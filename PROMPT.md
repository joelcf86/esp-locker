# ESP Locker - Contexto Actual del Proyecto

## Objetivo

Locker automatico para equipaje. El usuario elige un locker libre en la HMI
Nextion, el ESP32 marca el locker como ocupado e imprime un ticket con QR.
Al escanear el QR de regreso, el ESP32 identifica el locker y lo libera.

El ESP32 solo entrega senales de control a las etapas de potencia de los
actuadores. No alimenta directamente solenoides, cerraduras ni motores.

## Hardware Actual

| Componente | Detalle |
|---|---|
| MCU | ESP32-S3 N16R8 / DevKitC-1 |
| Pantalla | Nextion NX8048P070-011R, UART TTL, 3.3 V |
| Impresora | Kinwodon POS-8360L, USB Printer Class, VID `0416`, PID `5011` |
| Escaner | X7-1000A/JOVI, USB-COM CDC-ACM, VID `0218`, PID `0212` |
| Hub | Atolla USB, escaner e impresora conectados simultaneamente |
| Monitor/upload | Puente CH343 por el puerto UART de la placa |

El ESP32-S3 no tiene Bluetooth Classic. La impresora Bluetooth y
`BluetoothSerial` quedaron eliminados del firmware final.

## Pinout Definitivo

```text
Nextion TX/RX       GPIO17 / GPIO18       UART2 @ 9600
Buzzer activo       GPIO14                salida de control
Liberar todos       GPIO47                boton a GND, INPUT_PULLUP
Prueba escaneo      GPIO13                boton a GND, INPUT_PULLUP

Actuador locker 1   GPIO1                 salida a etapa de potencia
Actuador locker 2   GPIO2                 salida a etapa de potencia
Actuador locker 3   GPIO4                 salida a etapa de potencia
Actuador locker 4   GPIO5                 salida a etapa de potencia
Actuador locker 5   GPIO6                 salida a etapa de potencia

USB OTG D-          GPIO19
USB OTG D+          GPIO20
USB OTG VBUS        5 V
USB OTG GND         GND comun
```

Los cinco actuadores son **salidas**, no botones. Cada GPIO va solamente a la
entrada de control de su etapa de potencia. La etapa necesita fuente externa,
GND comun y proteccion adecuada; para bobinas se requiere diodo flyback.
El firmware usa salida activa en HIGH y un pulso de 1 segundo al guardar y al
liberar. Si la etapa es activa en LOW, hay que invertir `pulseActuator()`.

El buzzer activo indica el resultado del retiro: liberacion correcta = beep
corto, beep corto y beep largo; error de QR/token = tres beeps cortos.

Pines reservados y que no deben usarse para GPIO:

- GPIO19/20: USB D-/D+.
- GPIO26-32: Flash del modulo.
- GPIO33-37: PSRAM OPI del N16R8.
- GPIO0, 3, 45 y 46: strapping/arranque.
- GPIO43/44: UART0 por defecto.
- GPIO48: posible LED RGB de la placa.

El puente de pads USB-OTG de la placa debe estar soldado. El hub debe recibir
VBUS y tener GND comun. No conectar fuentes independientes a ambos puertos con
el puente cerrado.

## Firmware Master

Archivo principal:

```text
esp_locker_bt/esp_locker_bt.ino
```

El nombre del directorio conserva `bt` por compatibilidad con el repositorio,
pero el firmware actual ya no usa Bluetooth.

FQBN actual:

```text
esp32:esp32:esp32s3:USBMode=hwcdc,CDCOnBoot=default,PSRAM=opi,FlashSize=16M,PartitionScheme=default
```

Subir siempre a `115200`; el CH343 puede fallar a `921600`.

El firmware usa un unico stack USB Host del ESP-IDF. TinyUSB y el host IDF no
se usan juntos: TinyUSB no incluye clase Printer y ambos stacks no pueden ser
duenos simultaneos del periferico OTG.

El CDC del escaner se implementa manualmente:

- `SET_LINE_CODING`: 9600, 8N1.
- `SET_CONTROL_LINE_STATE`: DTR + RTS.
- Lectura bulk IN del endpoint `0x81`.
- Terminadores aceptados: TAB, CR y LF.
- Deduplicacion de payload repetido: 2 segundos.

La impresora usa bulk OUT en el endpoint `0x01` y comandos ESC/POS. El QR se
construye con `GS ( k`, sin libreria adicional.

## Estado y Persistencia

`lockerState[5]` es la fuente de verdad. `FREE` y `OCCUPIED` se guardan en
`Preferences`, namespace `locker`:

```text
lk0..lk4    estado de cada locker
opc         contador de operaciones
lang        idioma del ticket: 0=espanol, 1=ingles
```

`openLocker()` marca `OCCUPIED` antes de imprimir para evitar tickets
duplicados. Si la impresion falla, el locker queda ocupado y debe liberarse
manualmente.

Los cinco GPIO de actuadores se inicializan en LOW. `pulseActuator()` activa el
GPIO correcto durante 1 segundo al ocupar/guardar y al liberar el locker.

## Flujo Actual

1. Nextion envia la seleccion del locker.
2. `openLocker()` valida que este libre.
3. Se genera `operationId` y token de 64 bits.
4. Se guarda el estado ocupado.
5. Se imprime el ticket por USB.
6. Nextion recibe el nuevo bitmap de estados.
7. El escaner lee el QR del ticket.
8. El firmware extrae el numero de locker y llama `freeLocker()`.
9. El actuador recibe un pulso de 1 segundo.
10. `freeLocker()` guarda estado libre y actualiza Nextion.

Cada locker persiste tambien su operacion y token:

```text
op0..op4    operationId del ticket vigente
tk0..tk4    token de 64 bits del ticket vigente
```

Al escanear se deben validar simultaneamente locker, `operationId` y token. Un
QR de otro ticket, aunque tenga el mismo numero de locker, se rechaza y no
activa el actuador. Los QR simples `LOCKER:<n>` no sirven para liberar porque
no contienen las credenciales del ticket.

## Protocolo Nextion

Todos los comandos son cadenas terminadas por `FF FF FF`.

### Nextion hacia ESP32

```text
LOCKER:<n>     seleccionar y ocupar locker n
ADMIN:OK       abrir sesion admin (teclado flotante validado en la HMI)
ADMIN:OFF      cerrar sesion admin
ADMIN:PING     renovar la sesion admin sin sincronizar estados
OPEN=<n>       abrir locker n (pulsa actuador siempre, ocupado o libre)
FREE=<n>       liberar locker n solo si estaba ocupado
LANG:ES        imprimir siguientes tickets en espanol
LANG:EN        imprimir siguientes tickets en ingles
SCAN:ON        permitir una lectura para liberar locker
SCAN:OFF       cancelar el modo de retiro
BEEP           activar buzzer
ready          solicitar sincronizacion de estados
```

Tambien se aceptan `LANG=ES` y `LANG=EN`.

### Sesion admin

La HMI valida el PIN y luego envia:

```text
ADMIN:OK
```

El firmware abre una sesion de 5 minutos, sincroniza los cinco `lkX` con
`wepo` y responde con `sys0=1`. Mientras la sesion este activa acepta:

```text
OPEN=1
OPEN=2
OPEN=3
OPEN=4
OPEN=5
```

`OPEN=<n>` pulsa el actuador siempre, aunque el locker ya este libre. Si estaba
ocupado, ademas lo deja libre y actualiza la HMI. Es el comando que usan los
botones del panel de administracion.

`FREE=<n>` solo libera si estaba ocupado; si ya estaba libre no hace nada.

Cada comando admin renueva el tiempo de la sesion. Al salir, la HMI envia
`ADMIN:OFF` y el firmware responde `sys0=0`. Sin sesion admin, `OPEN=` y
`FREE=` se ignoran y solo quedan registrados en el monitor serie.

El boton fisico GPIO47 y el comando de consola `free <n>` no pasan por la
sesion admin: son mantenimiento local.

El idioma se debe enviar antes de `LOCKER:<n>`. Ejemplos:

```text
LANG:ES
LOCKER:5
```

```text
LANG:EN
LOCKER:5
```

El idioma se guarda en NVS y por defecto es espanol.

Para retirar pertenencias, la HMI debe enviar primero:

```text
SCAN:ON
```

El firmware acepta un QR valido solo mientras el modo de escaneo esta activo.
Despues de liberar un locker, cambia automaticamente a `SCAN:OFF`. La HMI puede
cancelar manualmente con `SCAN:OFF`. Tambien se aceptan `SCAN=ON` y `SCAN=OFF`.

Mientras la HMI no tenga el boton de retiro implementado, GPIO13 funciona como
boton temporal de prueba: presionarlo contra GND activa una lectura y permite
escanear un QR para liberar el locker correspondiente.

### ESP32 hacia Nextion

```text
LOCKER_OK=<n>
LOCKER_BUSY
LOCKER_STATE=<bitmap>
LANG_OK=ES
LANG_OK=EN
```

`LOCKER_STATE` usa un bit por locker: bit 0 = locker 1, hasta bit 4 = locker
5.

## Ticket e Idiomas

El texto del ticket se selecciona con `lang`:

Español:

```text
Escanea este codigo QR
para identificar tu locker:
Conserva este ticket
para recoger tus pertenencias
Tu espacio, mas simple
```

English:

```text
Scan this QR code
to identify your locker:
Keep this ticket
to collect your belongings
Your space, made simple
```

El encabezado, numero de locker, token y QR son iguales en ambos idiomas.

## Formatos QR Aceptados

El ticket generado usa:

```text
L=<locker>&I=<operationId>&T=<token>
```

Ejemplo:

```text
L=3&I=1&T=8A72F41C9B31D6E5
```

El parser del firmware tambien acepta:

```text
LOCKER:<n>
```

Para liberar deben coincidir `L`, `I` y `T` con los valores persistidos del
locker ocupado.

## Pruebas USB Verificadas

Sketches del repositorio:

```text
scanner_test/scanner_test.ino       prueba individual CDC
printer_test/printer_test.ino       prueba individual Printer Class
hub_test/hub_test.ino               enumeracion y descriptores del hub
usb_combo_test/usb_combo_test.ino   escaner + impresora simultaneos
```

Resultados confirmados:

- Escaner CDC directo: payload correcto y terminador TAB.
- Impresora USB directa: transferencia ESC/POS completada.
- Hub Atolla: ambos dispositivos enumeran simultaneamente.
- Combo: lectura del escaner e impresion por el mismo USB Host IDF.
- Payload real capturado: `L=5&I=3&T=981897898D90E92C`.

## Diagnostico por Monitor

```text
free <n>    liberar locker n
open <n>    ocupar e imprimir locker n para prueba
state       mostrar bitmap actual
boot wipe   borrar estado persistido
```

El monitor normal va por el CH343 en `/dev/ttyACM0`. `arduino-cli monitor`
puede mantener DTR/RTS en reset; para leer se usa el script local
`/tmp/opencode/serial_read.py`.

## Tests Pendientes

- Conectar la HMI con los comandos `LANG:ES` y `LANG:EN`.
- Confirmar ticket completo en ambos idiomas.
- Validar token persistido por locker antes de liberar en produccion.
- Verificar sincronizacion visual de `lk1..lk5` tras ocupacion y liberacion.

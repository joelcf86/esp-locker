# Proyecto Nextion - Locker BagPack

HMI del sistema de lockers para pantalla Nextion de 800x480.

## Abrir el proyecto

1. Abrir Nextion Editor.
2. `File > Open` y seleccionar `Locker_BagPack.HMI`.
3. Para probar: `Compile` y luego `Debug` (simulador).
4. Para la pantalla fisica: `Compile` genera el `.tft` y se copia a la microSD
   o se sube por el puerto serie de la Nextion.

## Contenido

| Archivo / carpeta | Uso |
|---|---|
| `Locker_BagPack.HMI` | Proyecto completo del editor Nextion |
| `fonts/` | Fuentes usadas por el proyecto |
| `*.bmp` | Fondos de 800x480 en RGB565 |
| `*.png` | Botones, iconos y paneles |

Los nombres de los archivos deben conservarse: el `.HMI` los referencia.
Si se mueve el proyecto de carpeta, hay que volver a importar las imagenes
desde el editor.

## Paginas

| Pagina | Funcion |
|---|---|
| `page0` | Seleccion de idioma |
| `page1` | Pantalla principal y teclado flotante de administracion |
| `page2` | Instrucciones / inicio |
| `page3` | Aviso de guardar pertenencias |
| `page4` | Animacion de generacion de QR |
| `page5` | Rejilla de lockers 1..5 |
| `page7` | Panel de administracion |

## Teclado flotante (page1)

- Se abre al tocar `p1`.
- Los digitos son `t1`..`t10` (1..9 y 0).
- `p15` borra el ultimo digito.
- `p16` valida el PIN.
- `t11` muestra la mascara.
- Al validar, la HMI envia `ADMIN:OK` al ESP32 y abre `page7`.

> El PIN se valida dentro de la HMI. Para produccion conviene cambiarlo y,
> si se requiere seguridad real, validarlo en el ESP32.

## Panel de administracion (page7)

Los botones `b0`..`b4` abren los lockers 1..5 con:

```text
OPEN=1 ... OPEN=5
```

`b5` cierra la sesion y vuelve a `page1`:

```text
ADMIN:OFF
```

`tm0` (1 segundo) repinta los botones segun `lk1..lk5` y envia
`ADMIN:PING` cada 60 segundos para mantener viva la sesion.

## Protocolo con el ESP32

| Comando | Efecto |
|---|---|
| `ADMIN:OK` | Abre sesion admin de 5 minutos |
| `ADMIN:PING` | Renueva la sesion |
| `ADMIN:OFF` | Cierra la sesion |
| `OPEN=<n>` | Abre el locker n siempre |
| `FREE=<n>` | Libera el locker n solo si estaba ocupado |

Comandos que envia el ESP32 a la HMI:

| Comando | Efecto |
|---|---|
| `lk1=0` ... `lk5=0` | Estado de cada locker |
| `wepo lk1,0` ... `wepo lk5,16` | Persistir estado en EEPROM |
| `LOCKER_STATE=<bitmap>` | Estado global (informativo) |
| `sys0=1` / `sys0=0` | Bandera de sesion admin |

## Persistencia

- `Program.s` hace `repo lk1,0` ... `repo lk5,16` al arrancar.
- `wepo` se ejecuta solo cuando cambia un estado.
- **El simulador no conserva la EEPROM entre reinicios**; la persistencia
  real solo se comprueba en la pantalla fisica.

## Notas

- No dejar bloques de `wepo` con ceros en `Program.s`: borran el estado en
  cada arranque.
- La HMI no libera lockers por si sola; solo refleja lo que ordena el ESP32.
- Para desarrollo se puede inyectar el estado desde el simulador con
  `lk1=1` / `lk1=0` en el panel "User MCU".

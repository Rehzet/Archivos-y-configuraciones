# Archivos y configuraciones
Este repositorio lo voy a utilizar para guardar mis archivos de configuración y otras cosillas.

## Scripts
###### Linux
* [Sound Blaster Z Switcher](https://raw.githubusercontent.com/Rehzet/Archivos-y-configuraciones/refs/heads/main/scripts/sbz_switcher.sh)

###### Raspberry Pi
* [Sincronizar tira LED iStrip+ con TV LG](https://raw.githubusercontent.com/Rehzet/Archivos-y-configuraciones/refs/heads/main/scripts/tv_istrip_sync.py): enciende o apaga la tira según el estado de la TV (webOS). Usa el comando `istrip` de [iStrip_plus](https://github.com/Rehzet/iStrip_plus).
  * Cuando la TV no está encendida (apagada, en espera o sin conexión), reenvía `istrip off` una vez por minuto durante 15 minutos (`--off-retry` y `--off-window`).
  * Uso: `tv_istrip_sync.py --tv-ip <IP de la TV> --strip-mac <MAC de la tira> [--istrip-command <ruta a istrip>]`

## Configuraciones

## Reglas udev
* [Deshabilitar modo ratón Ducky One 3 TKL RGB](https://raw.githubusercontent.com/Rehzet/Archivos-y-configuraciones/refs/heads/main/udev_rules/99-ducky-disable-mouse.rule)

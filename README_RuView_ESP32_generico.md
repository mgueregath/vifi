# Guia completa: prueba real de RuView con ESP32 generica

**Version:** 2026-07-03  
**Objetivo:** capturar CSI real con ESP32 clasicas/genericas y alimentar RuView mediante un bridge Serial CSV -> UDP ADR-018.

---

## 1. Arquitectura objetivo

```text
ESP32 #1 como AP/TX
        ↓ WiFi
ESP32 #2 como STA/RX capturando CSI
        ↓ Serial USB, CSV "CSI_DATA"
Python bridge
        ↓ UDP 5005, formato binario RuView ADR-018
RuView Docker
        ↓
http://localhost:3000
```

Esta guia no usa el firmware oficial de RuView para ESP32-S3/C6. Usa **ESP32-CSI-Tool** para capturar CSI desde ESP32 clasicas y un bridge Python para adaptar la salida a RuView.

---

## 2. Que hardware sirve

### Recomendado

- 2 x ESP32 DevKit V1
- ESP32-WROOM-32
- ESP32-WROVER
- NodeMCU ESP32

### No recomendado para esta prueba

- ESP8266
- Wemos D1 mini ESP8266
- NodeMCU ESP8266

El ESP32 clasico soporta captura CSI mediante las APIs WiFi CSI de ESP-IDF. ESP32-CSI-Tool esta disenado justamente para recolectar Channel State Information desde microcontroladores ESP32.

---

## 3. Software requerido

- ESP-IDF v4.3
- Git
- Python 3.8+
- Docker Desktop o Docker Engine
- pyserial
- numpy y matplotlib para visualizacion local opcional
- Driver USB de tu placa: CP210x, CH340 o FTDI

> Importante: ESP32-CSI-Tool requiere ESP-IDF v4.3. No uses ESP-IDF 5.x para esta guia inicial.

---

## 4. Instalar ESP-IDF v4.3

### Windows

Instala ESP-IDF v4.3 usando el instalador oficial de Espressif. Luego abre:

```text
ESP-IDF 4.3 PowerShell
```

Valida:

```powershell
idf.py --version
```

Debe responder algo similar a:

```text
ESP-IDF v4.3
```

### Linux/macOS

```bash
mkdir -p ~/esp
cd ~/esp
git clone -b v4.3 --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh esp32
. ./export.sh
idf.py --version
```

---

## 5. Clonar ESP32-CSI-Tool

```bash
git clone https://github.com/StevenMHernandez/ESP32-CSI-Tool.git
cd ESP32-CSI-Tool
```

Este repositorio trae tres modos:

- `active_ap`: crea un Access Point con ESP32.
- `active_sta`: se conecta al AP y genera trafico para capturar CSI.
- `passive`: escucha CSI pasivamente en un canal.

Para partir usa 2 placas:

```text
ESP32 #1 -> active_ap
ESP32 #2 -> active_sta
```

---

## 6. Flashear ESP32 #1 como active_ap

Conecta el primer ESP32 por USB.

```bash
cd ESP32-CSI-Tool/active_ap
idf.py set-target esp32
idf.py menuconfig
```

Configura:

```text
Serial flasher config
  -> idf.py monitor baud rate
  -> Custom Baud Rate
  -> 921600

Serial flasher config
  -> Custom baud rate value
  -> 921600

Component config
  -> Common ESP32-related
  -> UART console baud rate
  -> 921600

Component config
  -> Wi-Fi
  -> WiFi CSI (Channel State Information)
  -> habilitar

Component config
  -> FreeRTOS
  -> Tick rate (Hz)
  -> 1000

ESP32 CSI Tool Config
  -> configura SSID/password del AP si aparece disponible
```

Compila y flashea:

```bash
idf.py build
idf.py flash monitor
```

Para salir del monitor:

```text
Ctrl + ]
```

Deja este ESP32 energizado y corriendo.

---

## 7. Flashear ESP32 #2 como active_sta

Abre otra terminal ESP-IDF y conecta el segundo ESP32.

```bash
cd ESP32-CSI-Tool/active_sta
idf.py set-target esp32
idf.py menuconfig
```

Configura lo mismo:

```text
baud 921600
WiFi CSI habilitado
FreeRTOS tick 1000
SSID/password igual al AP del ESP32 #1
```

Compila y flashea:

```bash
idf.py build
idf.py flash monitor
```

Si todo esta bien, comenzaras a ver lineas:

```text
CSI_DATA,...
```

---

## 8. Guardar una captura CSV de prueba

### Linux/macOS

```bash
idf.py monitor | grep "CSI_DATA" > prueba_csi.csv
```

### Windows PowerShell

```powershell
idf.py monitor | findstr "CSI_DATA" > prueba_csi.csv
```

Dejalo 30 a 60 segundos y revisa:

### Linux/macOS

```bash
head prueba_csi.csv
```

### Windows

```powershell
Get-Content .\prueba_csi.csv -TotalCount 5
```

Deberias ver algo similar a:

```text
CSI_DATA,STA,XX:XX:XX:XX:XX:XX,-42,...
```

---

## 9. Visualizar amplitud CSI antes de RuView

Instala dependencias:

```bash
pip install numpy matplotlib
```

Ejecuta desde `active_sta`:

```bash
idf.py monitor | python ../python_utils/serial_plot_csi_live.py
```

Prueba fisica:

```text
1. Deja los ESP32 quietos.
2. Alejate.
3. Camina entre ambos.
4. Sientate cerca.
5. Mueve una mano cerca de la linea entre ambos ESP32.
```

Si el grafico cambia, ya tienes CSI real.

---

## 10. Levantar RuView

En otra terminal:

```bash
docker run --rm   -e CSI_SOURCE=esp32   -p 3000:3000   -p 5005:5005/udp   ruvnet/wifi-densepose:latest
```

Abre:

```text
http://localhost:3000
```

En este punto RuView aun no recibira datos del ESP32-CSI-Tool directamente, porque ESP32-CSI-Tool emite CSV por serial y RuView espera frames UDP binarios ADR-018. Para eso usamos el bridge.

---

## 11. Crear bridge Serial CSV -> UDP RuView

Crea un archivo llamado:

```text
esp32_csi_to_ruview.py
```

Con este contenido:

```python
#!/usr/bin/env python3
import argparse
import csv
import socket
import struct
import sys
import time

try:
    import serial
except ImportError:
    print("Falta pyserial. Instala con: pip install pyserial", file=sys.stderr)
    raise

MAGIC = 0xC5110001


def int8(value: int) -> int:
    """Convierte entero Python a rango int8 valido."""
    if value < -128:
        return -128
    if value > 127:
        return 127
    return value


def to_u8_from_i8(value: int) -> int:
    """
    Convierte int8 con signo (-128..127) a byte equivalente (0..255).
    """
    return int8(value) & 0xFF


def parse_csi_payload(raw: str) -> list[int]:
    """
    Recibe el campo tipo:
      "[1 2 -3 4 ... ]"
    y devuelve lista de enteros int8.
    """
    raw = raw.strip().replace("[", "").replace("]", "")
    values = []

    for part in raw.split():
        part = part.strip()
        if not part:
            continue
        try:
            values.append(int8(int(part)))
        except ValueError:
            continue

    # Debe ser par: I/Q o imag/real.
    if len(values) % 2 != 0:
        values = values[:-1]

    return values


def channel_to_freq_mhz(channel: int) -> int:
    """Convierte canal WiFi 2.4 GHz a frecuencia central aproximada."""
    if 1 <= channel <= 14:
        return 2407 + channel * 5
    return 2412


def build_ruview_frame(row: list[str], seq: int, node_id: int, swap_iq: bool) -> bytes | None:
    """
    Convierte una linea CSV de ESP32-CSI-Tool a frame ADR-018 de RuView.

    Formato RuView:
      0      u32 magic 0xC5110001 LE
      4      u8 node_id
      5      u8 n_antennas
      6      u16 n_subcarriers
      8      u32 frequency MHz
      12     u32 sequence
      16     i8 RSSI
      17     i8 noise floor
      18-19  reserved
      20..   I/Q pairs int8
    """
    # Header oficial de ESP32-CSI-Tool:
    # type,role,mac,rssi,rate,sig_mode,mcs,bandwidth,smoothing,not_sounding,
    # aggregation,stbc,fec_coding,sgi,noise_floor,ampdu_cnt,channel,
    # secondary_channel,local_timestamp,ant,sig_len,rx_state,real_time_set,
    # real_timestamp,len,CSI_DATA

    if len(row) < 26:
        return None

    if row[0].strip() != "CSI_DATA":
        return None

    try:
        rssi = int8(int(row[3]))
    except Exception:
        rssi = -127

    try:
        noise_floor = int8(int(row[14]))
    except Exception:
        noise_floor = -96

    try:
        channel = int(row[16])
    except Exception:
        channel = 1

    csi_values = parse_csi_payload(row[25])

    if len(csi_values) < 2:
        return None

    # ESP32-CSI-Tool suele entregar pares en orden imag, real.
    # RuView describe I/Q. Para amplitud da igual; para fase puede cambiar.
    # swap_iq=True reordena cada par: imag,real -> real,imag.
    payload = bytearray()

    if swap_iq:
        for i in range(0, len(csi_values), 2):
            imag = csi_values[i]
            real = csi_values[i + 1]
            payload.append(to_u8_from_i8(real))
            payload.append(to_u8_from_i8(imag))
    else:
        for v in csi_values:
            payload.append(to_u8_from_i8(v))

    n_antennas = 1
    n_subcarriers = len(payload) // 2
    freq_mhz = channel_to_freq_mhz(channel)

    header = struct.pack(
        "<IBBHIbbH",
        MAGIC,
        node_id & 0xFF,
        n_antennas,
        n_subcarriers,
        freq_mhz,
        seq & 0xFFFFFFFF,
        rssi,
        noise_floor,
        0,
    )

    return header + bytes(payload)


def main():
    parser = argparse.ArgumentParser(
        description="Bridge ESP32-CSI-Tool serial CSV to RuView UDP ADR-018 frames"
    )
    parser.add_argument("--serial-port", required=True, help="Ej: COM7, /dev/ttyUSB0, /dev/cu.usbserial-XXXX")
    parser.add_argument("--baud", type=int, default=921600)
    parser.add_argument("--target-host", default="127.0.0.1")
    parser.add_argument("--target-port", type=int, default=5005)
    parser.add_argument("--node-id", type=int, default=1)
    parser.add_argument("--swap-iq", action="store_true", help="Reordena pares imag,real a real,imag")
    parser.add_argument("--print-every", type=int, default=100)
    args = parser.parse_args()

    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

    print(f"Abriendo serial {args.serial_port} @ {args.baud}")
    print(f"Enviando UDP a {args.target_host}:{args.target_port}")
    print("Esperando lineas CSI_DATA...")

    ser = serial.Serial(args.serial_port, args.baud, timeout=1)

    seq = 0
    sent = 0
    bad = 0
    t0 = time.time()

    while True:
        raw = ser.readline()
        if not raw:
            continue

        try:
            line = raw.decode("utf-8", errors="ignore").strip()
        except Exception:
            bad += 1
            continue

        if "CSI_DATA" not in line:
            continue

        try:
            row = next(csv.reader([line]))
            frame = build_ruview_frame(row, seq, args.node_id, args.swap_iq)
            if frame is None:
                bad += 1
                continue

            sock.sendto(frame, (args.target_host, args.target_port))
            seq += 1
            sent += 1

            if sent % args.print_every == 0:
                dt = max(time.time() - t0, 0.001)
                print(f"frames enviados={sent}, malos={bad}, rate={sent/dt:.1f} fps, last_size={len(frame)} bytes")

        except KeyboardInterrupt:
            print("Saliendo...")
            break
        except Exception as e:
            bad += 1
            if bad % 20 == 0:
                print(f"Errores acumulados={bad}, ultimo={e}", file=sys.stderr)


if __name__ == "__main__":
    main()

```

Instala dependencia:

```bash
pip install pyserial
```

---

## 12. Identificar puerto serial

### Windows

```powershell
Get-PnpDevice -Class Ports
```

Ejemplo:

```text
COM7
```

### Linux

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

### macOS

```bash
ls /dev/cu.*
```

---

## 13. Ejecutar el bridge

### Windows

```powershell
python esp32_csi_to_ruview.py --serial-port COM7 --baud 921600 --target-host 127.0.0.1 --target-port 5005 --swap-iq
```

### Linux/macOS

```bash
python3 esp32_csi_to_ruview.py --serial-port /dev/ttyUSB0 --baud 921600 --target-host 127.0.0.1 --target-port 5005 --swap-iq
```

Si RuView esta en otra maquina:

```bash
python3 esp32_csi_to_ruview.py   --serial-port /dev/ttyUSB0   --target-host 192.168.1.50   --target-port 5005   --swap-iq
```

Salida esperada:

```text
Abriendo serial COM7 @ 921600
Enviando UDP a 127.0.0.1:5005
Esperando lineas CSI_DATA...
frames enviados=100, malos=0, rate=32.4 fps, last_size=...
```

---

## 14. Validar paquetes UDP

### Linux/Raspberry Pi

```bash
sudo tcpdump -ni any udp port 5005 -X
```

### Windows

Usa Wireshark con filtro:

```text
udp.port == 5005
```

El frame debe comenzar con el magic `0xC5110001`, que es el identificador de frame CSI ADR-018 esperado por RuView.

---

## 15. Prueba fisica recomendada

Ubica los ESP32 asi:

```text
ESP32 AP  -------- persona -------- ESP32 STA
```

Configuracion inicial:

```text
Distancia entre ESP32: 1.5 m a 3 m
Altura: 80 cm a 1.5 m
Ambos en la misma habitacion
Sin metal pegado a las placas
```

Secuencia de prueba:

```text
1. Deja la zona vacia durante 30-60 segundos.
2. Entra caminando entre ambos ESP32.
3. Quedate quieto entre ambos.
4. Sientate a 1-2 metros.
5. Mueve una mano cerca de la linea directa.
6. Sal de la zona.
7. Compara cambios en RuView y en el contador del bridge.
```

Evita al inicio:

```text
microondas cerca
ventiladores cerca
motores
notebook muy pegado al ESP32
placas tocando superficies metalicas
distancias mayores a 5 m
paredes entre ambos nodos
```

---

## 16. Opcion con 3 ESP32: modo passive

Si tienes 3 ESP32:

```text
ESP32 #1 -> active_ap
ESP32 #2 -> active_sta
ESP32 #3 -> passive
```

El modo `passive` escucha paquetes en un canal. Por defecto escucha canal 3; si tu AP usa otro canal, debes cambiarlo en el codigo del proyecto `passive`.

Flasheo:

```bash
cd ESP32-CSI-Tool/passive
idf.py set-target esp32
idf.py menuconfig
idf.py build
idf.py flash monitor
```

Esto es util para capturar desde otro punto del espacio, pero no es necesario para la primera prueba.

---

## 17. Que resultados son realistas

Con esta guia puedes lograr:

```text
- Captura CSI real con ESP32 clasica.
- CSV CSI real por serial.
- Visualizacion de amplitud CSI.
- Deteccion visible de cambios por movimiento.
- Envio hacia RuView por UDP.
- Dashboard RuView alimentado con datos reales convertidos.
```

No esperes todavia:

```text
- Pose corporal precisa.
- Conteo robusto de multiples personas.
- Medicion medica de frecuencia cardiaca o respiracion.
- Resultados equivalentes a un setup RuView oficial con ESP32-S3/C6 optimizado.
```

Esta guia permite validar la idea y el flujo de datos. Para una prueba mas robusta conviene pasar luego a ESP32-S3 o ESP32-C6.

---

## 18. Troubleshooting

### No aparece `CSI_DATA`

Revisa:

```text
- Estas usando ESP-IDF v4.3.
- Activaste WiFi CSI en menuconfig.
- Baud rate configurado a 921600.
- active_sta esta conectado al active_ap.
- SSID/password coinciden.
- Ambos ESP32 estan energizados.
```

### El monitor muestra caracteres raros

Prueba otro baud rate:

```text
921600
1000000
1152000
1500000
1552000
```

### El bridge no envia frames

Verifica el puerto:

```bash
python esp32_csi_to_ruview.py --serial-port COM7 --baud 921600 --target-port 5005 --swap-iq
```

Si estas en Linux puede ser:

```bash
python3 esp32_csi_to_ruview.py --serial-port /dev/ttyUSB0 --baud 921600 --target-port 5005 --swap-iq
```

### RuView no recibe nada en Windows

Abre UDP 5005:

```powershell
New-NetFirewallRule -DisplayName "RuView UDP 5005" `
  -Direction Inbound `
  -Protocol UDP `
  -LocalPort 5005 `
  -Action Allow
```

### Docker en Windows no recibe UDP desde el host

Prueba estas opciones:

```text
1. Ejecutar RuView en Linux o Raspberry Pi.
2. Enviar el bridge a la IP real de la maquina que corre RuView.
3. Validar con Wireshark que UDP 5005 llega.
4. Probar RuView fuera de Docker si tienes toolchain Rust lista.
```

### La senal no cambia aunque hay datos

Prueba:

```text
- Separar mas los ESP32.
- Ubicarlos a 1-1.5 m de altura.
- Cruzar fisicamente entre ambos.
- Evitar superficies metalicas.
- Alejar las placas del notebook.
- Cambiar orientacion de las antenas.
```

---

## 19. Orden exacto recomendado

```text
1. Instalar ESP-IDF v4.3.
2. Clonar ESP32-CSI-Tool.
3. Flashear active_ap en ESP32 #1.
4. Flashear active_sta en ESP32 #2.
5. Confirmar lineas CSI_DATA.
6. Guardar prueba_csi.csv.
7. Ver grafico con serial_plot_csi_live.py.
8. Levantar RuView Docker.
9. Crear esp32_csi_to_ruview.py.
10. Ejecutar bridge serial -> UDP.
11. Abrir http://localhost:3000.
12. Hacer prueba fisica entre los dos ESP32.
```

---

## 20. Referencias tecnicas

- RuView: https://github.com/ruvnet/RuView
- ESP32-CSI-Tool: https://github.com/StevenMHernandez/ESP32-CSI-Tool
- ESP-IDF v4.3 Get Started: https://docs.espressif.com/projects/esp-idf/en/release-v4.3/esp32/get-started/index.html
- ESP-IDF WiFi CSI API: https://docs.espressif.com/projects/esp-idf/en/release-v4.3/esp32/api-reference/network/esp_wifi.html
- RuView ADR-018 / frame format: https://github.com/ruvnet/RuView/blob/main/docs/adr/ADR-018-esp32-dev-implementation.md
- RuView ESP32-S3 firmware README: https://github.com/ruvnet/RuView/blob/main/firmware/esp32-csi-node/README.md

---

## 21. Nota final

Este procedimiento es una adaptacion practica para usar ESP32 clasicas/genericas. Sirve para validar captura CSI real y alimentar RuView, pero no reemplaza completamente el pipeline oficial para ESP32-S3/C6. Para una prueba de campo mas estable, el siguiente paso recomendado es repetir la prueba con ESP32-S3 y firmware RuView oficial.

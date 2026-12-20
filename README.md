# Aerotermia Kosner AQUARIS D HT R‑290 en Home Assistant (RS485 / Modbus)

Así es como metí mi aerotermia **Kosner AQUARIS D HT R‑290 MONOBLOC** en Home Assistant: todo en local, sin nube de por medio. Una Waveshare con ESP32 y RS485 integrado, ESPHome, y a hablar Modbus RTU con la máquina. Se leen todos los sensores y, además, se puede **controlar** (modo, consignas, ACS, modo silencio y demás).

Lo he documentado pensando en quien empieza. Vas desde por dónde entran los cables hasta ver las entidades en Home Assistant, sin saltarte pasos.

![ESPHome](https://img.shields.io/badge/ESPHome-2026.x-blue) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-local-41BDF5) ![Licencia](https://img.shields.io/badge/licencia-MIT-green)

Así queda el panel en Home Assistant (el YAML de las tarjetas está en la [guía 5](docs/05-entidades-y-control.md#las-tarjetas-del-panel)):

<img src="docs/imgs/panel-home-assistant.png" alt="Panel de la aerotermia en Home Assistant" width="520">

---

## ⚠️ Antes de meter mano

- **Hay 230 V y hay propano.** Te vas a conectar al bus RS485 de una máquina enchufada a la red y con circuito de refrigerante R‑290 (propano, que es inflamable). Abrir el equipo puede **cargarte la garantía** y, si lo haces mal, es peligroso de verdad. Va bajo tu responsabilidad; si dudas, que lo vea un instalador.
- **Conecta en la unidad exterior, la que lleva el compresor.** En el monobloc hay **dos placas con la misma regleta** (`GND · L_A · L_B · H1 · H2`): la del depósito o unidad interior y la de la **unidad exterior**, dentro de la máquina. El Modbus contesta en los **H1/H2 de la exterior**; en los de la interior no contestó nada en las pruebas de otros usuarios ([issue 2](https://github.com/eibidia/kosner-aerotermia-esphome/issues/2)). Si el ESP arranca pero no llega ni un byte («Stop waiting for response» en el log), empieza por revisar esto.
- **Primero lee, luego escribe.** Empieza leyendo registros y entendiendo qué es cada cosa. No toques consignas hasta tener el mapa Modbus claro.
- **Esto no es oficial de Kosner.** Es un proyecto de aficionado, sin ninguna relación con el fabricante. "Kosner" y "AQUARIS" son de sus dueños.
- **Sobre el manual.** Las tablas de registros y códigos salen de mis notas observando la máquina con el manual al lado; no hay páginas del manual copiadas aquí.

---

## Qué necesitas (hardware)

Para la aerotermia uso **un Waveshare ESP32-S3-RS485-CAN**, con el transceptor RS485 integrado y aislado. El segundo módulo que se ve en las fotos lo uso para el fancoil. [Fotos del cuadro y de los módulos](https://github.com/eibidia/kosner-aerotermia-esphome/issues/1#issuecomment-6831825596) · [Proyecto del fancoil](https://github.com/eibidia/kosner-fancoil-esphome)

| Pieza | Detalle |
|---|---|
| Waveshare ESP32-S3-RS485-CAN | ESP32‑S3 con RS485 aislado y 16 MB de flash (en ESPHome: `board: esp32-s3-devkitc-1`). [Documentación](https://www.waveshare.com/wiki/ESP32-S3-RS485-CAN) |
| Alimentación | USB‑C de 5 V o su borne de 7 a 36 V CC (yo, una fuente de unos 12 V en carril DIN). **Solo una de las dos a la vez** |
| Cable de par trenzado | Para el bus A/B hasta la placa de la unidad exterior de la aerotermia |

El bus de esta máquina va en **Modbus RTU, dirección 251, 9600 8N2**. El detalle fino y las fotos, en la guía de conexiones.

> ¿Prefieres un ESP32-S3 DevKitC con un transceptor RS485 suelto? Esta guía no lo cubre. Si lo montas, usa un transceptor de **3,3 V** (tipo MAX3485) o adapta el nivel de `RO`: un MAX485 alimentado a 5 V mete 5 V en un pin de 3,3 V del ESP32-S3 y puede dañarlo (ver [issue 1](https://github.com/eibidia/kosner-aerotermia-esphome/issues/1)).

---

## Cómo está organizado esto

Dos partes bien separadas: por un lado el cableado, por otro la configuración en Home Assistant.

| Documento | De qué va |
|---|---|
| [`docs/01-conexiones-fisicas.md`](docs/01-conexiones-fisicas.md) | Dónde van los cables RS485 (bornes H1/H2 de la unidad exterior), la Waveshare y fotos del montaje |
| [`docs/02-configuracion-esphome.md`](docs/02-configuracion-esphome.md) | Instalar ESPHome, el `secrets.yaml`, flashear la placa y adoptarla en Home Assistant |
| [`docs/03-mapa-modbus.md`](docs/03-mapa-modbus.md) | Tablas de registros **3X (lectura)** y **4X (escritura/control)** con sus escalas |
| [`docs/04-codigos-averia-proteccion.md`](docs/04-codigos-averia-proteccion.md) | Códigos **E (avería)** y **P (protección)** |
| [`docs/05-entidades-y-control.md`](docs/05-entidades-y-control.md) | Qué entidades salen en HA, cómo tocar modo/consignas/ACS/silencio y el YAML del panel |
| [`esphome/aerotermia.yaml`](esphome/aerotermia.yaml) | El firmware ESPHome completo |

---

## En cuatro pasos (si ya te manejas)

1. **Conecta** la Waveshare a los bornes **H1/H2 de la placa de la unidad exterior**, la del compresor, y no a los de la interior. → [guía](docs/01-conexiones-fisicas.md)
2. `cp secrets.yaml.example secrets.yaml` y mete tu WiFi y tus claves (ese fichero está en `.gitignore`, no se sube).
3. Flashea `esphome/aerotermia.yaml` con ESPHome. → [guía](docs/02-configuracion-esphome.md)
4. Home Assistant descubre el dispositivo solo. Lo adoptas y aparecen todos los sensores y controles.

Y si te apetece, luego montas tarjetas de panel para el clima y el ACS.

---

## Gracias y aportes

Todo esto sale de trastear e ir documentando. Si mejoras algo, los PR son bienvenidos. Sin garantías (licencia MIT).

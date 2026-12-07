# Aerotermia Kosner AQUARIS D HT R‑290 en Home Assistant (RS485 / Modbus)

Así es como metí mi aerotermia **Kosner AQUARIS D HT R‑290 MONOBLOC** en Home Assistant: todo en local, sin nube de por medio. Un ESP32 con un módulo RS485, ESPHome, y a hablar Modbus RTU con la máquina. Se leen todos los sensores y, además, se puede **controlar** (modo, consignas, ACS, modo silencio y demás).

Lo he documentado pensando en quien empieza. Vas desde por dónde entran los cables hasta ver las entidades en Home Assistant, sin saltarte pasos.

![ESPHome](https://img.shields.io/badge/ESPHome-2026.x-blue) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-local-41BDF5) ![Licencia](https://img.shields.io/badge/licencia-MIT-green)

Así queda el panel en Home Assistant (el YAML de las tarjetas está en la [guía 5](docs/05-entidades-y-control.md#las-tarjetas-del-panel)):

<img src="docs/imgs/panel-home-assistant.png" alt="Panel de la aerotermia en Home Assistant" width="520">

---

## ⚠️ Antes de meter mano

- **Hay 230 V y hay propano.** Te vas a conectar al bus RS485 de una máquina enchufada a la red y con circuito de refrigerante R‑290 (propano, que es inflamable). Abrir el equipo puede **cargarte la garantía** y, si lo haces mal, es peligroso de verdad. Va bajo tu responsabilidad; si dudas, que lo vea un instalador.
- **Primero lee, luego escribe.** Empieza leyendo registros y entendiendo qué es cada cosa. No toques consignas hasta tener el mapa Modbus claro.
- **Esto no es oficial de Kosner.** Es un proyecto de aficionado, sin ninguna relación con el fabricante. "Kosner" y "AQUARIS" son de sus dueños.
- **Sobre el manual.** Las tablas de registros y códigos salen de mis notas observando la máquina con el manual al lado; no hay páginas del manual copiadas aquí.

---

## Qué necesitas (hardware)

Para la aerotermia uso **un Waveshare ESP32-S3-RS485-CAN**, con el transceptor RS485 integrado. El segundo módulo que se ve en las fotos lo uso para el fancoil. [Fotos del cuadro y de los módulos](https://github.com/eibidia/kosner-aerotermia-esphome/issues/1#issuecomment-6831825596) · [Proyecto del fancoil](https://github.com/eibidia/kosner-fancoil-esphome)

Vale cualquiera de estos dos montajes; el firmware es el mismo y usa los mismos pines (TX `GPIO17`, RX `GPIO18`, DE/RE `GPIO21`):

| Opción | Piezas | Comentario |
|---|---|---|
| **A · Todo en uno** (la que uso yo) | Waveshare ESP32‑S3‑RS485‑CAN | RS485 ya integrado: solo hay que llevar A/B a la máquina. La más sencilla. |
| **B · Placa + transceptor** | ESP32‑S3 DevKitC‑1 o similar + módulo TTL↔RS485 con pin DE/RE | Mejor un módulo de **3,3 V** (MAX3485 / SP3485). Con un MAX485 de 5 V hay que adaptar el nivel de `RO` ([por qué](https://github.com/eibidia/kosner-aerotermia-esphome/issues/1)). |

Además, en los dos casos: **par trenzado** para el bus A/B hasta la placa de control y **5 V** para la placa (fuente o USB).

El bus de esta máquina va en **Modbus RTU, dirección 251, 9600 8N2**. El detalle fino y las fotos, en la guía de conexiones.

---

## Cómo está organizado esto

Dos partes bien separadas: por un lado el cableado, por otro la configuración en Home Assistant.

| Documento | De qué va |
|---|---|
| [`docs/01-conexiones-fisicas.md`](docs/01-conexiones-fisicas.md) | Dónde van los cables RS485 (bornes H1/H2), pines del ESP32, fotos del montaje |
| [`docs/02-configuracion-esphome.md`](docs/02-configuracion-esphome.md) | Instalar ESPHome, el `secrets.yaml`, flashear la placa, adoptarla en Home Assistant y qué hacer si algo falla |
| [`docs/03-mapa-modbus.md`](docs/03-mapa-modbus.md) | Tablas de registros **3X (lectura)** y **4X (escritura/control)** con sus escalas |
| [`docs/04-codigos-averia-proteccion.md`](docs/04-codigos-averia-proteccion.md) | Códigos **E (avería)** y **P (protección)** |
| [`docs/05-entidades-y-control.md`](docs/05-entidades-y-control.md) | Qué entidades salen en HA, cómo tocar modo/consignas/ACS/silencio y el YAML del panel |
| [`esphome/aerotermia.yaml`](esphome/aerotermia.yaml) | El firmware ESPHome completo |
| [`secrets.yaml.example`](secrets.yaml.example) | Plantilla de secretos (WiFi, clave de la API, OTA) |

---

## Puesta en marcha

Si es tu primera vez, sigue las guías en orden: [1) conexiones](docs/01-conexiones-fisicas.md) → [2) firmware y Home Assistant](docs/02-configuracion-esphome.md). La guía 2 lo explica botón a botón, tanto desde el complemento de ESPHome de Home Assistant como desde el ordenador.

Si ya te manejas con ESPHome, son cuatro pasos:

1. **Flashea la placa en la mesa**, por USB (necesitas Python 3.12 o superior):

   ```bash
   git clone https://github.com/eibidia/kosner-aerotermia-esphome.git
   cd kosner-aerotermia-esphome
   pip install esphome
   cp secrets.yaml.example esphome/secrets.yaml   # y rellénalo: WiFi, api_key, contraseña OTA
   esphome run esphome/aerotermia.yaml
   ```

   `secrets.yaml` tiene que estar **en la misma carpeta que el YAML** (`esphome/`). Está en `.gitignore`: no se sube.
2. **Conecta** el RS485 a la placa de control de la aerotermia: A(D+) → `H2`, B(D−) → `H1`. → [guía](docs/01-conexiones-fisicas.md)
3. Home Assistant **descubre el dispositivo solo**. Lo adoptas con tu `api_key` y aparecen todos los sensores y controles.
4. Comprueba que llegan lecturas reales (por ejemplo `Aero · Agua entrada TA`). Si todo sale en *Desconocido*, el bus no comunica: [qué revisar](docs/01-conexiones-fisicas.md#paso-8--si-no-comunica-lo-normal-la-primera-vez).

Y si te apetece, luego montas las [tarjetas del panel](docs/05-entidades-y-control.md#las-tarjetas-del-panel) para el clima y el ACS.

### Probado con

- **Máquina:** Kosner AQUARIS D HT R‑290 MONOBLOC de 16 kW trifásica. Otras potencias o revisiones de placa pueden comportarse distinto; si la tuya no contesta, mira las [issues](https://github.com/eibidia/kosner-aerotermia-esphome/issues) y cuenta tu caso.
- **ESPHome:** 2026.11 (la configuración valida sin errores; el aviso sobre la contraseña de `ota` es informativo).

---

## Gracias y aportes

Todo esto sale de trastear e ir documentando. Si mejoras algo, los PR son bienvenidos. Sin garantías (licencia MIT).

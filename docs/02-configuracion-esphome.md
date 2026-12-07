# 2) Configuración en ESPHome y Home Assistant — Aerotermia

Aquí grabas el firmware en la placa y la das de alta en Home Assistant. No hace falta saber programar: es copiar, rellenar cuatro datos y pulsar un botón.

> **Consejo:** haz esta guía **con la placa en la mesa**, conectada por USB al ordenador, antes de llevarla a la máquina. Así separas problemas: primero que arranque y coja WiFi, luego el bus (guía 1).

## Qué necesitas

- La placa ESP32‑S3 y un **cable USB de datos** (muchos cables son solo de carga y no sirven).
- Home Assistant funcionando en tu red.
- El nombre y la contraseña de tu WiFi de **2,4 GHz** (el ESP32 no ve redes de 5 GHz).
- Los dos ficheros de este repo: [`esphome/aerotermia.yaml`](../esphome/aerotermia.yaml) y [`secrets.yaml.example`](../secrets.yaml.example).

Hay dos maneras de hacerlo. Elige **una**:

| Camino | Para quién |
|---|---|
| **A · Desde Home Assistant** (ESPHome Device Builder) | Lo más cómodo si usas Home Assistant OS. Todo con el navegador. |
| **B · Desde tu ordenador** (línea de comandos) | Si tu Home Assistant va en Docker sin complementos, o prefieres la terminal. |

---

## Camino A · Desde Home Assistant

### A1 — Instala ESPHome Device Builder

En Home Assistant: **Ajustes → Complementos** (en las versiones recientes se llama **Aplicaciones**) **→ tienda → ESPHome Device Builder → Instalar → Iniciar**. Marca *Mostrar en la barra lateral* y ábrelo.

### A2 — Rellena los secretos

Arriba a la derecha pulsa **SECRETS**. Pega ahí el contenido de [`secrets.yaml.example`](../secrets.yaml.example) y cambia los valores por los tuyos:

| Clave | Qué poner |
|---|---|
| `wifi_ssid` / `wifi_password` | Tu WiFi de 2,4 GHz |
| `ap_ssid` / `ap_password` | Nombre y contraseña (mínimo 8 caracteres) de la red de rescate que crea el ESP si no encuentra tu WiFi |
| `api_key` | Una clave de cifrado en base64 (abajo tienes cómo generarla) |
| `ota_password` | Una contraseña cualquiera, para las actualizaciones por WiFi |

Para la `api_key` vale cualquiera de estos dos comandos (cópiate el resultado, lo pide Home Assistant en el paso final):

```bash
openssl rand -base64 32
```

```bash
python3 -c "import secrets,base64;print(base64.b64encode(secrets.token_bytes(32)).decode())"
```

Guarda con **SAVE**.

### A3 — Crea el dispositivo y pega el firmware

1. Pulsa **+ NEW DEVICE**, ponle un nombre (por ejemplo `aerotermiabus`) y, si el asistente te ofrece instalar ya, **sáltatelo** (*Skip*).
2. En la tarjeta del dispositivo pulsa **EDIT**.
3. Borra todo lo que haya y pega el contenido completo de [`esphome/aerotermia.yaml`](../esphome/aerotermia.yaml).
4. **SAVE**.

Antes de instalar, repasa en el propio fichero las tres cosas que dependen de tu montaje (ver [Qué puedes tocar](#qué-puedes-tocar-en-el-yaml)).

### A4 — Primer flasheo, por USB

La placa viene virgen, así que **la primera vez va por cable** (todavía no tiene WiFi ni OTA).

1. Pulsa **INSTALL**.
2. Elige una de las dos opciones por cable:
   - **Plug into this computer**: la placa va al USB del ordenador desde el que estás navegando. Necesita Chrome o Edge.
   - **Plug into the computer running ESPHome Device Builder**: la placa va al USB del equipo donde corre Home Assistant.
3. Selecciona el puerto serie y espera. La primera compilación tarda **varios minutos** (descarga las herramientas); las siguientes van mucho más rápido.

Si no aparece ningún puerto, o no entra en modo de grabación: cambia de cable y prueba a **mantener pulsado el botón BOOT** de la placa mientras la conectas al USB.

A partir de aquí todas las actualizaciones van **por WiFi** (*INSTALL → Wirelessly*), sin cables.

Sigue en [Adoptarla en Home Assistant](#adoptarla-en-home-assistant).

---

## Camino B · Desde tu ordenador (línea de comandos)

Necesitas **Python 3.12 o superior** y `git`. En Windows usa PowerShell; los comandos son los mismos salvo donde se indica.

```bash
# 1. Descarga el proyecto
git clone https://github.com/eibidia/kosner-aerotermia-esphome.git
cd kosner-aerotermia-esphome

# 2. Instala ESPHome en un entorno aparte
python3 -m venv .venv
source .venv/bin/activate          # en Windows:  .venv\Scripts\Activate.ps1
pip install esphome

# 3. Crea tu fichero de secretos JUNTO al YAML del firmware
cp secrets.yaml.example esphome/secrets.yaml      # en Windows:  copy secrets.yaml.example esphome\secrets.yaml
```

Abre `esphome/secrets.yaml` con cualquier editor y rellénalo (la tabla del paso [A2](#a2--rellena-los-secretos) explica cada clave y cómo generar la `api_key`). Ese fichero está en `.gitignore`: no se sube a GitHub.

```bash
# 4. Comprueba que la configuración es válida (no toca la placa)
esphome config esphome/aerotermia.yaml
```

Tiene que terminar con `INFO Configuration is valid!`. Entonces conecta la placa por USB y:

```bash
# 5. Compila y graba. La primera vez elige el puerto serie (/dev/ttyACM0, /dev/ttyUSB0, COM3…)
esphome run esphome/aerotermia.yaml
```

La primera compilación descarga las herramientas de Espressif y tarda unos minutos. Cuando acabe de grabar, el mismo comando se queda mostrando los **logs** de la placa: debes ver que se conecta a tu WiFi y la IP que le ha tocado.

Para las siguientes veces:

```bash
esphome run esphome/aerotermia.yaml     # ahora ofrece "Over The Air": actualiza por WiFi
esphome logs esphome/aerotermia.yaml    # solo ver los logs
```

---

## Adoptarla en Home Assistant

Cuando la placa arranca y entra en tu WiFi, Home Assistant la **descubre sola**:

1. **Ajustes → Dispositivos y servicios**. Aparece una tarjeta *Descubierto: ESPHome* con «Aerotermia RS485».
2. Pulsa **Añadir / Configurar**.
3. Si pide la **clave de cifrado**, pega la `api_key` de tu `secrets.yaml`.

Si no aparece sola: **Añadir integración → ESPHome** y escribe la IP de la placa (sale en los logs).

De golpe tienes en Home Assistant todos los sensores de la máquina (temperaturas, presiones, caudal, compresor…) y los controles (modo, consignas, ACS, silencio). El detalle, en la [guía 5](05-entidades-y-control.md).

## Qué puedes tocar en el YAML

El fichero funciona tal cual con el montaje de la [guía 1](01-conexiones-fisicas.md). Solo hay tres cosas que dependen de tu caso:

| Qué | Dónde | Cuándo cambiarlo |
|---|---|---|
| **Tamaño de flash** | `esp32:` → `flash_size: 16MB` | Si tu placa trae 8 MB o 4 MB. Con un valor mayor que el real, la placa no arranca. |
| **IP fija** | `wifi:` → bloque `manual_ip:` (viene comentado) | Por defecto la IP la da el router (DHCP). Si quieres IP fija, quita los `#` y pon una IP libre de tu red. |
| **Pines** | `uart:` (TX `GPIO17`, RX `GPIO18`) y `modbus:` → `flow_control_pin: GPIO21` | Solo si has cableado el módulo RS485 a otros pines. En la Waveshare ESP32‑S3‑RS485‑CAN son justo estos. |

## Comprobar que todo va

Hazlo en este orden; cada punto descarta una cosa:

1. **La placa arranca y tiene WiFi.** En los logs sale `WiFi connected` (o similar) y una IP. Esto ya lo puedes ver en la mesa, sin la máquina.
2. **Home Assistant la ve.** En **Ajustes → Dispositivos y servicios → ESPHome** el dispositivo aparece conectado.
3. **El bus Modbus contesta.** Con la placa ya cableada a `H1/H2` y la máquina con tensión, en menos de un minuto las entidades dejan de estar en *Desconocido* y ves temperaturas reales (por ejemplo `Aero · Agua entrada TA`).

Mientras la placa no esté conectada a la máquina es **normal** que todas las entidades salgan como *Desconocido* y que el log repita avisos de Modbus sin respuesta: no es un fallo del firmware.

## Si algo falla

| Lo que ves | Qué pasa | Arreglo |
|---|---|---|
| `Error reading file secrets.yaml: No such file or directory` | `secrets.yaml` no está en la misma carpeta que `aerotermia.yaml` | Cópialo a `esphome/secrets.yaml` (camino B) o rellena **SECRETS** (camino A) |
| `Invalid key format, please check it's using base64` | La `api_key` sigue siendo el texto de la plantilla | Genera una clave con uno de los comandos del paso A2 y pégala |
| `... is not a valid IPv4 address` | Has activado `manual_ip` sin poner una IP completa | Pon una IP real (`192.168.1.50`) o vuelve a comentar el bloque |
| `WARNING 'ota' password wastes significant flash and RAM…` | Aviso informativo de ESPHome | No impide nada; se puede ignorar |
| No aparece el puerto serie | Cable de solo carga, o la placa no está en modo de grabación | Otro cable; mantén **BOOT** pulsado al conectar |
| Graba bien pero no sale en la red | WiFi mal escrita o red de 5 GHz | Revisa `wifi_ssid`/`wifi_password`. Si no conecta, el ESP crea la red de rescate `ap_ssid`: conéctate a ella con el móvil y corrige la WiFi desde el portal |
| Tras grabar, la placa se reinicia en bucle | `flash_size` mayor que la flash real de tu placa | Ajusta `flash_size` y vuelve a grabar por USB |
| Todo va pero las entidades siguen en *Desconocido* y el log solo muestra Modbus sin respuesta | El bus no comunica | Vuelve a la [guía 1, paso 8](01-conexiones-fisicas.md#paso-8--si-no-comunica-lo-normal-la-primera-vez): lo primero, invertir A/B |

---

⬅️ Antes: [1) Conexiones físicas](01-conexiones-fisicas.md) · ➡️ Siguiente: [3) Mapa Modbus](03-mapa-modbus.md)

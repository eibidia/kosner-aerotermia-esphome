# 2. Grabar la Waveshare y añadirla a Home Assistant

El firmware es un solo fichero, [`esphome/aerotermia.yaml`](../esphome/aerotermia.yaml), hecho para la **Waveshare ESP32-S3-RS485-CAN**. La primera vez se graba por USB-C. Después se actualiza por Wi-Fi.

> [!IMPORTANT]
> Mientras la grabas, alimenta la Waveshare solo por el USB-C. Si ya tiene la fuente en el borne de 7 a 36 V, desconéctala antes: con las dos se puede dañar.

## 1. Instala ESPHome

Con Home Assistant OS, lo más cómodo es la aplicación **ESPHome Device Builder**. La tienes en **Configuración → Aplicaciones → Tienda de aplicaciones**; en versiones anteriores, las aplicaciones se llamaban complementos.

También puedes usar [la aplicación de escritorio](https://esphome.io/install/), para macOS, Windows y Linux, o la línea de comandos con `pip install esphome`. El firmware compila con ESPHome 2026.12.2.

## 2. Pon tu Wi-Fi y tus claves

Descarga este repositorio con git, o con **Code → Download ZIP** en la página principal:

```bash
git clone https://github.com/eibidia/kosner-aerotermia-esphome.git
cd kosner-aerotermia-esphome
```

Tus datos van en un fichero aparte, `secrets.yaml`, en la misma carpeta que `aerotermia.yaml`. Copia la plantilla y rellénala:

```bash
cp secrets.yaml.example esphome/secrets.yaml
```

La clave de la API se genera con este comando:

```bash
openssl rand -base64 32
```

Con la aplicación de Home Assistant, la carpeta es `/config/esphome/`. Si ya tienes otros dispositivos de ESPHome, usa el `secrets.yaml` que hay ahí y añade solo las líneas que falten.

`secrets.yaml` está en el `.gitignore`, así que no se sube a GitHub.

## 3. Mira si quieres cambiar algo

Con la Waveshare funciona tal cual. Hay dos cosas que quizá quieras ajustar:

- La IP la da tu router. Si la quieres fija, resérvala en el router o quita las almohadillas del bloque `manual_ip` y pon la tuya.
- El nombre de la placa, en `friendly_name`. De ahí salen los identificadores de las entidades, así que, si lo cambias, cámbialo también en las tarjetas de la [guía 5](05-entidades-y-control.md#las-tarjetas-del-panel).

Deja como están `board: esp32-s3-devkitc-1` y los pines `GPIO17`, `GPIO18` y `GPIO21`. Lo primero es el perfil genérico que usa ESPHome para los ESP32-S3, no el nombre de otra placa, y los pines son los del RS485 de la Waveshare.

## 4. Grábala por USB-C

Conecta la Waveshare con un cable USB-C de datos al ordenador o al servidor de Home Assistant.

En ESPHome Device Builder, pulsa **Create device**, elige **Import from File** y dale `aerotermia.yaml`. Después pulsa **Install** en su tarjeta y elige el puerto USB. Si prefieres la línea de comandos:

```bash
esphome run esphome/aerotermia.yaml
```

La primera compilación tarda varios minutos. A partir de ahí, las actualizaciones van por Wi-Fi.

> [!TIP]
> Si no aparece el puerto, prueba con otro cable: muchos cables USB son solo de carga. Si sigue sin salir, pon la placa en modo descarga: mantén pulsado `BOOT`, pulsa y suelta `RESET`, y suelta `BOOT`.

Al validar el fichero, ESPHome recomienda cambiar la contraseña de las actualizaciones por Wi-Fi (`ota`) por cifrado. Es un consejo y no impide grabar.

## 5. Añádela a Home Assistant

Cuando la placa se conecta a tu Wi-Fi, Home Assistant la descubre sola. Sale como **Descubierto** en **Configuración → Dispositivos y servicios**. Acéptala y, si te pide la clave de cifrado, pega la `api_key` de tu `secrets.yaml`.

Aparecen las 42 entidades de la [guía 5](05-entidades-y-control.md). Hasta que conectes el bus estarán sin valor.

## 6. Comprueba que llegan datos

Con los dos hilos puestos y la máquina encendida, las lecturas empiezan a salir en menos de un minuto. Si no llega ninguna, sigue el [paso 8 de la guía 1](01-conexiones-fisicas.md#paso-8--si-no-comunica).

---

Anterior: [1. Conexiones físicas](01-conexiones-fisicas.md) · Siguiente: [3. Mapa Modbus](03-mapa-modbus.md)

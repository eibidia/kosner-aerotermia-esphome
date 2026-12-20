# 1) Conexiones físicas — Aerotermia Kosner AQUARIS D HT R‑290

> ⚠️ **Antes de nada, deja la máquina sin tensión.** Dentro hay 230 V y el equipo lleva refrigerante R‑290 (propano, inflamable). No abras la placa con el equipo enchufado. Si no te sientes seguro, que lo haga un instalador.

## Lo que vas a montar

Una **Waveshare ESP32-S3-RS485-CAN** hace de pasarela: lleva el ESP32-S3 y un transceptor **RS485 aislado** en la misma placa, y se conecta al bus Modbus de la **placa de la unidad exterior** de la aerotermia. Entre el ESP y el RS485 no hay que cablear nada: solo **dos hilos al bus (A/B)** y la alimentación. Se conecta a tu WiFi y aparece en Home Assistant.

El bus de esta máquina va en **Modbus RTU, dirección de esclavo 251, 9600 baudios, 8 datos, sin paridad, 2 stop (8N2)**.

## Materiales

- Una **Waveshare ESP32-S3-RS485-CAN** (en ESPHome: `board: esp32-s3-devkitc-1`, 16 MB de flash). [Documentación de Waveshare](https://www.waveshare.com/wiki/ESP32-S3-RS485-CAN)
- **Alimentación**: por **USB-C** (5 V) o por su **borne de 7 a 36 V CC**. **Solo una de las dos a la vez**: Waveshare avisa de que usar las dos puede dañar el módulo.
- **Par trenzado** para tirar el bus A/B hasta la placa de la unidad exterior.
- Un destornillador pequeño para los bornes.

---

# Paso a paso

## Paso 1 · Conoce la placa

La Waveshare lleva todo en **bornes de tornillo**. Lo que te interesa:

- **Alimentación**: borne de 7 a 36 V CC (positivo y negativo), o USB-C de 5 V.
- **RS485**: borne con **`A+`** y **`B−`**. Es el que va a la aerotermia.
- **Jumper de 120 Ω**: activa la resistencia de terminación del RS485 (lo retomamos en el Paso 8).
- **LED**: `PWR` en rojo. En el RS485, **verde cuando el ESP transmite y azul cuando recibe**.
- También tiene un borne **CAN** (`H` / `L`): aquí no se usa.

## Paso 2 · Los pines ya vienen resueltos

El ESP y el transceptor RS485 ya están unidos dentro de la placa, así que **no hay que cablear nada entre ellos**. El firmware de este repo usa los pines de la Waveshare:

| Función | ESP32-S3 |
|---|---|
| TX (hacia el bus) | **GPIO17** |
| RX (desde el bus) | **GPIO18** |
| Control de dirección (enviar/recibir) | **GPIO21** |

No tienes que tocar nada: el YAML del repo ya los trae.

## Paso 3 · Prepara el cable del bus

Corta un tramo de **par trenzado** (los dos hilos de un par) para ir de la Waveshare hasta la placa. Cuanto más corto y limpio, mejor. Pela unos milímetros en cada punta.

## Paso 4 · Localiza los bornes en la placa de la unidad exterior

**Con la máquina apagada y sin tensión**, abre la tapa de la **unidad exterior**, la que lleva el compresor, y busca el bloque de bornes de señal débil. Verás una regleta rotulada **`GND · L_A · L_B · H1 · H2`**.

> **Ojo: hay dos regletas iguales.** El monobloc tiene otra placa, en el depósito o unidad interior, con la misma regleta `GND · L_A · L_B · H1 · H2`. Ahí va el mando cableado y los `H1`/`H2` quedan libres, pero el Modbus **no contesta** (en las pruebas del [issue 2](https://github.com/eibidia/kosner-aerotermia-esphome/issues/2) no llegaba ni un byte). El bus bueno es el de la placa de la unidad exterior.

- **`H1` y `H2`** → es el bus **Modbus** que vamos a usar. ✅
- `L_A` / `L_B` → es para el **mando cableado**. **No los toques.**

![Bornes H1/H2 de la placa, con el par RS485 (naranja y azul) ya conectado](imgs/aerotermia-bornes-h1h2.jpeg)

## Paso 5 · Conecta A/B del módulo a H1/H2

| Waveshare (borne RS485) | Borne de la aerotermia |
|---|---|
| `A+` (D+) | **H2** |
| `B−` (D−) | **H1** |

Aprieta bien cada borne. En **mi** instalación funcionó con **H2 → A+ (D+)** y **H1 → B− (D−)**; el manual no lo deja claro. Si al final no comunica, comprueba primero que estás en la placa de la unidad exterior y después **invierte A/B** (ver Paso 8).

## Paso 6 · Alimenta la Waveshare

Alimenta la placa por **USB-C** (5 V) o por su **borne de 7 a 36 V**, pero **no por los dos a la vez**. Yo la tengo con una fuente de unos 12 V en carril DIN; por USB me daba problemas. Para el primer flasheo (guía 2) usa el USB-C y deja libre el borne de alimentación.

Aún **no** enciendas la máquina; primero comprueba que el ESP arranca (LED `PWR` rojo) y coge WiFi (lo verás en ESPHome). Ya lo flashearemos en la [siguiente guía](02-configuracion-esphome.md).

## Paso 7 · Enciende la máquina y comprueba

Vuelve a dar tensión a la aerotermia. Con el firmware ya cargado (guía 2), en los **logs del dispositivo** en ESPHome deberías ver lecturas cambiando (temperaturas, presiones…). Si es así, **enhorabuena**: el bus comunica.

## Paso 8 · Si no comunica (lo normal la primera vez)

Ve probando en este orden:

1. **Comprueba que estás en la placa de la unidad exterior**, la del compresor. La regleta de la unidad interior es idéntica y no contesta (ver el aviso del Paso 4).
2. **Invierte A/B**: cambia el hilo de `H1` por el de `H2`. Es el error número uno una vez que estás en la placa buena.
3. Mira los **LED del RS485**: el verde se enciende cuando el ESP transmite y el azul cuando recibe. Si solo ves verde y nunca azul, no hay respuesta del bus: repasa los puntos 1 y 2.
4. Comprueba en el firmware la **dirección de esclavo 251**, la velocidad **9600 8N2** y los pines (**TX GPIO17**, **RX GPIO18**, `flow_control_pin: GPIO21`). El YAML del repo ya los trae.
5. Asegúrate de que la placa está **alimentada** (LED `PWR` rojo) por **una sola vía**, USB-C o borne, no las dos.
6. Prueba el **jumper de 120 Ω** puesto y quitado. Waveshare indica que viene sin puente, pero algunas placas llegan con él puesto de fábrica: hay quien lo tiene funcionando con él (a mí me funciona así) y quien lo tiene funcionando sin él.

---

## Diagrama de conexión (resumen)

```mermaid
flowchart LR
  subgraph W[Waveshare ESP32-S3-RS485-CAN]
    a[RS485 A+ D+]
    b[RS485 B- D-]
  end
  subgraph M[Placa unidad exterior]
    h2[H2]
    h1[H1]
  end
  a --- h2
  b --- h1
```

## Buenas prácticas de RS485

- **Par trenzado** para A/B, cable corto. Si el tramo es largo (yo tengo unos 12 m), usa cable **apantallado y trenzado**, por ejemplo un BUS/KNX de 2 hilos. Lo comprobé con el osciloscopio: con otro tipo de cable es probable que haya errores de lectura.
- La **resistencia de terminación de 120 Ω** de la Waveshare se activa con un jumper. Si el bus es largo o va inestable, pruébala puesta; si no comunica, pruébala también quitada (ver Paso 8).
- El RS485 de la Waveshare va **aislado**: en la foto del Paso 4 solo hay dos hilos, A y B, sin hilo de masa.

---

➡️ Siguiente: [2) Configuración en ESPHome y Home Assistant](02-configuracion-esphome.md)

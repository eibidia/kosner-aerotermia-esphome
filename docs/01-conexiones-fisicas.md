# 1) Conexiones físicas — Aerotermia Kosner AQUARIS D HT R‑290

> ⚠️ **Antes de nada, deja la máquina sin tensión.** Dentro hay 230 V y el equipo lleva refrigerante R‑290 (propano, inflamable). No abras la placa con el equipo enchufado. Si no te sientes seguro, que lo haga un instalador.

## Lo que vas a montar

Un **ESP32‑S3** habla con un **módulo RS485**, y ese módulo se conecta al bus Modbus de la **placa de control** de la aerotermia. Nada más. El ESP se alimenta a 5 V, se conecta a tu WiFi y aparece en Home Assistant.

El bus de esta máquina va en **Modbus RTU, dirección de esclavo 251, 9600 baudios, 8 datos, sin paridad, 2 stop (8N2)**.

> **Consejo:** graba antes el firmware con la placa en la mesa ([guía 2](02-configuracion-esphome.md)) y comprueba que coge WiFi. Así, cuando la lleves a la máquina, lo único nuevo que puede fallar es el bus.

## Materiales

Hay dos formas de montarlo. El firmware y los pines son los mismos en las dos:

- **Opción A · Todo en uno (la que uso yo):** una **Waveshare ESP32‑S3‑RS485‑CAN**. Trae el transceptor RS485 integrado y ya cableado a `GPIO17` (TX), `GPIO18` (RX) y `GPIO21` (DE/RE). Con esta placa **te saltas los pasos 1 y 2**: solo tienes que llevar sus bornes `A` y `B` a la máquina.
- **Opción B · Placa + transceptor aparte:** una placa **ESP32‑S3** (DevKitC‑1 o similar) y un **módulo RS485** TTL↔RS485 con pin de dirección **DE/RE**.

> ⚠️ **Si eliges la opción B, ojo con los 5 V.** Los pines del ESP32‑S3 trabajan a 3,3 V y no están pensados para recibir 5 V. Un **MAX485 alimentado a 5 V** puede sacar por `RO` casi 5 V. Lo recomendable es un transceptor de **3,3 V (MAX3485 o SP3485)** alimentado desde el pin `3V3` de la placa. Si ya tienes un MAX485 de 5 V, baja el nivel de `RO` con un divisor de dos resistencias antes de entrar en `GPIO18`. Más detalle en la [issue #1](https://github.com/eibidia/kosner-aerotermia-esphome/issues/1).

Para cualquiera de las dos:

- **Alimentador 220 V → 5 V** (o alimentar el ESP por USB).
- Unos **cables dupont** hembra‑hembra para unir ESP y módulo.
- **Par trenzado** para tirar el bus A/B hasta la placa de la aerotermia.
- Un destornillador pequeño para los bornes.

| Producto | Enlace |
|---|---|
| Módulo RS485 | https://es.aliexpress.com/item/1005010436682293.html |
| Alimentador 220 V → 5 V | https://es.aliexpress.com/item/1005007088963278.html |

---

# Paso a paso

## Paso 1 · Identifica los pines del módulo RS485

*(Pasos 1 y 2: solo para la opción B. Con la Waveshare ya viene hecho; pasa al Paso 3.)*

Un módulo RS485 típico tiene los pines en **dos lados**:

- **Lado micro (hacia el ESP32):** `VCC`, `GND`, `DI`, `DE`, `RE`, `RO`.
- **Lado bus (hacia la máquina):** `A` (o `A+` / `D+`) y `B` (o `B−` / `D−`).

Si tu módulo trae `DE` y `RE` como pines separados, los vas a **unir** en un solo cable (van juntos al mismo GPIO).

## Paso 2 · Cablea el ESP32 ↔ módulo RS485

Con el ESP y el módulo **sin alimentar**, une pin a pin con los dupont:

| Módulo RS485 | ESP32‑S3 | Para qué sirve |
|---|---|---|
| `VCC` | **3V3** (MAX3485 / SP3485) o **5 V** (MAX485) | alimenta el transceptor. Con 5 V, adapta el nivel de `RO` (ver aviso de arriba) |
| `GND` | **GND** | masa común |
| `DI` (Driver In) | **GPIO17** (TX) | lo que el ESP transmite |
| `RO` (Receiver Out) | **GPIO18** (RX) | lo que el ESP recibe |
| `DE` + `RE` (unidos) | **GPIO21** | conmuta entre enviar y recibir |

Repásalo un par de veces: **DI a TX, RO a RX** (no al revés) y **DE+RE juntos** a GPIO21. Es el 90 % de los fallos.

## Paso 3 · Prepara el cable del bus

Corta un tramo de **par trenzado** (los dos hilos de un par) para ir del módulo hasta la placa. Cuanto más corto y limpio, mejor. Pela unos milímetros en cada punta.

## Paso 4 · Localiza los bornes en la placa de la aerotermia

**Con la máquina apagada y sin tensión**, abre la tapa y busca el bloque de bornes de señal débil. Verás una regleta rotulada **`GND · L_A · L_B · H1 · H2`**.

- **`H1` y `H2`** → es el bus **Modbus** que vamos a usar. ✅
- `L_A` / `L_B` → es para el **mando cableado**. **No los toques.**

![Bornes H1/H2 de la placa, con el par RS485 (naranja y azul) ya conectado](imgs/aerotermia-bornes-h1h2.jpeg)

## Paso 5 · Conecta A/B del módulo a H1/H2

| Módulo RS485 | Borne de la aerotermia |
|---|---|
| `A` (D+) | **H2** |
| `B` (D−) | **H1** |

Aprieta bien cada borne. En **mi** instalación funcionó con **H2 → A(D+)** y **H1 → B(D−)**; el manual no lo deja claro. Si al final no comunica, lo primero es **invertir A/B** (ver Paso 8).

## Paso 6 · Alimenta el ESP32

Conecta el ESP a los **5 V** (por el alimentador o por USB). Aún **no** enciendas la máquina; primero comprueba que el ESP arranca y coge WiFi (lo verás en los logs de ESPHome y en Home Assistant). Si todavía no le has grabado el firmware, hazlo ahora con la [guía 2](02-configuracion-esphome.md).

## Paso 7 · Enciende la máquina y comprueba

Vuelve a dar tensión a la aerotermia. Con el firmware ya cargado (guía 2), en los **logs del dispositivo** en ESPHome deberías ver lecturas cambiando (temperaturas, presiones…). Si es así, **enhorabuena**: el bus comunica.

## Paso 8 · Si no comunica (lo normal la primera vez)

Ve probando en este orden:

1. **Invierte A/B**: cambia el hilo de `H1` por el de `H2`. Es el error número uno.
2. Comprueba que estás en **`H1`/`H2`** y no en `L_A`/`L_B` (esos son del mando cableado).
3. Revisa que **DI→GPIO17** y **RO→GPIO18** no están cruzados (opción B).
4. Confirma que `DE` y `RE` están **unidos** y van a **GPIO21** (opción B).
5. Comprueba que la **dirección de esclavo es 251** y la velocidad **9600 8N2** en el firmware.
6. Asegúrate de que el transceptor está **alimentado** y la **masa (GND) es común** con el ESP.
7. Prueba **con y sin la resistencia de terminación de 120 Ω** (en la Waveshare es un jumper). En tramos cortos no suele hacer falta.

Cómo saber si comunica: en Home Assistant las entidades dejan de estar en *Desconocido* y, en los logs del dispositivo, dejan de repetirse los avisos de Modbus sin respuesta. Si después de todo sigue sin contestar ni un byte, puede que tu revisión de placa sea distinta de la mía: hay un caso abierto en la [issue #2](https://github.com/eibidia/kosner-aerotermia-esphome/issues/2); cuenta ahí el tuyo.

---

## Diagrama de conexión (resumen)

```mermaid
flowchart LR
  subgraph ESP[ESP32-S3]
    e17[GPIO17 TX]
    e18[GPIO18 RX]
    e21[GPIO21 DE/RE]
    e5[3V3 o 5V]
    eg[GND]
  end
  subgraph RS[Modulo RS485]
    di[DI]
    ro[RO]
    dere[DE + RE]
    vcc[VCC]
    rg[GND]
    a[A D+]
    b[B D-]
  end
  subgraph M[Placa aerotermia]
    h2[H2]
    h1[H1]
  end
  e17 --- di
  e18 --- ro
  e21 --- dere
  e5 --- vcc
  eg --- rg
  a --- h2
  b --- h1
```

## Buenas prácticas de RS485

- **Par trenzado** para A/B, cable corto.
- Si el bus es largo o va inestable, activa la **resistencia de terminación de 120 Ω** del módulo (suele ser un jumper) en el extremo del bus.
- Compartir la **masa** entre ESP y máquina da estabilidad; si las tierras son distintas, valóralo con cuidado.

---

➡️ Siguiente: [2) Configuración en ESPHome y Home Assistant](02-configuracion-esphome.md)

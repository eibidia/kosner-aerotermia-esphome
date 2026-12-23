# 1. Conexiones físicas

Vas a llevar dos hilos desde una **Waveshare ESP32-S3-RS485-CAN** hasta la placa de la unidad exterior de la aerotermia. La Waveshare ya trae el ESP32-S3 y el RS485 aislado en la misma placa, así que entre ellos no hay nada que cablear.

> [!WARNING]
> Deja la máquina sin tensión antes de abrirla. Dentro hay tensión de red y refrigerante R-290 (propano, inflamable). Si no te sientes seguro, que lo haga un instalador.

> [!TIP]
> Graba primero la Waveshare en la mesa, con la [guía 2](02-configuracion-esphome.md), y móntala después. Así no coinciden el USB-C y la fuente, y ya sabes que el firmware arranca.

## Lo que necesitas

- Una Waveshare ESP32-S3-RS485-CAN ([documentación oficial](https://www.waveshare.com/wiki/ESP32-S3-RS485-CAN)).
- Una fuente de 7 a 36 V CC o un cargador USB-C de 5 V.
- Cable de par trenzado para llegar hasta la unidad exterior.
- Un destornillador pequeño para los bornes.

## Paso 1 · Conoce la placa

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imgs/waveshare-oscuro.svg">
    <img src="imgs/waveshare-claro.svg" width="880" alt="Frontal de la Waveshare ESP32-S3-RS485-CAN: arriba, el USB-C y los bornes GND y VCC de 7 a 36 V; en medio, los LED RS485 y PWR; abajo, los bornes B- y A+ del RS485. El conector auxiliar y los bornes CAN no se usan">
  </picture>
</p>

El LED `PWR` se enciende en rojo cuando hay corriente. El de `RS485` se pone verde cuando la placa envía y azul cuando recibe, y es la mejor pista para saber si la máquina contesta.

La placa lleva además un jumper que pone o quita la resistencia de terminación de 120 Ω del RS485. De momento déjalo como venga.

## Paso 2 · Los pines ya vienen resueltos

El firmware de este repositorio usa los pines de la Waveshare, así que no hay que tocar nada:

| Función | Pin del ESP32-S3 |
|---|---|
| TX, hacia el bus | `GPIO17` |
| RX, desde el bus | `GPIO18` |
| Cambio entre enviar y recibir | `GPIO21` |

## Paso 3 · Prepara el cable del bus

Usa los dos hilos de un mismo par trenzado y que el tramo sea lo más corto posible. Pela unos milímetros en cada punta.

El mío mide unos 12 m. Es un cable BUS/KNX de dos hilos, trenzado y apantallado, y lo comprobé con el osciloscopio: con otro tipo de cable, a esa distancia, es probable que haya errores de lectura.

Si tu cable lleva malla, la [norma de Modbus sobre línea serie](https://www.modbus.org/file/secure/modbusoverserial.pdf) pide conectarla a la tierra de protección en uno de los extremos.

## Paso 4 · Localiza los bornes en la placa de la unidad exterior

Con la máquina sin tensión, abre la tapa de la **unidad exterior**, la que lleva el compresor, y busca la regleta de señal rotulada `GND · L_A · L_B · H1 · H2`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imgs/dos-placas-oscuro.svg">
    <img src="imgs/dos-placas-claro.svg" width="880" alt="Las dos regletas son iguales. En la de la unidad exterior, H1 y H2 contestan. En la del depósito o unidad interior, donde va el mando cableado, no contesta nada">
  </picture>
</p>

El depósito o unidad interior tiene otra placa con la misma regleta. Ahí va el mando cableado, y sus `H1` y `H2` no contestan al Modbus ([issue 2](https://github.com/eibidia/kosner-aerotermia-esphome/issues/2)). El polímetro no sirve para distinguirlas: en reposo, las dos dan alrededor de 5 V entre `H2` y `H1`.

Esta es la de mi unidad exterior, con los dos hilos puestos:

<p align="center">
  <img src="imgs/foto-bornes.webp" width="880" alt="Regleta de la placa de la unidad exterior. El hilo naranja sale de H1 y va a B-; el azul sale de H2 y va a A+">
  <br>
  <sub><a href="imgs/aerotermia-bornes-h1h2.jpeg">Foto original, sin rótulos</a></sub>
</p>

- `H1` y `H2` son el bus Modbus. Ahí va la Waveshare.
- `L_A` y `L_B` son del mando cableado. No los toques.

Ese `H1`/`H2` es el bus con el que se ponen varias unidades exteriores en cascada. Por eso puedes controlar la máquina desde ahí sin quitar el mando cableado, que también va por RS485 pero con un protocolo propio.

## Paso 5 · Conecta A/B del módulo a H1/H2

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imgs/cableado-oscuro.svg">
    <img src="imgs/cableado-claro.svg" width="880" alt="Cableado completo: A+ a H2 y B- a H1 con un par trenzado, y la Waveshare alimentada por el borne de 7 a 36 V o por USB-C, nunca por los dos a la vez">
  </picture>
</p>

| Waveshare | Aerotermia, unidad exterior |
|---|---|
| `A+` | `H2` |
| `B-` | `H1` |

Aprieta bien cada borne. Fíjate en el rótulo y no en el color del hilo: en mi cable, `H2` es el azul y `H1` el naranja.

El manual no deja claro cuál es el positivo. Así me funciona a mí y así le funciona a otro usuario. Si al final no comunica, cruza los dos hilos.

## Paso 6 · Alimenta la Waveshare

Usa el borne de 7 a 36 V CC o el USB-C de 5 V, **nunca los dos a la vez**: Waveshare avisa de que se puede dañar la placa.

<p align="center">
  <img src="imgs/foto-cuadro.webp" width="880" alt="Carril DIN con la fuente de alimentación y dos Waveshare ESP32-S3-RS485-CAN, una para la aerotermia y otra para el fancoil">
  <br>
  <sub>Mi cuadro: la fuente y las dos Waveshare. Una es la de la aerotermia y la otra, la del <a href="https://github.com/eibidia/kosner-fancoil-esphome">fancoil</a>.</sub>
</p>

Yo uso una fuente de carril DIN de unos 12 V, porque por USB me daba problemas.

No la alimentes desde los 5 V de la placa de la aerotermia: no funciona bien. Si no tienes un enchufe cerca, pon un transformador pequeño de 230 V CA a 5 V CC.

Antes de encender la máquina, comprueba que el LED `PWR` está rojo y que la placa sale conectada en ESPHome. Solo funciona con Wi-Fi de 2,4 GHz, así que mira que llegue la señal hasta donde la has montado.

## Paso 7 · Enciende la máquina y comprueba

Vuelve a dar corriente a la aerotermia y abre el log de la placa en ESPHome. Pregunta cada 30 segundos, así que en menos de un minuto deberías ver temperaturas y presiones. Si salen, el bus funciona y puedes cerrar la tapa.

## Paso 8 · Si no comunica

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imgs/leds-oscuro.svg">
    <img src="imgs/leds-claro.svg" width="880" alt="Ningún LED: sin corriente. PWR rojo y RS485 apagado: la placa no pregunta. RS485 verde y nunca azul: nadie contesta. RS485 verde y azul: hay conversación">
  </picture>
</p>

Prueba en este orden, con la máquina sin tensión cada vez que toques un hilo:

1. Comprueba que estás en la placa de la **unidad exterior**. La regleta de la interior es idéntica y no contesta (paso 4).
2. Cruza los hilos de `H1` y `H2`.
3. Cambia el jumper de 120 Ω. Waveshare dice que viene quitado, pero algunas placas llegan con él puesto. A mí me funciona puesto y a otro usuario, quitado.
4. Mira que la Waveshare se alimente por una sola vía y que el LED `PWR` esté rojo.
5. Si has cambiado el firmware, vuelve a los valores del repositorio: dirección 251, 9600 8N2, TX en `GPIO17`, RX en `GPIO18` y `flow_control_pin: GPIO21`.

Cuando nadie contesta, el log de ESPHome lo dice así:

```text
[W][modbus:099]: Stop waiting for response from 251 2020936us after last send
[W][modbus_controller:276]: Modbus device=251 set offline
```

Si sigue igual, [abre un issue](https://github.com/eibidia/kosner-aerotermia-esphome/issues/new/choose) y cuéntame tu modelo, en qué placa estás y qué sale en el log.

---

Siguiente: [2. Grabar la Waveshare y añadirla a Home Assistant](02-configuracion-esphome.md)

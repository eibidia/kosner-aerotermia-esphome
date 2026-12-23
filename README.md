<div align="center">

# Aerotermia Kosner en Home Assistant

Lee y controla una Kosner AQUARIS D HT R-290 desde Home Assistant,<br>con una placa Waveshare y ESPHome. En tu red y sin nube.

[![Placa: Waveshare ESP32-S3-RS485-CAN](https://img.shields.io/badge/placa-Waveshare_ESP32--S3--RS485--CAN-5f5f5f)](#la-placa-es-siempre-la-misma)
[![ESPHome 2026](https://img.shields.io/badge/ESPHome-2026.x-5f5f5f)](docs/02-configuracion-esphome.md)
[![Bus: Modbus RTU](https://img.shields.io/badge/bus-Modbus_RTU-5f5f5f)](docs/03-mapa-modbus.md)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-5f5f5f)](LICENSE)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/imgs/portada-oscuro.webp">
  <img src="docs/imgs/portada-claro.webp" width="880" alt="La Waveshare ESP32-S3-RS485-CAN, con sus dos hilos en los bornes B- y A+, junto a un panel de Home Assistant con los mandos y las lecturas de la aerotermia">
</picture>

</div>

La Waveshare se conecta con dos hilos a la unidad exterior de la aerotermia y cada 30 segundos le pregunta cómo está. Home Assistant recibe las temperaturas, el caudal, las presiones y las averías, y desde él cambias el modo, las consignas, el agua caliente o el silencio.

Lo tengo funcionando en casa. Las guías están pensadas para quien empieza: van desde qué borne es cada cosa hasta el panel ya montado.

## La placa es siempre la misma

Todo lo que hay en este repositorio, el firmware, los esquemas y las fotos, está hecho con una **Waveshare ESP32-S3-RS485-CAN**. Lleva dentro el ESP32-S3 y el RS485 aislado, y se conecta con bornes de tornillo. No hay que soldar nada ni añadir un transceptor.

<p align="center">
  <img src="docs/imgs/foto-waveshare.webp" width="430" alt="Dos Waveshare ESP32-S3-RS485-CAN en carril DIN, con los cables en los bornes de alimentación y de RS485">
  <br>
  <sub>Las dos de mi cuadro. Para la aerotermia hace falta una; la otra lleva el <a href="https://github.com/eibidia/kosner-fancoil-esphome">fancoil</a>.</sub>
</p>

En el firmware verás `board: esp32-s3-devkitc-1`. No es otra placa: es el nombre del perfil genérico que usa ESPHome para los ESP32-S3, y con la Waveshare se deja así.

El montaje con un ESP32-S3 suelto y un transceptor aparte no está cubierto aquí. Si vas por ese camino, usa un transceptor de 3,3 V, como el MAX3485. Un MAX485 alimentado a 5 V mete 5 V en un pin de 3,3 V y puede dañar el ESP32-S3 ([issue 1](https://github.com/eibidia/kosner-aerotermia-esphome/issues/1)).

## Qué hace

- Lee temperaturas, presiones, caudal, corriente y frecuencia del compresor. Son 42 entidades, contando los mandos.
- Escribe en la máquina: modo, consignas de agua, de ambiente y de ACS, silencio, desinfección del ACS y apoyo eléctrico.
- Da las averías y las protecciones con su código, como `E03` o `P10`. En la [guía 4](docs/04-codigos-averia-proteccion.md) está qué significa cada uno.
- Convive con el mando cableado, que sigue funcionando como antes.
- No necesita internet: la placa y Home Assistant hablan dentro de tu red.

## Cómo funciona

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/imgs/como-funciona-oscuro.svg">
    <img src="docs/imgs/como-funciona-claro.svg" width="880" alt="La unidad exterior habla Modbus RTU por dos hilos RS485 con la Waveshare, y la Waveshare habla por Wi-Fi con Home Assistant">
  </picture>
</p>

La máquina habla Modbus RTU por RS485, un bus de dos hilos. La Waveshare hace las preguntas, convierte las respuestas en entidades y las manda a Home Assistant por Wi-Fi, con la API cifrada de ESPHome. Cuando cambias algo en Home Assistant, la orden hace el camino contrario.

## Antes de empezar

> [!WARNING]
> Dentro de la máquina hay tensión de red y propano (R-290), que es inflamable. Córtale la corriente antes de abrirla. Abrirla también puede costarte la garantía. Si tienes dudas, que lo haga un instalador.

Empieza por leer. Lo que escribes desde Home Assistant le llega a la máquina de verdad, así que no toques las consignas hasta saber [qué es cada registro](docs/03-mapa-modbus.md).

| Necesitas | Detalle |
|---|---|
| Waveshare ESP32-S3-RS485-CAN | [Documentación oficial](https://www.waveshare.com/wiki/ESP32-S3-RS485-CAN) |
| Alimentación | Una fuente de 7 a 36 V CC para el borne, o un cargador USB-C de 5 V. Una de las dos, **nunca las dos a la vez**. Yo uso una fuente de unos 12 V en carril DIN |
| Cable para el bus | Un par trenzado. Si el tramo es largo, también apantallado: el mío mide unos 12 m y es un BUS/KNX de dos hilos |
| Cable USB-C de datos | Para grabar el firmware la primera vez |
| ESPHome | Como aplicación de Home Assistant o en tu ordenador |

No alimentes la Waveshare desde los 5 V de la placa de la aerotermia: no funciona bien.

## Dónde se conecta

La máquina tiene dos placas con la misma regleta, `GND · L_A · L_B · H1 · H2`, y el Modbus solo contesta en una: la de la **unidad exterior**, la que lleva el compresor.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/imgs/dos-placas-oscuro.svg">
    <img src="docs/imgs/dos-placas-claro.svg" width="880" alt="Las dos regletas son iguales. En la de la unidad exterior, H1 y H2 contestan. En la del depósito o unidad interior, donde va el mando cableado, no contesta nada">
  </picture>
</p>

De la Waveshare a esa regleta van dos hilos: `A+` a `H2` y `B-` a `H1`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/imgs/cableado-oscuro.svg">
    <img src="docs/imgs/cableado-claro.svg" width="880" alt="Cableado completo: A+ a H2 y B- a H1 con un par trenzado, y la Waveshare alimentada por el borne de 7 a 36 V o por USB-C, nunca por los dos a la vez">
  </picture>
</p>

## En cuatro pasos

1. Graba la Waveshare en la mesa, antes de montarla, con un cable USB-C. La [guía 2](docs/02-configuracion-esphome.md) explica dónde van tu Wi-Fi y tus claves.
2. Corta la corriente de la máquina y lleva los dos hilos hasta la placa de la unidad exterior. La [guía 1](docs/01-conexiones-fisicas.md) tiene las fotos y cada borne señalado.
3. Desconecta el USB-C, alimenta la Waveshare por su borne y vuelve a dar corriente a la máquina.
4. Home Assistant descubre la placa sola. Acéptala y pega las tarjetas de la [guía 5](docs/05-entidades-y-control.md#las-tarjetas-del-panel).

## El panel

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/imgs/panel-mandos-oscuro.webp">
    <img src="docs/imgs/panel-mandos-claro.webp" width="410" alt="Tarjeta de mandos: consigna de ambiente, consigna de ACS, climatización, ACS, modo y silencio">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/imgs/panel-lecturas-oscuro.webp">
    <img src="docs/imgs/panel-lecturas-claro.webp" width="410" alt="Tarjeta de lecturas: agua de salida y de entrada, depósito de ACS, exterior, compresor, caudal, presión del agua, modo de control, averías y protecciones">
  </picture>
</p>

Las dos tarjetas usan solo lo que trae Home Assistant. El YAML para copiar y pegar está en la [guía 5](docs/05-entidades-y-control.md#las-tarjetas-del-panel).

## Si no contesta

Mira los LED de la Waveshare:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/imgs/leds-oscuro.svg">
    <img src="docs/imgs/leds-claro.svg" width="880" alt="Ningún LED: sin corriente. PWR rojo y RS485 apagado: la placa no pregunta. RS485 verde y nunca azul: nadie contesta. RS485 verde y azul: hay conversación">
  </picture>
</p>

Si el RS485 se pone verde y nunca azul, comprueba primero que estás en la placa de la unidad exterior. Si lo estás, cruza los dos hilos. Lo siguiente es cambiar el jumper de 120 Ω: a mí me funciona puesto y a otro usuario, quitado. El resto de comprobaciones está en el [paso 8 de la guía 1](docs/01-conexiones-fisicas.md#paso-8--si-no-comunica).

## En qué máquinas funciona

| AQUARIS D HT R-290 Monobloc | Cómo va |
|---|---|
| 16 kW trifásica | Lecturas y control. Es la mía |
| 12 kW con depósito Konnect 170/50 | Llegan todas las lecturas ([issue 2](https://github.com/eibidia/kosner-aerotermia-esphome/issues/2)) |
| 9 kW con interior Integra | La placa interior no contesta y falta probar la exterior ([issue 2](https://github.com/eibidia/kosner-aerotermia-esphome/issues/2)) |

Si tienes otra, [cuéntame cómo te ha ido](https://github.com/eibidia/kosner-aerotermia-esphome/issues/new/choose) y la apunto.

## Las guías

| Guía | Qué hay dentro |
|---|---|
| [1. Conexiones físicas](docs/01-conexiones-fisicas.md) | Los bornes, las fotos del montaje y qué mirar si no contesta |
| [2. Grabar la placa](docs/02-configuracion-esphome.md) | ESPHome, tus claves, la primera grabación y Home Assistant |
| [3. Mapa Modbus](docs/03-mapa-modbus.md) | Los registros que se leen y se escriben, con sus escalas |
| [4. Averías y protecciones](docs/04-codigos-averia-proteccion.md) | Qué significa cada código `E` y `P` |
| [5. Entidades y panel](docs/05-entidades-y-control.md) | Las 42 entidades y el YAML de las tarjetas |

El firmware es un solo fichero: [`esphome/aerotermia.yaml`](esphome/aerotermia.yaml).

## Sobre este proyecto

Sale de trastear con mi máquina e ir tomando notas, con el manual al lado. Las tablas de registros y códigos son mías y aquí no hay páginas del manual copiadas. No tengo ninguna relación con Kosner: Kosner y AQUARIS son marcas de sus dueños.

Los valores que se ven en las imágenes son de ejemplo. Si mejoras algo, manda un PR. La licencia es [MIT](LICENSE), sin garantías.

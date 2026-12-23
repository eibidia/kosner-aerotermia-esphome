# 3. Mapa Modbus

Estos son los registros que uso con mi AQUARIS D HT R-290, sacados de observar la máquina con el manual al lado. La columna «Entidad» dice cómo se llama cada uno en Home Assistant, donde todos llevan «Aero» delante.

## Cómo se habla con la máquina

| Ajuste | Valor |
|---|---|
| Protocolo | Modbus RTU, con CRC-16 |
| Dirección de la máquina | 251 (`0xFB`) |
| Velocidad | 9600 baudios, 8 bits, sin paridad y 2 de parada (8N2) |
| Registros 3X, de lectura | Función `0x04` |
| Registros 4X, de escritura | Funciones `0x03`, `0x06` y `0x10` (`register_type: holding` en ESPHome) |
| Numeración | En decimal y empezando por 0: el `3X0042` es `address: 42` |

Donde pone ÷10, el registro trae el valor multiplicado por 10: un 384 son 38,4 °C. El resto viene tal cual. `S16` es un número con signo y `U16`, sin signo.

## Dónde está cada sonda

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imgs/sondas-oscuro.svg">
    <img src="imgs/sondas-claro.svg" width="880" alt="Situación de las sondas: T4, T3, TP y TH en la unidad exterior; TA y TB en la entrada y la salida de agua; TE1 en el depósito de inercia; TW en el depósito de ACS y Tidr en el mando cableado">
  </picture>
</p>

Cada número es la dirección del registro que da esa lectura. El esquema está simplificado y representa la máquina en calefacción; tu instalación puede tener otras piezas.

## Registros 3X, de lectura

| Dirección | Entidad | Tipo | Escala | Qué es |
|---|---|---|---|---|
| 3 | Modo de control | U16 | | 0 agua fija · 1 agua + curva · 2 ambiente fija · 3 ambiente + curva |
| 9 | No se lee | U16 | bits | Modo actual: bit 0 refrigeración, bit 1 calefacción, bit 2 ACS |
| 38 | Retorno de aceite, Descongelación, Anticongelación, Desinfección ACS, Temp baja (no arranca) | U16 | bits | Estado del sistema, en ese orden: bits 1, 2, 3, 4 y 11 |
| 40 | Temp ambiente Tidr | S16 | ÷10 | Temperatura ambiente, la de la sonda del mando cableado |
| 42 | Agua entrada TA | S16 | ÷10 | Agua que entra en la máquina |
| 43 | Agua salida TB | S16 | ÷10 | Agua que sale de la máquina |
| 44 | Depósito inercia TE1 | S16 | ÷10 | Depósito de inercia |
| 46 | Depósito ACS TW | S16 | ÷10 | Depósito de agua caliente |
| 49 | Bobina exterior T3 | S16 | ÷10 | Batería exterior |
| 50 | Ambiente exterior T4 | S16 | ÷10 | Aire de la calle |
| 52 | Descarga compresor TP | S16 | ÷10 | Descarga del compresor |
| 53 | Succión TH | S16 | ÷10 | Aspiración del compresor |
| 56 | Temp objetivo salida TOut | S16 | ÷10 | En teoría, el objetivo de salida. En mi máquina copia la temperatura de salida (TB), así que no vale como consigna |
| 61 | Presión agua salida | U16 | ÷10 | bar |
| 62 | PWM bomba | U16 | | % |
| 64 | Caudal agua | U16 | ÷10 | m³/h |
| 70 | Apertura EXV | U16 | | Pasos de la válvula de expansión |
| 72 | Velocidad ventilador | U16 | | rpm |
| 77 | Corriente compresor | U16 | ÷10 | A |
| 79 | Frecuencia compresor | U16 | | Hz |
| 80 | Bomba principal | U16 | 0/1 | Bomba de agua en marcha |
| 81 | Válvula 4 vías | U16 | 0/1 | Válvula de 4 vías activada |
| 86 | Alta presión | U16 | | kPa |
| 87 | Baja presión | U16 | | kPa |
| 90 a 95 | Avería, Códigos avería | U16 | bits | E01 a E96, 16 por registro. Están en la [guía 4](04-codigos-averia-proteccion.md) |
| 96 a 100 | Protección activa, Códigos protección | U16 | bits | P01 a P80, igual que los anteriores |
| 103 | Modo real (raw) | U16 | bits | Lo que está haciendo: 0 en espera · 1 refrigeración · 2 calefacción · 8 ACS |

## Registros 4X, de escritura

> [!CAUTION]
> Escribir aquí cambia de verdad cómo trabaja la máquina. Empieza por algo inofensivo, como subir un grado la consigna de ACS, y comprueba que el valor se mantiene pasado un minuto.

| Dirección | Entidad | Tipo | Valores |
|---|---|---|---|
| 2100 | Modo | U16 | 1 refrigeración · 2 calefacción · 4 automático |
| 2101 | Climatización | U16 | 0 apagado · 1 zona 1 · 2 zona 2 · 3 las dos zonas |
| 2102 | ACS | U16 | 0 apagado · 1 encendido |
| 2103 | Silencio, Desinfección ACS, Calentador apoyo | U16 | Un registro para tres mandos: ver [más abajo](#el-registro-2103-lo-comparten-tres-mandos) |
| 2105 | Consigna ACS | S16 | °C × 10 |
| 2106 | Consigna refrigeración | S16 | °C × 10, zona 1 |
| 2107 | Consigna calefacción | S16 | °C × 10, zona 1 |
| 2114 | Consigna ambiente | S16 | °C × 10 |

El firmware está hecho para una sola zona: el interruptor de climatización escribe 0 o 1. Si tienes dos zonas, al usarlo apagarías la segunda.

### Las consignas van multiplicadas por 10

El registro guarda los grados por 10: `430` son 43,0 °C, aunque el manual dé a entender que el valor es directo. En ESPHome se resuelve con `multiply: 10` en cada `number`.

### El registro 2103 lo comparten tres mandos

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imgs/registro-2103-oscuro.svg">
    <img src="imgs/registro-2103-claro.svg" width="880" alt="Registro 2103: el bit 6 es la desinfección del ACS, los bits 5 y 4 son el modo silencio (00 apagado, 01 nivel 1, 10 nivel 2) y el bit 3 es el apoyo eléctrico. El firmware lee el registro entero, cambia solo sus bits y lo vuelve a escribir">
  </picture>
</p>

El silencio no son dos interruptores, es un número de 0 a 2 guardado en dos bits. Y al lado están la desinfección y el apoyo eléctrico. Si escribes el registro pensando solo en uno, borras los otros, así que los tres mandos leen el registro entero, cambian sus bits y lo vuelven a escribir.

Si grabaste la placa antes del 23 de diciembre de 2026, vuelve a grabarla con el firmware actual. En el anterior, tocar la desinfección o el apoyo eléctrico apagaba el silencio.

---

Anterior: [2. Grabar la placa](02-configuracion-esphome.md) · Siguiente: [4. Averías y protecciones](04-codigos-averia-proteccion.md)

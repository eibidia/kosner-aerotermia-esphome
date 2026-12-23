# 5. Entidades y panel

Al añadir la placa, Home Assistant crea 42 entidades: 32 son lecturas y 10 son mandos. Todas llevan «Aero» delante del nombre. En la [guía 3](03-mapa-modbus.md) está el registro del que sale cada una.

## Lo que lees

| Grupo | Entidades |
|---|---|
| Agua | Agua entrada TA, Agua salida TB, Temp objetivo salida TOut, Depósito inercia TE1, Depósito ACS TW, Caudal agua, Presión agua salida, PWM bomba y Bomba principal |
| Aire | Ambiente exterior T4 y Temp ambiente Tidr |
| Compresor y gas | Frecuencia compresor, Corriente compresor, Descarga compresor TP, Succión TH, Bobina exterior T3, Alta presión, Baja presión, Apertura EXV, Velocidad ventilador y Válvula 4 vías |
| Estado | Modo real (raw), Modo de control, Descongelación, Anticongelación, Desinfección ACS, Retorno de aceite y Temp baja (no arranca) |
| Avisos | Avería, Códigos avería, Protección activa y Códigos protección ([qué significa cada uno](04-codigos-averia-proteccion.md)) |

No uses «Temp objetivo salida TOut» para saber a qué temperatura quiere llegar la máquina. En la mía copia la temperatura de salida del agua.

## Lo que mandas

| Entidad | Qué hace |
|---|---|
| Modo | Calefacción, Refrigeración o Automático |
| Climatización | Enciende o apaga la calefacción y la refrigeración |
| ACS | Enciende o apaga el agua caliente |
| Consigna calefacción | Temperatura del agua en calefacción |
| Consigna refrigeración | Temperatura del agua en refrigeración |
| Consigna ambiente | Temperatura de la casa, si la máquina trabaja por ambiente |
| Consigna ACS | Temperatura del agua caliente |
| Silencio | Apagado, Nivel 1 o Nivel 2, que es el más silencioso |
| Desinfección ACS | Ciclo contra la legionela en el depósito |
| Calentador apoyo | Fuerza la resistencia eléctrica de apoyo, que consume bastante |

«Desinfección ACS» sale dos veces: el sensor dice si se está haciendo y el interruptor la pide.

### Consigna de agua o de ambiente

La máquina puede trabajar de dos maneras. En una le dices a qué temperatura quieres el agua. En la otra le dices a qué temperatura quieres la casa y ella calcula el agua.

«Modo de control» te dice en cuál está: *agua fija*, *agua + curva*, *ambiente fija* o *ambiente + curva*. Con curva, además, tiene en cuenta la temperatura de la calle. Si está en uno de agua, mover la consigna de ambiente no hace nada.

## Las tarjetas del panel

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imgs/panel-mandos-oscuro.webp">
    <img src="imgs/panel-mandos-claro.webp" width="410" alt="Tarjeta de mandos: consigna de ambiente, consigna de ACS, climatización, ACS, modo y silencio">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imgs/panel-lecturas-oscuro.webp">
    <img src="imgs/panel-lecturas-claro.webp" width="410" alt="Tarjeta de lecturas: agua de salida y de entrada, depósito de ACS, exterior, compresor, caudal, presión del agua, modo de control, averías y protecciones">
  </picture>
</p>

Están hechas con las tarjetas que trae Home Assistant, sin instalar nada más. Edita tu panel, añade una tarjeta **Manual** y pega el YAML de cada una.

Los identificadores salen del nombre que trae la placa, «Aerotermia RS485». Si lo has cambiado, mira cómo se llaman las tuyas en **Configuración → Dispositivos y servicios → ESPHome** y ajústalos.

### Mandos

```yaml
type: vertical-stack
cards:
  - type: heading
    heading: Mandos
  - type: grid
    columns: 2
    square: false
    cards:
      - type: tile
        entity: number.aerotermia_rs485_aero_consigna_ambiente
        name: Consigna ambiente
        icon: mdi:home-thermometer
        color: green
        features:
          - type: numeric-input
            style: buttons
      - type: tile
        entity: number.aerotermia_rs485_aero_consigna_acs
        name: Consigna ACS
        icon: mdi:thermometer-water
        color: amber
        features:
          - type: numeric-input
            style: buttons
      - type: tile
        entity: switch.aerotermia_rs485_aero_climatizacion
        name: Climatización
        icon: mdi:hvac
        color: blue
        features:
          - type: toggle
      - type: tile
        entity: switch.aerotermia_rs485_aero_acs
        name: ACS
        icon: mdi:water-boiler
        color: amber
        features:
          - type: toggle
      - type: tile
        entity: select.aerotermia_rs485_aero_modo
        name: Modo
        icon: mdi:sun-snowflake-variant
        color: deep-orange
        features:
          - type: select-options
      - type: tile
        entity: select.aerotermia_rs485_aero_silencio
        name: Silencio
        icon: mdi:volume-low
        color: indigo
        features:
          - type: select-options
```

### Lecturas

```yaml
type: vertical-stack
cards:
  - type: heading
    heading: Lecturas
  - type: grid
    columns: 2
    square: false
    cards:
      - type: tile
        entity: sensor.aerotermia_rs485_aero_agua_salida_tb
        name: Agua de salida
        icon: mdi:thermometer-chevron-up
        color: deep-orange
      - type: tile
        entity: sensor.aerotermia_rs485_aero_agua_entrada_ta
        name: Agua de entrada
        icon: mdi:thermometer-chevron-down
        color: blue
      - type: tile
        entity: sensor.aerotermia_rs485_aero_deposito_acs_tw
        name: Depósito ACS
        icon: mdi:water-boiler
        color: amber
      - type: tile
        entity: sensor.aerotermia_rs485_aero_ambiente_exterior_t4
        name: Exterior
        icon: mdi:thermometer
        color: light-blue
      - type: tile
        entity: sensor.aerotermia_rs485_aero_frecuencia_compresor
        name: Compresor
        icon: mdi:sine-wave
        color: indigo
      - type: tile
        entity: sensor.aerotermia_rs485_aero_caudal_agua
        name: Caudal
        icon: mdi:waves-arrow-right
        color: cyan
      - type: tile
        entity: sensor.aerotermia_rs485_aero_presion_agua_salida
        name: Presión del agua
        icon: mdi:gauge
        color: blue-grey
      - type: tile
        entity: sensor.aerotermia_rs485_aero_modo_de_control
        name: Modo de control
        icon: mdi:tune-variant
        color: teal
      - type: tile
        entity: sensor.aerotermia_rs485_aero_codigos_averia
        name: Averías
        icon: mdi:alert-circle-check-outline
        color: green
      - type: tile
        entity: sensor.aerotermia_rs485_aero_codigos_proteccion
        name: Protecciones
        icon: mdi:shield-check-outline
        color: green
```

### Desinfección y apoyo eléctrico

No están en la tarjeta de mandos porque un toque en el icono los enciende, y el apoyo consume bastante. Si los quieres a mano, ponlos con confirmación:

```yaml
type: tile
entity: switch.aerotermia_rs485_aero_calentador_apoyo
name: Apoyo eléctrico
icon: mdi:heating-coil
color: red
icon_tap_action:
  action: toggle
  confirmation:
    text: ¿Cambiar el apoyo eléctrico?
```

Para la desinfección es igual, con `switch.aerotermia_rs485_aero_desinfeccion_acs`.

---

Anterior: [4. Averías y protecciones](04-codigos-averia-proteccion.md) · [Volver al inicio](../README.md)

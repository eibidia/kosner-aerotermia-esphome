# 4. Averías (E) y protecciones (P)

La máquina avisa con dos familias de códigos:

- Una **protección (P)** suele ser pasajera. La máquina se protege de una presión o una temperatura fuera de sitio y sigue sola cuando se normaliza.
- Una **avería (E)** es un fallo de una sonda, una comunicación, el compresor o la electrónica. Esa sí hay que mirarla.

En Home Assistant los ves en «Aero · Códigos avería» y «Aero · Códigos protección». Si no hay nada, pone «Ninguna». El firmware los saca de los registros 90 a 95 (E01 a E96) y 96 a 100 (P01 a P80), donde cada bit es un código.

Aquí están los que tengo anotados. Si te sale otro, o quieres saber el motivo exacto, búscalo en el manual de tu máquina.

## Protecciones (P)

| Código | Motivo |
|---|---|
| P01 | Protección por flujo de agua |
| P02 | Alta presión |
| P03 | Baja presión |
| P04 | Sobrecalentamiento de la batería exterior (T3) |
| P05 | Temperatura de descarga alta |
| P06 | Anticongelación del agua de salida |
| P07 | Anticongelación de la tubería del condensador |
| P08 | Presión media (paro) |
| P10 | Sensor de baja presión |
| P11 / P12 | Ventilador DC nº1 / nº2 |
| P13 | Válvula de 4 vías |
| P14 | Detección de fuga de refrigerante |
| P21 | Bomba DC anómala |
| P25 | Sensor de presión de salida |

Un ejemplo: en la mía salió `P10`, «sensor de baja presión», con la máquina en reposo, el compresor parado y las presiones igualadas. Se quitó sola y no había nada roto.

## Averías (E)

| Código | Motivo |
|---|---|
| E01 | Comunicación con el controlador |
| E02 | Sensor de descarga (TP) |
| E03 | Sensor de la batería exterior (T3) |
| E04 | Sensor ambiente exterior (T4) |
| E05 | Sensor de línea de líquido (T5) |
| E06 | Sensor de retorno / aspiración (TH) |
| E07 | Sensor de ACS (TW) |
| E08 | Sensor de agua de entrada (TA) |
| E09 | Sensor de agua de salida (TB) |
| E10 | Comunicación control ↔ accionamiento |
| E13 | Sensor de presión de descarga |
| E14 | Baja presión (LPS) |
| E15 / E16 | Bus DC bajo / alto |
| E17 | Corriente de entrada CA |
| E18 | IPM |
| E19 | PFC |
| E20 | El compresor no arranca |
| E21 | Pérdida de fase |
| E22 | Reinicio del IPM |
| E23 | Sobrecorriente del compresor |
| E24 | Temperatura alta del PFC |
| E25 | Circuito de detección de corriente |
| E26 | Desfase |
| E27 | Sensor del PFC |
| E28 | Comunicaciones |
| E29 | Temperatura alta del IPM |
| E30 | Sensor del IPM |
| E34 | Tensión CA anómala |
| E35 | EEPROM |
| E36 | Reinicio / apagado |
| E49 | Sensor de agua final (TC) |
| E50 | Sensor solar (Tso) |
| E51 | Sensor Tro del control cableado |
| E52 | Sensor de la zona 2 (TZ2) |
| E53 / E54 | Sensor del depósito de inercia (TE1 / TE2) |
| E56 | PS1 |
| E57 / E58 | Sensor de gas |
| E59 | Módulo desconectado |

---

Anterior: [3. Mapa Modbus](03-mapa-modbus.md) · Siguiente: [5. Entidades y panel](05-entidades-y-control.md)

# Taller 7 - Inteligencia Artificial Generativa

Este repositorio contiene el desarrollo de los puntos 4 y 5 del Taller 7.

## Punto 4 - Agente de mantenimiento

Se implementó un agente en Python capaz de:

- buscar un repuesto por código;
- consultar su stock y ubicación en almacén;
- generar una orden de trabajo a partir de una falla y un equipo;
- actualizar el historial de fallas.

### Caso de prueba

- Equipo: `Motor M-101`
- Falla: `Vibración alta en rodamiento`
- Repuesto: `REP-001`
- Descripción: `Rodamiento 6204`
- Stock: `8`
- Ubicación: `A-01`
- Orden generada: `OT-0001`

![Stock de repuestos](resultados/stock_repuestos.png)

![Flujo del agente](resultados/flujo_agente_mantenimiento.png)

Archivo principal: `Taller7_Punto4_Agente_Mantenimiento.ipynb`

---

## Punto 5 - ESP32 y uso de un LLM

Se analizó una arquitectura donde el ESP32 adquiere datos y realiza el control local, mientras que el LLM se ejecuta en un servidor local o en la nube.

Caso de prueba:

- Temperatura: `82.4 °C`
- Vibración: `7.1 mm/s`
- Diagnóstico sugerido: posible problema de rodamiento o desalineación
- Prioridad: alta
- Acción propuesta: `GENERAR_ALERTA`
- Resultado: acción autorizada

El ESP32 valida la respuesta antes de ejecutar cualquier acción. Esto evita que un LLM controle directamente el hardware sin restricciones.

![Arquitectura ESP32 + LLM](resultados/arquitectura_esp32_llm.png)

![Resultado ESP32 + LLM](resultados/resultado_esp32_llm.png)

### Restricciones principales

- memoria RAM y flash limitadas;
- capacidad de procesamiento reducida para ejecutar LLMs modernos localmente;
- latencia y consumo energético;
- dependencia de conectividad en una arquitectura remota;
- necesidad de proteger datos y credenciales;
- las acciones del LLM deben validarse antes de controlar hardware;
- el control crítico en tiempo real debe mantenerse determinista.

Archivo principal: `Taller7_Punto5_ESP32_LLM.ipynb`

---

## Ejecución

Los notebooks están preparados para Google Colab.

1. Abrir Google Colab.
2. Subir el archivo `.ipynb`.
3. Ejecutar las celdas en orden.

Para el punto 4, el notebook crea automáticamente `datos_mantenimiento.json`.

## Estructura

```text
Taller7/
├── README.md
├── Taller7_Punto4_Agente_Mantenimiento.ipynb
├── Taller7_Punto5_ESP32_LLM.ipynb
├── datos_mantenimiento.json
└── resultados/
    ├── stock_repuestos.png
    ├── flujo_agente_mantenimiento.png
    ├── arquitectura_esp32_llm.png
    └── resultado_esp32_llm.png
```

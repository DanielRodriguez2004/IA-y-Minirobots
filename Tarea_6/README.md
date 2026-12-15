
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

<img width="1440" height="720" alt="stock_repuestos" src="https://github.com/user-attachments/assets/740a9931-f099-49d8-b067-06b38477b349" />



<img width="2141" height="519" alt="flujo_agente_mantenimiento" src="https://github.com/user-attachments/assets/95064d6e-829d-4cb5-b9d6-adf833e01968" />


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

<img width="2141" height="519" alt="arquitectura_esp32_llm" src="https://github.com/user-attachments/assets/de743356-aad5-4c3b-851f-537c2064da6a" />


<img width="1242" height="612" alt="resultado_esp32_llm" src="https://github.com/user-attachments/assets/e7fd4712-10ae-4708-8799-e2e4abdbabc0" />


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

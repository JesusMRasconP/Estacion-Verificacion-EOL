# Estación de Verificación End-of-Line (EOL) — Control PLC & Digital Twin.Rev1.0

![Estado](https://img.shields.io/badge/Estado-Rev_1.0_PLC_Validado-brightgreen)
![PLC](https://img.shields.io/badge/PLC-Studio_5000_Logix_Designer-blue)
![Simulación](https://img.shields.io/badge/Digital_Twin-Factory_I%2FO_%2B_Logix_Emulate-orange)

Proyecto de automatización industrial para una celda de inspección **End-of-Line (EOL)** diseñada y validada mediante puesta en marcha virtual (*Virtual Commissioning*). El sistema realiza la singulación de piezas sobre transportador, posicionamiento y sujeción neumática, inspección de calidad mediante sensor de visión de 3 bits, clasificación automática (OK / NOK) y registro de métricas de producción.

---

## Stack Tecnológico

* **Programación PLC:** Rockwell Automation Studio 5000 Logix Designer (Lenguaje Ladder / LD)
* **Controlador Virtual:** Studio 5000 Logix Emulate
* **Gemelo Digital (3D):** Factory I/O (Interfaz mediante tags booleanos desacoplados)
* **HMI (En integración — Rev 2.0):** FactoryTalk View Studio ME (Estándar ISA-101)

---

## Arquitectura del Programa (`P00_MainProgram`)

La lógica está modularizada en rutinas dedicadas para facilitar el diagnóstico de fallas, la lectura en planta y la escalabilidad:

| Rutina | Función Principal |
| :--- | :--- |
| **`R00_MainRoutine`** | Rutina maestra encargada de la ejecución ordenada (`JSR`) de las subrutinas de control, arbitraje, seguridad y métricas. |
| **`R01_Automatic`** | Máquina de estados finitos (`Secuenciador` de pasos `0` a `70`) que gobierna el ciclo continuo: admisión, sujeción, evaluación binaria de visión (modo *All Digital*) y desvío de rechazo. |
| **`R02_Manual`** | Capa de arbitraje mutuamente excluyente entre modo Automático y Manual (`AutomaticoManual`), acondicionada por permisivos de seguridad antes de escribir hacia los actuadores. |
| **`R03_Varios`** | Gestión de cadena de seguridad (`ParoEmergencia`, `CortinaSeguridad`, `PermisivosSeguridad`) y control de torreta luminosa (`LuzVerdeArranque`, `LuzAmarillaManual`, `LuzRojaParo`). |
| **`R04_Metricas`** | Contadores de producción (`ContadorOK`, `ContadorNOK`), cálculo de `TotalPiezas` y lógica de reinicio de lote (`ReinicioContadores`). |

> **Nota de Arquitectura (Virtual Commissioning):** En la **Rev 1.0**, la capa de mapeo hacia módulos físicos (`Local:x:I/O`) se mantuvo desacoplada intencionalmente para evitar conflictos de escritura con el *backplane* virtual de Logix Emulate. La lógica interactúa directamente con la interfaz de tags del gemelo digital (`BOOL_IN` / `BOOL_OUT`), dejando el arbitraje de `R02_Manual` listo para enlazar tarjetas físicas en tablero.

---

## Flujo de Estados (`Secuenciador`)

1. **`Paso 0` — Reposo / Home:** Esperando comando `BotonArranque` con `PermisivosSeguridad` activos y modo Automático seleccionado.
2. **`Paso 10 - 20` — Singulación y Transporte:** Avance de banda de entrada y control de paso para evitar colisiones o piezas encimadas.
3. **`Paso 30 - 40` — Posicionamiento y Sujeción:** Detección en estación de prueba (`SensorPosicion`), activación de `PistonSujecion` y lectura estabilizada de bits del sensor de visión.
4. **`Paso 50 - 70` — Clasificación y Salida:** Liberación de pieza; si el resultado es **OK**, continúa hacia `SensorEOL` y suma a `ContadorOK`; si es **NOK**, activa `PistonRechazo` hacia la rampa de descarte y suma a `ContadorNOK`.

---

## Documentación del Código Escalera

Los diagramas completos exportados desde Studio 5000 se encuentran disponibles para consulta directa en la carpeta [`/02_Ladder_Documentation`](./02_Ladder_Documentation):

* [`R00_MainRoutine.pdf`](./02_Ladder_Documentation/R00_MainRoutine.pdf)
* [`R01_Automatic.pdf`](./02_Ladder_Documentation/R01_Automatic.pdf)
* [`R02_Manual.pdf`](./02_Ladder_Documentation/R02_Manual.pdf)
* [`R03_Varios.pdf`](./02_Ladder_Documentation/R03_Varios.pdf)
* [`R04_Metricas.pdf`](./02_Ladder_Documentation/R04_Metricas.pdf)

---

## Simulación y Pantalla HMI (Rev 2.0 — En desarrollo)

La siguiente actualización integrará la interfaz gráfica desarrollada en **FactoryTalk View ME** bajo lineamientos **ISA-101** (pantallas `MAIN/AUTO`, `MANUAL`, `METRICS`, `SAFETY/I-O` y `ALARMS`) junto con el video demostrativo en tiempo real:

<!-- Descomentar y reemplazar TU_ID_DEL_VIDEO al publicar la Rev 2.0 -->
<!-- [![Simulación Estación EOL](https://img.youtube.com/vi/TU_ID_DEL_VIDEO/maxresdefault.jpg)](https://www.youtube.com/watch?v=TU_ID_DEL_VIDEO) -->

*Próximos entregables en Rev 2.0:*
- [ ] Respaldo de aplicación HMI (`.APA`) y capturas de las 5 vistas operativas.
- [ ] Video demostrativo de ciclo continuo, cambio de modo Auto/Manual y manejo de alarmas.
- [ ] Capa opcional de mapeo hacia módulos físicos de E/S.

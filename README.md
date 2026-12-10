# Estación de Verificación End-of-Line (EOL) — PLC, HMI & Digital Twin

![Estado](https://img.shields.io/badge/Estado-v1.0.0_Completa-brightgreen)
![PLC](https://img.shields.io/badge/PLC-Studio_5000_Logix_Designer-blue)
![HMI](https://img.shields.io/badge/HMI-FactoryTalk_View_ME_(ISA--101)-lightgrey)
![Simulación](https://img.shields.io/badge/Digital_Twin-Factory_I%2FO_%2B_Logix_Emulate-orange)

Proyecto de automatización industrial para una celda de inspección **End-of-Line (EOL)** diseñada, programada y validada mediante puesta en marcha virtual (*Virtual Commissioning*). El sistema integra control secuencial en PLC, supervisión operativa bajo estándar **ISA-101** y simulación física 3D para ejecutar singulación de piezas, sujeción neumática, inspección de calidad (OK / NOK), gestión de alarmas y registro de métricas en tiempo real.

---

## Stack Tecnológico

* **Programación PLC:** Rockwell Automation Studio 5000 Logix Designer (Lenguaje Ladder / LD)
* **Controlador Virtual:** Studio 5000 Logix Emulate
* **Interfaz HMI:** FactoryTalk View Studio ME (Diseño de alto rendimiento bajo estándar **ISA-101**)
* **Gemelo Digital (3D):** Factory I/O (Interfaz mediante tags booleanos desacoplados)

---

## Arquitectura del Programa (`P00_MainProgram`)

La lógica está modularizada en seis rutinas dedicadas para facilitar el diagnóstico de fallas, la lectura en planta y la escalabilidad:

| Rutina | Función Principal |
| :--- | :--- |
| **`R00_MainRutine`** | Rutina maestra encargada de la ejecución ordenada (`JSR`) de las subrutinas de control, arbitraje, seguridad, métricas y alarmas. |
| **`R01_Automatico`** | Máquina de estados finitos (`Secuenciador` de pasos `0` a `80`) que gobierna el ciclo continuo: admisión con paro automático por tiempo muerto (`Timer[0]`), retención de flujo (`PistonPaso`), sujeción, evaluación de visión y desvío de rechazo. |
| **`R02_Manual`** | Capa de arbitraje mutuamente excluyente entre modo Automático y Manual (`AutomaticoManual`), acondicionada por `PermisivosSeguridad` antes de escribir hacia los actuadores. |
| **`R03_Varios`** | Gestión de cadena de seguridad (`ParoEmergencia`, `CortinaSeguridad`, `PermisivosSeguridad`), lógica de paro/reinicio (`LuzRojaParo`, `BotonReinicio`), control de torreta luminosa y unificación de salidas de bandas. |
| **`R04_Metricas`** | Contadores de producción (`ContadorOK`, `ContadorNOK`) protegidos mediante flancos únicos (`[ONS]`), cálculo de `TotalPiezas` y reinicio de lote (`ReinicioContadores`). |
| **`R05_Alarmas`** | Supervisión y enclavamiento de fallas críticas (paro de emergencia, cortina de seguridad, falla de carrera en pistón de rechazo y atasco en banda) con rearme seguro mediante `BotonReinicio`. |

> **Nota de Arquitectura (Virtual Commissioning):** En la versión **`v1.0.0`**, la capa de mapeo hacia módulos físicos (`Local:x:I/O`) se mantuvo desacoplada intencionalmente para evitar conflictos de escritura con el *backplane* virtual de Logix Emulate. La lógica interactúa directamente con la interfaz de tags del gemelo digital (`BOOL_IN` / `BOOL_OUT`), dejando el arbitraje de `R02_Manual` listo para enlazar tarjetas físicas en tablero.

---

## Flujo de Estados (`Secuenciador`)

1. **`Paso 0` — Reposo / Home:** Esperando comando `BotonArranque` con `PermisivosSeguridad` activos, sin condición de paro enclavada (`LuzRojaParo`) y modo Automático seleccionado.
2. **`Paso 10 - 20` — Admisión, Transporte y Ahorro Energético:** Avance de banda de entrada (`MotorConveyor1`); si transcurren 5 segundos (`Timer[0]`) sin detectar pieza en `SensorEntrada`, el ciclo se detiene automáticamente.
3. **`Paso 30 - 40` — Retención, Posicionamiento e Inspección:** Al llegar la pieza a `SensorPosicion`, se enclava `PistonPaso` para retener la siguiente caja en fila, baja `PistonSujecion` y se estabiliza la lectura del sensor de visión (`OK` / `NOK`).
4. **`Paso 50 - 60` — Clasificación y Expulsión (NOK):** En el paso `50` se registra el conteo mediante flanco `[ONS]`. Si la pieza es **NOK**, avanza al paso `60` donde `PistonRechazo` la desvía hacia la rampa de descarte, desenclava `PistonPaso` y regresa a `0`.
5. **`Paso 70 - 80` — Liberación y Salida (OK):** Si la pieza es **OK**, avanza sobre `MotorConveyor2` hasta cruzar `SensorEOL`, desenclava `PistonPaso` y regresa limpiamente a `0`.

---

## Interfaz Hombre-Máquina (HMI — Estándar ISA-101)

Desarrollada en **FactoryTalk View ME** priorizando fondos neutros y contraste funcional para reducir la fatiga visual y acelerar el diagnóstico operativo:

* **`MAIN/AUTO`:** Arranque y paro de ciclo, indicador de modo activo, monitoreo del paso actual del `Secuenciador` y vista general del proceso.
* **`MANUAL`:** Mando directo de bandas y cilindros neumáticos habilitado exclusivamente bajo selector `MANUAL` y `PermisivosSeguridad`.
* **`METRICS`:** Visualización en tiempo real de piezas buenas (`OK`), rechazadas (`NOK`), producción total y botón de reinicio de contadores.
* **`ALARMS`:** Diagnóstico de fallas críticas enclavadas, avisos operativos de línea sin pieza y confirmación de rearme.
* **`SAFETY/IO`:** Diagnóstico en vivo de permisivos de seguridad, sensores de campo y estado de actuadores hacia Factory I/O.

---

## Documentación del Código Escalera y Tags

Los diagramas completos exportados desde Studio 5000 se encuentran disponibles para consulta directa en la carpeta [`/02_Ladder_Documentation`](./02_Ladder_Documentation):

* [`R00_MainRutine.pdf`](./02_Ladder_Documentation/R00_MainRutine.pdf)
* [`R01_Automatico.pdf`](./02_Ladder_Documentation/R01_Automatico.pdf)
* [`R02_Manual.pdf`](./02_Ladder_Documentation/R02_Manual.pdf)
* [`R03_Varios.pdf`](./02_Ladder_Documentation/R03_Varios.pdf)
* [`R04_Metricas.pdf`](./02_Ladder_Documentation/R04_Metricas.pdf)
* [`R05_Alarmas.pdf`](./02_Ladder_Documentation/R05_Alarmas.pdf)
* [`ControllerTags.pdf`](./02_Ladder_Documentation/ControllerTags.pdf)
* [`LocalTags.pdf`](./02_Ladder_Documentation/LocalTags.pdf)

---

## Demostración y Entregables (`v2.0.0`)

* [ ] Rutina R_05 Alarmas, logica de control  monitoreo en HMI.
* [ ] Lógica modular PLC (`R00` – `R05`) validada en puesta en marcha virtual.
* [ ] Interfaz HMI de 5 pantallas bajo lineamientos ISA-101 (`FactoryTalk View ME`).
* [ ] Gemelo digital funcional en `Factory I/O` con simulación de fallas y ciclo continuo.
* [ ] Video demostrativo adjunto en el [Release v1.0.0](../../releases/tag/v1.0.0) (ciclo OK/NOK, bloqueo Auto/Manual y gestión de alarmas).

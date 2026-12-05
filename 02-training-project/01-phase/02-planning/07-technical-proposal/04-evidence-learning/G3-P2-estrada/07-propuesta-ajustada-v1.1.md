# B7 · Propuesta Técnica Ajustada `v1.1` con Control de Cambios (`SIGMAVITAL SGA`)
**Evidencia:** Guía 3 · Producto 2 (`G3-P2`) — Artefacto B7  
**Competencia:** 220501094 · **RAP:** 593061-03 (Criterio C6)  
**Versión:** **`1.1`** *(Ratificada tras validación con contraparte `@covaleda402` en [`05-acta-validacion.md`](./05-acta-validacion.md) y [`Issue #2`](https://github.com/MAET211/ADSO-3413974/issues/2))*  
**Fecha de versión `v1.1`:** `2026-12-04` *(reunión `2026-12-03 00:00–01:15 COT` y confirmación escrita `2026-12-04 00:22:11 COT`, anterior al `2026-12-05 06:00 a. m.`)*  
**Autor:** `@MAET211` · **Proyecto:** `SIGMAVITAL (SGA)` · **Escenario:** **Variante B**

> **Nota de trazabilidad de cierre:** La línea base contractual `v1.0` ([`03-propuesta-tecnica.md`](./03-propuesta-tecnica.md) y [`03-propuesta-tecnica.pdf`](./03-propuesta-tecnica.pdf)) refleja el alcance inicial de `$66.422.355 COP` IVA incluido (`P1 A6` = `$44.819.052` base). El presente documento consolida la actualización definitiva **`v1.1`** con las modificaciones `AJ-01`, `AJ-02` y la formalización `S3` aprobadas por `@covaleda402` en [`B5`](./05-acta-validacion.md) / [`Issue #2`](https://github.com/MAET211/ADSO-3413974/issues/2), cuyos valores están formulados y comprobados en [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) (Hoja `3_Ajuste_v1_1_PostValidacion`) y [`06-contrato-tdr-ans.md`](./06-contrato-tdr-ans.md).

---

## 1. Control de Cambios (`v1.0 -> v1.1`)

| ID Cambio | Versión | Sección / Artefacto Impactado | Descripción Detallada (`Antes v1.0 -> Después v1.1`) | Origen (`Acta B5`) | Cuantificación Impacto (Costo / Plazo / Riesgo) |
| :-: | :-: |---|---|:-:|:---|
| **`CC-01`** | `v1.1` | `B3` Sec. 4 (`03-arquitectura-despliegue-sga.svg`), Sec. 5, `P1 A4` y `B6 TdR-06` | **Eliminación de `Grafana (AGPLv3)`:** Se reemplaza el contenedor `Grafana OSS` en `Nodo_Aplicacion_Docker` por un módulo de métricas operativas y SLA desarrollado directamente en **`React + Recharts (MIT)`** integrado al portal RBAC del `Administrador`. | **`S1` (`AJ-01`)** *(Aceptada)* | **Costo Base:** `+$1.152.000 COP` (`32 h × $36.000/h`)<br>**Plazo:** `0` semanas (absorbe la `1` semana de holgura de la tarea **`T07`**, quedando en `16` semanas totales)<br>**Riesgo:** Elimina riesgo legal `AGPLv3` (`R3`). |
| **`CC-02`** | `v1.1` | `B3` Sec. 4, Sec. 10, `B6 ANS #4` y `P1 A5` | **Optimización de recuperación ante desastres (`RTO`):** Se reduce el `RTO` comprometido desde **`<= 4 horas`** (`v1.0`) hacia **`<= 2 horas`** (`v1.1`) agregando scripts de infraestructura como código (`IaC Docker Compose`) y restauración automática `pg_restore` desde `Backblaze B2`. | **`S2` (`AJ-02`)** *(Negociada)* | **Costo Base:** `+$440.000 COP` (`10 h DevOps × $44.000/h`)<br>**Plazo:** `0` semanas (ejecución paralela en `T11/T12`)<br>**Riesgo:** Protege la ventana máxima `<= 3,6 h/mes` del SLA `99,5 %`. |
| **`CC-03`** | `v1.1` | `B3` Sec. 3.1 y `B6 TdR-03/05` | **Formalización de reporte SMTP preventivo `REPS/SOAT` (`30/15/5 días`):** Se explicita como entregable mensual automático en consola administrativa y alertas `Resend` dentro de la cuota `<= 3.000 correos/mes`. | **`S3`** *(Aceptada)* | **Costo Base:** `$0 COP` (incluido en `TH-03` y `CLD-03`)<br>**Plazo:** `0` semanas. |
| **`CC-04`** | `v1.1` | `B3` Sec. 8 y [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) (Hoja 3) | **Actualización presupuestal integral `v1.1` (`Anexo D`):** Base sube de `$44.819.052` a **`$46.411.052`**; contingencia exacta `$4.300.000` (`9,27 %`); margen `12 %`; **Precio Venta Final con IVA 19 %: `$68.575.172 COP`** (`+$1.424.828` bajo tope `$70M`). | **`S1 + S2` (`AJ-01 + AJ-02`)** | **Incremento Venta c/IVA:** `+$2.152.817 COP` (`+3,24 %`), manteniéndose dentro del tope **`$70.000.000`** de Variante B. |
| **`CC-05`** | `v1.1` | Registro explícito de sugerencia descartada | **Rechazo técnico documentado a clúster multi-región `99,9 %` (`S4`):** Se mantiene topología eficiente de nodo único VPS `KVM 4` + bóveda S3 externa por cumplimiento de tope presupuestal. | **`S4`** *(Rechazada)* | Evita desviación estimada `+$18M–$24M` que superaría el tope `$70.000.000`. |

---

## 2. Actualizaciones Consolidadas de la Propuesta Técnica (`v1.1`)

### 2.1 Resumen Ejecutivo y Financiero Actualizado (`Sustituye cifras de v1.0 Sec. 1 y 8`)
* **Valor Total Contractual Año 1 (`v1.1` con IVA 19 %):** **`$68.575.172 COP`** (Base `$46.411.052` + Contingencia `R1..R5` `$4.300.000` (`9,27 %`) = Costo `$50.711.052`; Margen `12 %` sobre el precio = `$6.915.143`; Precio Venta Neto = `$57.626.195`; IVA `19 %` = `$10.948.977`).
* **Cumplimiento del Tope Variante B (`$70.000.000 COP`):** **`CUMPLE`**, conservando una holgura final de **`$1.424.828 COP`**.

### 2.2 Ajuste en Arquitectura de Observabilidad y Recuperación (`Sustituye parcialmente v1.0 Sec. 4`)
* En `Nodo_Aplicacion_Docker`, la capa de monitoreo mantiene únicamente **`Prometheus (Apache-2.0)`** como recolector de métricas internas (`CPU`, `RAM`, latencias `/health` y `Socket.IO`), exponiendo los tableros gerenciales y de SLA directamente dentro del componente **`Comp_InterfazWebMovil`** en `React + Recharts (MIT)` sin ningún binario `AGPLv3`.
* En `Nodo_Datos_Respaldo` y `Boveda_Respaldos_30d`, se incorpora el paquete automatizado de recuperación `IaC` que certifica **`RTO <= 2 horas`** (`CC-02`).

### 2.3 Actualización de Ruta Crítica y Holguras (`Sustituye fila T07 y T12 en v1.0 Sec. 6`)
* La adición de `32 h` Frontend (`AJ-01`) incrementa el esfuerzo de **`T07`** (Panel en Tiempo Real + Tablero de Métricas `React/Recharts`) en **`+1 semana` (`duración 3 -> 4 semanas`, `ES=8, EF=12, LS=8, LF=12, Holgura = 0`)**. Como `T07` poseía exactamente `1` semana de holgura en `v1.0`, la duración total del proyecto se mantiene inalterada en **`16 semanas` (`4` meses)**.
* La automatización `IaC` (`10 h` DevOps de `AJ-02`) se ejecuta en paralelo con las pruebas y documentación de **`T11/T12`** sin añadir semanas adicionales.

### 2.4 Matriz de Riesgos y ANS Definitivos (`v1.1`)
* **Riesgo `R3` (Licencia/Componentes UI):** Probabilidad residual reducida gracias a la sustitución temprana de `Grafana AGPLv3` por `React + Recharts (MIT)`, manteniendo intacta la reserva de contingencia de `$4.300.000 COP` (`9,27 %`, dentro de `5 %–15 %`) para cubrir posibles ajustes de reportes PDF/Excel o latencias.
* **ANS Definitivo (`B6` Sec. 3):** Disponibilidad **`>= 99,5 %` mensual**, Asignación automática **`<= 2,0 s` (`P95`)**, **`RPO <= 24 h`**, **`RTO <= 2 horas`**, y Respuesta crítica `P1` **`<= 30 min`** / mitigación **`<= 2 h`**.

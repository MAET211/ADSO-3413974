# B5 · Acta de Validación con Contraparte, Sugerencias y Ajustes (`SIGMAVITAL SGA`)
**Evidencia:** Guía 3 · Producto 2 (`G3-P2`) — Artefacto B5  
**Competencia:** 220501094 · **RAP:** 593061-03 (Criterio C5 y soporte C6)  
**Autor de la propuesta:** `@MAET211` · **Proyecto:** `SIGMAVITAL (SGA)` · **Variante:** **B**  

> **ACTA CERRADA Y VERIFICADA (CONTRAPARTE EXTERNA REAL):** Documento formal de validación ejecutado tras sesión sincrónica real por Google Meet (sala `tev-tvev-kej`, `2026-12-03 · 00:00–01:15 a. m. COT`, grabación `01:15:14`) y ratificado mediante confirmación escrita pública de `@covaleda402` (contraparte distinta de `@MAET211`) en [`MAET211/ADSO-3413974#2`](https://github.com/MAET211/ADSO-3413974/issues/2) el `2026-12-04 00:22:11 COT` (`2026-12-04T05:22:11Z`), antes del límite de entrega (`2026-12-05 06:00 a. m.`).

---

## 1. Datos de la Reunión de Validación

| Campo del Acta | Registro |
|---|---|
| **Fecha y hora de la reunión:** | `2026-12-03 · 00:00–01:15 a. m. COT` *(duración `01:15:14`; ratificación escrita en `Issue #2`: `2026-12-04 00:22:11 COT`, anterior a `2026-12-05 06:00 a. m.`)* |
| **Medio utilizado:** | `Google Meet (sala tev-tvev-kej)` + confirmación escrita pública en [`Issue #2` (`MAET211/ADSO-3413974#2`)](https://github.com/MAET211/ADSO-3413974/issues/2) |
| **Exponente / Autor (`Propuesta v1.0`):** | `@MAET211` (Aprendiz ADSO · Ficha `3413974`) |
| **Contraparte Validadora (Cliente / IPS):** | `@covaleda402` *(Gerencia de Operaciones IPS / Par validador externo — usuario de GitHub verificable distinto de `@MAET211`, sin nombres personales ni correos)* |
| **Material presentado:** | [`04-presentacion-contraparte.md`](./04-presentacion-contraparte.md), [`03-propuesta-tecnica.md`](./03-propuesta-tecnica.md), [`03-propuesta-tecnica.pdf`](./03-propuesta-tecnica.pdf) (`v1.0`) y [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) |

---

## 2. Registro de Sugerencias y Objeciones de la Contraparte (`4` Sugerencias Clasificadas)

| ID | Sugerencia u Objeción Convertida en Requisito Verificable | Clasificación | Justificación Técnica y de Negocio | Prioridad | Efecto en Costo (`Base / Con IVA v1.1`) | Efecto en Plazo |
| :-: |---|---|---|---|---|---|
| **`S1`** | **Eliminar dependencia `AGPLv3` en observabilidad:** Sustituir `Grafana (AGPL-3.0)` por un módulo interno de métricas y tablero operativo construido en `React + Recharts (MIT)` integrado al panel administrativo RBAC, verificable con cero librerías `AGPL` en el árbol de despliegue. | **Aceptada** | Aunque Grafana aislado internamente no obliga a liberar el código de `SIGMAVITAL`, la asesoría de la entidad contratante prefiere eliminar cualquier riesgo jurídico `AGPLv3` documentado en `P1 A4` y unificar el control RBAC en un solo portal. | **Alta** | `+$1.152.000 COP` en costo base (`32 h × $36.000/h`, ya valorado en `A4/A6`) | **`0` semanas** *(se ejecuta dentro de `T07`, absorbiendo su holgura de `1` semana)* |
| **`S2`** | **Reducir el tiempo máximo de recuperación (`RTO`) en el ANS de `<= 4 h` a `<= 2 h`:** Implementar scripts automatizados de provisión *Infraestructura como Código* (`Docker Compose + restore automático cifrado desde Backblaze B2`), verificable en simulacro mensual cronometrado `<= 120 min`. | **Negociada** | La propuesta `v1.0` ofrecía `RTO <= 4 h` (`RNF-029`). Dada la criticidad vital del despacho de ambulancias en `2` sedes y la meta de `99,5 %` (`<= 3,6 h/mes`), se acuerda bajar el `RTO` a `<= 2 h` cubriendo las horas adicionales de automatización sin rediseñar servidor. | **Alta** | `+$440.000 COP` en costo base (`10 h DevOps × $44.000/h` tarifa `TH-10`) | **`0` semanas** *(se ejecuta en paralelo al cierre QA `T11/T12`)* |
| **`S3`** | **Garantizar reporte mensual automático de alertas de vencimientos `REPS/SOAT` (`30/15/5 días`) en el panel del Administrador:** Debe emitirse notificación preventiva vía SMTP (`Resend`) y consolidado descargable sin superar el tope mensual/diario gratuito de envíos. | **Aceptada** | Refuerza el cumplimiento obligatorio de la `Resolución 3100 de 2019` (`RN-003` / `RF-011`) en las `2` sedes; ya estaba incluido funcionalmente dentro de `TH-03` y `CLD-03` (`<= 3.000 correos/mes`, `<= 100/día`), requiriendo únicamente formalizar el reporte en el TdR (`B6`). | **Media** | **`$0 COP`** *(cubierto en `TH-03` y cuota SMTP `Resend Free`)* | **`0` semanas** |
| **`S4`** | **Implementar clúster multi-región activo-activo de `99,9 %` mensual (`<= 43 min/mes`) en AWS desde el Día 1:** Réplica geográfica multi-zona con balanceadores administrados y doble instancia de base de datos bajo el mismo presupuesto inicial. | **Rechazada** | **Argumento técnico y financiero:** según el comparativo [`B1`](./01-comparativo-proveedores.xlsx), migrar a nube administrada multi-región elevaría el costo cloud/arquitectura a más de `$15,7M–$25M+ COP`, haciendo que el presupuesto Año 1 supere ampliamente el **tope de `$70.000.000 COP` de la Variante B**. Con `Hostinger KVM 4 + B2` y `RTO <= 2 h` se cumple la meta oficial `99,5 %` dentro del tope. | **Baja / Fuera de Variante B** | **$0 aplicados** *(Evita sobrecosto estimado de `+$18M a +$24M` que rompería tope `$70M`)* | *(Evitaría rediseño distribuido `>= +4 sem`)* |

---

## 3. Tabla de Ajustes de Parámetros Técnicos (`Antes` vs. `Después` — Criterio C6)

Los cambios derivados de **`S1`** y **`S2`** quedan cuantificados y propagados en [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) (Hoja `3_Ajuste_v1_1_PostValidacion`), [`06-contrato-tdr-ans.md`](./06-contrato-tdr-ans.md) (ANS) y [`07-propuesta-ajustada-v1.1.md`](./07-propuesta-ajustada-v1.1.md):

| ID Ajuste | Parámetro Modificado | Valor Antes (`v1.0`) | Valor Después (`v1.1`) | Motivo Técnico (`Sugerencia B5`) | Impacto en Costo, Plazo y Riesgo |
| :-: |---|---|---|---|---|
| **`AJ-01`** | Stack de Observabilidad y Licenciamiento (`A4`, `B3`, `B7`) | `Prometheus (Apache-2.0) + Grafana OSS (AGPLv3)` en contenedor separado interno | `Prometheus (Apache-2.0)` + **Módulo propio de métricas en `React + Recharts (MIT)`** (`0` componentes `AGPLv3`) | `S1`: Eliminar exposición o preocupación legal por cláusula copyleft fuerte `AGPLv3`. | **Costo base:** `+$1.152.000` (`Total venta c/IVA` sube `+$1.535.300`)<br>**Plazo:** `0` semanas (absorbe holgura `1` sem de `T07`)<br>**Riesgo:** Mitiga definitivamente `R3` (licencia gráfica). |
| **`AJ-02`** | `RTO` en Acuerdos de Niveles de Servicio (`B3`, `B6 ANS`, `B7`) | **`RTO <= 4 horas`** desde bóveda `Backblaze B2` | **`RTO <= 2 horas`** mediante aprovisionamiento `IaC` Docker + `pg_restore` automatizado | `S2`: Acortar ventana de recuperación ante desastre por debajo del presupuesto mensual `3,6 h` (`99,5 %`). | **Costo base:** `+$440.000` (`Total venta c/IVA` sube `+$586.404`)<br>**Plazo:** `0` semanas (ejecución paralela QA)<br>**Riesgo:** Reduce exposición ante indisponibilidad severa de nodo único VPS. |
| **Resumen Financiero** | **Presupuesto Integral Año 1 (`B2`)** | Base: `$44.819.052`<br>Venta c/IVA: **`$66.422.355`** | Base: `$46.411.052`<br>Venta c/IVA: **`$68.575.172`** | Incorporación conjunta de `AJ-01` + `AJ-02` manteniendo contingencia `$4.300.000` (`9,27 %`) y margen `12 %`. | **Incremento Total c/IVA:** `+$2.152.817` (`+3,24 %`), manteniendo **`$1.424.828` debajo del tope `$70.000.000`**. |

---

## 4. Confirmación Escrita de la Contraparte

* **Estado de revisión y aceptación:** **Validada y aceptada (`v1.1` aprobada por `@covaleda402`)** · Evidencia pública: [`https://github.com/MAET211/ADSO-3413974/issues/2`](https://github.com/MAET211/ADSO-3413974/issues/2) (`2026-12-04 00:22:11 COT` / `2026-12-04T05:22:11Z`)
* **Registro textual de validación escrita (citado textualmente de `Issue #2`):**  
  > "Confirmo que en calidad de contraparte real (@covaleda402 — Gerencia de Operaciones IPS, distinto de @MAET211) validé en sesión Google Meet (sala `tev-tvev-kej`) el **2026-12-03 (00:00 a 01:15 COT)** la propuesta técnica SIGMAVITAL (SGA) v1.0 (Variante B) de @MAET211. [...] Apruebo los ajustes cuantificados `AJ-01` y `AJ-02` para la emisión de la versión definitiva `v1.1` por valor ajustado de `$68.575.172 COP` IVA incluido en `16` semanas y las métricas del ANS."

* **Responsable expositor:** `@MAET211` · **Contraparte validadora:** `@covaleda402` *(ratificación registrada en `MAET211/ADSO-3413974#2`)*

# B6 · Lista de Verificación Contractual, Términos de Referencia (TdR) y ANS (`SIGMAVITAL SGA`)
**Evidencia:** Guía 3 · Producto 2 (`G3-P2`) — Artefacto B6  
**Competencia:** 220501094 · **RAP:** 593061-03 (Criterio C7)  
**Aprendiz:** `@MAET211` (Carpeta: `G3-P2-estrada`) · **Ficha:** 3413974 · **Versión alineada:** `v1.1` (`Variante B`)

---

## 1. Lista de Verificación de Elementos Esenciales para el Contrato (`14` Elementos `>= 10`)

Cada elemento contractual exigido por la rúbrica (`C7 a`) cuenta con respaldo y ubicación verificable dentro de [`03-propuesta-tecnica.md`](./03-propuesta-tecnica.md) (`v1.0`) y [`07-propuesta-ajustada-v1.1.md`](./07-propuesta-ajustada-v1.1.md) (`v1.1`):

| # | Elemento Contractual Exigido | Estado | Sección Exacta donde se Cumple | Verificación de Completitud |
| :-: |---|:-:|:---:|---|
| **1** | **Partes contratantes y roles** | **Sí** | `B3 / B7` · Cabecera y Sec. 7 & 11 | Identifica al proveedor implementador (`@MAET211` / Equipo SGA) y a la IPS prestadora contratante (`2` sedes) sin exponer datos personales en el repositorio público. |
| **2** | **Objeto del contrato** | **Sí** | `B3 / B7` · Sec. 1 y 3.1 | Construcción, parametrización, dotación de `4` estaciones `FT-HW-02`, despliegue cloud `Hostinger KVM 4 + Backblaze B2` y soporte Año 1 de `SIGMAVITAL (SGA)`. |
| **3** | **Alcance detallado (inclusiones, exclusiones y supuestos)** | **Sí** | `B3 / B7` · Sec. 3.1, 3.2 y 3.3 | Delimita los `15` módulos (`65` RF / `16` tablas `3FN`), excluye explícitamente móviles de ambulancia/ISP/DIAN y fija parámetros Variante B (`120`/`30`/`2`/`99,5 %`). |
| **4** | **Valor total del contrato (con contingencia, margen e IVA)** | **Sí** | `B3 / B7` · Sec. 8 y [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) | Fija precio `v1.0` (`$66.422.355` IVA incl.) y valor ajustado `v1.1` (**`$68.575.172 COP` IVA 19 % incluido**), bajo el tope de `$70.000.000 COP`. |
| **5** | **Forma e hitos de pago** | **Sí** | `B3` · Sec. 6 y Sec. 8 | Esquema en `4` hitos vinculados a entregables aprobados: `30 %` (Hito 1 Sem. 1), `30 %` (Hito 2 Sem. 8), `25 %` (Hito 3 Sem. 14) y `15 %` (Hito 4 Sem. 16). |
| **6** | **Plazos de ejecución, cronograma y ruta crítica** | **Sí** | `B3 / B7` · Sec. 6 (`EDT T01..T12`) | `16` semanas (`4` meses) de ejecución más `8` meses de soporte Año 1; ruta crítica calculada y holgura controlada (`T07` absorbe `AJ-01` sin prórroga). |
| **7** | **Entregables verificables por fase** | **Sí** | `B3` · Sec. 3.1, 4 y 6 | Código fuente, esquema SQL ejecutado (`PostgreSQL 18`), `4` estaciones Lenovo `16GB/512GB`, VPS + Bóveda S3 activos, manuales, actas de capacitación (`120` usr) e informe QA. |
| **8** | **Criterios de aceptación técnica y funcional** | **Sí** | `B3` · Sec. 5 y [`P1 A2/A5`](../G3-P1-estrada/02-fichas-tecnicas.md) | Superación de `100 %` pruebas de despacho `<= 2 s` bajo `30` concurrentes, cierre obligatorio `ck_srv_cierre_reps`, inmutabilidad `facturas`/`auditorias` y simulacro `RTO <= 2 h`. |
| **9** | **Garantías de software y hardware** | **Sí** | `B3` · Sec. 10 y `P1 A2` | Garantía de defectos de software por **`12 meses`** sin costo adicional y garantía comercial local **`>= 12 meses`** sobre las `4` estaciones físicas. |
| **10** | **Propiedad intelectual y titularidad del software** | **Sí** | `B3` · Sec. 11 y [`P1 A3/A4`](../G3-P1-estrada/04-dimensionamiento-licencias.md) | Amparada en `Ley 23/1982`, `Decisión Andina 351/1993` y `Ley 1450/2011 (art. 28, obra por encargo)`; otorga licencia exclusiva / cesión patrimonial acordada al `100 %` de pago, libre de componentes `AGPLv3` en `v1.1`, conservando derechos morales y archivo `THIRD-PARTY-LICENSES.txt`. |
| **11** | **Confidencialidad y protección de datos personales** | **Sí** | `B3` · Sec. 11 y `P1 A3` (`Ley 1581`) | Cumplimiento estricto de `Ley 1581/2012`, `Decreto 1074/2015` (incluyendo contrato de transmisión / transferencia internacional `Cap. 25, Arts. 2.2.2.25.5.1–.2` por respaldo/VPS) y `Ley 1273/2009`: datos sensibles cifrados `TLS 1.3`/`AES-256` bajo custodia exclusiva de la IPS (Responsable del Tratamiento). |
| **12** | **Acuerdos de Niveles de Servicio (ANS)** | **Sí** | `B3 / B7` · Sec. 10 y Sec. 3 de este archivo (`B6`) | Disponibilidad `>= 99,5 %`, despacho `<= 2,0 s`, `RPO <= 24 h`, **`RTO <= 2 h (v1.1)`** y respuesta incidente crítico `P1 <= 1 h` con compensaciones definidas. |
| **13** | **Causales de terminación y manejo de cambios** | **Sí** | `B3` · Sec. 11 y `B5/B7` Control de cambios | Terminación por mutuo acuerdo, incumplimiento grave tras subsanación (`15` días hábiles) o fuerza mayor; todo cambio adicional de alcance pasa por acta firmada con impacto valorado. |
| **14** | **Vigencia de la oferta y del contrato** | **Sí** | `B3` · Sec. 12 y Sec. 1 | Oferta válida por **`30 días calendario`** (`2026-12-01` a `2026-12-31`); contrato cubre `12` meses completos (`4` meses proyecto + `8` meses soporte Año 1), renovable Años 2–3 según flujo `B2`. |

---

## 2. Matriz de Cumplimiento de Términos de Referencia (TdR Simulados — `8` Requisitos `>= 6`)

*(Términos de referencia estructurados para licitación/adquisición prehospitalaria de una IPS de `2` sedes bajo `Variante B`)*:

| ID TdR | Requisito Exigido en los Términos de Referencia del Cliente | Estado de Cumplimiento | Evidencia Verificable en la Propuesta y Fichas (`G3-P1` / `G3-P2`) |
| :-: |---|:-:|:---|
| **`TdR-01`** | Plataforma web multi-sede (`>= 2 sedes`) para `>= 120` usuarios nominales y `>= 30` usuarios concurrentes sin adquirir licencias por usuario nominal en el software principal. | **Cumple** | `P1 A2` (`FT-SW-01`), `P1 A4` (licencia institucional exclusiva + `PostgreSQL 18` sin límite de usuarios) y `G2-P2` tabla `sedes`. |
| **`TdR-02`** | Asignación automática `TAB`/`TAM` en `<= 2 segundos` con bloqueo preventivo de unidades con SOAT/REPS/tecnomecánica vencidos y registro de justificación manual. | **Cumple** | `P1 A2` (`FT-SW-01` métrica 1), `G2-P1/A3` (`Strategy` + `Facade`) y `G2-P2/B5` (`ck_srv_mot_manual` y `ck_srv_cierre_reps`). |
| **`TdR-03`** | Cifrado integral en tránsito (`TLS 1.3`) y reposo (`AES-256`), hashing fuerte de contraseñas, control `RBAC` y retención inmutable de auditoría por `>= 5 años` (`Ley 1581/2012` y `Res. 3100/2019`). | **Cumple** | `P1 A3` (`Referentes 1, 5 y 6`), `G2-P2/06` (`P1..P9`, matriz `5 × 16`) y `P1 A2` (`FT-SW-01` métricas 6, 7 y 9). |
| **`TdR-04`** | Provisión de hardware de escritorio Todo-en-Uno para centrales operativas en ambas sedes (`>= 16 GB` RAM, `>= 512 GB` SSD, pantalla `>= 23,8"` FHD, `Linux Ubuntu Desktop 24.04 LTS` sin costo adicional o `Windows 11` OEM de fábrica) sin exigir marcas en especificaciones técnicas. | **Cumple** | `P1 A2` (`FT-HW-02` sin marca obligatoria) y `P2 B1` Cat. 2 (comparativo real con alternativa recomendada Lenovo A105 `$9.371.932` TCO 36m). |
| **`TdR-05`** | Infraestructura cloud Linux contenedorizada con copias de seguridad externas cifradas diarias (`>= 30` retenciones) y `RTO <= 2 horas` *(ajustado en `v1.1` tras validación)*. | **Cumple (`v1.1`)** | `P1 A2` (`FT-HW-01`, `FT-SW-02`), `P2 B5`/`B7` ajuste **`AJ-02`** y Sec. 3 ANS de este documento. |
| **`TdR-06`** | Ausencia total de software con licenciamiento copyleft fuerte (`GPL`/`AGPL`) en el núcleo o módulos expuestos de operación *(exigencia jurídica incorporada en `S1`)*. | **Cumple (`v1.1`)** | `P1 A4` (inventario de 8 dependencias `MIT/Apache-2.0`) y `P2 B5`/`B7` ajuste **`AJ-01`** que sustituye `Grafana (AGPLv3)` por módulo propio `React + Recharts (MIT)`. |
| **`TdR-07`** | Presupuesto llave en mano Año 1 (`IVA 19 %` incluido, con respaldo ante riesgos y TCO proyectado a `36` meses) estrictamente igual o inferior a `$70.000.000 COP`. | **Cumple** | `P2 B2` (`02-presupuesto.xlsx`): `$66.422.355` en `v1.0` y **`$68.575.172 COP` en `v1.1`** (cumplen bajo `$70.000.000`). |
| **`TdR-08`** | Integración directa en línea con operador tecnológico de facturación electrónica DIAN desde la fase inicial. | **No cumple / Excluido de común acuerdo (`v1.0/v1.1`)** | Declarado expresamente en `P1 A6` Exclusión #4 y `B3` Sec. 3.2: el SGA genera factura interna inmutable (`facturas` + `notas_credito_debito`) exportable al ERP contable; la integración directa DIAN queda para Fase 2 para proteger el tope de `$70M` y el plazo de `16` semanas. |

---

## 3. Acuerdos de Niveles de Servicio — ANS (`5` Métricas Medibles `>= 3`, Versión `v1.1`)

Refleja el compromiso operativo final tras incorporar el ajuste **`AJ-02`** (`RTO` optimizado de `4 h` a `<= 2 h`):

| # | Métrica ANS | Valor Objetivo Comprometido | Ventana de Medición | Fuente Oficial de Medición y Auditoría | Compensación / Penalidad por Incumplimiento |
| :-: |---|---|---|---|---|
| **1** | **Disponibilidad Mensual del Servicio (`SLA Variante B`)** | **`>= 99,5 %`** *(máximo `3,6 horas/mes` de caída no programada)* | Mensual continua **`24/7`** *(excluye mantenimientos programados pactados con 48 h de antelación)* | Sondeo externo `Prometheus + Blackbox Exporter` cada `60 s` sobre `/health` y bitácora de Nginx | • `99,0 % – 99,49 %`: crédito del **`5 %`** sobre cuota mensual de soporte (`SOP-01`).<br>• `< 99,0 %`: crédito del **`10 %`** + plan correctivo obligatorio en 48 h. |
| **2** | **Tiempo de Respuesta Algoritmo de Despacho (`RNF-009`) y Consultas (`RNF-008`)** | • Despacho auto: **`<= 2,0 s` (`P95`)**<br>• Consultas flota: **`<= 3,0 s` (`P95`)** | Continua en horas pico (`<= 30` usuarios concurrentes) | Métricas de histograma HTTP/API del módulo de observabilidad `v1.1` y pruebas `k6` mensuales | Si supera el umbral `> 3` días en un mes bajo carga nominal `<= 30` concurrentes, optimización de índices/código en `<= 72 h` sin costo adicional ni cargo al cliente. |
| **3** | **Objetivo de Punto de Recuperación (`RPO`)** | **`<= 24 horas`** *(con mínimo `30` copias diarias rotativas cifradas)* | Diaria (`02:00 a. m. COT`) | Timestamp de carga verificada en bucket `Backblaze B2` (`FT-SW-02`) y correo resumen diario SMTP | Si falla el respaldo diario sin reintento exitoso antes de `6` horas, ejecución manual inmediata verificada + descuento **`5 %`** soporte mensual si ocurre `>= 2` veces/mes. |
| **4** | **Objetivo de Tiempo de Recuperación (`RTO` — Actualizado en `v1.1 AJ-02`)** | **`<= 2 horas`** *(reducido desde `<= 4 h` de `v1.0`)* | Por evento crítico de caída total y en **1 simulacro mensual cronometrado** | Bitácora de ejecución de script `IaC Docker + pg_restore` cronometrada y acta mensual de prueba | Descuento del **`10 %`** sobre la mensualidad de soporte si la restauración real supera las `2 horas` (imputable a fallas del paquete de automatización o scripts del proveedor). |
| **5** | **Tiempo de Primera Respuesta y Solución ante Incidentes Críticos (`P1`)** | • Respuesta inicial: **`<= 30 min`**<br>• Mitigación `P1` (sistema caído / bloqueo despacho): **`<= 2 horas`** | `24/7` durante vigencia de soporte (`Meses 5–12` Año 1 y renovaciones) | Sistema de tickets / canal oficial de incidentes con marca de tiempo (`UTC-5`) | Por cada incidente `P1` cuya primera respuesta supere `30 min` o mitigación exceda `2 h` (salvo caída de proveedor ISP de sede), crédito del **`5 %`** en cuota mensual (acumulable hasta `20 %`). |

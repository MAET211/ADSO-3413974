# G3 · Propuesta técnica · README de entrega (`G3-P2-estrada`)

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | **P2 · Propuesta técnica y validación** |
| Usuario de GitHub del autor | `@MAET211` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | **B** (`120` usuarios totales, `30` concurrentes, `2` sedes, `99,5 %` mensual, tope `$70.000.000 COP`) |
| Caso de estudio (nombre del proyecto de mi fork) | **`SIGMAVITAL (SGA)` — Sistema Gestor de Ambulancias** |
| Fecha de la última actualización | `2026-12-04` *(cierre integral `B1`–`B7`, PDF compilado `B3`, contraste directo tiendas CO en `B1` y acta ratificada en `Issue #2`)* |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Comparativo y Presupuesto (`B1`, `B2`) | [`G3-P1-estrada/02-fichas-tecnicas.md`](../G3-P1-estrada/02-fichas-tecnicas.md), [`06-condiciones-economicas.xlsx`](../G3-P1-estrada/06-condiciones-economicas.xlsx) y [`03-execute/17-week/02-optional-activity/`](../../../../../../03-execute/17-week/02-optional-activity/) | Usé exactamente las especificaciones `FT-HW-01`, `FT-SW-02` y `FT-HW-02` del P1 para comparar proveedores reales (`B1`) y partí peso a peso de los `$44.819.052 COP` base de `A6` para construir `B2` con contingencia, margen, IVA y trazabilidad al diagrama. |
| Propuesta y Diagrama de Despliegue (`B3`) | [`G2-P1-estrada/06-vista-despliegue.drawio`](../../../06-architecture/04-evidence-learning/G2-P1-estrada/06-vista-despliegue.drawio), [`05-vista-componentes.md`](../../../06-architecture/04-evidence-learning/G2-P1-estrada/05-vista-componentes.md) y [`G2-P2-estrada/05-script-creacion-sga.sql`](../../../06-architecture/04-evidence-learning/G2-P2-estrada/05-script-creacion-sga.sql) | Reutilicé y **ajusté explícitamente** la vista de despliegue de `G2-P1` en [`03-arquitectura-despliegue-sga.drawio`](./03-arquitectura-despliegue-sga.drawio) y `.svg`, corrigiendo concurrencia `<20` $\rightarrow$ `30`, disponibilidad `97 %` $\rightarrow$ `99,5 %`, agregando `2` sedes y especificando puertos/protocolos. |
| Presentación (`B4`) | [`03-execute/14-week/02-optional-activity/SGA_Presentacion.pptx`](../../../../../../03-execute/14-week/02-optional-activity/SGA_Presentacion.pptx) | Evolucioné la narrativa técnica previa hacia un guion ejecutivo de negociación (`10` diapositivas / `10 min`) orientado a beneficios del cliente, cifras TCO, MAPAN y `4` objeciones anticipadas. |
| Riesgos y EDT (`B3`, `B6`, `B7`) | [`G1-P1-estrada/02-plan-actividades-analisis.md`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-estrada/02-plan-actividades-analisis.md) y [`G2-P2-estrada/06-politicas-seguridad-datos.md`](../../../06-architecture/04-evidence-learning/G2-P2-estrada/06-politicas-seguridad-datos.md) | Estructuré una EDT nueva de `12` tareas con ruta crítica CPM calculada (`16` semanas) y una matriz nueva de `6` riesgos con valor esperado (`Anexo B`) conectada por fórmula a la contingencia en `B2`. |

Punto de partida adicional (cuando no existía tabla previa en el fork): precios comerciales públicos consultados el `2026-12-01` en Hostinger, AWS Lightsail/S3, DigitalOcean, Backblaze B2 y MercadoLibre Colombia (contrastados con URLs de producto el `2026-12-04` en TECSI CO, Tecnoplaza CO y Tienda HP CO para Todo-en-Uno `16GB/512GB`), más plantillas de contrato/TdR/ANS construidas desde cero bajo `Rubricas_G3.md`.

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| **B1** Comparativo de proveedores | Creé [`01-comparativo-proveedores.xlsx`](./01-comparativo-proveedores.xlsx) + informe `.md` con `2` categorías (`Nube/Bóveda` y `4` estaciones `2` sedes), `3` alternativas reales cada una verificadas en tiendas directas (`TECSI CO`, `Tecnoplaza CO`, `Tienda HP CO`) y base ML CO, `5` criterios (`=100 %`) y TCO 36m con fórmulas y normalización SO (`Ubuntu Desktop 24.04 LTS $0` / OEM). | Demuestra ahorro de `$11.768.640` en nube (`Hostinger KVM 4 + B2` vs AWS) y `$843.364` en estaciones (`Lenovo A105` vs HP 24-cr) cumpliendo C1. |
| **B2** Presupuesto | Creé [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) (`3` hojas enlazadas) con `6` categorías, software/hardware separados, directo/indirecto, único/recurrente, trazabilidad a nodos/exclusiones, contingencia = suma exacta `R1..R5` (`$4.300.000`), margen `12 %` sobre el precio, IVA `19 %` final (`$66.422.355` en `v1.0` / `$68.575.172` en `v1.1` bajo tope `$70M`) y flujo `36m`. | Cumple C2 y Anexo D manteniendo 100 % paridad con `P1 A6` (`$44.819.052` base). |
| **B3** Propuesta técnica + Diagrama | Redacté propuesta `v1.0` de `12` secciones, compilé [`03-propuesta-tecnica.pdf`](./03-propuesta-tecnica.pdf) (`6` páginas verificadas, dentro de `6–12`) y generé diagrama ajustado `.drawio`/`.svg` con `0` solapamientos y parámetros Variante B corregidos (`Prometheus + Grafana v1.0`, `RTO <= 4 h ANS v1.0`). | Cumple C3 y corrige el parámetro `<20 usr / 97 %` que traía el diagrama `G2-P1/A6`. |
| **B4** Presentación | Construí guion de `10` minutos / `10` diapositivas con Objetivo, Posición Ideal, Mínima, MAPAN y `4` objeciones anticipadas. | Prepara la defensa ante contraparte real (`C4`). |
| **B5** Acta de validación | Cerré el acta con `4` sugerencias clasificadas (`S1`..`S4`, incluyendo rechazo técnico de `S4`), tabla de ajustes `AJ-01`/`AJ-02`, sesión Google Meet real (`2026-12-03 · 00:00–01:15 COT`, sala `tev-tvev-kej`) y ratificación escrita de `@covaleda402` en [`Issue #2`](https://github.com/MAET211/ADSO-3413974/issues/2) (`2026-12-04 00:22:11 COT`). | Cumple verificación externa real distinta de `@MAET211` sin fabricar firmas ni fechas futuras (`C5`). |
| **B6** Contrato, TdR y ANS | Construí lista de verificación contractual (`14` elementos con `Ley 1450/2011 art. 28` y `Decreto 1074/2015 Cap. 25` transmisión internacional), matriz TdR (`8` requisitos, `TdR-04` con `Ubuntu 24.04 LTS / OEM`) y ANS `v1.1` (`5` métricas con ventana, medición y compensación, `RTO <= 2 h`). | Cubre integralmente criterios de contratación TI y niveles de servicio (`C7`). |
| **B7** Propuesta v1.1 | Consolidé control de cambios `CC-01..CC-05` con fecha `2026-12-04`, ratificado tras [`Issue #2`](https://github.com/MAET211/ADSO-3413974/issues/2), integrando `AJ-01` (reemplazo `Grafana AGPLv3` absorbiendo holgura de `T07`) y `AJ-02` (`RTO <= 2 h`). | Cierra trazabilidad `B5 -> B2 -> B6 ANS -> B7` (`C6`). |

## 4. Enlaces a los entregables

### Solo Producto 2

- [x] B1. Análisis comparativo de proveedores (2 categorías, 3 alternativas cada una): [`01-comparativo-proveedores.xlsx`](./01-comparativo-proveedores.xlsx) y [`01-comparativo-proveedores.md`](./01-comparativo-proveedores.md)
- [x] B2. Presupuesto de software y hardware (hoja de cálculo con fórmulas, columna de trazabilidad a los nodos del diagrama y fila de margen): [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) y [`02-presupuesto.md`](./02-presupuesto.md)
- [x] B3. Propuesta técnica (12 secciones, `6` páginas dentro del rango `6–12`, diagrama de arquitectura o despliegue) versión 1.0: [`03-propuesta-tecnica.md`](./03-propuesta-tecnica.md), [`03-propuesta-tecnica.pdf`](./03-propuesta-tecnica.pdf), [`03-arquitectura-despliegue-sga.drawio`](./03-arquitectura-despliegue-sga.drawio) y [`03-arquitectura-despliegue-sga.svg`](./03-arquitectura-despliegue-sga.svg)
- [x] B4. Presentación a la contraparte: [`04-presentacion-contraparte.md`](./04-presentacion-contraparte.md)
- [x] B5. Acta de validación (sugerencias clasificadas y ajustes): [`05-acta-validacion.md`](./05-acta-validacion.md) *(validada con `@covaleda402` en sesión `2026-12-03` + [`Issue #2`](https://github.com/MAET211/ADSO-3413974/issues/2) `2026-12-04 00:22:11 COT`)*
- [x] B6. Lista de verificación para contrato, matriz de cumplimiento de términos de referencia y ANS: [`06-contrato-tdr-ans.md`](./06-contrato-tdr-ans.md)
- [x] B7. Propuesta ajustada versión 1.1 con control de cambios: [`07-propuesta-ajustada-v1.1.md`](./07-propuesta-ajustada-v1.1.md) *(ratificada y sincronizada con `B2`, `B5` e `Issue #2`)*

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

Los mínimos y las rúbricas están en `Rubricas_G3.md` (carpeta `03-support-material` de esta actividad).

| Mínimo | Mi conteo |
|---|---|
| [P2] Alternativas por categoría / criterios que suman 100 % | `3` alternativas en cada una de las `2` categorías / **sí** (`100 %`) |
| [P2] Riesgos en la matriz (6 o más) / tareas de la EDT (10 o más, con duración y predecesoras) | `6` riesgos (`R1..R6`) / `12` tareas EDT (`T01..T12`, ruta crítica `16` sem) |
| [P2] Sugerencias clasificadas (4 o más) / ajustes de parámetros (2 o más) | `4` sugerencias (`S1..S4`) / `2` ajustes cuantificados (`AJ-01`, `AJ-02`) cerrados y aprobados en `B5` e `Issue #2` |
| [P2] Fecha del acta de validación (anterior a la entrega) | Sesión sincrónica `2026-12-03` (`00:00–01:15 COT`) y confirmación escrita `2026-12-04 00:22:11 COT` ([`Issue #2`](https://github.com/MAET211/ADSO-3413974/issues/2)) |
| Mis hojas de cálculo usan fórmulas | **sí** (`0` errores verificados en `01-comparativo-proveedores.xlsx` y `02-presupuesto.xlsx`) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-02` | Publicación inicial de comparativo `B1`, propuesta `B3` con diagrama `.drawio`/`.svg` y guion de presentación `B4`. | `480fb97` |
| `2026-12-03` | Publicación de presupuesto multi-hoja `B2`, matriz/ANS `B6` y ejecución de presentación sincrónica Google Meet (`tev-tvev-kej`). | `a498e18` |
| `2026-12-04` | Ratificación de contraparte `@covaleda402` en [`Issue #2`](https://github.com/MAET211/ADSO-3413974/issues/2), compilación `03-propuesta-tecnica.pdf` (`6` págs.), contraste directo `B1` (`TECSI`/`Tecnoplaza`/`Tienda HP CO`), corrección diagrama `.drawio`/`.svg` y cierre `B5`, `B6`, `B7`. | *(Commit #3 de cierre `2026-12-04`)* |

Regla: commits en al menos 2 días distintos entre la publicación de la guía (sábado 21 de noviembre de 2026) y la entrega, con un mínimo de 3 commits por producto.

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| Hostinger VPS (`https://www.hostinger.com/vps-hosting`) | `2026-12-01` | Tarifas intro (`$12,99/m`) y renovación (`$28,99/m`) de KVM 4 (`B1`, `B2`). |
| AWS Lightsail (`https://aws.amazon.com/lightsail/pricing/`) y AWS S3 (`https://aws.amazon.com/s3/pricing/`) | `2026-12-01` | Cotización oficial de la mejor alternativa descartada en Categoría 1 (`B1`). |
| DigitalOcean Droplets (`https://www.digitalocean.com/pricing/droplets`) | `2026-12-01` | Tercera alternativa de cómputo cloud 16 GB RAM (`B1`). |
| Backblaze B2 (`https://www.backblaze.com/cloud-storage/pricing`) y Resend SMTP (`https://resend.com/pricing`) | `2026-12-01` | Precios reales de bóveda cifrada S3 (`$6,95/TB/m`) y relay SMTP (`<= 3.000/m` free) (`B1`, `B2`). |
| Tiendas directas y base Colombia (`TECSI CO`, `Tecnoplaza CO`, `Tienda HP CO` y línea base ML CO) — URLs exactas en [`01-comparativo-proveedores.md`](./01-comparativo-proveedores.md) y [`01-comparativo-proveedores.xlsx`](./01-comparativo-proveedores.xlsx) | `2026-12-01` / `2026-12-04` | Referencias y PVP verificados en Colombia de Lenovo AIO A105 (`$2.449.000` base / `$2.480.000` TECSI / `$2.299.000` FreeDOS Tecnoplaza), HP AIO 24 (`$2.699.900` base / `$2.733.256` HP CO) y HP ProOne 240 G10 (`$3.099.900` base / `$2.799.900–$3.499.900` HP CO) + normalización `Ubuntu 24.04 LTS` (`B1`, `B2`). |
| Validación externa en GitHub Issue [`MAET211/ADSO-3413974#2`](https://github.com/MAET211/ADSO-3413974/issues/2) (`@covaleda402`) | `2026-12-04` | Evidencia pública escrita de validación de contraparte real distinta de `@MAET211` sobre `v1.1` (`$68.575.172 COP` IVA incl., `AJ-01`, `AJ-02`, `S1–S4`) (`B5`, `B7`). |
| Normativa vigente citada en [`../G3-P1-estrada/03-referente-tecnico.md`](../G3-P1-estrada/03-referente-tecnico.md) (`Ley 1581/2012`, `Decreto 1074/2015`, `Ley 23/1982`, `Decisión Andina 351/1993`, `ISO/IEC 25010:2023`, `Resolución 3100/2019`, `Ley 1273/2009`) | `2026-12-01` | Sustento de cláusulas contractuales, privacidad y propiedad intelectual (`B3`, `B6`, `B7`). |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| **Antigravity AI Assistant** | Redacción estructurada de documentos `B1`–`B7`, generación de diagrama Draw.io/SVG y construcción de libros Excel vía COM. | Artefactos `B1`–`B7` y `README.md`. | Verifiqué en Microsoft Excel `0` errores de fórmula en `01-comparativo-proveedores.xlsx` y `02-presupuesto.xlsx`, recalculé ruta crítica CPM de las `12` tareas EDT en Node.js (`16` semanas), comprobé paridad total `$44.819.052` con `G3-P1/A6` y verifiqué `0` solapamientos geométricos en el diagrama SVG. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso `SIGMAVITAL (SGA)` proviene del trabajo formativo previo del año (`Equipo SGA` en `03-execute/`); los cálculos, comparativos, propuesta, presupuestos y diagrama ajustado de `G3-P2-estrada` son de autoría individual de `@MAET211`.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@MAET211` · Fecha: `2026-12-04`

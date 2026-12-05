# G3 · Propuesta técnica · README de entrega (`G3-P1-estrada`)

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | **P1 · Especificaciones técnicas** |
| Usuario de GitHub del autor | `@MAET211` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | **B** (`120` usuarios totales, `30` concurrentes, `2` sedes, `99,5 %` mensual, tope `$70.000.000 COP`) |
| Caso de estudio (nombre del proyecto de mi fork) | **`SIGMAVITAL (SGA)` — Sistema Gestor de Ambulancias** |
| Fecha de la última actualización | `2026-12-04` |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Formato y fichas técnicas (`A1`, `A2`) | [`03-execute/14-week/02-optional-activity/Normativa_Proyecto_SGA_Completa.docx`](../../../../../../03-execute/14-week/02-optional-activity/Normativa_Proyecto_SGA_Completa.docx), [`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-estrada/01-ficha-interpretacion-plataforma.md`](../../../06-architecture/04-evidence-learning/G2-P1-estrada/01-ficha-interpretacion-plataforma.md) y [`06-vista-despliegue.md`](../../../06-architecture/04-evidence-learning/G2-P1-estrada/06-vista-despliegue.md) | Tomé el stack real (`Node.js 20 + TypeScript 5 + PostgreSQL 18 + Nginx + Docker`), los nodos de despliegue y los `65 RF`/`29 RNF` de G1/G2, traduciéndolos a un formato propio de 15 campos (`A1`) y 4 fichas técnicas neutrales sin marcas con métricas verificables derivadas de la **Variante B** (`A2`). |
| Referente técnico (`A3`) | [`03-execute/14-week/02-optional-activity/Normativa_Proyecto_SGA_Completa.docx`](../../../../../../03-execute/14-week/02-optional-activity/Normativa_Proyecto_SGA_Completa.docx) y [`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P2-estrada/06-politicas-seguridad-datos.md`](../../../06-architecture/04-evidence-learning/G2-P2-estrada/06-politicas-seguridad-datos.md) | Separé las reglas internas del proyecto (`RN-001`..`RN-018` y normativa del MVP) frente a los `6` referentes legales/estándares oficiales (`Ley 1581/2012 + Decreto 1074/2015`, `Ley 23/1982`, `Decisión Andina 351/1993`, `ISO/IEC 25010:2023`, `Resolución 3100/2019 + Res. 544/2023` y `Ley 1273/2009`), todos consultados con URL oficial vigente al `2026-12-01`. |
| Licencias e inventario (`A4`) | [`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-estrada/05-vista-componentes.md`](../../../06-architecture/04-evidence-learning/G2-P1-estrada/05-vista-componentes.md) y referencia de estructura [`03-execute/12-week/01-session/design-software/web/package.json`](../../../../../../03-execute/12-week/01-session/design-software/web/package.json) | Inventarié `8` componentes y `8` dependencias reales del código `SIGMAVITAL (SGA)` (`express`, `socket.io`, `pg`, `jsonwebtoken`, `bcrypt`, `typescript`, `react`, `grafana AGPLv3`), calculando cantidades desde Variante B y declarando licencia propia y costo de reemplazo de Grafana. |
| Condiciones técnicas (`A5`) | [`02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-estrada/08-informe-analisis.md`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-estrada/08-informe-analisis.md) y [`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-estrada/06-vista-despliegue.md`](../../../06-architecture/04-evidence-learning/G2-P1-estrada/06-vista-despliegue.md) | Actualicé y concilié explícitamente la concurrencia preliminar (`>= 20` / errata `<20` en SVG G2-P1) hacia **`30` concurrentes** y la disponibilidad (`>= 97 %`) hacia **`99,5 %` mensual**, fundamentando almacenamiento a 3 años (`~34,5 GB`), ancho de banda, `RPO <= 24 h` y `RTO <= 4 h`. |
| Condiciones económicas (`A6`) | [`02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-estrada/04-matriz-requisito-caso-uso.md`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-estrada/04-matriz-requisito-caso-uso.md) (`15` módulos / `65` RF) y [`03-execute/17-week/02-optional-activity/`](../../../../../../03-execute/17-week/02-optional-activity/) | Construí la estimación ascendente (*Bottom-Up*) de `10` ítems de esfuerzo (`780 h`) y proyección completa a `12` y `36` meses en libro Excel con fórmulas vivas (`06-condiciones-economicas.xlsx`). |

Punto de partida adicional (cuando no existía tabla previa en el fork): normas oficiales consultadas en Función Pública, SUIN-Juriscol, WIPO Lex, MinSalud e ISO el `2026-12-01`; precios comerciales públicos de VPS/Almacenamiento y estaciones Todo-en-Uno en Colombia al `2026-12-01`; SMLMV Colombia 2026 (`$1.750.905 COP`).

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| **A1** Formato de ficha técnica | Diseñé formato propio de `15` campos basado en `ISO/IEC/IEEE 29148` e `ISO/IEC 25010:2023`. | Exige `>= 12` campos estructurados incluyendo valor, unidad y método de verificación (`Rubricas_G3.md` C1). |
| **A2** Fichas técnicas (`4` fichas) | Redacté `FT-SW-01` (`SIGMAVITAL SGA`), `FT-SW-02` (Bóveda + SMTP), `FT-HW-01` (VPS) y `FT-HW-02` (`4` estaciones `2 sedes`), con `7` a `9` métricas medibles, compatibilidad Linux Ubuntu/Windows OEM sin marcas obligatorias y conteo exacto de `11` casos de uso (`CU-01..CU-11`) / serie `RNF-001..029` (`24` trazados en `.md`). | Reemplaza descripciones genéricas del año por requisitos verificables de **Variante B** (`30` concurrentes, `120` usuarios, `2` sedes, `99,5 %`). |
| **A3** Referente técnico legal | Construí tabla de `6` referentes legales/técnicos verificados (`2026-12-01` / re-verificados `2026-12-04`) separada de la normativa interna SGA, con transmisión internacional (`Decreto 1074/2015`), obra por encargo (`Ley 1450/2011 art. 28`), `ISO 27001:2022` (`82875`) y enlaces oficiales corregidos para `Decisión 351` (`WIPO Lex 9445/223494`) y `Ley 1273/2009` (`i=34492`). | Cumple C3 (`100` puntos): separa regla interna de ley vigente con URL oficial real verificada (`HTTP 200`). |
| **A4** Licencias e inventario | Dimensioné `8` componentes por fórmula desde Variante B (precisando `Ubuntu Desktop 24.04 LTS $0` o Windows OEM de fábrica en `HW-02` si viene en FreeDOS), inventarié `8` dependencias reales del código (detectando `AGPLv3` en Grafana con costo de reemplazo `$1.152.000`) y definí licencia propietaria a la medida. | Evita riesgos legales de copyleft o licencias OEM y adapta el inventario de ejemplo al stack real Node.js/TS/PostgreSQL 18 (`C4`). |
| **A5** Condiciones técnicas | Derivé `8` parámetros técnicos medibles con fórmulas y concilié el salto desde `>= 20 usr / 97 %` hacia `30 concurrentes / 99,5 %` de la Variante B. | Elimina inconsistencias heredadas de `G2-P1/06-vista-despliegue.svg` y sustenta la capacidad a `36` meses (`C5`). |
| **A6** Condiciones económicas | Generé [`06-condiciones-economicas.xlsx`](./06-condiciones-economicas.xlsx) (`3` hojas enlazadas con fórmulas vivas verificadas en Excel) y su documento soporte a `12` meses (`$44.819.052` base sin IVA) y `36` meses (`$64.101.292` base sin IVA). | Cumple cálculos a `12` y `36` meses, rango `-10 % / +15 %`, TRM `$4.000`, IVA `19 %` final y verificación de cumplimiento bajo el tope `$70.000.000` (`C6`). |

## 4. Enlaces a los entregables

### Solo Producto 1

- [x] A1. Formato de ficha técnica: [`01-formato-ficha-tecnica.md`](./01-formato-ficha-tecnica.md)
- [x] A2. Fichas técnicas diligenciadas (4 o más): [`02-fichas-tecnicas.md`](./02-fichas-tecnicas.md)
- [x] A3. Referente técnico (4 referentes obligatorios con fecha y enlace de verificación; un quinto opcional): [`03-referente-tecnico.md`](./03-referente-tecnico.md) *(incluye 6 referentes legales/técnicos verificados + separación de normativa interna)*
- [x] A4. Dimensionamiento de licencias e inventario de dependencias: [`04-dimensionamiento-licencias.md`](./04-dimensionamiento-licencias.md)
- [x] A5. Estimación de condiciones técnicas (5 o más parámetros): [`05-condiciones-tecnicas.md`](./05-condiciones-tecnicas.md)
- [x] A6. Estimación preliminar de condiciones económicas (hoja de cálculo con fórmulas): [`06-condiciones-economicas.xlsx`](./06-condiciones-economicas.xlsx) y [`06-condiciones-economicas.md`](./06-condiciones-economicas.md)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

Los mínimos y las rúbricas están en `Rubricas_G3.md` (carpeta `03-support-material` de esta actividad).

| Mínimo | Mi conteo |
|---|---|
| [P1] Fichas diligenciadas / características medibles por ficha | `4` fichas (`FT-SW-01`, `FT-SW-02`, `FT-HW-01`, `FT-HW-02`) / `7 a 9` características medibles por ficha |
| [P1] Referentes técnicos (4 o más) / incluyen Ley 1581 de 2012, Ley 23 de 1982, Decisión Andina 351 y un estándar | `6` referentes / **sí** |
| [P1] Componentes de licencias / dependencias inventariadas | `8` componentes / `8` dependencias directas |
| Mis hojas de cálculo usan fórmulas | **sí** (`0` errores verificados en Excel) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-01` | Auditoría integral de `G1` y `G2`, definición de **Variante B**, consulta oficial de fuentes/precios y elaboración local de `A1` a `A6` + Excel verificado en `G3-P1-estrada`. | *(Preparación local Día 0)* |
| `2026-12-02` | Entrega de formato `A1`, `4` fichas técnicas neutras `A2` y referente normativo `A3`. | `fc44a84` |
| `2026-12-03` | Entrega de licenciamiento e inventario `A4`, condiciones técnicas `A5` y estimación económica `A6` (`.md` + `.xlsx`). | `2f77182` |
| `2026-12-04` | Saneamiento tras auditoría E2E: enlaces reales `Decisión 351` (`9445`/`223494`), `Ley 1273` (`34492`), `Ley 1450/2011` (`43101`), `ISO 27001:2022` (`82875`), transmisión internacional (`D. 1074`), ajuste `11` casos de uso en `A2`, precisión SO `Ubuntu 24.04 LTS / OEM` en `A4` y cierre de `README.md`. | *(Commit #3 de cierre `2026-12-04`)* |

Regla: commits en al menos 2 días distintos entre la publicación de la guía (sábado 21 de noviembre de 2026) y la entrega, con un mínimo de 3 commits por producto.

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| Función Pública — Ley 1581 de 2012 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981`) | `2026-12-01` | Validar requisitos vigentes de protección de datos personales sensibles en salud (`A3`). |
| Función Pública / SUIN-Juriscol — Decreto 1074 de 2015 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=76608` · `https://www.suin-juriscol.gov.co/viewDocument.asp?ruta=Decretos/30019935`) | `2026-12-01` *(verif. `2026-12-04`)* | Validar reglamentación vigente de Ley 1581 y contrato de transmisión internacional Cap. 25 (`A3`). |
| Función Pública — Ley 23 de 1982 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431`) y Ley 1450 de 2011 art. 28 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=43101`) | `2026-12-01` *(re-verif. `2026-12-04`)* | Sustentar derechos morales y titularidad patrimonial en obra por encargo (`A3`, `A4`). |
| WIPO Lex / DNDA Colombia — Decisión Andina 351 de 1993 (`https://www.wipo.int/wipolex/es/legislation/details/9445` · `https://www.wipo.int/wipolex/es/text/223494` · `https://www.derechodeautor.gov.co/`) | `2026-12-04` | Verificar Arts. 23–27 sobre programas de ordenador como obras literarias y registro declarativo DNDA (`A3`, `A4`). |
| ISO — `ISO/IEC 25010:2023` (`https://www.iso.org/standard/78176.html`) e `ISO/IEC 27001:2022` (`https://www.iso.org/standard/82875.html`) | `2026-12-01` *(re-verif. `2026-12-04`)* | Sustentar modelo de calidad de producto software y controles vigentes de seguridad (`A1`, `A3`). |
| MinSalud — Resolución 3100 de 2019 y Res. 544 de 2023 (`https://www.minsalud.gov.co/Normatividad_Nuevo/Resoluci%C3%B3n%20No.%203100%20de%202019.pdf` · `https://www.minsalud.gov.co/Normatividad_Nuevo/Resoluci%C3%B3n%20No.%20544%20de%202023.pdf`) | `2026-12-01` | Validar condiciones REPS vigentes para transporte asistencial `TAB` y `TAM` (`A2`, `A3`). |
| Función Pública — Ley 1273 de 2009 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=34492`) | `2026-12-04` | Referenciar tipos penales informáticos vinculados al control de acceso y bitácora (`A3`). |
| npmjs / PostgreSQL / Grafana GitHub (`express`, `socket.io`, `pg`, `jsonwebtoken`, `bcrypt`, `typescript`, `react`, `postgresql.org/about/licence/`, `github.com/grafana/grafana/blob/main/LICENSE`) | `2026-12-01` | Verificar licencias SPDX reales, compatibilidad y alerta `AGPLv3` (`A4`). |
| Hostinger VPS (`https://www.hostinger.com/vps-hosting`), Backblaze B2 (`https://www.backblaze.com/cloud-storage/pricing`), AIO Lenovo A105 Colombia (`https://www.tecsidecolombia.com/todo-en-uno/379-computador-todo-en-uno-lenovo-a105-24-amd-ryzen-5-40-16-gb-lpddr5-512-gb-ssd-23-8-full-hd-0199276578167.html` · `https://tecnoplaza.com.co/products/todo-en-uno-lenovo-a105-ryzen-5-40-16gb-512gb-23-8-fhd-gris`) y SMLMV Colombia 2026 (`$1.750.905 COP`) | `2026-12-01` *(verif. `2026-12-04`)* | Precios reales de referencia para servidor VPS KVM 4, almacenamiento S3 `1 TB`, estaciones All-in-One y tarifas base (`A2`, `A4`, `A6`). |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| **Antigravity AI Assistant** | Estructuración de tablas Markdown, diseño del libro Excel mediante automatización COM y verificación cruzada de coherencia frente a `G1`, `G2` y `Rubricas_G3.md`. | Artefactos `A1`–`A6` y `README.md`. | Verifiqué personalmente las URLs oficiales y fechas de consulta, ejecuté reconstrucción completa de fórmulas en Microsoft Excel confirmando `0` errores (`#NAME?`/`#REF!`), comprobé manualmente cada cifra de Variante B (`120`/`30`/`2`/`99,5 %`/`$70M`) y la neutralidad tecnológica sin marcas obligatorias. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso `SIGMAVITAL (SGA)` proviene del trabajo formativo previo del año (`Equipo SGA` en `03-execute/`), pero toda la adaptación a Variante B, dimensionamiento, referentes legales y hoja económica de esta entrega `G3-P1-estrada` es de autoría individual de `@MAET211`.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@MAET211` · Fecha: `2026-12-04`

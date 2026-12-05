# Propuesta Técnica y Económica v1.0 · `SIGMAVITAL (SGA)`
**Proyecto:** Sistema Gestor de Ambulancias (`SIGMAVITAL - SGA`: Sistema de Gestión Integral de Movilidad Asistencial, Vigilancia y Traslado)  
**Escenario Asignado:** **Variante B** (`120` usuarios totales, `30` concurrentes pico, `2` sedes: `Base Norte / Sede Central` y `Base Sur`, disponibilidad `>= 99,5 %` mensual, tope año 1 `$70.000.000 COP`)  
**Elaborado por:** `@MAET211` (Carpeta: `G3-P2-estrada`, Ficha `3413974`) · **Fecha:** `2026-12-01` · **Versión:** `1.0` · **PDF compilado (6 págs., rango 6–12):** [`03-propuesta-tecnica.pdf`](./03-propuesta-tecnica.pdf)

---

## 1. Resumen Ejecutivo

La presente propuesta técnica y comercial estructura la construcción, despliegue en la nube, dotación de puestos operativos de central y puesta en marcha del sistema **`SIGMAVITAL (SGA)`** versión `1.0` para la operación prehospitalaria de emergencias médicas en **`2` sedes operativas** (`Base Norte / Sede Central` y `Base Sur`), dimensionado bajo la **Variante B** (`120` cuentas nominales RBAC y `30` usuarios concurrentes en hora pico) con acuerdo de disponibilidad continua **`24/7 >= 99,5 %` mensual**.

El proyecto integra el análisis de **`65` Requisitos Funcionales (`RF-001`..`RF-065`)**, **`29` Requisitos No Funcionales (`ISO/IEC 25010:2023`)**, **`18` Reglas de Negocio (`RN-001`..`RN-018`)** y un modelo relacional verificado de **`16` tablas en Tercera Forma Normal (`22` llaves foráneas)** en `PostgreSQL 18.x`. Se ejecuta en un plazo total de **`16` semanas (`4` meses)** más **`8` meses** de soporte SLA incluido dentro del primer año, por un valor total llave en mano de **`$66.422.355 COP` IVA del 19 % incluido** (precio neto antes de IVA `$55.817.105 COP`), respetando el tope presupuestal de **`$70.000.000 COP`** con un margen de holgura de `$3.577.645 COP`.

---

## 2. Entendimiento de la Necesidad

Conforme al diagnóstico consolidado durante el levantamiento inicial en [`Instrumentos_SGA_Completos`](../../../../../../03-execute/08-week/02-optional-activity/Complete-SGA-Instruments/Instrumentos_SGA_Completos%20%281%29%20%281%29.docx) y [`G1-P2/08-informe-analisis.md`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-estrada/08-informe-analisis.md), la operación prehospitalaria actual basada en radio, teléfono y hojas de cálculo fragmentadas genera cuatro problemáticas críticas:
1. **Demoras en despacho y riesgo clínico:** Ausencia de visibilidad en tiempo real del estado real de unidades de Transporte Asistencial Básico (`TAB`) y Medicalizado (`TAM`) entre las `2` sedes, provocando errores de complejidad clínica y latencias superiores a varios minutos frente al umbral vital de **`<= 2 segundos` (`RNF-009`)**.
2. **Incumplimiento preventivo REPS / Resolución 3100 de 2019:** Despacho ocasional de móviles con SOAT, revisión técnico-mecánica o habilitación REPS vencidos (`RN-003`), o tripulaciones con certificaciones caducadas y turnos continuos excedidos (`RN-004`).
3. **Vacíos de cierre clínico, facturación y trazabilidad:** Cierres de atención incompletos sin registro obligatorio de destino hospitalario y responsable (`RN-005`), alteraciones posteriores de facturación sin notas contables formales (`RN-014`) y carencia de bitácora inmutable de auditoría a 5 años (`RN-010`).
4. **Riesgo legal sobre datos sensibles de salud (`Ley 1581 de 2012`):** Exposición potencial de historias clínicas e identidad de pacientes al no existir cifrado fuerte en tránsito/reposo ni control por mínimo privilegio (`RBAC`).

`SIGMAVITAL (SGA)` resuelve íntegramente estos dolores mediante una plataforma centralizada multi-sede con motor de asignación automática en `<= 2 s`, tablero WebSockets en vivo, bloqueo preventivo REPS a nivel de base de datos (`CHECK`/`RESTRICT`), facturación inmutable y cumplimiento normativo verificable.

---

## 3. Alcance del Proyecto (Inclusiones, Exclusiones y Supuestos)

### 3.1 Inclusiones del Alcance (`v1.0`)
* Construcción e integración completa de los **15 módulos oficiales (`RF-001` a `RF-065`)**: Autenticación JWT + bloqueo 5 fallos (`RN-009`), Ambulancias `TAB`/`TAM` y dotación, Personal médico/conductores, Pacientes bajo Ley 1581, Emergencias (triage + motor automático `<= 2 s` + asignación manual auditada `RN-007` + cierre formal `RN-005`), Monitoreo tiempo real `Socket.IO`, Financiero inmutable (`facturas` + `notas_credito_debito` + mora automática), Control físico de visitantes en `2` sedes, Propietarios/Unidades, Proveedores/Contratos (`RN-012`), Repositorio Documental con hash (`RN-013`), PQRS pública sin inicio de sesión (`RN-011`), Auditoría inmutable 5 años `JSONB`, Novedades operativas (`RN-016`) y Reportes PDF/Excel.
* Adquisición, configuración y entrega de **`4` estaciones físicas Todo-en-Uno (`FT-HW-02`, `16 GB` RAM / `512 GB` SSD / pantalla `23,8"` FHD)** con licenciamiento Endpoint EDR (`2` puestos por sede en `Base Norte` y `Base Sur`).
* Aprovisionamiento durante **12 meses** del servidor VPS productivo (`FT-HW-01`: `4 vCPU, 16 GB RAM, 200 GB NVMe`), dominio institucional `.com.co`, relay SMTP transaccional (`<= 3.000 correos/mes`) y bóveda externa cifrada de `1 TB` (`FT-SW-02`) con retención mínima de `30` copias diarias.
* Capacitación por roles para los `120` usuarios en `2` sedes (`24 horas`), pruebas QA E2E/carga (`30` concurrentes) y **`8` meses** de soporte post-despliegue incluidos dentro del Año 1 (`99,5 %` SLA).

### 3.2 Exclusiones Explícitas
1. Tabletas o teléfonos móviles instalados dentro de ambulancias (`TAB`/`TAM`): se utilizan equipos existentes en campo propiedad de la IPS compatibles con navegador HTML5 (`Chrome`/`Edge` sobre `HTTPS`).
2. Enlaces de Internet dedicado en `Base Norte` y `Base Sur`, cableado estructurado interno y UPS físicas de las sedes.
3. Equipos biomédicos asistenciales y adecuación vehicular de ambulancias.
4. Integración directa de timbrado XML ante proveedor tecnológico de facturación electrónica DIAN (el módulo liquida factura interna inmutable lista para exportación contable).

### 3.3 Supuestos de Trabajo (`Variante B` y `Anexo D`)
* **Escenario operativo:** `120` cuentas nominales (`60` por sede promedio), `30` usuarios concurrentes pico (`25 %`), `2` sedes y SLA `>= 99,5 %` mensual (`<= 3,6 horas/mes` de caída). Se actualiza oficialmente la especificación preliminar de G1/G2 (`>= 20` concurrentes / `97 %` disponibilidad) hacia los valores superiores de la Variante B.
* **Parámetros económicos:** Precios sin IVA por ítem, **TRM `$4.000 COP/USD`**, hardware nacional desagregado (`PVP / 1,19`) y aplicación única del **IVA `19 %`** al final sobre el precio de venta neto con contingencia.

---

## 4. Solución Técnica y Arquitectura del Sistema (`G2-P1` Ajustada a Variante B)

El sistema adopta una **Arquitectura en 4 Capas Estrictas (Monolito Modular Desacoplado)** combinada con los patrones GoF **`Strategy`** (`IEstrategiaAsignacion` para despacho automático en `<= 2 s` vs. manual justificado `RN-007`) y **`Facade`** (`FachadaEmergenciaSGA` para orquestar atómicamente creación/despacho y el cierre paralelo `CU-05` + `CU-11` + `CU-06`). Ninguna vista de interfaz accede directamente a la base de datos.

### Diagrama de Arquitectura de Despliegue y Componentes Ajustado (`Variante B`)

* **Fuente editable:** [`03-arquitectura-despliegue-sga.drawio`](./03-arquitectura-despliegue-sga.drawio) · **Imagen vectorial (`0` cruces y `0` colisiones):** [`03-arquitectura-despliegue-sga.svg`](./03-arquitectura-despliegue-sga.svg)

![Arquitectura de Despliegue Ajustada SIGMAVITAL SGA](./03-arquitectura-despliegue-sga.svg)

* **Nodos, componentes y protocolos ajustados respecto de `G2-P1/06-vista-despliegue`:**
  1. **`Nodo_Cliente_WebMovil` (`Base Norte` + `Base Sur`):** Aloja el cliente SPA `React 18` (`Comp_InterfazWebMovil`) en las `4` estaciones `FT-HW-02` y móviles en campo; se comunica exclusivamente vía **`HTTPS / WSS (TCP 443)`** con `TLS 1.3`.
  2. **`Nodo_Proxy_Reverso` (`DMZ Edge Ubuntu 24.04`):** `Nginx` (`2-clause BSD`) con certificados `Let's Encrypt`, redirección `80 -> 443`, *rate limiting* y `Fail2Ban` (`Ley 1273/2009`); reenvía por red Docker interna vía **`HTTP / WS (TCP 3000)`**.
  3. **`Nodo_Aplicacion_Docker` (`Hostinger KVM 4: 4 vCPU, 16 GB RAM, 200 GB NVMe`):** Corre contenedores `OCI Docker Engine CE` con backend `Node.js 20 + TypeScript 5` (componentes `Comp_SeguridadAcceso`, `Comp_NucleoEmergencias`, `Comp_FlotaPersonal`, `Comp_FacturacionCartera`, `Comp_PQRSeInformes`), Worker Cron (`REPS`/`Mora`) y stack `Prometheus + Grafana` corregido explícitamente a la meta **`30` concurrentes (`RNF-009 <= 2 s`) y `>= 99,5 %` SLA**. Se conecta al correo externo vía **`SMTP STARTTLS (TCP 587)`** (`Servidor_Correo_SMTP` / `Resend`).
  4. **`Nodo_Datos_Respaldo` (`Subred Privada VPC sin IP pública`):** Motor `PostgreSQL 18.x ACID` (`16` tablas `3FN`, `22` FK, `Comp_PersistenciaAuditoria`), pool de **`50` conexiones** y almacenamiento SSD cifrado; solo acepta **`PostgreSQL SSL (TCP 5432)`** interno y envía respaldos diarios cifrados `AES-256` hacia **`Boveda_Respaldos_30d`** (`Backblaze B2 1 TB`) vía **`HTTPS S3 (TCP 443)`** garantizando `RPO <= 24 h` y `RTO <= 4 h`.

---

## 5. Especificaciones Técnicas, Licenciamiento y Capacidad (Remisión al Producto 1)

Las especificaciones técnicas completas del servicio, software, hardware, marco normativo vigente y dimensionamiento de recursos se detallan integralmente en la carpeta [`../G3-P1-estrada/`](../G3-P1-estrada/README.md):
* **Formato y Fichas Técnicas (`4` fichas sin marcas exigidas, `7–9` métricas c/u):** [`01-formato-ficha-tecnica.md`](../G3-P1-estrada/01-formato-ficha-tecnica.md) y [`02-fichas-tecnicas.md`](../G3-P1-estrada/02-fichas-tecnicas.md) (`FT-SW-01`, `FT-SW-02`, `FT-HW-01`, `FT-HW-02`).
* **Referente Técnico y Normatividad Legal Verificada (`6` normas vigentes al `2026-12-01`):** [`03-referente-tecnico.md`](../G3-P1-estrada/03-referente-tecnico.md) (`Ley 1581/2012 + Decreto 1074/2015`, `Ley 23/1982`, `Decisión Andina 351/1993`, `ISO/IEC 25010:2023 / 27001:2022`, `Resolución 3100/2019 + Res. 544/2023` y `Ley 1273/2009`).
* **Dimensionamiento de Licencias (`8` componentes, `8` dependencias y decisión propietaria):** [`04-dimensionamiento-licencias.md`](../G3-P1-estrada/04-dimensionamiento-licencias.md) (incluyendo alerta `AGPLv3` en Grafana con reemplazo valorado en `$1.152.000 COP`).
* **Estimación de Condiciones Técnicas (`8` parámetros Variante B):** [`05-condiciones-tecnicas.md`](../G3-P1-estrada/05-condiciones-tecnicas.md) (`~34,5 GB` ocupados a 36 meses sobre `200 GB NVMe`, `~180 GB/mes` tráfico sobre `4 TB`, latencia despacho `~0,50 s <= 2 s`, `RPO <= 24 h`, `RTO <= 4 h`).

---

## 6. Metodología, Cronograma (EDT de `12` Tareas) y Ruta Crítica Calculada (`CPM`)

Coherente con [`G1-P1/01-caracterizacion-y-metodologia.md`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-estrada/01-caracterizacion-y-metodologia.md), el proyecto se ejecuta bajo marco ágil **Scrum** organizado en **`8` Sprints quincenales (`16` semanas totales = `4` meses de implementación)**.

### 6.1 Estructura de Desglose de Trabajo (EDT — `12` Tareas) y Cálculo Exacto de Holguras

| ID | Tarea EDT (`WBS`) | Duración (Sem.) | Predecesoras | ES | EF | LS | LF | Holgura (`LS-ES`) | ¿Ruta Crítica? |
| :-: |---|---:|---|---:|---:|---:|---:|---:|:---:|
| **`T01`** | Acta de inicio, refinamiento Variante B y provisión VPS/Bóveda (`Hito 1: Sem. 1`) | `1` | — | `0` | `1` | `0` | `1` | `0` | **Sí** |
| **`T02`** | DDL PostgreSQL 18 (`16` tablas, `22` FK, `CHECK` REPS) y seeds `2` sedes | `2` | `T01` | `1` | `3` | `1` | `3` | `0` | **Sí** |
| **`T03`** | Módulo Seguridad, Auth JWT, RBAC 5 roles y bloqueo `RN-009` | `2` | `T02` | `3` | `5` | `3` | `5` | `0` | **Sí** |
| **`T04`** | Módulo Flota `TAB/TAM`, Personal médico y validación REPS/SOAT | `2` | `T02` | `3` | `5` | `3` | `5` | `0` | **Sí** |
| **`T05`** | Núcleo Emergencias (`CU-02..05`), Strategy `<= 2 s`, Facade (`Hito 2: Sem. 8`) | `3` | `T03, T04` | `5` | `8` | `5` | `8` | `0` | **Sí** |
| **`T06`** | Adquisición e instalación `4` Estaciones Todo-en-Uno y EDR en `2` sedes | `3` | `T01` | `1` | `4` | `6` | `9` | **`5`** | No |
| **`T07`** | Panel Monitoreo Tiempo Real Socket.IO e interfaz `P-01..P-03` | `3` | `T05, T06` | `8` | `11` | `9` | `12` | **`1`** | No |
| **`T08`** | Módulo Financiero inmutable (`facturas`, `notas_credito_debito`, mora) | `2` | `T05` | `8` | `10` | `8` | `10` | `0` | **Sí** |
| **`T09`** | Módulos Soporte (`Visitantes`, `Propietarios`, `Proveedores`, `Documental`) | `2` | `T04` | `5` | `7` | `8` | `10` | **`3`** | No |
| **`T10`** | Módulos PQRS Pública, Auditoría 5 años JSONB, Novedades y Reportes | `2` | `T08, T09` | `10` | `12` | `10` | `12` | `0` | **Sí** |
| **`T11`** | Pruebas QA E2E, carga `30+` concurrentes, OWASP y simulacro `RTO/RPO` (`Hito 3: Sem. 14`) | `2` | `T07, T10` | `12` | `14` | `12` | `14` | `0` | **Sí** |
| **`T12`** | Despliegue TLS 1.3, capacitación `120` usuarios (`2` sedes) y Go-Live (`Hito 4: Sem. 16`) | `2` | `T11` | `14` | `16` | `14` | `16` | `0` | **Sí** |

* **Ruta Crítica Calculada (`0` holgura, duración total = `16` semanas):** `T01 -> T02 -> (T03 || T04) -> T05 -> T08 -> T10 -> T11 -> T12`.
* **Hitos Contractuales:** **Hito 1 (`Sem. 1`):** Infraestructura cloud habilitada; **Hito 2 (`Sem. 8`):** Núcleo clínico de despacho operativo en ambiente staging; **Hito 3 (`Sem. 14`):** Aprobación QA y entrega física de estaciones en 2 sedes; **Hito 4 (`Sem. 16`):** Paso a producción `24/7` e inicio de soporte meses 5–12.

---

## 7. Equipo de Trabajo y Roles del Proyecto

Se conserva exactamente la estructura de equipo de `4` integrantes declarada en [`G1-P1/01-caracterizacion-y-metodologia.md`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-estrada/01-caracterizacion-y-metodologia.md) sin exponer datos personales reales:

| Rol en el Proyecto | Identificación / Perfil | Responsabilidades Principales en Construcción y Entrega | Horas Asignadas (`A6`) |
|---|---|---|---:|
| **Scrum Master / Arquitecto y DevOps (`@MAET211`)** | `@MAET211` (Líder Técnico) | Gobierno Scrum, despliegue Docker/Nginx TLS 1.3, configuración PostgreSQL 18 / Backblaze B2 y coordinación con la contraparte. | `115 h` (`TH-01` + `TH-10`) |
| **Desarrollador Backend / Core** | Integrante Equipo SGA (`Perfil Backend`) | API REST Node.js/TS, RBAC 5 roles, algoritmo `Strategy` (`<= 2 s`), bloqueos REPS/SOAT y `Facade` transaccional. | `255 h` (`TH-02` + `TH-03` + `TH-04`) |
| **Desarrollador Frontend / Fullstack** | Integrante Equipo SGA (`Perfil Frontend/Fullstack`) | Tablero `Socket.IO`, pantallas `P-01..P-03`, módulos financieros/PQRS/soporte/reportes y documentación de usuario. | `340 h` (`TH-05` + `TH-06` + `TH-07` + `TH-08`) |
| **Ingeniero QA / Pruebas y Capacitación** | Integrante Equipo SGA (`Perfil QA/Soporte`) | Suite E2E, pruebas de carga `k6` (`30` concurrentes), seguridad OWASP, simulacro `RPO/RTO` y jornadas de capacitación (`2` sedes). | `70 h` QA (`TH-09`) + `24 h` Cap. (`CAP-01`) |

---

## 8. Costos y Modelo Financiero (Remisión a `B1` y `B2`)

El presupuesto detallado con fórmulas vivas, trazabilidad por nodo/componente y flujo a `36` meses reposa en [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) y [`02-presupuesto.md`](./02-presupuesto.md), respaldado por la selección de proveedores en [`01-comparativo-proveedores.md`](./01-comparativo-proveedores.md):
* **Subtotal Costos Base Año 1 (Categorías 1..5 sin IVA):** **`$44.819.052 COP`** (idéntico al estimado de `P1 A6`: Software/Nube/Serv. `$35.963.600` + Hardware/VPS `$8.855.452`).
* **Reserva de Contingencia (suma exacta `R1..R5`):** **`$4.300.000 COP`** (`9,59 %` del subtotal base).
* **Utilidad / Margen comercial (`12 %` sobre el precio: `Costo / (1 - 0,12)`):** `$6.698.053 COP` → **Precio de Venta Neto:** `$55.817.105 COP`.
* **IVA (`19 %` al final):** `$10.605.250 COP` → **TOTAL INVERSIÓN CLIENTE AÑO 1 CON IVA (`v1.0`):** **`$66.422.355 COP`** (`CUMPLE` tope `$70.000.000` de Variante B).
* **Forma de pago propuesta (4 hitos):** `30 %` a firma y acta de inicio (Hito 1); `30 %` a aprobación núcleo despacho/estaciones (Hito 2); `25 %` a aprobación QA integral (Hito 3); `15 %` al cierre de puesta en producción y capacitación (Hito 4).

---

## 9. Matriz de Riesgos y Reserva de Contingencia (`Anexo B` — `6` Riesgos)

| N.º | Riesgo | Causa Raíz | Prob. (`%`) | Impacto (`$ COP`) | Valor Esperado (`P×I`) | Respuesta (Evitar/Mitigar/Transferir/Aceptar) | Responsable | ¿Cubierto con Reserva? |
| :-: |---|---|---:|---:|---:|---|---|:---:|
| **`R1`** | Retraso en validación documental REPS y parametrización de tarifas IPS | Demora administrativa o ajuste normativo en tarifas `TAB/TAM` | `25 %` | `$4.000.000` | **`$1.000.000`** | **Mitigar:** levantar tarifas base en Sprint 1 y reservar horas de ajuste | Scrum Master (`@MAET211`) | **Sí** |
| **`R2`** | Picos de latencia o contención `> 30` concurrentes en cambio de turno | Consultas pesadas concurrentes sobre flota e historial | `20 %` | `$4.500.000` | **`$900.000`** | **Mitigar:** pruebas de carga `k6` tempranas e índices compuestos BD | Backend Lead | **Sí** |
| **`R3`** | Desajuste en generación PDF/Excel o reemplazo de componente visual | Requisitos específicos de reportes o política de licencia gráfica | `30 %` | `$3.000.000` | **`$900.000`** | **Mitigar:** generadores desacoplados y horas reservadas de ajuste UI | Frontend Dev | **Sí** |
| **`R4`** | Variación cambiaria USD `> $4.000` o ajuste en renovación cloud | Volatilidad TRM sobre contratos `KVM 4` / `Backblaze B2` | `20 %` | `$1.500.000` | **`$300.000`** | **Aceptar activamente:** cubrir diferencial cambiario desde reserva | `@MAET211` / Compras | **Sí** |
| **`R5`** | Intento de intrusión o fuerza bruta sobre exposición pública HTTPS | Ataques automatizados contra `/login` o consulta pública PQRS | `15 %` | `$8.000.000` | **`$1.200.000`** | **Mitigar / Transferir:** Nginx + `Fail2Ban` + auditoría OWASP + respuesta | DevOps / Seguridad | **Sí** |
| **`R6`** | Ausencia temporal de un integrante del equipo durante 16 semanas | Incapacidad médica o cruce de calendario | `10 %` | `$3.500.000` | **`$350.000`** | **Mitigar (sin reserva):** documentación viva 4 capas y revisión cruzada | Equipo SGA | **No** |
| | **TOTAL VALOR ESPERADO CUBIERTO CON RESERVA (`R1..R5`)** | | | | **`$4.300.000`** | **`9,59 %` del Subtotal Base (`$44.819.052`, dentro de `5 %–15 %`)** | | |

---

## 10. Garantías, Niveles de Servicio y Soporte Técnico

* **Garantía de Software (`12` meses):** Corrección sin costo adicional de cualquier defecto funcional, de integridad relacional o de seguridad atribuible a la construcción `v1.0` respecto de los requisitos del SRS aprobados.
* **Garantía de Hardware (`>= 12` meses):** Respaldo oficial del fabricante/distribuidor en Colombia sobre las `4` estaciones Todo-en-Uno `FT-HW-02`.
* **Soporte Operativo Año 1 (`Meses 5–12` incluidos):** Monitoreo continuo `24/7`, administración de copias cifradas en `Backblaze B2`, actualizaciones de seguridad Ubuntu/PostgreSQL/Node.js y atención por severidad según el **ANS formal (`B6`)**: disponibilidad mensual **`>= 99,5 %`**, despacho automático **`<= 2,0 s`** (`P95`), **`RPO <= 24 h`** y **`RTO <= 4 h`** (con opción de optimización acordada en validación).

---

## 11. Condiciones Comerciales, Confidencialidad y Propiedad Intelectual

* **Propiedad Intelectual (`Ley 23 de 1982` y `Decisión Andina 351 de 1993`):** Contra el pago total del `100 %` de los hitos pactados, el desarrollador otorga al cliente licencia exclusiva de uso comercial e institucional (o cesión patrimonial según se pacte en el contrato definitivo `B6`) sobre el código fuente propio de `SIGMAVITAL (SGA)` y sus esquemas de base de datos, conservando el equipo autor sus derechos morales de paternidad y entregando el archivo `THIRD-PARTY-LICENSES.txt` para componentes `MIT`/`Apache-2.0`/`PostgreSQL`/`2-BSD`.
* **Confidencialidad y Protección de Datos (`Ley 1581 de 2012` y `Decreto 1074 de 2015`):** Todos los datos clínicos de pacientes y credenciales de sedes pertenecen exclusivamente a la institución prestadora de salud (Responsable del Tratamiento); el equipo implementador actuará únicamente bajo acuerdo de confidencialidad y mínimo privilegio (`Ley 1273 de 2009`) sin retener copias reales de datos de pacientes al cierre de la puesta en marcha.

---

## 12. Vigencia de la Oferta y Anexos

* **Vigencia de la propuesta técnica y económica:** **`30 días calendario`** contados desde la fecha de emisión (`2026-12-01` hasta `2026-12-31`), sujeta a estabilización normativa y variación superior al `+/- 5 %` en TRM oficial para los rubros cotizados en USD.
* **Anexos que integran la propuesta:**
  * Anexo 1: Artefactos técnicos y fichas `A1`–`A6` ([`G3-P1-estrada`](../G3-P1-estrada/README.md)).
  * Anexo 2: Análisis comparativo de proveedores y TCO 36m ([`01-comparativo-proveedores.xlsx`](./01-comparativo-proveedores.xlsx)).
  * Anexo 3: Presupuesto detallado, riesgos y flujo 36m ([`02-presupuesto.xlsx`](./02-presupuesto.xlsx)).
  * Anexo 4: Modelos de análisis y arquitectura base (`G1-P1`, `G1-P2`, `G2-P1` A2/A3/A4/A5, `G2-P2` DDL PostgreSQL 18 ejecutado) y diagrama ajustado [`03-arquitectura-despliegue-sga.svg`](./03-arquitectura-despliegue-sga.svg).

# A6 · Estimación Preliminar de Condiciones Económicas (`SIGMAVITAL SGA` — Variante B)
**Evidencia:** Guía 3 · Producto 1 (`G3-P1`) — Artefacto A6  
**Competencia:** 220501094 · **RAP:** 593060-01 (Criterio C6)  
**Aprendiz:** `MAET211` (Carpeta: `G3-P1-estrada`) · **Ficha:** 3413974  
**Libro de cálculo con fórmulas vivas:** [`06-condiciones-economicas.xlsx`](./06-condiciones-economicas.xlsx) (`3` hojas enlazadas: `1_Parametros_y_Esfuerzo`, `2_Estimacion_12_y_36M`, `3_Resumen_Tope_Supuestos`).

---

## 1. Método de Estimación y Convenciones Aplicadas (`Anexo D`)

* **Método de estimación de esfuerzo declarado:** **Estimación ascendente (*Bottom-Up*) por horas por módulo del SRS y fases de ingeniería**, partiendo de los **15 módulos / 65 Requisitos Funcionales (`RF-001`..`RF-065`)** y la hoja de ruta técnica de `G1` y `G2`.
* **Referencia salarial colombiana (`2026`):** Se toma como piso referencial el **SMLMV Colombia 2026 (`$1.750.905 COP`)** con factor prestacional/operativo y perfilamiento ADSO/Junior-SemiSenior (`$34.000`–`$44.000 COP/hora`).
* **Convenciones de cálculo (`Anexo D` de `Rubricas_G3.md`):**
  * Valores unitarios y subtotales en **COP sin IVA** (el hardware con precio de venta al público en tienda colombiana se desagrega dividiendo por `1,19` mediante fórmula `=REDONDEAR(2449000/(1+Tasa_IVA);0)` para evitar doble tributación).
  * Precios cotizados en dólares estadounidenses (`VPS`, `Backblaze B2`) convertidos con la **TRM oficial de referencia `$4.000 COP/USD`**.
  * El **IVA (`19 %`)** se calcula al final sobre `(Subtotal + Contingencia)`.

---

## 2. Estimación de Talento Humano (`10` Ítems de Esfuerzo `>= 8`)

| Código | Ítem de Esfuerzo (Módulo / Fase SGA) | Perfil | Tipo | Periodicidad | Horas | Tarifa/h (`COP`) | Subtotal (`COP`) |
|---|---|---|---|:---:|---:|---:|---:|
| **`TH-01`** | Diseño final, BD PostgreSQL 18 (`16` tablas, `22` FK, `CHECK` REPS) y seeds multi-sede | Arquitecto / Backend | Directo | Único | `50` | `$40.000` | **`$2.000.000`** |
| **`TH-02`** | Módulo Seguridad, Auth JWT (`<=8 h`), RBAC 5 roles y bloqueo `RN-009` (`RF-001..007`) | Backend Dev | Directo | Único | `60` | `$36.000` | **`$2.160.000`** |
| **`TH-03`** | Módulo Flota `TAB/TAM`, Personal y validación REPS/SOAT bloqueante (`RF-008..017`) | Backend Dev | Directo | Único | `75` | `$36.000` | **`$2.700.000`** |
| **`TH-04`** | Núcleo Emergencias (`CU-02..05`), Strategy `<= 2 s`, Facade y cierre REPS (`RF-018..027`) | Backend / Core Dev | Directo | Único | `120` | `$40.000` | **`$4.800.000`** |
| **`TH-05`** | Tablero tiempo real Socket.IO (`CU-07`) e interfaz web/tablet `P-01..P-03` (`RF-028..029`) | Frontend Dev | Directo | Único | `85` | `$36.000` | **`$3.060.000`** |
| **`TH-06`** | Módulo Financiero inmutable (`facturas`, `notas_credito_debito`, mora, PDF `RF-030..035`) | Fullstack Dev | Directo | Único | `75` | `$36.000` | **`$2.700.000`** |
| **`TH-07`** | Módulos Soporte: Visitantes, Propietarios, Proveedores y Documental (`RF-036..039`, `045..054`) | Fullstack Dev | Directo | Único | `85` | `$34.000` | **`$2.890.000`** |
| **`TH-08`** | Módulos PQRS Pública, Auditoría 5 años JSONB, Novedades y Reportes (`RF-040..044`, `055..065`) | Fullstack Dev | Directo | Único | `95` | `$34.000` | **`$3.230.000`** |
| **`TH-09`** | Pruebas QA E2E, carga `>= 30` concurrentes (`<= 2 s`), OWASP y simulacro `RTO/RPO` | QA Tester | Directo | Único | `70` | `$35.000` | **`$2.450.000`** |
| **`TH-10`** | Gerencia técnica Scrum, despliegue VPS Docker/Nginx TLS 1.3 y documentación | Scrum Master / DevOps | **Indirecto** | Único | `65` | `$44.000` | **`$2.860.000`** |
| **Total** | **`10` ítems (`715 h` directas + `65 h` indirectas)** | | | | **`780`** | | **`$28.850.000`** |

*(Desglose exacto en Hoja 1 de [`06-condiciones-economicas.xlsx`](./06-condiciones-economicas.xlsx): Directo = **`$25.990.000`**, Indirecto = **`$2.860.000`**).*

---

## 3. Estimación Consolidada a `12` Meses y `36` Meses (`COP` sin IVA)

| Código | Categoría | Rubro Detallado | Tipo | Periodicidad | Valor Año 1 (`12m`) | Años 2–3 (`24m`) | Total `36 Meses` |
|---|---|---|---|---|---:|---:|---:|
| **`TH-DIR`** | Talento humano | Construcción módulos `1..15` y pruebas QA (`715 h`) | Directo | Único | `$25.990.000` | `$0` | `$25.990.000` |
| **`TH-IND`** | Talento humano | Gerencia técnica Scrum y DevOps (`65 h`) | Indirecto | Único | `$2.860.000` | `$0` | `$2.860.000` |
| **`LIC-01`** | Licencias | Stack base abierto (`Node.js/TS/PostgreSQL 18/Nginx/Docker/Prometheus/Grafana`) | Directo | Recurrente | `$0` | `$0` | `$0` |
| **`LIC-02`** | Licencias | Seguridad Endpoint / Antivirus Corporativo (`4` estaciones × `$95.000/año`) | Indirecto | Recurrente | `$380.000` | `$760.000` | `$1.140.000` |
| **`LIC-03`** | Licencias | Registro y renovación anual de dominio `.com.co` + DNS | Indirecto | Recurrente | `$120.000` | `$240.000` | `$360.000` |
| **`HW-02`** | Hardware | `4` Estaciones Todo-en-Uno `16GB/512GB/23.8"` (`$2.057.983` base c/u) | Directo | Único | `$8.231.932` | `$0` | `$8.231.932` |
| **`CLD-01A`** | Hardware / Nube | Servidor VPS Nube (`4 vCPU, 16 GB, 200 GB NVMe`) meses 1–24 (`$12,99 USD/m`) | Directo | Recurrente | `$623.520` | `$623.520` | `$1.247.040` |
| **`CLD-01B`** | Hardware / Nube | Servidor VPS Nube tarifa renovación año 3 meses 25–36 (`$28,99 USD/m`) | Directo | Recurrente | `$0` | `$1.391.520` | `$1.391.520` |
| **`CLD-02`** | Operación / Nube | Bóveda externa cifrada `S3` `1 TB` (`$6,95 USD/m`) | Directo | Recurrente | `$333.600` | `$667.200` | `$1.000.800` |
| **`CLD-03`** | Operación / Nube | Relay SMTP transaccional (`<= 3.000 correos/mes`) | Directo | Recurrente | `$0` | `$0` | `$0` |
| **`CAP-01`** | Capacitación/Soporte | Capacitación por roles (`120` usuarios en `2` sedes · `24 h × $45.000`) | Directo | Único | `$1.080.000` | `$0` | `$1.080.000` |
| **`SOP-01`** | Capacitación/Soporte | Soporte SLA `99,5 %` y mantenimiento (`8 m` Año 1; `24 m` Años 2–3 @ `$650.000/m`) | Directo | Recurrente | `$5.200.000` | `$15.600.000` | `$20.800.000` |
| **TOTAL** | | **SUBTOTAL COSTOS BASE (SIN IVA / SIN CONTINGENCIA / SIN MARGEN)** | | | **`$44.819.052`** | **`$19.282.240`** | **`$64.101.292`** |

---

## 4. Clasificación de Costos, Rango de Error y Validación contra el Tope (`$70.000.000 COP`)

Calculado mediante fórmulas vivas (`=SUMAR.SI(...)`, `=REDONDEAR(...)`, `=SI(...)`) en la Hoja 3 del archivo Excel:

| Clasificación / Concepto | Horizonte `12` Meses (`COP`) | `%` Año 1 | Horizonte `36` Meses (`COP`) |
|---|---:|---:|---:|
| **Costos Directos (sin IVA)** | `$41.459.052` | `92,5 %` | `$59.741.292` |
| **Costos Indirectos (sin IVA)** | `$3.360.000` | `7,5 %` | `$4.360.000` |
| **Costos Únicos (CapEx / Desarrollo / Capacitación)** | `$38.161.932` | `85,1 %` | `$38.161.932` |
| **Costos Recurrentes (OpEx nube, licencias, soporte)** | `$6.657.120` | `14,9 %` | `$25.939.360` |
| **Rango de error preliminar (`-10 %` a `+15 %` sobre base sin IVA)** | `$40.337.147` a `$51.541.910` | — | `$57.691.163` a `$73.716.486` |
| **Referencia Contingencia Estimada (`9,59 %` — se sustenta por riesgos en `B2`)** | `$4.300.000` | `9,59 %` | `$4.300.000` |
| **Base Preliminar + Contingencia (sin margen comercial)** | `$49.119.052` | — | `$68.401.292` |
| **IVA Referencial (`19 %` al final sobre subtotal + contingencia)** | `$9.332.620` | `19,0 %` | `$12.996.245` |
| **Total Técnico Estimado Año 1 con Contingencia e IVA** | **`$58.451.672`** | — | **`$81.397.537`** |
| **Holgura disponible frente al Tope Año 1 (`$70.000.000` — Variante B)** | **`+$11.548.328` (`CUMPLE TOPE`)** | — | — |

---

## 5. Lista de Supuestos y Exclusiones Explícitas

### Supuestos Económicos y Operativos (`A6`)
1. La TRM de conversión para servicios cloud en USD (`VPS KVM 4` y `Backblaze B2`) se fija en **`$4.000 COP/USD`** según el Anexo A de `Rubricas_G3.md`.
2. La duración del desarrollo, pruebas QA y puesta en producción es de **4 meses (`16 semanas`)**, iniciando el soporte recurrente mensual en el **mes 5** (`8 meses` durante el Año 1 y `24 meses` en Años 2 y 3).
3. El IVA del hardware adquirido en Colombia se desagregó del precio comercial (`$2.449.000 / 1,19 = $2.057.983`) para mantener todas las categorías netas sin IVA y aplicar el **19 % únicamente al final**.
4. La reserva preliminar de contingencia (`$4.300.000`, `9,59 %`) se formaliza riesgo por riesgo (`R1..R6`) y se integra junto con la utilidad/margen comercial en el presupuesto oficial de [`G3-P2/B2`](../G3-P2-estrada/).
5. La cifra de reemplazo eventual de `Grafana (AGPLv3)` por módulo propio React (`32 h × $36.000 = $1.152.000 COP`, documentada en `A4` con la tarifa Frontend `TH-05`) solo se activa si la contraparte exige eliminar esa herramienta administrativa; dentro del escenario base no genera sobrecosto.

### Exclusiones Explícitas (No Incluidas en el Presupuesto Año 1)
1. **Terminales móviles dentro de ambulancias (`TAB`/`TAM`):** las unidades operan inicialmente con tabletas/teléfonos institucionales ya disponibles o esquema BYOD en campo compatible HTML5 (`Nodo_Cliente_WebMovil`).
2. **Conectividad a Internet empresarial y energía/UPS física en las 2 sedes:** corresponden a la infraestructura locativa preexistente de `Base Norte` y `Base Sur`.
3. **Equipos biomédicos y adecuación física vehicular (`Resolución 3100 de 2019`):** fuera del alcance de software TI.
4. **Licenciamiento de facturación electrónica DIAN directa ante proveedor tecnológico autorizado:** el módulo financiero (`RF-031`) genera facturas internas inmutables y notas crédito/débito del servicio prehospitalario; la integración con operador DIAN (si la IPS factura electrónicamente desde este sistema y no desde su ERP contable) queda prevista como fase evolutiva posterior.

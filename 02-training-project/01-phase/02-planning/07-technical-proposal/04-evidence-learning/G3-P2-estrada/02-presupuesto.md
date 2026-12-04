# B2 · Presupuesto Integral de Software y Hardware (`SIGMAVITAL SGA` — Variante B)
**Evidencia:** Guía 3 · Producto 2 (`G3-P2`) — Artefacto B2  
**Competencia:** 220501094 · **RAP:** 593062-02 (Criterio C2)  
**Aprendiz:** `@MAET211` (Carpeta: `G3-P2-estrada`) · **Ficha:** 3413974 · **Variante:** **B** (`Tope Año 1: $70.000.000 COP`)  
**Libro de cálculo con fórmulas vivas:** [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) (`3` hojas: `1_Presupuesto_Anio1_v1_0`, `2_Riesgos_y_Flujo_36M`, `3_Ajuste_v1_1_PostValidacion`).

---

## 1. Presupuesto Año 1 (`v1.0`) por `6` Categorías y Trazabilidad Estricta a Nodos del Diagrama

Cifras base en **COP sin IVA** (`TRM = $4.000 COP/USD`), 100 % consistentes peso por peso con [`P1 A6`](../G3-P1-estrada/06-condiciones-economicas.xlsx) y el comparativo [`B1`](./01-comparativo-proveedores.xlsx):

| Código | Categoría (`6`) | SW / HW | Rubro / Descripción | Tipo | Periodo | Cant. Año 1 | Subtotal Año 1 (`COP` sin IVA) | Nodo / Componente del Diagrama (`03-arquitectura-despliegue-sga.svg`) |
|---|---|---|---|---|---|---:|---:|---|
| **`TH-DIR`** | 1. Talento humano | Software | Construcción módulos `1..15` (`65 RF`) y pruebas QA (`715 h`) | Directo | Único | `1` | **`$25.990.000`** | `Comp_SeguridadAcceso`, `Comp_NucleoEmergencias`, `Comp_FlotaPersonal`, `Comp_FacturacionCartera`, `Comp_PQRSeInformes`, `Comp_PersistenciaAuditoria`, `Comp_InterfazWebMovil` |
| **`TH-IND`** | 1. Talento humano | Software | Gerencia técnica Scrum y despliegue DevOps Docker/Nginx (`65 h`) | Indirecto | Único | `1` | **`$2.860.000`** | Transversal a `Nodo_Proxy_Reverso`, `Nodo_Aplicacion_Docker`, `Nodo_Datos_Respaldo` |
| **`LIC-01`** | 2. Licencias | Software | Stack abierto (`Node.js 20, TS 5, PostgreSQL 18, Nginx, Docker CE, Prometheus, Grafana`) | Directo | Recurrente | `1` | **`$0`** | `Nodo_Aplicacion_Docker`, `Nodo_Proxy_Reverso`, `Nodo_Datos_Respaldo` |
| **`LIC-02`** | 2. Licencias | Software | Licencias Seguridad Endpoint / Antivirus Corporativo (`2 est. × 2 sedes`) | Indirecto | Recurrente | `4` | **`$380.000`** | `Nodo_Cliente_WebMovil` (`4` estaciones en `Base Norte` y `Base Sur`) |
| **`LIC-03`** | 2. Licencias | Software | Registro y renovación anual dominio `.com.co` + DNS TLS (`Let's Encrypt`) | Indirecto | Recurrente | `1` | **`$120.000`** | `Nodo_Proxy_Reverso` (`Nginx TLS 1.3`) |
| **`HW-02`** | 3. Hardware e infra. | Hardware | `4` Estaciones Todo-en-Uno Lenovo `16GB/512GB/23,8"` (Base `$2.057.983` c/u) | Directo | Único | `4` | **`$8.231.932`** | `Nodo_Cliente_WebMovil` (Puestos fijos despacho/facturación en 2 sedes) |
| **`CLD-01A`** | 3. Hardware e infra. | Hardware | Servidor VPS Hostinger KVM 4 (`4 vCPU, 16 GB, 200 GB NVMe`) `$12,99 USD/m × 12` | Directo | Recurrente | `12 m` | **`$623.520`** | Aloja físicamente `Nodo_Proxy_Reverso`, `Nodo_Aplicacion_Docker`, `Nodo_Datos_Respaldo` |
| **`CLD-02`** | 4. Nube y operación | Software/Cloud | Bóveda externa cifrada Backblaze B2 S3 (`1 TB`, `$6,95 USD/m × 12`) | Directo | Recurrente | `12 m` | **`$333.600`** | `Boveda_Respaldos_30d` (vía `TLS / S3` desde `Nodo_Datos_Respaldo`) |
| **`CLD-03`** | 4. Nube y operación | Software/Cloud | Relay SMTP transaccional (`Resend Free <= 3.000 correos/mes`) | Directo | Recurrente | `12 m` | **`$0`** | `Servidor_Correo_SMTP` / `Gateway_WebSockets_SMTP` (`TCP 587`) |
| **`CAP-01`** | 5. Capacitación/Soporte | Software/Serv. | Capacitación por roles a `120` usuarios en `2` sedes (`24 h × $45.000`) | Directo | Único | `24 h` | **`$1.080.000`** | `Comp_InterfazWebMovil` en `Nodo_Cliente_WebMovil` |
| **`SOP-01`** | 5. Capacitación/Soporte | Software/Serv. | Soporte SLA `99,5 %`, monitoreo y mantenimiento (`Meses 5–12 = 8 m × $650.000`) | Directo | Recurrente | `8 m` | **`$5.200.000`** | Operación `24/7` sobre todos los nodos y componentes |
| **`EXCL-01`** | *Exclusión justificada* | HW existente | Tabletas/móviles en ambulancias `TAB`/`TAM` e ISP/UPS de sedes | Excluido | N/A | `0` | **`$0`** | `Nodo_Cliente_WebMovil` (móviles ya existentes en campo) e infra locativa sedes |
| **SUBTOTAL** | **Categorías 1..5** | | **SUBTOTAL COSTOS BASE AÑO 1 (SIN IVA / SIN CONTINGENCIA)** | | | | **`$44.819.052`** | *(Software/Serv.: `$35.963.600` · Hardware/VPS: `$8.855.452`)* |
| **`CTG-01`** | **6. Contingencia** | Reserva Riesgos | **Suma exacta Valores Esperados Riesgos cubiertos (`R1..R5`)** | Indirecto | Único | `1` | **`$4.300.000`** | **`9,59 %` del subtotal base** *(dentro de `5 %–15 %` sin ajustar probabilidades)* |

---

## 2. Resumen Financiero Anexo D (`Margen`, `Precio de Venta` e `IVA 19 %` al final)

* **Fórmula comercial declarada explícitamente (`Anexo D` de `Rubricas_G3.md`):** **Margen sobre el precio (`Precio_Venta_Neto = Costo_Con_Contingencia / (1 - Margen)`)**, con **`Margen = 12 %`** *(nota técnica: un margen del `12 %` sobre el precio equivale a un recargo del `13,64 %` sobre el costo; no son equivalentes)*.

| Concepto Financiero (`Anexo D` — Año 1) | Escenario Base **`v1.0`** (`COP`) | Escenario Ajustado **`v1.1`** (`+AJ-01` + `AJ-02`) |
|---|---:|---:|
| **Subtotal Costos Base Año 1 (Categorías 1..5 sin IVA)** | `$44.819.052` | `$46.411.052` *(+$1.592.000)* |
| **Categoría 6 · Reserva de Contingencia (`R1..R5 = 1M + 900k + 900k + 300k + 1,2M`)** | `$4.300.000` (`9,59 %`) | `$4.300.000` (`9,27 %`) |
| **Costo Total del Proyecto + Contingencia (sin IVA)** | `$49.119.052` | `$50.711.052` |
| **Utilidad / Margen comercial (`12 %` sobre el precio de venta)** | `$6.698.053` | `$6.915.143` |
| **Precio de Venta Neto antes de IVA (`= Costo / (1 - 0,12)`)** | **`$55.817.105`** | **`$57.626.195`** |
| **IVA (`19 %` aplicado al final sobre Precio de Venta Neto con Contingencia)** | **`$10.605.250`** | **`$10.948.977`** |
| **TOTAL PRECIO DE VENTA FINAL AL CLIENTE AÑO 1 CON IVA** | **`$66.422.355 COP`** | **`$68.575.172 COP`** |
| **Verificación contra Tope Variante B (`$70.000.000 COP`)** | **CUMPLE (`+$3.577.645` holgura)** | **CUMPLE (`+$1.424.828` holgura)** |

### Desglose de Clasificación Obligatorio (Año 1 Base `$44.819.052`)
* **Software / Servicios / Nube (`TH + LIC + CLD-02/03 + CAP/SOP`):** `$35.963.600 COP` (`80,2 %`) · **Hardware / VPS (`HW-02 + CLD-01A`):** `$8.855.452 COP` (`19,8 %`).
* **Directos Base:** `$41.459.052 COP` (`92,5 %`) · **Indirectos Base + Contingencia:** `$3.360.000 + $4.300.000 = $7.660.000 COP`.
* **Únicos (Año 1):** `$38.161.932 COP` (`85,1 %`) · **Recurrentes (Año 1):** `$6.657.120 COP` (`14,9 %`).

---

## 3. Flujo Consolidado a `36` Meses (`v1.0` Base y Facturación Cliente)

Calculado dinámicamente en la Hoja 2 de [`02-presupuesto.xlsx`](./02-presupuesto.xlsx) reflejando el incremento real de renovación de `Hostinger KVM 4` en el Año 3 (`$28,99 USD/mes`) y la operación continua `12 meses/año` de soporte en Años 2 y 3:

| Categoría | Año 1 (`1–12 m`) | Año 2 (`13–24 m`) | Año 3 (`25–36 m`) | Total `36` Meses (`COP`) |
|---|---:|---:|---:|---:|
| **1. Talento humano** | `$28.850.000` | `$0` | `$0` | `$28.850.000` |
| **2. Licencias (`EDR + Dominio + OSS`)** | `$500.000` | `$500.000` | `$500.000` | `$1.500.000` |
| **3. Hardware (`4` AIO) + VPS Nube** | `$8.855.452` | `$623.520` | `$1.391.520` | `$10.870.492` |
| **4. Bóveda `S3 (1 TB)` + SMTP** | `$333.600` | `$333.600` | `$333.600` | `$1.000.800` |
| **5. Capacitación y Soporte (`99,5 %`)** | `$6.280.000` | `$7.800.000` | `$7.800.000` | `$21.880.000` |
| **SUBTOTAL COSTOS BASE (sin IVA — exacto P1 A6)** | **`$44.819.052`** | **`$9.257.120`** | **`$10.025.120`** | **`$64.101.292`** |
| **6. Contingencia (Año 1) + Margen `12 %` + IVA `19 %`** | `$21.603.303` | `$3.261.031` | `$3.531.576` | `$28.395.910` |
| **TOTAL FACTURADO AL CLIENTE CON IVA (`36` MESES)** | **`$66.422.355`** | **`$12.518.151`** | **`$13.556.696`** | **`$92.497.202 COP`** |

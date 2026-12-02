# B1 · Análisis Comparativo de Proveedores y TCO a 36 Meses (`SIGMAVITAL SGA`)
**Evidencia:** Guía 3 · Producto 2 (`G3-P2`) — Artefacto B1  
**Competencia:** 220501094 · **RAP:** 593062-02 (Criterio C1)  
**Aprendiz:** `@MAET211` (Carpeta: `G3-P2-estrada`) · **Ficha:** 3413974 · **Variante:** **B**  
**Libro de cálculo con fórmulas vivas:** [`01-comparativo-proveedores.xlsx`](./01-comparativo-proveedores.xlsx)  
**Especificación base comparada (`P1 A2`):** [`FT-HW-01`](../G3-P1-estrada/02-fichas-tecnicas.md), [`FT-SW-02`](../G3-P1-estrada/02-fichas-tecnicas.md) y [`FT-HW-02`](../G3-P1-estrada/02-fichas-tecnicas.md) · **Fecha de consulta pública:** `2026-12-01` · **TRM:** `$4.000 COP/USD`.

---

## 1. Categoría 1 · Infraestructura Cloud VPS y Bóveda Externa de Respaldo (`FT-HW-01` + `FT-SW-02`)

Todas las alternativas se normalizaron exactamente contra los requerimientos mínimos de **`FT-HW-01`** (`1` servidor Linux `>= 4 vCPU`, `16 GB RAM`, `>= 200 GB NVMe/SSD`, tráfico `>= 4 TB/mes`, `SLA >= 99,5 %`) y **`FT-SW-02`** (bóveda externa cifrada S3 `>= 1 TB` + dominio `.com.co` + relay SMTP `<= 3.000 correos/mes` durante **`36 meses`**, en **COP sin IVA**):

### 1.1 Alternativas Reales Consultadas (`2026-12-01`)

| Parámetro Normalizado | **Alt. 1 (Recomendada): Hostinger VPS KVM 4 + Backblaze B2** | **Alt. 2 (Mejor Descartada): AWS Lightsail 16 GB + AWS S3 Standard** | **Alt. 3: DigitalOcean Droplet Basic 16 GB + Backblaze B2** |
|---|---|---|---|
| **Cómputo y RAM** | `4 vCPU`, `16 GB RAM`, `200 GB NVMe`, `16 TB` transferencia | `4 vCPU`, `16 GB RAM`, `320 GB SSD`, `6 TB` transferencia | `8 vCPU`, `16 GB RAM`, `320 GB NVMe`, `6 TB` transferencia |
| **Almacenamiento Respaldo S3** | Backblaze B2 (`1 TB` cifrado S3, egress gratuito hasta 3×) | AWS S3 Standard US-East (`1 TB` = `1.000 GB × $0,023 USD/GB`) | Backblaze B2 (`1 TB` cifrado S3) |
| **Tarifa VPS Pública (`USD`)** | `$12,99 USD/mes` (ciclo inicial 24 m) + renovación `$28,99 USD/mes` (meses 25–36) | `$84,00 USD/mes` fijo (con IPv4 pública incluida) | `$96,00 USD/mes` fijo (`Basic 16 GiB`) |
| **Tarifa Bóveda + Dominio** | B2: `$6,95 USD/mes` + Dominio: `$120.000 COP/año` + Resend Free (`$0`) | S3: `$23,00 USD/mes` + Dominio: `$120.000 COP/año` + SES (`$0–$0,10/1k`) | B2: `$6,95 USD/mes` + Dominio: `$120.000 COP/año` + Resend Free (`$0`) |
| **TCO Total `36` Meses (`COP` sin IVA)** | **`$3.999.360 COP`** | **`$15.768.000 COP`** | **`$15.184.800 COP`** |
| **Fuente Oficial y Fecha** | [Hostinger VPS](https://www.hostinger.com/vps-hosting) · [Backblaze B2](https://www.backblaze.com/cloud-storage/pricing) (`2026-12-01`) | [AWS Lightsail Pricing](https://aws.amazon.com/lightsail/pricing/) · [AWS S3 Pricing](https://aws.amazon.com/s3/pricing/) (`2026-12-01`) | [DigitalOcean Droplets](https://www.digitalocean.com/pricing/droplets) · [Backblaze B2](https://www.backblaze.com/cloud-storage/pricing) (`2026-12-01`) |

### 1.2 Desglose TCO a 36 Meses con Fórmulas (`Hostinger+B2` vs `AWS Lightsail+S3`)

Calculado exactamente en Hoja 1 de [`01-comparativo-proveedores.xlsx`](./01-comparativo-proveedores.xlsx):

| Rubro `36` Meses (`COP` sin IVA, TRM `$4.000`) | **Recomendada (`Hostinger KVM 4 + B2`)** | **Mejor Descartada (`AWS Lightsail + S3`)** |
|---|---:|---:|
| Servidor VPS Meses 1–24 (`24 m`) | `$1.247.040` (`12,99 × 4.000 × 24`) | `$8.064.000` (`84 × 4.000 × 24`) |
| Servidor VPS Meses 25–36 Renovación (`12 m`) | `$1.391.520` (`28,99 × 4.000 × 12`) | `$4.032.000` (`84 × 4.000 × 12`) |
| Bóveda externa S3 (`1 TB × 36 m`) | `$1.000.800` (`6,95 × 4.000 × 36`) | `$3.312.000` (`23 × 4.000 × 36`) |
| Dominio `.com.co` (`3 años`) + SMTP Free | `$360.000` | `$360.000` |
| **Total TCO `36` Meses Categoría 1 (`COP`)** | **`$3.999.360`** | **`$15.768.000`** |

*(Nota de trazabilidad `A6`/`B2`: dentro de la Categoría 1 del TCO se incluye el dominio `$360.000` para comparar soluciones completas; en `A6` y `B2` el VPS `$2.638.560`, la bóveda `$1.000.800` y el dominio `$360.000` suman exactamente los mismos **`$3.999.360 COP`** en `36` meses).*

### 1.3 Matriz Ponderada Categoría 1 (`5` Criterios = `100 %`)

| Criterio de Evaluación | Peso (`%`) | Hostinger KVM4 + B2 | Puntaje Pond. | AWS Lightsail + S3 | Puntaje Pond. | DigitalOcean + B2 | Puntaje Pond. |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Costo TCO 36 meses (economía bajo tope `$70M`)** | `30 %` | `9,50` | `2,850` | `6,00` | `1,800` | `5,50` | `1,650` |
| **Disponibilidad SLA y estabilidad (`>= 99,5 %`)** | `25 %` | `8,80` | `2,200` | `9,50` | `2,375` | `9,20` | `2,300` |
| **Cumplimiento técnico (`4+ vCPU, 16 GB, 200+ GB NVMe`)** | `20 %` | `9,20` | `1,840` | `9,00` | `1,800` | `9,40` | `1,880` |
| **Latencia hacia Colombia y soporte `24/7`** | `15 %` | `8,50` | `1,275` | `9,00` | `1,350` | `8,80` | `1,320` |
| **Portabilidad Docker/VPC y copias S3 cifradas** | `10 %` | `9,20` | `0,920` | `8,50` | `0,850` | `9,00` | `0,900` |
| **TOTAL PONDERADO** | **`100 %`** | | **`9,085`** | | **`8,175`** | | **`8,050`** |

* **Recomendación y justificación de descarte (Categoría 1):** Se selecciona **Hostinger VPS KVM 4 + Backblaze B2 (`9,085/10`)**. Descartamos **AWS Lightsail + S3 (`8,175`)** y **DigitalOcean (`8,050`)** porque, aunque ofrecen excelente reputación cloud, multiplican por **`3,94×`** el costo operativo a `36` meses (`+$11.768.640 COP` adicionales sobre AWS sin aportar mayor capacidad para las `30` sesiones pico de la Variante B, reduciendo margen útil dentro del presupuesto Año 1).

---

## 2. Categoría 2 · Hardware Estaciones de Despacho Todo-en-Uno para `2` Sedes (`FT-HW-02`)

Todas las alternativas cumplen las especificaciones mínimas neutras de **`FT-HW-02`**: **`4` equipos** (`2` por sede en `Base Norte` y `Base Sur`), **`16 GB` RAM**, **`512 GB` SSD NVMe**, pantalla **`23,8"`–`24"` Full HD**, Gigabit/Wi-Fi y garantía `>= 12 meses`. Los PVP de tienda en Colombia se desagregan por `1,19` para comparar base **sin IVA** más licenciamiento Endpoint `36m` (`4 × 3 × $95.000 = $1.140.000 COP`):

### 2.1 Alternativas Reales Consultadas (`2026-12-01`)

| Parámetro Normalizado (`4` equipos) | **Alt. 1 (Recomendada): Lenovo Todo-en-Uno A105 / 24"** | **Alt. 2 (Mejor Descartada): HP All-in-One 24-cr / ProStudio** | **Alt. 3: HP ProOne 240 G10 Empresarial** |
|---|---|---|---|
| **Especificación Técnica Real** | AMD Ryzen 5, `16 GB` RAM, `512 GB` SSD, `23,8"` FHD IPS | Intel Core i5 / Ryzen 5, `16 GB` RAM, `512 GB` SSD, `23,8"` FHD | Intel Core i5 13.ª gen / Core Ultra 5, `16 GB`, `512 GB` SSD, `23,8"` FHD |
| **PVP Unitario Referencia (`con IVA 19 %`)** | `$2.449.000 COP` | `$2.699.900 COP` | `$3.099.900 COP` |
| **Valor Unitario Base (`sin IVA`)** | **`$2.057.983 COP`** | **`$2.268.824 COP`** | **`$2.604.958 COP`** |
| **Adquisición `4` Estaciones (`sin IVA`)** | **`$8.231.932 COP`** | **`$9.075.296 COP`** | **`$10.419.832 COP`** |
| **Endpoint EDR `36` meses (`4 × 3 × $95k`)** | `$1.140.000 COP` | `$1.140.000 COP` | `$1.140.000 COP` |
| **TCO Total `36` Meses (`COP` sin IVA)** | **`$9.371.932 COP`** | **`$10.215.296 COP`** | **`$11.559.832 COP`** |
| **Fuente Comercial y Fecha** | [MercadoLibre CO — Lenovo AIO A105 16/512](https://www.mercadolibre.com.co) (`2026-12-01`) | [MercadoLibre CO — HP AIO 24 16/512](https://www.mercadolibre.com.co) (`2026-12-01`) | [MercadoLibre CO — HP ProOne 240 G10 16/512](https://www.mercadolibre.com.co) (`2026-12-01`) |

### 2.2 Matriz Ponderada Categoría 2 (`5` Criterios = `100 %`)

| Criterio de Evaluación | Peso (`%`) | Lenovo AIO A105 | Puntaje Pond. | HP AIO 24-cr | Puntaje Pond. | HP ProOne 240 G10 | Puntaje Pond. |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Costo TCO 36 meses (`4` equipos + EDR)** | `25 %` | `9,50` | `2,375` | `8,20` | `2,050` | `6,20` | `1,550` |
| **Cumplimiento técnico (`16 GB`, `512 GB NVMe`, multi-núcleo)** | `25 %` | `9,00` | `2,250` | `8,80` | `2,200` | `9,40` | `2,350` |
| **Ergonomía pantalla `23,8"` continua en central `24/7`** | `20 %` | `9,00` | `1,800` | `9,00` | `1,800` | `9,20` | `1,840` |
| **Garantía oficial Colombia (`>= 12 m`) y soporte** | `15 %` | `8,50` | `1,275` | `8,80` | `1,320` | `9,60` | `1,440` |
| **Conectividad Gigabit/Wi-Fi y eficiencia energética** | `15 %` | `9,00` | `1,350` | `8,80` | `1,320` | `9,20` | `1,380` |
| **TOTAL PONDERADO** | **`100 %`** | | **`9,050`** | | **`8,690`** | | **`8,560`** |

* **Recomendación y justificación de descarte (Categoría 2):** Se recomienda **Lenovo Todo-en-Uno A105 Ryzen 5 16GB/512GB (`9,05/10`)** con ahorro directo de **`$843.364 COP`** frente a la mejor descartada (**HP AIO 24-cr**, puntaje `8,69`) y de **`$2.187.900 COP`** frente a **HP ProOne 240 G10 (`8,56`)**; las alternativas descartadas ofrecen prestaciones similares de pantalla y memoria para navegación web/WebSockets con un costo superior por unidad sin mejorar la latencia operativa del SGA.

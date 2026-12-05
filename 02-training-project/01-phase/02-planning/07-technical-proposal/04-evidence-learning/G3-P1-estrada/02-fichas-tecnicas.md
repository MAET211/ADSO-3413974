# A2 · Fichas Técnicas Diligenciadas (`SIGMAVITAL SGA` — Variante B)
**Evidencia:** Guía 3 · Producto 1 (`G3-P1`) — Artefacto A2  
**Competencia:** 220501094 · **RAP:** 593060-01 (Criterio C2)  
**Aprendiz:** `MAET211` (Carpeta: `G3-P1-estrada`) · **Ficha:** 3413974  
**Parámetros de Escenario Aplicados (Variante B):** `120` usuarios totales · `30` usuarios concurrentes (pico) · `2` sedes (`Base Norte / Sede Central` y `Base Sur`) · `99,5 %` disponibilidad mensual · Tope año 1 `$70.000.000 COP` · TRM `$4.000 COP/USD`.

Todas las fichas utilizan el formato estandarizado de 15 campos definido en [`01-formato-ficha-tecnica.md`](./01-formato-ficha-tecnica.md), garantizando **neutralidad tecnológica estricta** (cero marcas comerciales exigidas como requisito) y coherencia directa con los insumos de `G1`, `G2` y [`Normativa_Proyecto_SGA_Completa.docx`](../../../../../../03-execute/14-week/02-optional-activity/Normativa_Proyecto_SGA_Completa.docx).

---

## 1. Ficha Técnica `FT-SW-01` · Software Propio `SIGMAVITAL (SGA)` v1.0

| Campo | Especificación |
|---|---|
| **1. Código y Versión:** | `FT-SW-01` · `v1.0` |
| **2. Denominación Genérica:** | Plataforma Web Distribuida de Gestión Integral Prehospitalaria y Despacho de Ambulancias (`SIGMAVITAL - SGA`) |
| **3. Categoría / Componente (`G2-P1`):** | Software propio a la medida · Integra los **7 componentes** de `05-vista-componentes.svg` (`Comp_InterfazWebMovil`, `Comp_SeguridadAcceso`, `Comp_NucleoEmergencias`, `Comp_FlotaPersonal`, `Comp_FacturacionCartera`, `Comp_PQRSeInformes`, `Comp_PersistenciaAuditoria`). |
| **4. Descripción y Alcance:** | Sistema de información en arquitectura estricta de **4 capas** (Presentación SPA responsiva, API REST + WebSockets con RBAC, Dominio con patrones GoF `Strategy` y `Facade`, Persistencia relacional ACID en `16` tablas y `22` FK en 3FN) orientado a la recepción de emergencias, clasificación triage, asignación automática (`<= 2 s`) o manual justificada de unidades `TAB`/`TAM`, cierre clínico REPS, facturación inmutable con notas crédito/débito, PQRS pública y auditoría por 5 años para **2 sedes**. |
| **5. Línea Base Tecnológica:** | Edición `v1.0` construida sobre runtime LTS ECMAScript/TypeScript en backend no bloqueante, SPA web responsiva y motor relacional SQL compatible con `PostgreSQL >= 18`. |
| **6. Requisitos y Reglas (`SRS`):** | `RF-001` a `RF-065` (`15` módulos, `11` casos de uso `CU-01`..`CU-11`); serie base `RNF-001` a `RNF-029` (`24` códigos trazados explícitamente en `G1`/`G2`); `RN-001` a `RN-018`. |
| **7. Cantidad y Unidad de Medida:** | **`1` plataforma institucional multi-sede (`2 sedes`, dimensionada para `120` usuarios nominales y `30` usuarios concurrentes pico)** (`= 1 instancia productiva + base de datos unificada con tabla sedes`). |
| **9. Compatibilidad e Interoperabilidad:** | Navegadores compatibles HTML5/TLS 1.3 (Chrome `>= 100`, Edge, Firefox, Safari) en estaciones de escritorio y tabletas/móviles de tripulación; motor relacional compatible `PostgreSQL 18.x` (ACID, `JSONB`, `UUID`, `INET`); protocolo `SMTP STARTTLS (TCP 587)` y contenedorización estándar `OCI/Docker`. |
| **10. Normas y Estándares Aplicables:** | `Ley 1581 de 2012` y `Decreto 1074 de 2015` (datos sensibles), `Ley 23 de 1982` y `Decisión Andina 351 de 1993` (propiedad intelectual de software), `Resolución 3100 de 2019 / Res. 544 de 2023` (habilitación REPS `TAB`/`TAM`), `Ley 1273 de 2009`, `ISO/IEC 25010:2023` e `ISO/IEC 27001:2022`. |
| **11. Licenciamiento / Suministro:** | Desarrollo a la medida con licencia propietaria / cesión patrimonial o licencia institucional exclusiva al cliente tras entrega; integra únicamente librerías abiertas compatibles (`MIT`, `Apache-2.0`, `PostgreSQL License`, `BSD-2-Clause`) debidamente inventariadas en [`04-dimensionamiento-licencias.md`](./04-dimensionamiento-licencias.md). |
| **12. Garantía, Soporte y ANS:** | Garantía de defectos de construcción por **`12 meses`**; disponibilidad mensual comprometida **`>= 99,5 %`** (tope `<= 3,6 h/mes` de caída); soporte técnico post-despliegue de `8 meses` del año 1 para mantener continuidad operativa `24/7`. |
| **13. Neutralidad Tecnológica:** | Al tratarse del software desarrollado a la medida para la entidad contratante, no impone librerías o servicios propietarios atados a un fabricante único; su contenedorización OCI permite portabilidad entre proveedores cloud compatibles Linux x86_64. |
| **14. Referencia Económica (`COP` sin IVA):** | **`$28.850.000 COP`** (esfuerzo de construcción, QA y despliegue según `A6`) + **`$6.280.000 COP`** (capacitación 120 usuarios en 2 sedes y soporte 8 meses año 1). |
| **15. Observaciones de Operación:** | Actualiza el umbral inicial de `RNF-010` (`>= 20`) y `RNF-013` (`>= 97 %`) a las metas superiores de la **Variante B** (`30` usuarios concurrentes pico y `99,5 %` mensual). Requiere segregación estricta por `id_sede` (`Base Norte` y `Base Sur`) sin alterar la unificación de flota. |

#### 8. Características Técnicas Medibles (`FT-SW-01` — `9` Características)
| # | Característica Medible | Valor Requerido | Unidad de Medida | Método y Herramienta de Verificación |
| :-: |---|---|---|---|
| **1** | Latencia del motor de asignación automática (`RNF-009`) | `<= 2,0` | Segundos (`P95`) | Prueba de carga `k6` / `JMeter` sobre `POST /api/emergencias/asignar` bajo 30 hilos simultáneos midiendo cronometría en servidor. |
| **2** | Tiempo de respuesta de consultas operativas críticas (`RNF-008`) | `<= 3,0` | Segundos (`P95`) | Prueba de rendimiento API en consulta de flota `TAB`/`TAM` y cierre formal `CU-05` con datos de `16` tablas indexadas. |
| **3** | Concurrencia simultánea sin degradación (`Variante B` / `RNF-010`) | `>= 30` | Usuarios concurrentes activos | Simulación combinada `30` sesiones `HTTPS` + `Socket.IO` continuas durante `15 min` con `0 %` errores HTTP `5xx`. |
| **4** | Capacidad nominal de usuarios multi-sede (`Variante B`) | `>= 120` | Cuentas registradas (`2` sedes) | Carga de prueba con `120` usuarios repartidos en los `5` roles RBAC y `2` sedes verificada vía consulta SQL `SELECT COUNT(*) FROM usuarios`. |
| **5** | Disponibilidad operativa mensual (`Variante B`) | `>= 99,5` | `%` mensual (`<= 3,6 h/mes` caída) | Sondeo automático cada `60 s` mediante `Prometheus + Blackbox Exporter` sobre `/health` y registro mensual de incidentes. |
| **6** | Robustez de almacenamiento de credenciales (`RNF-001`) | `>= 12` | Cost factor `bcrypt` (o `Argon2id` + sal `>= 16 B`) | Inspección de código del componente `Comp_SeguridadAcceso` y auditoría directa sobre columna `usuarios.password_hash`. |
| **7** | Cifrado integral en tránsito (`RNF-002`) | `100` | `%` conexiones sobre `TLS 1.3` (`HTTPS/WSS`) | Verificación automática con `curl -Iv` / `openssl s_client` comprobando redirección `HTTP 80 -> HTTPS 443` y rechazo `TLS < 1.2`. |
| **8** | Protección automática contra fuerza bruta (`RN-009`) | `5` fallos / `30` min | Intentos / minutos de bloqueo | Prueba funcional automatizada de 5 inicios fallidos consecutivos validando bloqueo en `usuarios.bloqueado_hasta` por `30 min`. |
| **9** | Inmutabilidad y retención de bitácora sanitaria (`RN-010`) | `>= 5` | Años de retención append-only (`JSONB`) | Revisión de privilegios PostgreSQL confirmando `REVOKE UPDATE, DELETE` sobre `auditorias` y prueba de intento de borrado bloqueado. |

---

## 2. Ficha Técnica `FT-SW-02` · Servicio de Bóveda de Respaldo Cifrada y Correo Transaccional

| Campo | Especificación |
|---|---|
| **1. Código y Versión:** | `FT-SW-02` · `v1.0` |
| **2. Denominación Genérica:** | Servicio Administrado de Almacenamiento Externo S3-Compatible para Respaldos Cifrados y Relay de Correo Transaccional SMTP |
| **3. Categoría / Componente (`G2-P1`):** | Servicio en la nube · Soporta `Boveda_Respaldos_30d`, `Servidor_Correo_SMTP` y `Gateway_WebSockets_SMTP` (`06-vista-despliegue.svg` y `05-vista-componentes.svg`). |
| **4. Descripción y Alcance:** | Provee almacenamiento de objetos externo e independiente del VPS principal para almacenar los volcados diarios automatizados (`pg_dump`) cifrados de las `16` tablas del SGA, así como la mensajería transaccional por `SMTP STARTTLS` para recuperación segura de contraseñas (`RF-004`), alertas de vencimiento SOAT/REPS (`RF-011`/`RN-003`), contratos (`RF-047`) y vencimientos de cartera (`RF-033`). |
| **5. Línea Base Tecnológica:** | Protocolo estándar `S3-compatible API` sobre `HTTPS` con cifrado cliente/servidor `AES-256` y relay autenticado `SMTP STARTTLS (RFC 3207 / 587)` con registros `SPF`, `DKIM` y `DMARC`. |
| **6. Requisitos y Reglas (`SRS`):** | `RF-004`, `RF-011`, `RF-033`, `RF-041`, `RF-047`, `RF-056`; `RNF-002`, `RNF-004`, `RNF-021`, `RNF-029`; `RN-003`, `RN-010`, `RN-012`. |
| **7. Cantidad y Unidad de Medida:** | **`1` servicio anual de bóveda externa (`1 TB` capacidad asignada + `1` dominio institucional `.com.co` + cuota `<= 3.000 correos/mes`)** para `12 meses` (escalable a `36 meses`) cubriendo `2 sedes` y `120 usuarios`. |
| **9. Compatibilidad e Interoperabilidad:** | Compatible con herramientas estándar CLI S3 (`rclone`, `aws-cli`), volcados nativos `PostgreSQL 18` (`pg_dump`/`pg_restore`), cifrado GPG/OpenSSL `AES-256` y librerías cliente SMTP estándar de `Node.js`. |
| **10. Normas y Estándares Aplicables:** | `Ley 1581 de 2012` y `Decreto 1074 de 2015` (custodia externa segura de copias con datos clínicos sensibles), `Resolución 3100 de 2019` (preservación documental), `ISO/IEC 27001:2022` (Control A.8.13 Copias de respaldo). |
| **11. Licenciamiento / Suministro:** | Suscripción mensual SaaS por capacidad contratada en bóveda + plan transaccional SMTP + registro anual de dominio DNS (tarifa USD convertida a TRM `$4.000 COP/USD`). |
| **12. Garantía, Soporte y ANS:** | Durabilidad de objetos `>= 99,999999999 %` (11 nueves) o equivalente redundante, disponibilidad SLA `>= 99,9 %` en almacenamiento y soporte `24/7` por consola/ticket ante fallos de acceso API. |
| **13. Neutralidad Tecnológica:** | Cualquier proveedor de almacenamiento de objetos S3-compatible y relay SMTP estándar que cumpla las 7 métricas verificables y mantenga cifrado `AES-256`/`TLS 1.3` es elegible sin atarse a una marca específica. |
| **14. Referencia Económica (`COP` sin IVA):** | **`$333.600 COP/año`** bóveda `1 TB` (`$6,95 USD/mes × $4.000 × 12`) + **`$120.000 COP/año`** dominio institucional + **`$0 COP/año`** capa transaccional SMTP (`<= 3.000` correos/mes) = **`$453.600 COP/año`** (`$1.360.800 COP` a 36 meses). |
| **15. Observaciones de Operación:** | El volcado SQL debe cifrarse localmente antes de transmitirse hacia la bóveda externa. Se ejecuta prueba mensual documentada de restauración (`pg_restore`) para certificar el `RTO <= 4 h`. |

#### 8. Características Técnicas Medibles (`FT-SW-02` — `7` Características)
| # | Característica Medible | Valor Requerido | Unidad de Medida | Método y Herramienta de Verificación |
| :-: |---|---|---|---|
| **1** | Capacidad contratada inicial en bóveda S3 | `>= 1.000` (`1 TB`) | Gigabytes (`GB`) | Consulta de cuota y uso mensual vía CLI S3 o consola administrativa del proveedor. |
| **2** | Retención mínima de copias diarias automatizadas (`RNF-029`) | `>= 30` | Días / copias rotativas (+ historial 5 años anualizado) | Regla de ciclo de vida del bucket + conteo automatizado por script de los últimos 30 archivos diarios cifrados. |
| **3** | Objetivo de punto de recuperación (`RPO`) | `<= 24` | Horas entre respaldos | Verificación automática de la marca temporal (`LastModified`) de cada respaldo ejecutado a las `02:00 a. m.` |
| **4** | Objetivo de tiempo de recuperación (`RTO`) | `<= 4` | Horas máximas de restauración | Simulacro mensual cronometrado de descarga desde bóveda, descifrado y ejecución de `pg_restore` sobre BD limpia. |
| **5** | Cifrado de respaldo en reposo y envío (`RNF-004`) | `256` / `TLS 1.3` | Bits (`AES-256`) / protocolo | Auditoría de headers TLS en carga y verificación de cifrado `GPG/OpenSSL` antes de subir objeto. |
| **6** | Capacidad mínima de mensajería SMTP (`RF-004`, `RF-011`) | `>= 3.000` | Correos transaccionales/mes | Revisión de métrica mensual de envíos del relay (`STARTTLS TCP 587`) frente a los `120` usuarios totales. |
| **7** | Tasa de entrega y disponibilidad de almacenamiento | `>= 99,5` | `%` mensual | Verificación de registros `SPF/DKIM/DMARC` en DNS y reporte de disponibilidad SLA mensual del proveedor. |

---

## 3. Ficha Técnica `FT-HW-01` · Infraestructura Servidor Cloud VPS (`Nodo Proxy + App + BD`)

| Campo | Especificación |
|---|---|
| **1. Código y Versión:** | `FT-HW-01` · `v1.0` |
| **2. Denominación Genérica:** | Servidor Privado Virtual (VPS) Linux Dedicado de Alto Desempeño para Proxy Reverso, Contenedores de Aplicación y Motor PostgreSQL 18 |
| **3. Categoría / Componente (`G2-P1`):** | Hardware / Infraestructura Cloud · Materializa `Nodo_Proxy_Reverso`, `Nodo_Aplicacion_Docker` y `Nodo_Datos_Respaldo` (`06-vista-despliegue.svg`). |
| **4. Descripción y Alcance:** | Recurso de cómputo virtualizado con virtualización completa (KVM o equivalente) y almacenamiento SSD NVMe destinado a ejecutar de forma aislada los contenedores Nginx (terminación TLS 1.3), backend Node.js/TypeScript + Socket.IO, workers cron (`REPS`/mora), Prometheus/Grafana y el motor PostgreSQL 18.x conectado únicamente por red privada Docker/VPC (sin exposición pública del puerto `5432`). |
| **5. Línea Base Tecnológica:** | Virtualización hardware `x86_64` con kernel Linux LTS (`Ubuntu 22.04` / `24.04 LTS`), almacenamiento sólido NVMe y red privada con IPv4 dedicada. |
| **6. Requisitos y Reglas (`SRS`):** | `RNF-002`, `RNF-004`, `RNF-006`, `RNF-008`, `RNF-009`, `RNF-010`, `RNF-013`, `RNF-015`, `RNF-022`, `RNF-029`. |
| **7. Cantidad y Unidad de Medida:** | **`1` servidor VPS productivo** (`= MAX(1; REDONDEAR.MAS(30 concurrentes / 30; 0))` instancias de `>= 4 vCPU` y `16 GB RAM`) contratado por **`12 meses`** iniciales (proyectado a **`36 meses`**). |
| **9. Compatibilidad e Interoperabilidad:** | Compatible con Linux `64 bits` (`Ubuntu LTS`), motor de contenedores `Docker Engine CE (OCI)` y `Docker Compose`, certificados `Let's Encrypt TLS 1.3`, `PostgreSQL 18.x` y firewall `UFW`/`iptables` + `Fail2Ban`. |
| **10. Normas y Estándares Aplicables:** | `ISO/IEC 25010:2023` (Eficiencia y Fiabilidad `99,5 %`), `ISO/IEC 27001:2022` (Seguridad en comunicaciones y redes), `Ley 1581 de 2012` (segregación de acceso a BD de salud), `Ley 1273 de 2009` (mitigación DDoS/intrusión). |
| **11. Licenciamiento / Suministro:** | Arrendamiento mensual/anual IaaS/VPS (precios de mercado en USD convertidos a **TRM `$4.000 COP/USD`**), sin costo adicional por licencias de hipervisor ni sistema operativo Ubuntu LTS. |
| **12. Garantía, Soporte y ANS:** | SLA mínimo garantizado de infraestructura y red **`>= 99,5 %` mensual**; reemplazo automático de hardware subyacente ante fallos físicos; soporte técnico de infraestructura `24/7`. |
| **13. Neutralidad Tecnológica:** | **No se exige marca comercial de proveedor cloud ni de procesador específico**; cualquier proveedor VPS/Cloud (p. ej. infraestructura KVM, Lightsail o Droplet) que satisfaga las 8 características medibles y el SLA `99,5 %` es plenamente apto. |
| **14. Referencia Económica (`COP` sin IVA):** | **`$623.520 COP`** primer año (`$12,99 USD/mes × $4.000 TRM × 12` en ciclo de contratación vigente) y **`$2.638.560 COP`** acumulados a `36 meses` (contemplando tarifa de renovación estándar `$28,99 USD/mes` en el tercer año). |
| **15. Observaciones de Operación:** | El puerto `5432/TCP` de PostgreSQL debe permanecer estrictamente ligado a `127.0.0.1` o a la subred Docker interna sin exposición a internet. Requiere monitoreo activo `Prometheus` de CPU (`< 75 %`), RAM (`< 80 %`) y disco (`< 80 %`). |

#### 8. Características Técnicas Medibles (`FT-HW-01` — `8` Características)
| # | Característica Medible | Valor Requerido | Unidad de Medida | Método y Herramienta de Verificación |
| :-: |---|---|---|---|
| **1** | Capacidad de cómputo dedicada/virtual | `>= 4` | `vCPU` arquitectura `x86_64` (`>= 2,4 GHz`) | Ejecución de `lscpu` y monitoreo de tiempo *CPU steal* `< 5 %` bajo prueba de carga concurrente. |
| **2** | Memoria RAM disponible | `>= 16` | Gigabytes (`GB`) dedicados | Verificación mediante comando `free -h` confirmando `>= 15.5 GiB` útiles para contenedores y buffers PostgreSQL. |
| **3** | Almacenamiento de estado sólido rápido | `>= 200` | Gigabytes (`GB`) `SSD NVMe` | Verificación `df -h` + prueba de lectura/escritura secuencial y aleatoria (`fio` `>= 15.000 IOPS`). |
| **4** | Transferencia de datos mensual e interfaz de red | `>= 4` (`>= 1 Gbps`) | Terabytes (`TB/mes`) / `Gbps` puerto | Medición de capacidad de enlace y conteo de consumo mensual en el panel de telemetría del proveedor. |
| **5** | Disponibilidad mensual garantizada por infraestructura | `>= 99,5` | `%` mensual (`<= 3,6 h/mes` indisponibilidad) | Sondeo sintético externo continuo y revisión contractual de métricas SLA del proveedor elegido. |
| **6** | Exposición mínima de puertos y aislamiento de BD (`RNF-002`) | `<= 2` públicos (`80/443`) | Puertos TCP abiertos hacia Internet | Auditoría periódica externa con `nmap -Pn` confirmando cierre total de puertos `5432` (PostgreSQL) y `3000` (API interna). |
| **7** | Latencia de red hacia Colombia | `<= 95` | Milisegundos (`ms` promedio ICMP/HTTPS) | Medición continua desde las `2 sedes` en Colombia hacia el nodo DMZ Edge (centros de datos costa este EE. UU. / LATAM). |
| **8** | Frecuencia mínima de instantáneas (*snapshots*) locales/de nodo | `>= 1` | Snapshot semanal automático del servidor | Revisión del historial automático de snapshots semanales del servidor independiente del respaldo SQL diario (`FT-SW-02`). |

---

## 4. Ficha Técnica `FT-HW-02` · Hardware Estación de Despacho en Sedes (`Nodo_Cliente_WebMovil`)

| Campo | Especificación |
|---|---|
| **1. Código y Versión:** | `FT-HW-02` · `v1.0` |
| **2. Denominación Genérica:** | Estación de Cómputo Todo-en-Uno (All-in-One) para Puestos de Despacho, Monitoreo `24/7` y Gestión Administrativa/Facturación |
| **3. Categoría / Componente (`G2-P1`):** | Hardware físico de usuario final · Materializa los puestos fijos de `Nodo_Cliente_WebMovil` en sedes (`06-vista-despliegue.svg` y Mockups `P-01`/`P-02`). |
| **4. Descripción y Alcance:** | Equipo de cómputo integrado (pantalla FHD panorámica + unidad de procesamiento silenciosa + teclado/mouse ergonómicos) destinado a operar de forma continua el tablero en tiempo real de emergencias WebSockets (`P-01`), la validación de despachos manuales (`P-02`) y los módulos de facturación, proveedores y PQRS en las **2 sedes operativas**. |
| **5. Línea Base Tecnológica:** | Equipos de línea comercial/empresarial vigente con procesador multicore moderno, memoria `16 GB`, almacenamiento `SSD NVMe` y pantalla integrada IPS/VA de alta visibilidad continua. |
| **6. Requisitos y Reglas (`SRS`):** | `RF-009`, `RF-021`, `RF-022`, `RF-023`, `RF-028`, `RF-029`, `RF-030`..`RF-044`; `RNF-008`, `RNF-016`, `RNF-017`, `RNF-023`. |
| **7. Cantidad y Unidad de Medida:** | **`4` estaciones físicas** (`= 2 estaciones por sede × 2 sedes`: 1 puesto de Coordinación Operativa 24/7 + 1 puesto Administrativo/Facturación/PQRS por sede en `Base Norte` y `Base Sur`). *(Las terminales móviles en ambulancia operan con dispositivos preexistentes de las unidades bajo HTML5/HTTPS sin requerir compra en este presupuesto).* |
| **9. Compatibilidad e Interoperabilidad:** | Compatible con sistemas operativos estándar de escritorio (`Linux Ubuntu 24.04 LTS Desktop` sin costo de licencia o `Windows 11` OEM si el equipo incluye licencia de fábrica), navegadores web `Chrome >= 100` / `Edge` / `Firefox`, redes Gigabit Ethernet `IEEE 802.3ab` y estándares `Wi-Fi 5/6`. |
| **10. Normas y Estándares Aplicables:** | `ISO/IEC 25010:2023` (Usabilidad y Compatibilidad en operación continua), `ISO/IEC 27001:2022` (Control de puestos de usuario final y bloqueo por inactividad), ergonomía visual en centrales `24/7`. |
| **11. Licenciamiento / Suministro:** | Compra directa de activo físico (pago único en Año 1) con garantía del distribuidor/fabricante y protección adicional con licencia Endpoint/Antivirus (`A4`). |
| **12. Garantía, Soporte y ANS:** | Garantía comercial mínima de **`12 meses`** en Colombia por defectos de fábrica, con disponibilidad de reemplazo o atención técnica en un plazo no mayor a **`48 horas hábiles`**. |
| **13. Neutralidad Tecnológica:** | **No se exige marca comercial ni fabricante específico**; cualquier estación Todo-en-Uno o escritorio compacto con pantalla que cumpla las 8 características medibles es válida (en `B1` se evalúan alternativas equivalentes reales del mercado colombiano). |
| **14. Referencia Económica (`COP` sin IVA):** | **`$2.057.983 COP`** base sin IVA por unidad (derivado de precio de mercado con IVA incluido `$2.449.000 COP / 1,19`) $\rightarrow$ Total `4` estaciones: **`$8.231.932 COP`** sin IVA (pago único Año 1). |
| **15. Observaciones de Operación:** | Cada estación debe contar en sede con toma eléctrica regulada (UPS existente en sede) y bloqueo automático de pantalla a los `15 min` de inactividad en coherencia con `RF-003`. |

#### 8. Características Técnicas Medibles (`FT-HW-02` — `8` Características)
| # | Característica Medible | Valor Requerido | Unidad de Medida | Método y Herramienta de Verificación |
| :-: |---|---|---|---|
| **1** | Procesamiento multi-núcleo de estación | `>= 6` (`>= 12` hilos) | Núcleos físicos (`>= 3,0 GHz` turbo) | Inspección física en BIOS/OS (`msinfo32` / `wmic cpu`) al recibir equipos en sede. |
| **2** | Memoria RAM instalada | `>= 16` | Gigabytes (`GB` DDR4/DDR5) | Verificación en administrador de sistema confirmando `16 GB` reconocidos antes de entrega a sede. |
| **3** | Unidad de almacenamiento principal | `>= 512` | Gigabytes (`GB`) `SSD NVMe` | Inspección de disco (`CrystalDiskInfo` / `Get-PhysicalDisk`) comprobando interfaz NVMe y estado `100 %` saludable. |
| **4** | Pantalla panorámica integrada para tablero `P-01` | `>= 23,8` (`1920x1080`) | Pulgadas / resolución mínima (`Full HD`) | Medición de especificaciones y comprobación visual del tablero SGA sin desplazamiento horizontal (`scroll`). |
| **5** | Conectividad de red cableada e inalámbrica | `>= 1.000` Ethernet + `Wi-Fi 5/6` | `Mbps` RJ-45 / estándar IEEE inalámbrico | Prueba de enlace cableado Gigabit contra switch de sede y verificación de conectividad Wi-Fi de respaldo. |
| **6** | Eficiencia de consumo eléctrico | `<= 90` | Watts (`W`) promedio nominal | Revisión de etiqueta de fuente/adaptador de energía y hoja técnica oficial del fabricante. |
| **7** | Compatibilidad con navegador y WebSockets SGA | `<= 5,0` | Segundos de carga inicial tablero `P-01` | Prueba funcional abriendo `SIGMAVITAL` en Chrome/Edge verificando recepción en vivo de eventos Socket.IO. |
| **8** | Cobertura de garantía en territorio colombiano | `>= 12` | Meses de garantía oficial | Validación de factura comercial y certificado de garantía vigente emitido por tienda/fabricante autorizado en Colombia. |

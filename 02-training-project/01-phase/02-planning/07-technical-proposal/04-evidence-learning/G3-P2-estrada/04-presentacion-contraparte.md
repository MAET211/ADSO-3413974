# B4 · Presentación a la Contraparte y Guion de Negociación (`SIGMAVITAL SGA`)
**Evidencia:** Guía 3 · Producto 2 (`G3-P2`) — Artefacto B4  
**Competencia:** 220501094 · **RAP:** 593061-03 (Criterio C4)  
**Presentador:** `@MAET211` · **Contraparte Objetivo:** Cliente / Gerencia de Operaciones IPS (`2` sedes: `Base Norte` y `Base Sur`)  
**Duración estimada del guion:** **`10 minutos`** (`10` diapositivas estructuradas) · **Escenario:** **Variante B** (`$70.000.000 COP` tope Año 1).

---

## 1. Estrategia y Propósito de la Negociación (Declaración Previa)

| Elemento de Negociación | Definición Numérica y Estratégica para `SIGMAVITAL (SGA)` (`v1.0`) |
|---|---|
| **Objetivo Principal** | Aprobar la propuesta integral de implantación de `SIGMAVITAL (SGA)` (`15` módulos / `65` RF, `2` sedes, `120` usuarios, `30` concurrentes, SLA `>= 99,5 %`) en `16` semanas dentro del tope de `$70.000.000 COP`. |
| **Posición Ideal (`Apertura`)** | Cierre en **`$66.422.355 COP` IVA incluido** (margen `12 %`, `16` semanas de implementación + `8` meses de soporte Año 1, pagos `30/30/25/15`, uso estándar de Grafana aislado internamente y `RTO <= 4 h`). |
| **Posición Mínima Aceptable (`Reserva`)** | Aceptar ajustes técnicos puntuales hasta un techo comercial de **`$69.000.000 COP` con IVA** (respetando el tope `$70M` de Variante B) o ajustar margen mínimo al `9 %` (`~$64,2M` con IVA) únicamente si se acotan módulos de soporte o se mantiene la infraestructura en `Hostinger KVM 4 + B2`. Nunca reducir `RNF-009 (<= 2 s)`, auditoría `5 años`, ni validaciones REPS obligatorias. |
| **MAPAN (`BATNA` — Mejor Alternativa a un Acuerdo)** | Si el cliente exige condiciones inferiores al mínimo sostenible o un clúster multi-región `99,9 %` bajo tope `$70M`, ofrecer una **Fase Piloto Núcleo Crítico (`MVP Despacho + Flota + Cierre REPS + Factura`)** para `1` sede o licenciamiento SaaS recurrente mensual sin compra de hardware Todo-en-Uno, evitando asumir pérdidas operativas o incumplir garantías REPS. |

---

## 2. Guion de Presentación (`10` Diapositivas · `10 Minutos` en Orden del Interés del Cliente)

### Diapositiva 1 · Portada y Propósito (`0:00 – 0:45`)
* **Mensaje clave:** Presentación de la propuesta `SIGMAVITAL (SGA)` para transformar la coordinación de ambulancias `TAB`/`TAM` en `Base Norte` y `Base Sur` con respuesta de despacho en `<= 2 segundos`, cumplimiento legal REPS y control total del presupuesto Año 1.

### Diapositiva 2 · El Problema Operativo y Riesgo Actual (`0:45 – 1:45`)
* **Contenido:** Hoy los despachos por radio/Excel generan pérdida de trazabilidad entre `Base Norte` y `Base Sur`, riesgo de enviar unidades con SOAT o habilitación REPS vencidos, demoras superiores a varios minutos y exposición de datos sensibles de pacientes (`Ley 1581 de 2012`).

### Diapositiva 3 · Beneficios Directos para la Operación y Gerencia (`1:45 – 2:45`)
* **Beneficios cuantificables:** Despacho algorítmico `<= 2 s` (`RNF-009`), `0` ambulancias despachadas con documentos vencidos (`RN-003`), cierre clínico 100 % conforme a `Resolución 3100 de 2019` (`RN-005`), facturación inmutable desde el minuto cero del cierre (`RN-014`) y bitácora auditable de `5` años.

### Diapositiva 4 · La Solución `SIGMAVITAL (SGA)` y Pantallas Críticas (`2:45 – 3:45`)
* **Contenido:** Plataforma web y móvil en `4` capas para `120` usuarios RBAC (`5` roles + consulta pública PQRS) y `30` usuarios concurrentes pico, con tablero georreferenciado `Socket.IO` en vivo (`P-01`), justificación auditada de cambios manuales (`P-02`) y cierre REPS con liberación y factura concurrente (`P-03`).

### Diapositiva 5 · Arquitectura, Seguridad y Cumplimiento Legal (`3:45 – 4:45`)
* **Contenido:** Presentación del diagrama [`03-arquitectura-despliegue-sga.svg`](./03-arquitectura-despliegue-sga.svg): Nginx `TLS 1.3`, VPS Docker aislado (`Hostinger KVM 4`), `PostgreSQL 18` (`16` tablas `3FN`, `22` FK) en subred privada sin exposición externa y respaldos diarios cifrados `AES-256` en `Backblaze B2` (`1 TB`). Cumplimiento verificado de `Ley 1581/2012`, `Decreto 1074/2015`, `Ley 1273/2009`, `Ley 23/1982` y `Decisión Andina 351/1993`.

### Diapositiva 6 · Comparativo de Proveedores y Eficiencia Económica (`4:45 – 5:45`)
* **Cifras exactas (`B1`):** Demostración del ahorro de **`$11.768.640 COP`** a `36` meses en nube eligiendo `Hostinger KVM 4 + Backblaze B2` (`$3.999.360`) frente a AWS Lightsail (`$15.768.000`), y de **`$843.364 COP`** en las `4` estaciones `Lenovo AIO 16GB/512GB` (`$9.371.932` TCO 36m) frente a HP 24-cr (`$10.215.296`).

### Diapositiva 7 · Inversión Total y Presupuesto Año 1 (`5:45 – 6:45`)
* **Cifras exactas (`B2 v1.0`):**
  * Costo Base Categorías 1..5 (`780 h` desarrollo/QA + `4` estaciones + VPS/B2/EDR + capacitación/soporte): **`$44.819.052 COP`**.
  * Reserva de Contingencia (`R1..R5`): **`$4.300.000 COP` (`9,59 %`)**.
  * Margen comercial `12 %`: **`$6.698.053 COP`** $\rightarrow$ Precio Neto: **`$55.817.105 COP`**.
  * IVA (`19 %` al final): **`$10.605.250 COP`** $\rightarrow$ **TOTAL LLAVE EN MANO AÑO 1 CON IVA: `$66.422.355 COP`** (**`$3.577.645 COP` por debajo del tope `$70M`**).

### Diapositiva 8 · Cronograma de `16` Semanas e Hitos (`6:45 – 7:45`)
* **Contenido:** Ruta crítica en `12` tareas (`16` semanas / `4` meses de construcción hasta Go-Live + `8` meses de soporte incluido), hitos verificables en Semanas `1`, `8`, `14` y `16` con esquema de pagos `30 / 30 / 25 / 15 %`.

### Diapositiva 9 · Gestión de Riesgos, Garantía y Niveles de Servicio (`7:45 – 8:45`)
* **Contenido:** `6` riesgos analizados (`5` cubiertos con reserva = `$4.300.000`), garantía de `12` meses en software y hardware, SLA operativo **`>= 99,5 %` mensual**, **`RPO <= 24 h`** y **`RTO <= 4 h`** (con apertura para ajustar parámetros críticos en mesa de validación).

### Diapositiva 10 · Objeciones Previstas, Siguientes Pasos y Cierre (`8:45 – 10:00`)
* **Cierre:** Invitación a revisar objeciones técnicas, confirmar ajustes prioritarios en el Acta (`B5`), definir responsables de validación por parte de la IPS y firmar el acta de inicio para arrancar la Semana `1`.

---

## 3. Objeciones Anticipadas de la Contraparte y Respuesta Preparada (`4` Objeciones `>= 3`)

| # | Objeción Probable del Cliente | Argumento Técnico y Económico de Respuesta |
| :-: |---|---|
| **1** | *«¿Por qué usar software de monitoreo como Grafana (`AGPLv3`) si nuestra área jurídica exige cero dependencias con licencias copyleft fuertes?»* | «Excelente observación preventiva: ya identificamos la licencia `AGPLv3` de Grafana en nuestro inventario (`A4`). En la arquitectura base corre aislado para administración interna sin exponerse ni modificarse; sin embargo, si prefieren eliminar por completo el componente `AGPLv3`, podemos reemplazarlo por un módulo de métricas propio en `React + Recharts (MIT)` por **`+$1.152.000 COP` base** (`32 h` Frontend dentro de la holgura de `T07`, sin retrasar las `16` semanas), manteniendo el precio final aún por debajo del tope `$70M`.» |
| **2** | *«Un `RTO` de `4 horas` nos parece amplio ante una caída grave del servidor; ¿podemos bajarlo a `<= 2 horas`?»* | «Sí es viable técnicamente: automatizando el aprovisionamiento de contenedores e infraestructura como código (`IaC Docker + scripts de recuperación desatendida pg_restore`) mediante **`+10 horas` DevOps (`+$440.000 COP` base)** en paralelo al cierre QA, garantizamos **`RTO <= 2 horas`** en el ANS sin alterar las `16` semanas de entrega y permaneciendo debajo de los `$70.000.000`.» |
| **3** | *«¿Por qué no montamos desde el Día 1 un clúster multi-región activo-activo de `99,9 %` de disponibilidad en AWS o Azure?»* | «Según nuestros cálculos comparativos (`B1`), un esquema multi-zona activo-activo con bases administradas elevaría la factura cloud a más de `$15M–$25M` anuales y añadiría complejidad de sincronización distribuida que dispararía el presupuesto por encima de **`$90.000.000 COP`**, rompiendo el tope de `$70M`. Con `Hostinger KVM 4 + Backblaze B2` alcanzamos `>= 99,5 %` mensual (`<= 3,6 h/mes`) cumpliendo las normas REPS a un cuarto del costo.» |
| **4** | *«¿Qué pasa si después del despliegue necesitamos agregar una tercera sede o nuevas ambulancias?»* | «La base de datos PostgreSQL 18 ya incorpora la entidad `sedes` normalizada en 3FN y `ambulancias` con discriminador `TAB/TAM`; registrar una nueva sede o móviles adicionales es una acción administrativa nativa por interfaz RBAC sin necesidad de reprogramar código ni reestructurar tablas.» |

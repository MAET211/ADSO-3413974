# A1 · Formato Oficial de Ficha Técnica del Proyecto SIGMAVITAL (SGA)
**Evidencia:** Guía 3 · Producto 1 (`G3-P1`) — Artefacto A1  
**Competencia:** 220501094 · **RAP:** 593060-01 (Criterio C1)  
**Aprendiz:** `MAET211` (Carpeta: `G3-P1-estrada`) · **Ficha:** 3413974  
**Proyecto:** Sistema Gestor de Ambulancias **`SIGMAVITAL (SGA)`** · **Variante B** (`120` usuarios totales, `30` concurrentes, `2` sedes, `99,5 %` disponibilidad, tope `$70.000.000 COP`)

---

## 1. Estándar Metodológico Base del Formato

Este formato propio de ficha técnica adapta y combina los lineamientos de:
* **ISO/IEC/IEEE 29148:2018** (sucesor de **IEEE Std 830**) para especificación estructurada, inequívoca y verificable de requisitos de sistema, restricciones e interoperabilidad.
* **ISO/IEC 25010:2023 (*SQuaRE — Product Quality Model*)** para la clasificación objetiva de características medibles (eficiencia de desempeño, compatibilidad, usabilidad, fiabilidad, seguridad y mantenibilidad).
* **Principio de Neutralidad Tecnológica (Ley 80 de 1993 / Guía TI SENA):** prohíbe exigir marcas comerciales o fabricantes específicos como requisito habilitante, admitiendo referencias únicamente bajo compatibilidad técnica justificada.

---

## 2. Definición de Campos Obligatorios del Formato (`15` Campos)

Todas las fichas diligenciadas en [`02-fichas-tecnicas.md`](./02-fichas-tecnicas.md) deben completar obligatoriamente los **15 campos estructurales** definidos a continuación (superando el mínimo de 12 exigido en `Rubricas_G3.md`):

| # | Nombre del Campo | Propósito y Regla de Diligenciamiento |
| :-: |---|---|
| **1** | **Código de Ficha y Versión** | Identificador único trazable (`FT-SW-xx` para software/servicio o `FT-HW-xx` para hardware/infraestructura) y versión vigente (`v1.0`). |
| **2** | **Denominación Técnica Genérica** | Nombre descriptivo neutral del componente sin mencionar marcas comerciales como requisito. |
| **3** | **Categoría y Nodo / Componente (`G2-P1`)** | Clasificación (`Software propio`, `Servicio en la nube`, `Infraestructura Cloud`, `Hardware físico`) y enlace directo al diagrama de arquitectura/componentes/despliegue de `G2-P1`. |
| **4** | **Descripción Técnica y Alcance en SIGMAVITAL (SGA)** | Rol operativo que cumple el elemento dentro del flujo prehospitalario (`TAB`/`TAM`, triage, despacho, monitoreo o auditoría). |
| **5** | **Línea Base / Vigencia Tecnológica** | Nivel de versión o generación mínima soportada (por ejemplo LTS vigente o arquitectura x86_64/ARM actual). |
| **6** | **Requisitos (`RF` / `RNF`) y Reglas (`RN`) Vinculados** | Identificadores exactos del SRS (`RF-001`..`RF-065`, `RNF-001`..`RNF-029`, `RN-001`..`RN-018`) que este artefacto satisface. |
| **7** | **Cantidad Dimensionada y Unidad de Medida** | Cantidad numérica exacta, unidad de medida (licencias, nodos, equipos, TB, meses) y fórmula de derivación desde la **Variante B**. |
| **8** | **Especificaciones y Características Medibles** | Tabla de **6 o más atributos medibles** con estructura estricta: `Característica | Valor Requerido | Unidad de Medida | Método y Herramienta de Verificación`. **Prohibido usar adjetivos vagos** («rápido», «potente», «alta calidad»). |
| **9** | **Compatibilidad e Interoperabilidad** | Protocolos abiertos, formatos de datos, protocolos de red o interfaces estándar con los que debe operar (único espacio donde se citan estándares/plataformas compatibles por necesidad técnica). |
| **10** | **Normas y Estándares Aplicables** | Referentes legales (`Ley 1581/2012`, `Decreto 1074/2015`, `Ley 23/1982`, `Decisión Andina 351/1993`, `Resolución 3100/2019`, `Ley 1273/2009`) y estándares técnicos (`ISO/IEC 25010:2023`, `ISO/IEC 27001:2022`). |
| **11** | **Esquema de Licenciamiento o Suministro** | Tipo de licencia (propietaria/a la medida, libre permisiva MIT/Apache/BSD/PostgreSQL, SaaS o adquisición de activo) y obligaciones clave. |
| **12** | **Garantía, Soporte y ANS Mínimos** | Cobertura temporal de garantía (mínimo 12 meses en hardware), ventanas de soporte y métricas exigibles (disponibilidad, RTO/RPO, tiempos de atención). |
| **13** | **Restricciones de Neutralidad Tecnológica** | Declaración expresa de aceptación de cualquier proveedor o fabricante que demuestre cumplimiento medible de las características del campo 8. |
| **14** | **Referencia Económica Preliminar** | Costo unitario y total de referencia en pesos colombianos (**COP sin IVA**; si el mercado cotiza en USD se aplica la **TRM oficial de `$4.000 COP/USD`**), enlazado con `A6` y `B2`. |
| **15** | **Observaciones de Despliegue y Mantenimiento** | Requisitos físicos, eléctricos, ambientales, de ciberseguridad o ciclo de vida requeridos para la operación continua `24/7` en las **2 sedes**. |

---

## 3. Plantilla Maestra Reutilizable (Estructura Base)

```markdown
### Ficha Técnica [FT-XX-00] · [Denominación Genérica]
| Campo | Especificación |
|---|---|
| **1. Código y Versión:** | `FT-XX-00` · `v1.0` |
| **2. Denominación Genérica:** | [Nombre neutral] |
| **3. Categoría / Componente (G2-P1):** | [Categoría] · [Componente/Nodo] |
| **4. Descripción y Alcance:** | [Descripción operativa en SIGMAVITAL SGA] |
| **5. Línea Base Tecnológica:** | [Especificación de vigencia] |
| **6. Requisitos y Reglas (`SRS`):** | [`RF-xxx`, `RNF-xxx`, `RN-xxx`] |
| **7. Cantidad y Unidad de Medida:** | [Cantidad + unidad + derivación desde Variante B] |
| **9. Compatibilidad e Interoperabilidad:** | [Protocolos y plataformas compatibles] |
| **10. Normas y Estándares Aplicables:** | [Leyes y normas ISO/sector aplicables] |
| **11. Licenciamiento / Suministro:** | [Modelo y obligaciones] |
| **12. Garantía, Soporte y ANS:** | [Cobertura y métricas objetivo] |
| **13. Neutralidad Tecnológica:** | No exige marca comercial específica; admite equivalentes verificables. |
| **14. Referencia Económica (`COP` sin IVA):** | [Valor de referencia ligado a A6/B2] |
| **15. Observaciones de Operación:** | [Notas de despliegue en Base Norte / Base Sur y mantenimiento] |

#### 8. Características Técnicas Medibles (Mínimo 6)
| # | Característica Medible | Valor Requerido | Unidad de Medida | Método y Herramienta de Verificación |
| :-: |---|---|---|---|
| 1 | ... | ... | ... | ... |
```

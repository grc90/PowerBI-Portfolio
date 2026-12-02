# Power BI Portfolio — Gregorio Ruiz

Portfolio de proyectos de análisis de datos y Business Intelligence, centrado en Power BI.
*Data analysis & Business Intelligence portfolio, focused on Power BI.*

## Sobre mí / About me

**ES** — Analista con background en marketing y más de una década transformando datos en decisiones. Experiencia construyendo dashboards, automatizando reportes y midiendo KPIs (ROI, CAC, CPL) con Excel, Power BI, Looker Studio y SQL. Orientado a resultados, con foco en storytelling de datos para negocio.

**EN** — Analyst with a marketing background and over a decade turning data into decisions. Experienced in building dashboards, automating reports, and tracking KPIs (ROI, CAC, CPL) using Excel, Power BI, Looker Studio, and SQL. Results-driven, with a focus on data storytelling for business.

**Ubicación / Location:** Barcelona, España. Disponibilidad presencial e híbrido en Barcelona, remoto en EMEA. · *Available on-site/hybrid in Barcelona, remote across EMEA.*

## Estado del portfolio / Portfolio status

**ES** — El primer proyecto (Maven Marketing) está completo: pipeline de Power Query, modelo estrella, medidas DAX y un reporte de 4 páginas, todo versionado en formato PBIP y documentado. El segundo (Customer Churn) también está completo, con la misma estructura. Los otros dos son carpetas reservadas sin contenido aún.

**EN** — The first project (Maven Marketing) is complete: Power Query pipeline, star schema model, DAX measures, and a 4-page report, all versioned in PBIP format and documented. The second (Customer Churn) is complete too, with the same structure. The other two are placeholder folders with no content yet.

## Proyectos / Projects

| Proyecto | Carpeta | Estado | Notas |
|---|---|---|---|
| Maven Marketing | [`01_Maven_Market/`](./01_Maven_Market/) | ✅ Completo | Modelo estrella, medidas DAX y reporte de 4 páginas en PBIP, con documentación y conclusiones |
| Customer Churn | [`02_Customer_Churn/`](./02_Customer_Churn/) | ✅ Completo | Dataset IBM Telco (7,043 clientes); modelo, medidas DAX y reporte de 4 páginas en PBIP, con documentación y conclusiones |
| Supply Chain | [`03_Supply_Chain/`](./03_Supply_Chain/) | 📁 Reservado | Carpeta creada, sin contenido aún |
| Marketing Analytics | [`04_Marketing_Analytics/`](./04_Marketing_Analytics/) | 📁 Reservado | Carpeta creada, sin contenido aún |

---

## 01 — Maven Marketing

![Executive Summary](./01_Maven_Market/images/overview.png)

- **Objetivo:** Analizar los datos de 2,240 clientes de una campaña de marketing (segmentación, rendimiento de canales y campañas, y desempeño de productos) para responder un set concreto de preguntas de negocio con un modelo de datos y un dashboard en Power BI.
- **Fuente / atribución:** El dataset (`data/raw/Marketing Campaign.xlsx`) y el brief original ([`docs/Project Brief - Marketing Campaign.pdf`](./01_Maven_Market/docs/Project%20Brief%20-%20Marketing%20Campaign.pdf)) provienen de un caso de estudio público desarrollado originalmente por **Shahid Khan** ([LinkedIn](https://www.linkedin.com/in/shahid-khan-791b78239/), [Kaggle](https://www.kaggle.com/shahidkhan01174)). Este proyecto retoma ese dataset para construir un modelo y un análisis propios, incluyendo una revisión crítica de algunas conclusiones del brief original (ver [`docs/04_business_questions.md`](./01_Maven_Market/docs/04_business_questions.md)).
- **Dataset:** 2,240 clientes × 28 columnas (hoja `marketing_data`), con demografía, gasto por categoría de producto, respuesta a 6 campañas y compras por canal (Web/Catálogo/Tienda).
- **Power Query:** Pipeline en dos capas: staging con todas las correcciones de calidad y capa de modelo que arma el esquema estrella. Ver [`docs/06_power_query.md`](./01_Maven_Market/docs/06_power_query.md).
- **Modelo de datos:** Esquema estrella/constelación propio (`Dim_Customer`, `Fact_Spend`, `Fact_Channel`, `Fact_Campaign`, `Dim_Campaign`, `Dim_Date`), con la justificación de cada decisión de diseño. Ver [`docs/05_data_model.md`](./01_Maven_Market/docs/05_data_model.md).
- **Limpieza de datos:** `Income` en 0 (24 filas) y un outlier de $666,666, `Year_Birth` implausible (3 filas), normalización de `Marital_Status`. 2,240 filas retenidas, 0 eliminadas. Ver [`docs/03_data_quality.md`](./01_Maven_Market/docs/03_data_quality.md).
- **Medidas DAX:** Ver [`docs/07_dax_measures.md`](./01_Maven_Market/docs/07_dax_measures.md).
- **Reporte (4 páginas):** Executive Summary, Customer Segmentation, Campaign & Channel Performance y Product Performance.

**KPIs (total de la base, sin filtros):**

| KPI | Valor |
|---|---|
| Clientes | 2,240 |
| Gasto total (2 años) | $1,356,988 |
| Gasto promedio por cliente | $606 |
| Tasa de respuesta (6 campañas) | 7.45% |
| Última campaña vs promedio histórico | 14.91% vs 5.96% |
| Clientes que aceptaron al menos una campaña | 27.19% |

**Hallazgos principales:**

- La última campaña rinde unas 2.5× más que el promedio histórico; la Campaña 2 (1.34%) es la más débil.
- Solo el 27% de los clientes respondió alguna vez a una campaña: el alcance es el problema principal.
- El ingreso es el mejor predictor de respuesta (16.55% en ingresos altos vs 2.94% en bajos), y tener hijos en casa la reduce unas 3× incluso dentro del mismo tramo de ingreso.
- El Catálogo vende menos en volumen, pero es donde compran los clientes de mayor valor, así que no está claro que esté "rindiendo poco".

**Key findings:**

- The last campaign performs about 2.5× better than the historical average; Campaign 2 (1.34%) is the weakest.
- Only 27% of customers ever responded to a campaign: reach is the main problem.
- Income is the strongest predictor of response (16.55% for high income vs 2.94% for low), and having children at home cuts it by about 3×, even within the same income bracket.
- Catalogue sells less by volume, but it's where the highest-value customers buy, so it's not clear it's actually "underperforming".

Conclusiones completas en [`docs/09_conclusions.md`](./01_Maven_Market/docs/09_conclusions.md) y limitaciones en [`docs/08_limitations.md`](./01_Maven_Market/docs/08_limitations.md).

- **Herramientas:** Power BI (Power Query, modelado, DAX, diseño de reportes), formato PBIP (modelo en TMDL + reporte en PBIR, versionable en git).
- **Cómo visualizarlo:** Ver las capturas en [`01_Maven_Market/images/`](./01_Maven_Market/images/) o abrir `01_Maven_Market/powerbi/maven_market.pbip` con [Power BI Desktop](https://powerbi.microsoft.com/desktop/). Detalle completo en el [README del proyecto](./01_Maven_Market/README.md).

## 02 — Customer Churn

![Executive Summary](./02_Customer_Churn/images/01.executive-summary.png)

- **Objetivo:** Analizar 7,043 clientes de una operadora de telecomunicaciones para encontrar dónde se concentra el churn, cuánto ingreso mensual se pierde y qué segmentos priorizar para retención.
- **Fuente / atribución:** Dataset **Telco Customer Churn** de IBM (datos de muestra ficticios), publicado en [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) por *blastchar*.
- **Dataset:** 7,043 clientes × 21 columnas: demografía, antigüedad, servicios, contrato, facturación, cargos y `Churn`.
- **Power Query:** Staging + capa de modelo, con la ruta del CSV en un parámetro y conversión de tipos con cultura `en-US`. Ver [`docs/06_power_query.md`](./02_Customer_Churn/docs/06_power_query.md).
- **Modelo de datos:** `Dim_Customer`, `Fact_Services` (8 servicios despivotados) y `Dim_Service`. Ver [`docs/05_data_model.md`](./02_Customer_Churn/docs/05_data_model.md).
- **Limpieza de datos:** 11 `TotalCharges` vacíos (clientes con antigüedad 0) a 0, `SeniorCitizen` normalizado a Yes/No. 7,043 filas retenidas, 0 eliminadas.
- **Medidas DAX:** Ver [`docs/07_dax_measures.md`](./02_Customer_Churn/docs/07_dax_measures.md).
- **Reporte (4 páginas):** Executive Summary, Contract & Billing, Services y Customer Profile & Tenure.

**KPIs (total de la base, sin filtros):**

| KPI | Valor |
|---|---|
| Clientes | 7,043 |
| Tasa de churn | 26.54% |
| MRR perdido | $139,131 (30.50% del total) |
| Antigüedad promedio (se fueron vs se quedaron) | 18.0 vs 37.6 meses |

**Hallazgos principales:**

- Los contratos mes a mes concentran el 87% del MRR perdido; los clientes mes a mes en su primer año, el 49%.
- La fibra óptica explica el 82% del MRR perdido y churnea más que DSL incluso con el mismo contrato y antigüedad.
- El cheque electrónico churnea más que los otros métodos de pago dentro de cada tipo de contrato.
- Seguridad online y soporte técnico van con mucho menos churn (≈15% vs ≈42%); el streaming no.

**Key findings:**

- Month-to-month contracts account for 87% of lost MRR; month-to-month customers in their first year, 49%.
- Fiber optic accounts for 82% of lost MRR and churns more than DSL even with the same contract and tenure.
- Electronic check churns more than the other payment methods within every contract type.
- Online security and tech support go with much lower churn (≈15% vs ≈42%); streaming doesn't.

Conclusiones completas en [`docs/09_conclusions.md`](./02_Customer_Churn/docs/09_conclusions.md) y limitaciones en [`docs/08_limitations.md`](./02_Customer_Churn/docs/08_limitations.md).

- **Herramientas:** Power BI (Power Query, modelado, DAX, diseño de reportes), formato PBIP (modelo en TMDL + reporte en PBIR, versionable en git).
- **Cómo visualizarlo:** Ver las capturas en [`02_Customer_Churn/images/`](./02_Customer_Churn/images/) o abrir `02_Customer_Churn/powerbi/customer_churn.pbip` (o el `.pbix`) con [Power BI Desktop](https://powerbi.microsoft.com/desktop/). Detalle completo en el [README del proyecto](./02_Customer_Churn/README.md).

## Próximos proyectos / Upcoming projects

`03_Supply_Chain` y `04_Marketing_Analytics` son carpetas reservadas para futuros proyectos. Aún no contienen archivos de trabajo, por lo que no se describe su alcance hasta tener contenido real.

*`03_Supply_Chain` and `04_Marketing_Analytics` are placeholder folders for upcoming projects. They don't contain any working files yet, so their scope isn't described until there's real content to show.*

## Skills

Herramientas y competencias confirmadas por mí para este portfolio:

- Power BI
- DAX
- Power Query
- Excel
- Looker Studio
- SQL
- Modelado de datos (esquema estrella/constelación)
- Limpieza y transformación de datos
- Construcción de dashboards
- Automatización de reportes
- Análisis y seguimiento de KPIs (ROI, CAC, CPL)
- Storytelling de datos para negocio

## Cómo visualizar los proyectos / How to view the projects

**ES** — Cada proyecto incluye capturas en su carpeta `images/` para verlo sin instalar nada. Para explorar el reporte interactivo se necesita [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito, Windows) y abrir el `.pbip` o `.pbix` del proyecto.

**EN** — Each project includes screenshots in its `images/` folder so it can be viewed without installing anything. To explore the interactive report, open the project's `.pbip` or `.pbix` file in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only).

## Contacto / Contact

- **Email:** grc90.rc@gmail.com
- **LinkedIn:** [linkedin.com/in/gregorioruiz](https://www.linkedin.com/in/gregorioruiz/)
- **GitHub:** [github.com/grc90](https://github.com/grc90)
- **Ubicación:** Barcelona, España — presencial/híbrido en Barcelona, remoto en EMEA

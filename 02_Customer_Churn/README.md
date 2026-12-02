# Customer Churn — Telco Customer Retention Analysis

## Fuente y atribución

El dataset ([`data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv`](./data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv)) es el **Telco Customer Churn** de IBM (datos de muestra ficticios de una operadora de telecomunicaciones), publicado en Kaggle por *blastchar*:

- Kaggle: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

Este proyecto usa ese dataset para construir un modelo de datos y un análisis propio en Power BI, centrado en entender qué clientes se van, cuánto ingreso se pierde y dónde conviene actuar primero.

## Objetivo

Analizar 7,043 clientes de una operadora de telecomunicaciones para identificar los factores asociados al abandono (churn), cuantificar su impacto en el ingreso mensual recurrente y priorizar segmentos para acciones de retención, mediante un modelo de datos y un dashboard en Power BI.

## Dataset

- **Fuente:** `data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv`
- **Tamaño:** 7,043 clientes × 21 columnas (1 fila por cliente, sin IDs duplicados).
- **Contenido:** demografía (género, senior, pareja, dependientes), antigüedad (`tenure`), servicios contratados (teléfono, internet y 6 servicios adicionales), contrato, facturación y forma de pago, cargos mensuales y totales, y la variable objetivo `Churn`.

## Modelo de datos

Una dimensión de clientes y un hecho de servicios despivotado:

- `Dim_Customer` (7,043 filas) — demografía, antigüedad, contrato, facturación, cargos y `Churn`, con tramos calculados
- `Fact_Services` (56,344 filas: 7,043 × 8 servicios) — estado de cada servicio por cliente (Yes / No / Not eligible)
- `Dim_Service` (8 filas) — nombre y grupo de cada servicio

Ver detalle en [`docs/05_data_model.md`](./docs/05_data_model.md), el código M completo en [`docs/06_power_query.md`](./docs/06_power_query.md) y las medidas en [`docs/07_dax_measures.md`](./docs/07_dax_measures.md).

## Limpieza y transformación de datos

- `TotalCharges` con un espacio en blanco (11 filas, todas con `tenure = 0`) → recodificado a 0: son clientes nuevos que aún no recibieron su primera factura
- `TotalCharges` importado como texto → convertido a decimal
- `SeniorCitizen` codificado como 0/1 → normalizado a Yes/No, como el resto de flags
- Resultado: 7,043 filas retenidas, 0 eliminadas

Ver detalle completo en [`docs/03_data_quality.md`](./docs/03_data_quality.md).

## Reporte (4 páginas)

1. **Executive Summary** — tasa de churn, clientes perdidos, MRR perdido, antigüedad promedio; churn y MRR perdido por contrato y tipo de internet
2. **Contract & Billing** — churn por método de pago dentro de cada contrato, mezcla de contratos por método de pago, facturación electrónica
3. **Services** — churn con y sin cada servicio, por cantidad de servicios adicionales y por internet × contrato
4. **Customer Profile & Tenure** — churn por antigüedad y perfil demográfico; reparto del MRR perdido por antigüedad × contrato

Segmentadores de `Contract` e `InternetService`, sincronizados en todas las páginas. Preguntas de negocio en [`docs/04_business_questions.md`](./docs/04_business_questions.md).

## KPIs o métricas

Valores sobre el total de la base (sin filtros):

| KPI | Valor |
|---|---|
| Clientes | 7,043 |
| Clientes perdidos | 1,869 |
| Tasa de churn | 26.54% |
| MRR perdido | $139,131 |
| % del MRR perdido | 30.50% |
| Antigüedad promedio (se fueron vs se quedaron) | 18.0 vs 37.6 meses |

## Capturas

![Executive Summary](./images/01.executive-summary.png)
![Contract & Billing](./images/02.contract-billing.png)
![Services](./images/03.services.png)
![Customer Profile & Tenure](./images/04.customer-profile-tenure.png)

## Hallazgos principales

- Los contratos mes a mes concentran el 86.9% del MRR perdido; dentro de ellos, los clientes en su primer año (28% de la base) explican por sí solos el 49.1%.
- La fibra óptica explica el 82% del MRR perdido y churnea más que DSL en todos los contratos y tramos de antigüedad. Con estos datos no se puede separar precio de calidad de servicio.
- El cheque electrónico tiene más churn que los demás métodos de pago dentro de cada tipo de contrato; el cheque por correo, también manual, no. El problema es ese método, no el pago manual.
- Seguridad online y soporte técnico van con mucho menos churn (≈15% vs ≈42%), y la diferencia se mantiene dentro de los contratos mes a mes. El streaming no muestra ese efecto.

Conclusiones completas en [`docs/09_conclusions.md`](./docs/09_conclusions.md) y limitaciones en [`docs/08_limitations.md`](./docs/08_limitations.md).

## Herramientas y skills demostradas

- Power BI (Power Query, modelado de datos, DAX, diseño de reportes)
- Limpieza y transformación de datos
- Definición y priorización de preguntas de negocio
- Formato PBIP (modelo en TMDL + reporte en PBIR, versionable en git)

## Cómo abrirlo

Abrir `powerbi/customer_churn.pbip` con [Power BI Desktop](https://powerbi.microsoft.com/desktop/) y refrescar. La ruta del CSV está en el parámetro `RawDataPath`: si clonás el repo en otra carpeta, cambiala en *Transformar datos → Administrar parámetros* antes de refrescar.

## Estado

✅ Modelo, medidas DAX y reporte de 4 páginas completos. Documentación completa en `docs/` (01 a 09).

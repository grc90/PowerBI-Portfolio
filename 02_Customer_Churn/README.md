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

## Limpieza y transformación de datos

- `TotalCharges` con un espacio en blanco (11 filas, todas con `tenure = 0`) → recodificado a 0: son clientes nuevos que aún no recibieron su primera factura
- `TotalCharges` importado como texto → convertido a decimal
- `SeniorCitizen` codificado como 0/1 → normalizado a Yes/No, como el resto de flags
- Resultado: 7,043 filas retenidas, 0 eliminadas

Ver detalle completo en [`docs/03_data_quality.md`](./docs/03_data_quality.md).

## Preguntas de negocio / páginas de dashboard planificadas

1. **Executive Summary** — tasa de churn, clientes perdidos, ingreso mensual perdido, antigüedad promedio
2. **Contract & Billing** — churn por tipo de contrato, método de pago y facturación electrónica
3. **Services** — churn por tipo de internet y por servicios adicionales (seguridad, soporte, streaming)
4. **Customer Profile & Tenure** — churn por perfil demográfico y por tramo de antigüedad

Ver detalle completo en [`docs/04_business_questions.md`](./docs/04_business_questions.md).

## Primeras señales (exploración inicial)

| Variable | Churn más alto | Churn más bajo |
|---|---|---|
| Contrato | Mes a mes: 42.7% | Dos años: 2.8% |
| Internet | Fibra óptica: 41.9% | Sin internet: 7.4% |
| Método de pago | Cheque electrónico: 45.3% | Tarjeta de crédito automática: 15.2% |
| Antigüedad | 0–12 meses: 47.4% | 49–72 meses: 9.5% |

Churn global: **26.54%** (1,869 de 7,043 clientes). Son cruces simples de una variable a la vez; el análisis en Power BI va a revisar cómo interactúan (por ejemplo, cuánto del efecto de la fibra óptica se explica por el tipo de contrato).

## Herramientas y skills demostradas

- Power BI (Power Query, modelado de datos, DAX, diseño de reportes)
- Limpieza y transformación de datos
- Definición y priorización de preguntas de negocio
- Formato PBIP (modelo en TMDL + reporte en PBIR, versionable en git)

## Estado

🚧 En curso. Completado: estructura del proyecto, brief, diccionario de datos, auditoría de calidad y preguntas de negocio (`docs/01` a `docs/04`). Pendiente: Power Query, modelo de datos, medidas DAX y reporte.

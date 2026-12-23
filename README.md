# RappiPlus | Análisis de negocio y toma de decisiones

**Herramientas:** Python · SQL · Power BI · pandas · NumPy · SciPy

## 1. Descripción del proyecto

Este proyecto tiene como objetivo analizar el desempeño comercial de RappiPlus y evaluar el comportamiento de sus usuarios, con el fin de identificar oportunidades de mejora en la rentabilidad, el proceso de compra y la retención de clientes.

El análisis integra herramientas de Python, SQL y Power BI para transformar datos en información útil para la toma de decisiones.

## 2. Análisis realizado

- **Preparación de datos:** limpieza, transformación y validación de datos de pedidos, catálogo y marketing con Python.
- **Rentabilidad:** análisis de ingresos, costos, utilidad, margen y gasto en marketing.
- **Embudo de conversión:** análisis de las etapas del proceso de compra mediante consultas SQL.
- **Retención:** análisis de cohortes para evaluar la actividad de los usuarios a lo largo del tiempo.
- **Prueba A/B:** evaluación estadística de dos versiones de la interfaz de checkout.
- **Visualización:** desarrollo de un dashboard interactivo en Power BI.

## 3. Principales resultados

- Ingresos reportados: **$9,645,056.90**.
- Profit: **$2,927,902.36**.
- Margen de utilidad: **30.4%**.
- Ticket promedio: **$385.96**.
- Producto mas vendido: Vacuum-Pro-Black
- Conversión final del embudo: **49%**.
- La mayor pérdida de usuarios ocurrió entre el inicio del checkout y el registro de la información de pago.
- La prueba A/B no mostró diferencias estadísticamente significativas entre las versiones evaluadas.

*Nota metodológica: para el cálculo de utilidad y margen se excluyeron 30 registros que no tenían información de costos disponible.*

## 4. Dashboard en Power BI

El informe contiene tres secciones:

- **Overview:** indicadores generales de desempeño comercial.
- **Detalle:** análisis de ingresos por país y comportamiento de productos.
- **Pedidos:** consulta detallada de pedidos mediante navegación drill-through.

### Vista general

![Dashboard RappiPlus - Overview](images/rappiplus-overview.png)

### Análisis detallado

![Dashboard RappiPlus - Detalle](images/rappiplus-detail.png)

### Análisis de pedidos

![Dashboard RappiPlus - Pedidos](images/rappiplus-orders.png)

## 5. Herramientas utilizadas

- Python: pandas, NumPy y análisis estadístico.
- SQL: consultas, CTE, JOIN y análisis de conversión y retención.
- Power BI: visualización de datos y dashboard interactivo.

## 6. Conclusiones

El análisis permitió identificar puntos de fricción en el proceso de compra, evaluar el comportamiento de los usuarios y estudiar la rentabilidad del negocio. Los resultados ofrecen información para orientar futuras mejoras en el proceso de checkout y en la experiencia de los clientes.

## 7. Estructura del repositorio

- `data/`: datos utilizados en el análisis (cuando su publicación está permitida).
- `notebooks/`: análisis desarrollado en Python / consultas para el embudo y las cohortes.
- `dashboard/`: archivo de Power BI.
- `images/`: capturas del dashboard.

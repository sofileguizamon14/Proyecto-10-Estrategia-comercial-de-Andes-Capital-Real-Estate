# Proyecto 10: Estrategia comercial de Andes Capital Real Estate

## Objetivo del proyecto

Desarrollar un dashboard interactivo para analizar el desempeño comercial de una empresa inmobiliaria, identificando patrones de ventas, ingresos, comportamiento de clientes y características de las propiedades.

El objetivo es transformar los datos transaccionales en información útil para apoyar la toma de decisiones estratégicas y evaluar la evolución del negocio.

## Dataset

El proyecto utiliza tres tablas principales y una tabla calendario creada durante el análisis:

| Dataset | Descripción |
|---|---|
| `hecho_ventas_propiedades` | Registro de las transacciones de venta, precios, comisiones, canales y fechas. |
| `dim_clientes` | Información de clientes, segmento de comprador y ubicación. |
| `dim_propiedades` | Características de las propiedades, ubicación, tamaño y categoría. |
| `dim_fecha` | Tabla calendario creada para realizar análisis temporales. |

### Fuentes de datos

- [hecho_ventas_propiedades](https://drive.google.com/uc?export=download&id=1Q3ydhCzEs-CqzthWmGWYWe6GWOAcUQak)
- [dim_clientes](https://drive.google.com/file/d/1B6ESN4ApG_QtbkRLw0QHs9KCfhEvxTe-/view?usp=drive_link)
- [dim_propiedades](https://drive.google.com/uc?export=download&id=16mVi0WgzHqZVjs-fptzn-PUKU8VCb5L1)

## Etapas del análisis

### 1. Limpieza y validación de datos
- Revisión de tipos de datos.
- Identificación de valores nulos y duplicados.
- Validación de identificadores y registros.
- Preparación de las tablas para el modelado.

### 2. Creación de tabla calendario
Construcción de `dim_fecha` con campos como:
- Fecha.
- Año.
- Mes.
- Número de mes.
- Año-Mes.

Esta tabla permite realizar comparaciones temporales y aplicar funciones de inteligencia de tiempo.

### 3. Modelado de datos
Construcción de un modelo relacional bajo el esquema estrella, integrando la tabla de hechos de ventas con las dimensiones de clientes, propiedades y fechas.

### 4. Creación de medidas analíticas
Desarrollo de métricas para evaluar el desempeño comercial, entre ellas:
- Ingresos totales.
- Cantidad de ventas.
- Comisiones generadas.
- Precio promedio de venta.
- Ventas por tipo de propiedad.
- Ventas por segmento de cliente.
- Comparación de ingresos año contra año (YoY).
- Indicadores acumulados YTD y MTD.
- Recurrencia de clientes.

### 5. Diseño del dashboard
Desarrollo de visualizaciones interactivas para analizar:

- **Desempeño general:** ingresos, ventas y comisiones.
- **Análisis comercial:** ventas por tipo de propiedad, canal, ciudad y segmento de clientes.
- **Análisis temporal:** evolución de ventas y comparación entre periodos.
- **Análisis de cohortes:** comportamiento de recompra de clientes después de su primera compra.

### 6. Resumen ejecutivo
Interpretación de los indicadores y resultados obtenidos para identificar tendencias, oportunidades comerciales y posibles recomendaciones estratégicas.

## Herramientas y conceptos

- Power BI o Tableau (según la herramienta utilizada).
- Modelado de datos en esquema estrella.
- Medidas y columnas calculadas.
- Inteligencia de tiempo.
- Análisis de cohortes.
- Visualizaciones de datos.
- Indicadores clave de desempeño (KPI).

## Cómo ejecutar el proyecto

1. Descargar los archivos de datos desde los enlaces proporcionados.
2. Consultar el Jupyter Notebook del proyecto.
3. Seguir las instrucciones de limpieza y preparación de datos.
4. Crear la tabla calendario.
5. Construir el modelo de datos en esquema estrella.
6. Desarrollar las medidas analíticas.
7. Diseñar el dashboard en la herramienta seleccionada.
8. Analizar los resultados y elaborar el resumen ejecutivo.

## Resultado esperado

Un dashboard interactivo que permita comprender el desempeño comercial de Andes Capital Real Estate, analizar los ingresos y las ventas, identificar los segmentos y tipos de propiedades más relevantes, evaluar el crecimiento del negocio y estudiar la recurrencia de clientes mediante análisis de cohortes.

El proyecto busca fortalecer habilidades de preparación de datos, modelado dimensional, análisis comercial, inteligencia de tiempo y visualización de información para la toma de decisiones.

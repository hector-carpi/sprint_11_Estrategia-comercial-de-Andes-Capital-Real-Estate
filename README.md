# sprint_11_Estrategia-comercial-de-Andes-Capital-Real-Estate

# 🏢 Proyecto 10 | Dashboard de Análisis Comercial Inmobiliario

## 📖 Descripción del proyecto

Este proyecto fue desarrollado como parte del **Sprint 11 del Bootcamp de Data Analytics de TripleTen**.

El objetivo fue diseñar un **dashboard ejecutivo en Power BI** para analizar el desempeño comercial de una empresa inmobiliaria, permitiendo evaluar ventas, clientes, propiedades y tendencias del negocio mediante indicadores clave y visualizaciones interactivas que facilitan la toma de decisiones basada en datos.

---

## 🎯 Objetivo

Construir un dashboard interactivo que permita responder preguntas clave del negocio relacionadas con:

- ¿Cuál es el ingreso total generado por la empresa?
- ¿Qué tipo de propiedad genera mayores ingresos?
- ¿Qué segmentos de clientes compran más propiedades?
- ¿Qué canal de venta genera mayor participación en los ingresos?
- ¿Cómo evolucionan las ventas a lo largo del tiempo?
- ¿El negocio presenta crecimiento interanual (YoY)?
- ¿Los clientes vuelven a comprar después de su primera adquisición?

---

## 📂 Dataset

El proyecto utiliza una tabla de hechos y dos tablas dimensionales.

### 📌 hecho_ventas_propiedades

Tabla principal con el registro de cada venta de propiedades.

**Variables principales**

- Id Venta
- Fecha Venta
- Id Cliente
- Id Propiedad
- Ciudad
- Precio Venta
- Canal Venta
- Porcentaje Comisión
- Monto Comisión

### 👥 dim_clientes

Información de los clientes.

- Id Cliente
- Segmento Comprador
- País
- Ciudad

### 🏠 dim_propiedades

Información de las propiedades.

- Id Propiedad
- Tipo Propiedad
- Categoría
- Barrio
- Habitaciones
- Tamaño (m²)
- Precio Publicado

---

## 🛠 Herramientas utilizadas

- Power BI Desktop
- Power Query
- DAX
- Modelo Estrella (Star Schema)
- Inteligencia de Tiempo
- Análisis de Cohortes
- GitHub

---

## 📊 Proceso del análisis

### 1. Limpieza de datos

Se realizó una revisión de la calidad de los datos mediante:

- Validación de tipos de datos.
- Conversión del campo fecha al formato adecuado.
- Revisión de valores nulos.
- Validación de registros duplicados.
- Verificación de claves primarias.

---

### 2. Modelado de datos

Se construyó un modelo en esquema estrella compuesto por:

- **hecho_ventas_propiedades** como tabla de hechos.
- **dim_clientes** como dimensión de clientes.
- **dim_propiedades** como dimensión de propiedades.
- **dim_fecha** para los análisis temporales.

Las relaciones fueron configuradas con cardinalidad **1:* y dirección de filtro simple**, siguiendo las buenas prácticas de modelado en Power BI.

---

### 3. Medidas DAX

Se desarrollaron indicadores comerciales mediante DAX, incluyendo:

- Ingreso Total
- Cantidad de Ventas
- Ticket Promedio
- Comisión Total
- Participación por Tipo de Propiedad
- Participación por Canal de Venta
- Participación por Segmento de Cliente
- Ventas Year to Date (YTD)
- Crecimiento Year over Year (YoY)

También se implementaron columnas calculadas para construir el análisis de cohortes basado en la primera compra de cada cliente.

---

## 📈 Dashboard

El dashboard está compuesto por tres páginas principales.

### 📌 Overview Ejecutivo

Incluye:

- KPIs principales
- Evolución mensual de ingresos
- Ingresos por ciudad
- Crecimiento YoY
- Segmentadores interactivos

### 📌 Análisis Comercial

Permite analizar:

- Ingresos por tipo de propiedad.
- Ingresos por canal de venta.
- Ingresos por segmento de cliente.
- Participación porcentual por categoría.
- Tabla con indicadores comerciales y formato condicional.

### 📌 Análisis de Cohortes

Incluye una matriz de cohortes que permite visualizar:

- Recurrencia de clientes.
- Evolución de compras por cohorte.
- Comportamiento de recompra a lo largo del tiempo.

---

## 📌 Principales hallazgos

- El negocio generó un **Ingreso Total de $6,013.25 millones** durante el período analizado.
- Se registraron **8,500 ventas** de propiedades.
- El **Ticket Promedio** fue de **$707.35 mil**.
- La **Comisión Total** alcanzó **$200.63 millones**.
- Las **Casas** fueron el tipo de propiedad con mayor participación en los ingresos.
- El segmento **Primera vez** concentró el mayor volumen de compradores.
- El canal **Corredor** aportó aproximadamente **72.85%** del ingreso total.
- El negocio presentó un **crecimiento interanual (YoY) de 11.14%**.

---

## 💡 Recomendaciones

- Priorizar la comercialización de propiedades tipo **Casa**, ya que generan la mayor participación del ingreso.
- Fortalecer la estrategia comercial del canal **Corredor** para mantener su liderazgo.
- Diseñar campañas de fidelización para clientes de **Primera vez**, con el objetivo de incrementar la recompra.
- Utilizar el dashboard como herramienta de monitoreo continuo para apoyar la toma de decisiones comerciales.

---

## 📷 Dashboard

### 📊 Overview Ejecutivo

<img width="898" height="482" alt="image" src="https://github.com/user-attachments/assets/9ccff287-3109-41d0-bb52-586e8ac934f5" />


### 📈 Análisis Comercial

<img width="702" height="398" alt="image" src="https://github.com/user-attachments/assets/43c66102-96c2-4c22-9b66-0a1d1f3d18b3" />


### 📉 Análisis de Cohortes

<img width="696" height="395" alt="image" src="https://github.com/user-attachments/assets/4a167fc0-c7a3-44a4-923f-4f0703f8091b" />


---

## 👨‍💻 Autor

**Hector Carpinteyro Aguilar**

**Ingeniero Industrial | Data Analyst**

Bootcamp TripleTen – Data Analytics

- 💼 LinkedIn: *(Agregar enlace)*
- 💻 GitHub: *(Agregar enlace)*
LinkedIn: https://www.linkedin.com/in/TU_USUARIO/

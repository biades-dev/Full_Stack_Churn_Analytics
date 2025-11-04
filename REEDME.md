# Proyecto Full-Stack: Análisis de Churn (SQL, Python y Power BI)

Este proyecto simula un análisis de inteligencia de negocios de principio a fin para una compañía de telecomunicaciones, con el objetivo de predecir el abandono de clientes (Churn) e identificar sus causas principales.

El flujo de trabajo demuestra habilidades en el stack de analítica completo:
1.  **Base de Datos (SQL):** Se simula un entorno de base de datos (`SQLite`) con múltiples tablas. Se utiliza SQL (con `INNER JOINs` y `CASE`) para extraer y transformar los datos.
2.  **Modelado (Python):** Se utiliza `Pandas` para la limpieza final y `Statsmodels` para construir un modelo econométrico (Regresión Logística) que predice la probabilidad de abandono de cada cliente.
3.  **Visualización (Power BI):** El dataset final (con las predicciones del modelo) se carga en Power BI para crear un dashboard ejecutivo que identifica los KPIs clave y los *drivers* del churn.

---

## 🛠️ Herramientas Utilizadas
* **Python** (`Pandas`, `SQLAlchemy`, `Statsmodels`, `KaggleHub`)
* **SQL** (`INNER JOIN`, `CASE WHEN`)
* **Power BI** (`DAX`, `Modelado de Datos`, Visualización)

---

## 📊 Dashboard Final (Resultado)

Dado que GitHub no puede renderizar archivos `.pbix`, aquí se muestra el dashboard final que responde a las preguntas clave del negocio:

* ¿Cuál es nuestra tasa de churn y el ingreso total en riesgo?
* ¿Qué tipo de contrato y qué antigüedad tienen los clientes más riesgosos?
* ¿En qué segmentos de riesgo se dividen nuestros clientes?


![alt text](image.png)
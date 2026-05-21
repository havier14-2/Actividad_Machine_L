# 📘 Guía de Uso - Proyecto Final: De los Datos al Conocimiento (SCY1101)

Este proyecto integrador corresponde a la asignatura **SCY1101 - Programación para la Ciencia de Datos**. El objetivo es analizar un conjunto de datos históricos de combates de Artes Marciales Mixtas (MMA/UFC) utilizando técnicas de Aprendizaje Supervisado y No Supervisado para predecir al ganador de los encuentros.

---

## 🚀 Cómo hacer funcionar este Notebook en tu máquina

Sigue estos pasos detallados para configurar tu entorno local, asegurar la correcta lectura del dataset y ejecutar el código sin errores.

### 1. Prerrequisitos del Sistema
Asegúrate de tener instalado **Python (versión 3.8 o superior)** en tu computadora. Se recomienda fuertemente utilizar un entorno virtual limpio (`venv` o `conda`) para evitar conflictos entre versiones de librerías.

### 2. Clonar el Repositorio de GitHub
Abre tu Terminal (en Mac/Linux) o Símbolo del Sistema / Git Bash (en Windows) y ejecuta los siguientes comandos para descargar el proyecto e ingresar a la carpeta:

```bash
git clone [https://github.com/havier14-2/Actividad_Machine_L.git](https://github.com/havier14-2/Actividad_Machine_L.git)
cd Actividad_Machine_L
```

### 3. Configuración Esencial del Dataset (`all_fights.csv`)
Para que el modelo pueda leer los datos correctamente, el código utiliza una ruta relativa:
```python
df = pd.read_csv('all_fights.csv')
```

* **⚠️ REGLA DE ORO:** El archivo `all_fights.csv` **debe estar obligatoriamente en la misma carpeta** que el archivo del notebook (`.ipynb`). 
* Si descargaste el dataset por separado, muévelo manualmente a la raíz de la carpeta `Actividad_Machine_L` antes de correr el código.

### 4. Instalación de Librerías Necesarias
Para que todos los gráficos y algoritmos de Machine Learning funcionen correctamente, debes instalar las dependencias ejecutando este comando en tu terminal:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 5. Formas de Ejecución
Puedes abrir y ejecutar este archivo utilizando cualquiera de las siguientes herramientas:

* **Visual Studio Code:** Abre la carpeta del proyecto en VS Code, instala la extensión oficial de *Jupyter* y abre el archivo `.ipynb`.
* **Jupyter Notebook / Lab:** Ejecuta en tu terminal el comando `jupyter notebook` para abrir el servidor local en tu navegador web.
* **Google Colab:** Si prefieres trabajar en la nube, sube el archivo `.ipynb` y el archivo `all_fights.csv` juntos a una sesión de Google Colab.

> **Nota:** Una vez abierto el entorno, haz clic en **"Run All" (Ejecutar todo)** o ejecuta las celdas una por una de manera secuencial (de arriba hacia abajo) para mantener el flujo lógico de las variables.

---

## 📂 Estructura de Archivos del Proyecto

* 📄 `all_fights.csv`: Base de datos cruda con estadísticas físicas, récords e históricos de la UFC.
* 📓 `Proyecto_Final.ipynb`: Notebook principal segmentado en celdas (Limpieza, EDA, Clustering PCA + K-Means, Regresión Logística y Random Forest Optimizado).
* 📝 `README.md`: Documentación técnica del repositorio.

## 👥 Autor
* **Havier** (`havier14-2`)

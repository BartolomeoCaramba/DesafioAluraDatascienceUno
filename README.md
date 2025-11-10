# Desafío Alura Data Science Uno

## 📚 Descripción del Proyecto

Este repositorio contiene la solución del **Desafío Alura Data Science Uno**, un proyecto académico diseñado para aplicar conceptos fundamentales de Data Science, incluyendo análisis de datos, modelado de bases de datos, y programación en Python.

El proyecto integra conocimientos adquiridos en la ruta de formación de Data Science de Alura, combinando habilidades de programación, análisis exploratorio y visualización de datos.

---

## 🎯 Objetivos del Proyecto

- Aplicar conceptos de programación en Python para análisis de datos
- Diseñar y modelar bases de datos con enfoque en entidades y relaciones
- Utilizar bibliotecas como Pandas para manipulación y transformación de datos
- Realizar análisis exploratorio de datos (EDA)
- Limpiar, procesar y estructurar datos de diferentes fuentes
- Comunicar resultados mediante visualizaciones efectivas

---

## 📋 Contenido del Repositorio

```
DesafioAluraDatascienceUno/
│
├── README.md                 # Este archivo
├── notebooks/                # Jupyter Notebooks con análisis
│   ├── 01_exploratory_analysis.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_data_visualization.ipynb
│
├── data/                     # Conjuntos de datos
│   ├── raw/                  # Datos sin procesar
│   │   └── dataset_original.csv
│   └── processed/            # Datos procesados
│       └── dataset_cleaned.csv
│
├── src/                      # Código fuente Python
│   ├── __init__.py
│   ├── data_loader.py        # Funciones de carga de datos
│   ├── data_cleaner.py       # Funciones de limpieza
│   ├── analysis.py           # Funciones de análisis
│   └── visualization.py      # Funciones de visualización
│
├── requirements.txt          # Dependencias del proyecto
└── .gitignore               # Archivos a ignorar en Git
```

---

## 🛠️ Tecnologías Utilizadas

- **Python 3.8+**: Lenguaje de programación principal
- **Pandas**: Manipulación y análisis de datos
- **NumPy**: Computación numérica
- **Matplotlib**: Visualización de datos
- **Seaborn**: Visualizaciones estadísticas avanzadas
- **Jupyter Notebook**: Entorno interactivo para análisis
- **SQL**: Modelado y consultas de bases de datos
- **Git**: Control de versiones

---

## 📥 Instalación

### Prerrequisitos

- Python 3.8 o superior instalado
- pip (gestor de paquetes de Python)
- Git (para clonar el repositorio)

### Pasos de Instalación

1. **Clonar el repositorio**:

```bash
git clone https://github.com/BartolomeoCaramba/DesafioAluraDatascienceUno.git
cd DesafioAluraDatascienceUno
```

2. **Crear un entorno virtual**:

```bash
python -m venv venv
```

3. **Activar el entorno virtual**:

**En macOS/Linux**:
```bash
source venv/bin/activate
```

**En Windows**:
```bash
venv\Scripts\activate
```

4. **Instalar las dependencias**:

```bash
pip install -r requirements.txt
```

5. **Verificar la instalación**:

```bash
python -c "import pandas; import numpy; print('Instalación correcta!')"
```

---

## 🚀 Cómo Ejecutar el Proyecto

### Opción 1: Ejecutar Jupyter Notebooks

```bash
jupyter notebook
```

Luego abre los notebooks en el directorio `notebooks/` en el navegador.

### Opción 2: Ejecutar Scripts Python

```bash
python src/analysis.py
```

### Opción 3: Usar como módulo

```python
from src.data_loader import load_data
from src.data_cleaner import clean_data
from src.analysis import analyze_data

# Cargar datos
df = load_data('data/raw/dataset_original.csv')

# Limpiar datos
df_clean = clean_data(df)

# Analizar
results = analyze_data(df_clean)
print(results)
```

---

## 📊 Estructura de Datos

### Dataset Original

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | int | Identificador único |
| `fecha` | datetime | Fecha del registro |
| `categoria` | string | Categoría del dato |
| `valor` | float | Valor numérico |
| `estado` | string | Estado del registro |

*Nota: Ajusta esta tabla según tu dataset específico.*

---

## 📈 Análisis Realizados

### 1. Análisis Exploratorio de Datos (EDA)
- Distribución de variables
- Estadísticas descriptivas
- Identificación de valores faltantes
- Detección de outliers

### 2. Limpieza de Datos
- Manejo de valores nulos
- Eliminación de duplicados
- Conversión de tipos de datos
- Normalización de variables

### 3. Visualizaciones
- Gráficos de distribución
- Correlaciones entre variables
- Series temporales
- Análisis por categorías

---

## 🔒 Dependencias

Todas las dependencias están listadas en `requirements.txt`:

```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
jupyter>=1.0.0
ipython>=7.0.0
```

Para instalarlas:

```bash
pip install -r requirements.txt
```

---

## 🐛 Solución de Problemas

### Problema: ModuleNotFoundError: No module named 'pandas'

**Solución**: Asegúrate de haber activado el entorno virtual e instalado las dependencias:
```bash
source venv/bin/activate  # En macOS/Linux
pip install -r requirements.txt
```

### Problema: Jupyter no reconoce el entorno virtual

**Solución**: Instala ipykernel en el entorno virtual:
```bash
pip install ipykernel
python -m ipykernel install --user --name=venv
```

### Problema: Los datos no se cargan correctamente

**Solución**: Verifica que:
- El archivo CSV está en la ubicación correcta
- La codificación del archivo es UTF-8
- Las columnas coinciden con los nombres esperados

---

## 📚 Cursos Relacionados (Ruta Data Science - Alura)

1. **Python para Data Science: primeros pasos**
   - Fundamentos de Python
   - Variables y tipos de datos
   - Estructuras de control

2. **Modelado de Bases de Datos: entidades, relaciones y atributos**
   - Diseño conceptual
   - Diagramas E-R
   - Normalización

3. **Python para Data Science: trabajar con funciones, estructuras de datos y excepciones**
   - Funciones y módulos
   - Estructuras de datos avanzadas
   - Manejo de excepciones

4. **Pandas: conociendo la biblioteca**
   - DataFrames y Series
   - Manipulación de datos
   - Operaciones agregadas

5. **Practicando Python para Data Science Challenge**
   - Aplicación integral de conceptos
   - Resolución de problemas reales
   - Proyectos prácticos

---

## 👤 Autor

**Bartolomeo Caramba**

- GitHub: [@BartolomeoCaramba](https://github.com/BartolomeoCaramba)
- LinkedIn: [Perfil LinkedIn](https://linkedin.com/in/bartolomeo-caramba)

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo `LICENSE` para más detalles.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el proyecto
2. Crea una rama para tu característica (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📞 Soporte

Si tienes preguntas o encuentras problemas:

1. Verifica la sección de "Solución de Problemas"
2. Abre un Issue en el repositorio
3. Contacta directamente al autor

---

## 📝 Historial de Cambios

### Versión 1.0 (Noviembre 2025)
- Inicialización del proyecto
- Estructura básica del repositorio
- Implementación de funciones de carga y limpieza de datos
- Análisis exploratorio inicial
- Documentación completa

---

## ✅ Checklist de Completitud

- [x] Estructura del proyecto definida
- [x] README completo y detallado
- [x] Dependencias documentadas
- [x] Instrucciones de instalación claras
- [x] Ejemplos de uso proporcionados
- [ ] Notebooks con análisis completos
- [ ] Conjunto de datos descargado/procesado
- [ ] Tests unitarios implementados
- [ ] Documentación de API
- [ ] Certificado de Alura obtenido

---

## 🎓 Certificación

Este proyecto forma parte de la **Ruta Data Science de Alura**. Al completar todos los cursos y realizar este desafío exitosamente, recibirás un certificado oficial de Alura.

**Certificados Completados:**
- ✅ Python para Data Science: primeros pasos
- ⏳ Otros cursos en progreso

---

## 🔗 Enlaces Útiles

- [Documentación de Pandas](https://pandas.pydata.org/docs/)
- [Documentación de NumPy](https://numpy.org/doc/)
- [Documentación de Matplotlib](https://matplotlib.org/stable/contents.html)
- [Curso Alura Data Science](https://www.aluracursos.com/)
- [Python Oficial](https://www.python.org/)

---

## ⭐ Si te fue útil, ¡no olvides dejar una estrella!

---

**Última actualización:** Noviembre 2025

# LABORATORIO 14: SISTEMAS DIFUSOS
## Sistema Difuso para la Evaluación de Prioridad de Becas

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-orange?logo=googlecolab)
![Scikit-Fuzzy](https://img.shields.io/badge/Scikit--Fuzzy-Fuzzy%20Logic-green)
![Estado](https://img.shields.io/badge/Estado-Completado-success)

## 1. Descripción del proyecto

Este laboratorio desarrolla un sistema inteligente basado en **lógica difusa (Fuzzy Logic)** para evaluar la prioridad de asignación de becas estudiantiles, considerando diferentes criterios académicos y de participación.

El sistema utiliza funciones de pertenencia y reglas de inferencia difusa para procesar información de los estudiantes y generar una puntuación de prioridad comprendida entre 0 y 100.

El desarrollo se realiza en Google Colab mediante Python y la biblioteca Scikit-Fuzzy, permitiendo comprender cómo los sistemas difusos pueden utilizarse en procesos de toma de decisiones cuando existen condiciones intermedias o criterios que no pueden evaluarse exclusivamente mediante reglas binarias.

## 2. Objetivos

### Objetivo general
Implementar un sistema difuso que permita evaluar la prioridad de becas estudiantiles mediante variables académicas y reglas de inferencia, aplicando los fundamentos de la lógica difusa.

### Objetivos específicos
- Definir los universos de discurso de las variables de entrada y salida.
- Construir conjuntos difusos mediante funciones de pertenencia triangulares y trapezoidales.
- Implementar reglas de inferencia para determinar la prioridad de beca.
- Ejecutar procesos de fuzzificación y defuzzificación.
- Evaluar diferentes estudiantes y visualizar los resultados.
- Comparar el sistema difuso con un modelo de decisión basado en reglas rígidas.
- Ampliar el sistema mediante la incorporación de la situación económica como variable adicional.

## 3. Tecnologías y herramientas utilizadas

| Tecnología | Aplicación |
|---|---|
| Python | Lenguaje de programación |
| Google Colab | Entorno de ejecución |
| NumPy | Operaciones numéricas |
| Pandas | Organización y análisis de datos |
| Matplotlib | Visualización gráfica |
| Scikit-Fuzzy | Implementación del sistema difuso |

## 4. Arquitectura del sistema difuso

### 4.1. Modelo original

El sistema inicial considera tres variables de entrada y una variable de salida.

**Variables de entrada:**

| Variable | Rango | Conjuntos difusos |
|---|---:|---|
| Promedio académico | 0–20 | Bajo, medio, alto |
| Asistencia | 0–100 | Baja, media, alta |
| Participación | 0–10 | Baja, media, alta |

**Variable de salida:**

| Variable | Rango | Conjuntos difusos |
|---|---:|---|
| Prioridad de beca | 0–100 | Baja, media, alta |

El modelo original utiliza diez reglas difusas para determinar la prioridad de beca de acuerdo con las condiciones de cada estudiante.

### 4.2. Procesamiento difuso

El funcionamiento del sistema comprende las siguientes etapas:

1. **Entrada de datos:** recepción de los valores académicos del estudiante.
2. **Fuzzificación:** transformación de los valores numéricos en grados de pertenencia.
3. **Inferencia difusa:** aplicación de las reglas establecidas.
4. **Agregación:** combinación de los resultados de las reglas activadas.
5. **Defuzzificación:** transformación del resultado difuso en una puntuación numérica.
6. **Clasificación:** determinación del nivel de prioridad de beca.

## 5. Desarrollo del reto MIT

Como ampliación del laboratorio, se incorpora una cuarta variable de entrada denominada `situacion_economica`, con un rango de 0 a 10.

Se establecen tres conjuntos difusos:

- Baja: representa una situación económica de mayores necesidades.
- Media: representa condiciones económicas intermedias.
- Alta: representa mejores condiciones económicas.

Asimismo, se incorporan seis nuevas reglas difusas, integrándose con las diez reglas originales para obtener un sistema ampliado de **16 reglas de inferencia**.

Esta modificación permite considerar las necesidades económicas de los estudiantes junto con sus características académicas y de participación.

### Evaluación de cinco estudiantes

Se obtuvieron los siguientes resultados al comparar el sistema original con el sistema ampliado:

| Estudiante | Sistema original | Sistema ampliado | Diferencia |
|---|---:|---:|---:|
| 1 | 85.91 | 85.91 | 0.00 |
| 2 | 69.14 | 72.26 | +3.12 |
| 3 | 55.00 | 68.66 | +13.66 |
| 4 | 20.68 | 36.43 | +15.75 |
| 5 | 85.91 | 85.91 | 0.00 |

Los resultados muestran que tres de los cinco estudiantes incrementaron su puntuación de prioridad después de incorporar la variable situación económica.

El mayor incremento corresponde al estudiante 4, con 15.75 puntos adicionales.

## 6. Resultados del laboratorio

Durante el desarrollo se realizaron las siguientes actividades:

- Construcción de los conjuntos difusos y sus respectivas funciones de pertenencia.
- Representación gráfica de las variables lingüísticas.
- Evaluación manual de grados de pertenencia.
- Implementación de diez reglas difusas originales.
- Creación del sistema de control difuso.
- Evaluación individual y grupal de estudiantes.
- Visualización de resultados mediante gráficos.
- Comparación entre lógica difusa y reglas rígidas.
- Incorporación de la variable situación económica.
- Ampliación del sistema a dieciséis reglas difusas.
- Comparación de resultados antes y después de la modificación.

## 7. Conclusiones

El laboratorio permitió comprender la aplicación de la lógica difusa en la construcción de sistemas inteligentes orientados a la toma de decisiones. Mediante Scikit-Fuzzy se implementaron variables lingüísticas, funciones de pertenencia y reglas de inferencia para determinar la prioridad de becas estudiantiles.

La ampliación desarrollada en el reto MIT permitió incorporar la situación económica como un criterio adicional de evaluación. Los resultados evidenciaron variaciones en las puntuaciones de prioridad de tres estudiantes, demostrando la flexibilidad del modelo para integrar nuevos criterios de decisión.

Finalmente, se concluye que los sistemas difusos representan una alternativa útil para evaluar situaciones con múltiples variables y condiciones intermedias. Sin embargo, su aplicación en procesos reales requiere validar las reglas, garantizar la calidad de los datos y mantener la supervisión humana para promover decisiones transparentes y equitativas.

## 8. Ejecución del proyecto

El laboratorio puede ejecutarse directamente en Google Colab.

1. Ingresar al repositorio de GitHub.
2. Descargar o abrir el notebook de Jupyter (`.ipynb`).
3. Cargar el archivo en Google Colab.
4. Instalar las bibliotecas requeridas.
5. Ejecutar las celdas secuencialmente.
6. Revisar las tablas, gráficos y resultados generados.

### Instalación de dependencias

```bash
pip install numpy pandas matplotlib scikit-fuzzy
```

## 9. Estructura del repositorio

```text
SI-LAB14-Sistemas_Difusos/
│
├── README.md
│
├── LAB14_Sistemas_Difusos.ipynb
│
├── LAB14_Sistemas_Difusos.docx
│
└── evidencias/
    └── reto_MIT.docx
```

*Los nombres de los archivos pueden ajustarse a los nombres definitivos publicados en el repositorio.*

## 10. Autor

**Arnold Edward Villanueva Huamaní**

- Universidad: Universidad César Vallejo (UCV).
- Escuela profesional: Ingeniería de Sistemas.
- Asignatura: Sistemas Inteligentes.
- Tema: Sistemas Expertos y Sistemas Difusos.
- Docente: Luis Enrique Paraguay Arzapalo.
- Año: 2026.

## 11. Repositorio

Código fuente, notebook y documentación del laboratorio:

[SI-LAB14-Sistemas_Difusos](https://github.com/arnold-ucv/SI-LAB14-Sistemas_Difusos.git)

---

*Proyecto académico desarrollado con fines educativos para aplicar los fundamentos de la lógica difusa en sistemas inteligentes.*

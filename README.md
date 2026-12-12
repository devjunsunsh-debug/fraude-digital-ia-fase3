# Fraude digital potenciado por IA – Fase 3: validación y evaluación del modelo

Actividad 6 del curso **Fundamentos Matemáticos y Estadísticos para la Inteligencia Artificial** (Corporación Universitaria Iberoamericana). Profesor: Joaquin Sánchez.

**Equipo:** Cristian Camilo Alvarado Beltrán · Mónica Liseth Arce Sánchez · Marco Antonio Benavides Ipaz

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/devjunsunsh-debug/fraude-digital-ia-fase3/blob/main/Fase3_Validacion_Modelo_Fraude_Digital.ipynb)

## Qué hay en el repositorio

| Archivo | Contenido |
|---|---|
| `Fase3_Validacion_Modelo_Fraude_Digital.ipynb` | Notebook de la Fase 3, ya ejecutado (con resultados y gráficas) |
| `data/spaphish.csv.gz` | Copia del dataset SpaPhish (1.395 correos en español, 47 variables), comprimida |

## Cómo ejecutarlo

1. Abra el notebook con el botón **Abrir en Colab**.
2. Ejecute *Entorno de ejecución → Ejecutar todas*. Los datos se descargan solos de este repositorio; no hay que subir nada.
3. Tarda unos 6 minutos (la validación cruzada anidada es la parte más lenta). La semilla fija (42) hace que los resultados sean reproducibles.

En un equipo local: `pip install pandas numpy scipy scikit-learn statsmodels matplotlib seaborn` y ejecute el notebook desde la carpeta del repositorio.

## Flujo del análisis

Datos → limpieza y deduplicación → partición 80/20 (prueba reservada) → línea base (DummyClassifier) → regresión logística base → ajuste de hiperparámetros y regularización (validación cruzada anidada) → pruebas de hipótesis (Wilcoxon, t pareada) → umbral para priorizar el recall → evaluación final (bootstrap, McNemar) → validación temporal y explicabilidad.

## Datos y licencia

SpaPhish se publica con licencia **CC BY 4.0**, que permite redistribuirlo citando a sus autores:

> Bustio-Martínez, L., Fuentes-Fuentes, V., Agudelo-Fuentes, L. F., Herrera-Semenets, V., Llanes-Guilarte, D., Trujillo-Fernández, F. A., Cardeña-Matamoros, C. A., Betancourt-Moreno, C. F., Haase-Hernández, J. I., Molano-Jiménez, A. G., y van den Berg, J. (2026). *SpaPhish: A Spanish dataset for phishing and psychological pattern detection* (Versión 3) [Conjunto de datos]. Mendeley Data. https://doi.org/10.17632/hz2d6gz7pc.3

El archivo se incluye sin modificaciones, solo comprimido con gzip.

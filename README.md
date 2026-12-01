# PREDECIR LOS BEATS PER MINUTE DE CANCIONES

En este proyecto se quiere entrenar un algoritmo de regresión para predecir los beats per minute de las canciones a partir de los datos entregados, los cuales, cuentan con 9 independientes y una dependiente que es el valor de los BPM.

## ESTRUCTURA DEL REPOSITORIO

```text
|   .gitattributes
|   README.md
|   requirements.txt
|
+---data
|   \---Beats_PM # Contiene los archivos con los datos utilizados.
|           analisis_mood.csv           # Resutados de los modelos
|           correlaciones_bpm.csv
|           informacion_mutua.csv
|           resultados_modelos_benja.csv
|           resultados_modelos_esteban.csv
|           sample_submission.csv       # Datos descargados de Kaggel
|           test.csv                       
|           train.csv
|           X_test_original.csv         # Datos generados durante el proyecto
|           X_test_procesado.csv
|           X_train_original.csv
|           X_train_procesado.csv
|           y_test_procesado.csv
|           y_train_procesado.csv
|
+---notebooks
|       Analisis_Datos_BPM.ipynb        # Contiene el análisis de los datos
|       Evaluacion_BPM.ipynb            # Contiene la evaluación y conclusiones
|       Modelos_Benja.ipynb             # Modelos avanzados
|       Modelos_Esteban.ipynb           # Modelos base
|       requirements.txt                # Version de las librerías usadas
|
+---other
|       ML Challenge - Supervisado y No Supervisado - 2026_2027.pdf # Instrucciones
|
\---results  

## Tecnologías Utilizadas
Python 3.14
Pandas y Numpy          Manipulación y limpieza de daos
Matplotlib y Seaborn    Visualización de resultados
Sci-kit learn           Entrenamiento y métricas
XGBoost

## INSTALACIÓNN Y EJECUCIÓN
1. Clona el repositorio
2. Crea un un entorno virtual
3. Instala las dependencias desde el archivo requirements.txt
4. Ejecutar los archivos en el siguiente orden:
    - Analisis_de_Datos
    - Modelos_Esteban
    - Modelos_Benja
    - Evaluacion
        

## Authors: 
- Esteban Calle
- Sergio Madaleno Figueroa
- Johan Jiménez
- Benjamín Carbonell

# Mapa-Sonoro-La-Victoria
Proyecto del curso Inteligencia Artificial Aplicada, Universidad de Lima (2026-2).
ODS 11: Ciudades y Comunidades Sostenibles.

Clasificador de sonidos hecho en Orange que reconoce cuatro tipos de sonido
(claxons, ruido de fondo, ladridos y risas) a partir de 36 características de cada audio.
Se compararon cuatro modelos (Random Forest, SVM, kNN y regresión logística) y se
eligió la SVM, que se probó con audios nuevos para describir ocho zonas de La Victoria.

## Integrantes
- Alessandro Cordova Egoavil
- Daniel Alessandro Morote Huayhua
- Edgar Calderon Cuya
- Miguel Angel Paucar Chavarría

Profesora: Luz Aydely Herrera Santillan

## Archivos
- `Generar_Data.py`: código en Python que calcula las 36 características de cada audio.
- `Mapa_Sonoro.ows`: flujo de trabajo de Orange.
- `Data_Sonidos.csv`: base de entrenamiento (240 audios, 60 por clase).
- `Data_Sonidos_Nuevos.csv`: 50 audios nuevos grabados por el grupo, usados solo para probar el modelo.

## Datos
Cada fila del CSV es un audio. Columnas: archivo, zona, hora, 36 características
(promedio y desviación estándar de 13 MFCC, centroide, ancho de banda, rolloff, ZCR y RMS) y clase.
Los 240 audios de entrenamiento se obtuvieron de internet.
Los 50 audios nuevos los grabó el grupo en La Victoria.

## Cómo ejecutarlo
1. Instalar [Orange 3](https://orangedatamining.com/download/).
2. Abrir `Orange.ows`.
3. En los widgets File y File (1), volver a elegir los CSV, porque el flujo guarda las rutas del computador donde se creó.
4. Revisar Test and Score, Confusion Matrix y Predictions.

Para calcular las características desde audios nuevos: Se usa el codigo de Python.

## Resultados
En validación cruzada de 10 pliegues la SVM obtuvo exactitud 0.963 y AUC 0.995.
Con los 50 audios nuevos acertó 49 (exactitud 0.980).

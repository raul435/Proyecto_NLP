# Traducción automática neuronal del inglés al español

Proyecto final integrador de Procesamiento de Lenguaje Natural. Comparamos cuatro modelos de traducción del inglés al español sobre la misma partición de prueba de Tatoeba/ManyThings. Evaluamos la calidad de las traducciones, el comportamiento durante el entrenamiento y el costo computacional.

## Modelos

| Modelo | Arquitectura | Entrenamiento |
| --- | --- | --- |
| A | BiLSTM con atención de Luong | Desde cero durante 15 épocas |
| B | Transformer compacto, con 2 capas por lado, 4 cabezas y dimensión 128 | Desde cero durante 15 épocas |
| C | Transformer base, con 6 capas por lado, 8 cabezas y dimensión 512 | Desde cero durante 15 épocas |
| D | Opus-MT (`Helsinki-NLP/opus-mt-en-es`) | Dos configuraciones de ajuste fino, de 3 épocas cada una |

## Datos y evaluación

Usamos el corpus paralelo Tatoeba/ManyThings. Conservamos los pares con entre 8 y 120 palabras en inglés y hasta 120 en español. Mezclamos los pares con semilla `23` y aplicamos una partición de 80 % para entrenamiento, 10 % para validación y 10 % para prueba.

| Entrenamiento | Validación | Prueba | SHA-256 Test Audit ID |
| ---: | ---: | ---: | --- |
| 29,130 | 3,641 | 3,642 | `dbac04ac5648` |

Los vocabularios de A, B y C se construyeron solo con entrenamiento. Elegimos los checkpoints por pérdida de validación y reservamos la partición de prueba para la evaluación final. Para calcular BLEU con `sacrebleu`, aplicamos la misma normalización a las predicciones y a las referencias. Los grupos de longitud se definen por el número de palabras de la oración en inglés.

## Resultados

| Modelo | BLEU global | BLEU (8–18 palabras) | BLEU (>18 palabras) | Parámetros entrenables |
| --- | ---: | ---: | ---: | ---: |
| A · BiLSTM + atención | 30.89 | 31.08 | 22.62 | 14,424,666 |
| B · Transformer compacto | 7.32 | 7.40 | 3.85 | 3,698,906 |
| C · Transformer base | 24.75 | 25.03 | 11.87 | 55,207,258 |
| D · Opus-MT (ajuste completo) | 58.56 | 58.49 | 59.76 | 77,943,296 |

D obtuvo el mayor BLEU global. Entre los Transformers entrenados desde cero, C superó a B por **17.43 puntos** y el tiempo promedio por época subió de **16.42 a 55.23 segundos**. El grupo de más de 18 palabras contiene 31 oraciones, por lo que su BLEU describe un subconjunto pequeño.

## Cómo reproducir el experimento en Colab

1. Abre [Proyecto_NLP.ipynb](Proyecto_NLP.ipynb) en Google Colab y selecciona una GPU como acelerador.
2. Ejecuta las celdas iniciales. El notebook instala `sacrebleu`, monta Google Drive, descarga el corpus y construye los vocabularios. Al crear la partición, verifica que el ID de auditoría sea `dbac04ac5648` antes de continuar.
3. Ejecuta las secciones A, B, C y D en orden. C reutiliza las definiciones del Transformer y del entrenamiento de B. La sección D instala `transformers`, `sentencepiece` y `sacremoses`.
4. Consulta las salidas de evaluación y las gráficas del notebook. Los checkpoints se guardan en `MyDrive/Proyecto_NLP_NMT` en la cuenta de Drive que montaste.

## Integrantes

- José Raúl Arredondo López
- Zacbe Ortega Obregón

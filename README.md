# Detección de uso de casco en obras · Construction Safety Detection

[Español](#español) | [English](#english)

[Abrir en Google Colab / Open in Google Colab](https://colab.research.google.com/github/Hanyer001/Proyecto-de-Procesamiento-de-Im-genes-Digitales-y-Visi-n-por-Computador/blob/main/proyecto.ipynb)

## Español

Estudio académico de **detección de infracciones por ausencia de casco de seguridad** mediante un detector YOLOv8n ajustado al conjunto de datos, YOLO-World de vocabulario abierto y los modelos de visión y lenguaje Florence-2 y Moondream2.

Proyecto desarrollado **en dupla** para la asignatura **Procesamiento de Imágenes Digitales y Visión por Computador** de la **Universidad Alberto Hurtado**. El cuaderno y las demostraciones están en español.

### Autores

| Integrante | Perfil de GitHub | Participación |
| --- | --- | --- |
| Hanyer | [@Hanyer001](https://github.com/Hanyer001) | Coautor del proyecto académico |
| rvvnald | [@rvvnald](https://github.com/rvvnald) | Coautor del proyecto académico |

**Este trabajo fue realizado conjuntamente por ambos integrantes.** Que el repositorio esté alojado en la cuenta de Hanyer001 y que los commits hayan sido publicados desde esa cuenta no implica autoría individual. Ambos integrantes comparten el mérito del proyecto; no se atribuyen tareas específicas sin documentarlas previamente.

**[Ver cuaderno](proyecto.ipynb)** · [Demostración del detector](https://youtu.be/HCQj_n97s-8) · [Discusión sobre despliegue](https://youtu.be/XaC0UP39Vbw)

### Pregunta de investigación

¿Cómo se comportan un detector especializado, uno de vocabulario abierto y modelos de visión y lenguaje al determinar si un trabajador de una obra **no lleva casco**?

El experimento utiliza el conjunto **Construction Site Safety de Roboflow, versión 30**, y extrae aproximadamente un fotograma por segundo de un video de demostración independiente. Explora localización de objetos, clasificación de eventos, tiempo de inferencia y sensibilidad a la formulación del prompt.

### Modelos y enfoques

| Enfoque | Modelo | Función en el experimento |
| --- | --- | --- |
| Vocabulario cerrado | YOLOv8n con fine-tuning | Detecta clases del conjunto de datos, incluida `NO-Hardhat`. |
| Vocabulario abierto | YOLOv8s-World | Busca las clases textuales `hard hat`, `head` y `person`. |
| Visión y lenguaje con localización | Florence-2-base | Demuestra la localización mediante cajas a partir de una consulta textual. |
| Visión y lenguaje generativo | Moondream2, revisión `2024-05-20` | Responde preguntas sobre ausencia de casco y permite explorar variaciones del prompt. |

### Resultados registrados a nivel de evento

La evaluación final contiene **14 fotogramas etiquetados manualmente**, seis de ellos con infracciones por ausencia de casco. Los valores corresponden a las salidas guardadas del cuaderno y no a una nueva ejecución independiente.

| Modelo | Verdaderos positivos | Falsos positivos | Falsos negativos | F1 de evento |
| --- | ---: | ---: | ---: | ---: |
| YOLOv8n | 2 | 1 | 4 | 0.444 |
| YOLO-World | 0 | 0 | 6 | 0.000 |
| Moondream2 | 6 | 8 | 0 | 0.600 |

Moondream2 predijo una infracción en todos los fotogramas evaluados. Su F1 más alto en esta muestra no demuestra una capacidad útil para distinguir escenas con y sin infracciones. YOLOv8n omitió cuatro de los seis fotogramas positivos. **Estos resultados no validan un sistema de supervisión de seguridad para producción.**

La heurística de YOLO-World considera una detección de `head` como indicio de ausencia de casco, sin establecer la asociación persona–cabeza–casco. Florence-2 se demuestra por separado y no tiene un resultado F1 final de evento en el cuaderno.

### Cómo reproducir el estudio

El cuaderno está preparado para un **entorno Python de Google Colab con GPU CUDA** y rutas `/content/`. Las ejecuciones guardadas utilizaron una Tesla T4.

1. Descarga o clona el repositorio y abre `proyecto.ipynb` en Colab o en un entorno compatible.
2. Revisa las celdas de instalación y utiliza un entorno aislado. Se instalan Ultralytics, Roboflow y una versión fijada de Transformers para los experimentos con VLM.
3. Descarga Construction Site Safety, versión 30, desde Roboflow con tus propias credenciales, proporcionadas durante la ejecución. No publiques claves en el repositorio.
4. Proporciona tu video y ajusta la ruta `/content/videoplayback 2.mp4` y las rutas del conjunto de datos.
5. Ejecuta la extracción de fotogramas y el entrenamiento antes de las celdas que cargan el checkpoint generado `best.pt`.
6. Revisa cada fotograma y alinea las etiquetas con el orden numérico de sus nombres antes de evaluar. La lista de etiquetas incluida no debe reutilizarse con un video distinto.

El repositorio contiene el cuaderno; el conjunto de datos, el video de entrada y los pesos entrenados se obtienen o generan por separado. No es una aplicación de inferencia lista para ejecutar.

### Limitaciones y próximos pasos

- La muestra de 14 fotogramas es demasiado pequeña para sostener conclusiones de generalización o despliegue.
- La evaluación recorta predicciones y etiquetas a su longitud mínima. Una evaluación reproducible debería rechazar longitudes diferentes.
- Las métricas de cajas y el F1 binario de evento responden a preguntas distintas. Antes de comparar la validación de YOLO-World con el detector ajustado, debe revisarse la correspondencia de identificadores de clase.
- Los tiempos guardados proceden de rutas de ejecución diferentes. La medición de Moondream2 excluye la codificación de la imagen, por lo que no constituye una comparación de latencia completa entre modelos.
- Las variantes de prompts en español e inglés generan respuestas diferentes; buscar la palabra `yes` en la respuesta es un clasificador limitado.
- Hay ajustes de dependencias específicos del entorno, incluido un módulo ficticio `flash_attn`, y celdas que cargan código remoto de modelos. Para reproducir el estudio de forma fiable se requiere depurar el entorno y fijar las revisiones.

Una continuación del trabajo debería incluir un conjunto de evaluación independiente y más amplio, correspondencias de clases verificadas, precisión, exhaustividad y matrices de confusión, mediciones repetidas de latencia y prompts consistentes. La revisión humana sigue siendo necesaria al valorar resultados relacionados con seguridad.

### Dependencias y atribución

Se utilizan Ultralytics YOLO, Roboflow, PyTorch, OpenCV, Hugging Face Transformers, Florence-2 y Moondream2. Consulta las licencias y fichas de las versiones concretas de los datos, bibliotecas y modelos antes de redistribuirlos. El repositorio no declara una licencia general.

---

## English

### Construction Safety Detection — Computer Vision Study

### Authors

| Team member | GitHub profile | Credit |
| --- | --- | --- |
| Hanyer | [@Hanyer001](https://github.com/Hanyer001) | Academic project co-author |
| rvvnald | [@rvvnald](https://github.com/rvvnald) | Academic project co-author |

**This academic project was developed jointly by a two-person team** for the Digital Image Processing and Computer Vision course at Universidad Alberto Hurtado. Both members share credit for the project. Hosting the repository and publishing commits under Hanyer001's account does not imply sole authorship. Specific individual responsibilities are not assigned here without prior documentation.

An academic notebook exploring **hard-hat violation detection** with a fine-tuned YOLOv8n detector, open-vocabulary YOLO-World, Florence-2 and Moondream2.

Developed for the Digital Image Processing and Computer Vision course at Universidad Alberto Hurtado. The notebook and demonstrations are in Spanish.

**[Read the notebook](proyecto.ipynb)** · [Detector demonstration](https://youtu.be/HCQj_n97s-8) · [Deployment discussion](https://youtu.be/XaC0UP39Vbw)

### Research question

How do a task-specific detector, an open-vocabulary detector and vision-language models behave when asked whether a construction worker is **not wearing a hard hat**?

The notebook uses the Construction Site Safety dataset from Roboflow, version 30, and samples a separate demonstration video at approximately one frame per second. It explores localization, event-level classification, inference time and sensitivity to prompt wording.

### Approaches

| Approach | Model | Role in the experiment |
| --- | --- | --- |
| Closed vocabulary | Fine-tuned YOLOv8n | Detects dataset classes, including `NO-Hardhat`. |
| Open vocabulary | YOLOv8s-World | Uses text classes such as `hard hat`, `head` and `person`. |
| Grounded vision-language model | Florence-2-base | Demonstrates bounding-box grounding for a text query. |
| Generative vision-language model | Moondream2, revision `2024-05-20` | Answers questions about missing hard hats and is tested with prompt variations. |

### Recorded event-level results

The final evaluation cell contains **14 manually labeled video frames**, including six positive hard-hat violations. These values come from the notebook's saved outputs; they have not been independently reproduced here.

| Model | True positives | False positives | False negatives | Event F1 |
| --- | ---: | ---: | ---: | ---: |
| YOLOv8n | 2 | 1 | 4 | 0.444 |
| YOLO-World | 0 | 0 | 6 | 0.000 |
| Moondream2 | 6 | 8 | 0 | 0.600 |

Moondream2 predicted a violation in every evaluated frame. Its higher F1 in this small sample therefore does not establish useful discrimination between safe and unsafe frames. YOLOv8n also missed four of six positive frames. These results do **not** validate a production safety-monitoring system.

The YOLO-World event heuristic treats a detected `head` as evidence of a missing hard hat; it does not establish a person-to-head-to-helmet association. Florence-2 is demonstrated separately and has no final event-level F1 result in the notebook.

### Reproduce the study

The notebook is designed around a **Google Colab-style Python environment with a CUDA GPU** and `/content/` paths. The recorded runs used a Tesla T4.

1. Download or clone this repository and open `proyecto.ipynb` in Colab or a compatible notebook environment.
2. Review its installation cells and use an isolated runtime. The notebook installs Ultralytics, Roboflow and a pinned Transformers version for its VLM experiments.
3. Download Construction Site Safety version 30 through Roboflow using your own credentials, entered at runtime. Never commit a key.
4. Supply your own input video and update the `/content/videoplayback 2.mp4` path and dataset paths.
5. Run frame extraction and training before cells that load the generated `best.pt` checkpoint.
6. Review each sampled frame and align its label with the numerical filename order before running event evaluation. Do not reuse the included label list for a different video.

The repository contains the notebook, not the dataset, input video or trained weights. It is not a ready-to-run inference application.

### Limitations and next steps

- The 14-frame event sample is too small to support generalization or a deployment claim.
- The evaluation truncates predictions and labels to their minimum length. A reproducible evaluation should reject mismatched lengths instead.
- Box-level metrics and binary event F1 answer different questions. YOLO-World's saved box validation requires review of class-ID mapping before comparison with the fine-tuned detector.
- Saved timing outputs use different execution paths. Moondream's timed answer excludes image encoding, so these figures are not an end-to-end speed benchmark across models.
- Spanish and English prompt variants produce different answers; parsing an answer by checking for `yes` is a limited classifier.
- The notebook contains environment-specific dependency workarounds, including a dummy `flash_attn` module, and cells that load remote model code. It needs environment cleanup and pinned revisions before reliable reproduction.

A stronger follow-up would use a larger held-out event dataset, verified class mappings, precision/recall and confusion matrices, repeated latency measurements and consistent prompts. Human review remains necessary when assessing safety-related outputs.

### Dependencies and attribution

The experiment uses Ultralytics YOLO, Roboflow, PyTorch, OpenCV, Hugging Face Transformers, Florence-2 and Moondream2. Consult the licenses and model cards for the exact dataset, package and model revisions you use before redistribution. No repository-wide license is declared here.


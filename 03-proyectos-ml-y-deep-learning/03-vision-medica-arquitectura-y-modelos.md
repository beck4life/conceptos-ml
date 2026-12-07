# 03. Proyecto Aplicado: Visión Médica (Detección de Cáncer en Radiografías)

> **Dudas clave que resuelve:**
> - ¿Qué algoritmos de Deep Learning se usan para detectar cáncer en radiografías?
> - ¿Qué modelos preentrenados existen en Hugging Face y ecosistema abierto?
> - ¿Qué cuidados críticos exige un proyecto médico real?

---

## 1. Algoritmos y Arquitecturas Principales

Para imágenes médicas se usa **Aprendizaje Supervisado con Deep Learning (Visión por Computadora)**:

- **Redes Neuronales Convolucionales (CNNs):** El estándar más probado para detectar bordes, texturas, masas y nódulos.
  - Arquitecturas clave: **DenseNet** (muy popular en radiología; *CheXNet* usa `DenseNet-121`), **ResNet**, **EfficientNet** y **ConvNeXt**.
- **Vision Transformers (ViT) e híbridos (ej. Swin Transformer):** Capturan relaciones globales en toda la imagen; brillan con buen preentrenamiento o grandes datasets.

### Según el tipo de salida que necesites
- **Clasificación (sí/no o probabilidad):** CNN o ViT con capa final de clasificación.
- **Detección de objetos (ubicar tumor con recuadro):** Faster R-CNN, RetinaNet o YOLO.
- **Segmentación (delimitar la forma exacta de la lesión):** **U-Net** o **nnU-Net** (estándar en segmentación médica).

---

## 2. Modelos Conocidos y Descargables en Hugging Face

En la práctica **casi nunca se entrena desde cero**; se usa **Transfer Learning / Fine-Tuning** partiendo de un modelo preentrenado.

### Radiografías de tórax (cáncer de pulmón, nódulos y masas)
- **`microsoft/rad-dino`** *(Hugging Face)*: Vision Transformer (DINOv2) preentrenado en cientos de miles de radiografías de tórax. Excelente base para *fine-tuning*.
- **`google/cxr-foundation`** *(Hugging Face)*: Genera *embeddings* médicos de alta calidad; ideal si tienes pocos datos etiquetados.
- **`google/medgemma`** *(Hugging Face)*: Modelos multimodales abiertos (imagen + texto) entrenados en imágenes médicas.
- **`torchxrayvision`** *(librería Python)*: Trae `DenseNet-121` ya entrenado en datasets masivos (NIH, CheXpert, MIMIC) listo para predecir hallazgos como *Nodule* y *Mass*.

### Otros estudios médicos
- **Mamografías (cáncer de mama):** **Mirai** (MIT, open-source) o *backbones* de `timm`/HF (`ConvNeXt`, `EfficientNet`, `Swin`) afinados con datasets como RSNA Breast Cancer, CBIS-DDSM o VinDr-Mammo.
- **Tomografías (CT) y Resonancias (MRI) 3D:** **MONAI Model Zoo** (ej. `lung_nodule_ct_detection`) y **nnU-Net**.
- **Biopsias / Histopatología:** `MahmoodLab/UNI` y `prov-gigapath/prov-gigapath`.
- **Cáncer de piel (melanoma):** `google/derm-foundation` o clasificadores ViT/ConvNeXt sobre el dataset ISIC.

> **Aviso crítico:** Ningún modelo abierto de Hugging Face reemplaza un diagnóstico médico ni tiene certificación clínica (FDA/CE). Sirven para prototipos, investigación o punto de partida para validación clínica rigurosa.

---

## 3. Reglas de Oro en Proyectos Médicos Reales

1. **Formato DICOM (`.dcm`):** En hospitales las radiografías no vienen en `.png`/`.jpg`; se leen con `pydicom` o **MONAI**.
2. **División por paciente (`patient_id`):** Usa `GroupShuffleSplit` de `scikit-learn` para que varias radiografías del mismo paciente **nunca** queden unas en *train* y otras en *val/test* (evita *data leakage*).
3. **Desbalanceo:** Usa *Data Augmentation*, `pos_weight` en la función de pérdida o *Focal Loss*.
4. **Métricas clínicas:** Prioriza **Sensibilidad (Recall)** (no dejar pasar un cáncer), **AUC-ROC** y ajuste de umbral (ej. `0.25`–`0.35`).
5. **Explicabilidad (XAI):** Usa **Grad-CAM** para generar mapas de calor y comprobar que el modelo mira los pulmones/lesión y **no** textos en las esquinas, marcas del hospital o tubos médicos (*shortcut learning*).

Siguiente paso (código PyTorch + `transforms.Compose` + Fine-Tuning en 2 etapas): [04-vision-medica-pytorch-y-fine-tuning.md](./04-vision-medica-pytorch-y-fine-tuning.md).

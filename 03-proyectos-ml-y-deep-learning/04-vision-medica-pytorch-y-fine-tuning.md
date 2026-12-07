# 04. Tutorial Práctico: PyTorch, `transforms.Compose` y Fine-Tuning en 2 Etapas

> **Dudas clave que resuelve:**
> - ¿Cómo se ve el código completo de entrenamiento e inferencia de radiografías en PyTorch?
> - ¿Qué hace exactamente cada línea de `transforms.Compose` y por qué hay dos (`train_transforms` vs. `val_transforms`)?
> - ¿Cómo se hace *Fine-Tuning* en 2 etapas con un modelo de Hugging Face (`microsoft/rad-dino`)?

---

## 1. Entendiendo `transforms.Compose` (Preprocesamiento de Imágenes)

`transforms.Compose([...])` encadena pasos en orden para preparar cada imagen antes de entrar a la red neuronal:

```python
train_transforms = transforms.Compose([
    transforms.Grayscale(num_output_channels=3),  # 1. Convierte 1 canal (gris) a 3 canales (RGB)
    transforms.Resize((224, 224)),                # 2. Tamaño uniforme para el batch
    transforms.RandomHorizontalFlip(),            # 3. Data Augmentation (solo train)
    transforms.RandomRotation(10),                # 4. Rotación aleatoria ±10° (solo train)
    transforms.ToTensor(),                        # 5. Convierte a tensor y escala [0.0, 1.0]
    transforms.Normalize([0.485, 0.456, 0.406],   # 6. Estandarización con media/std de ImageNet
                         [0.229, 0.224, 0.225]),
])

val_transforms = transforms.Compose([
    transforms.Grayscale(num_output_channels=3),
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize([0.485, 0.456, 0.406],
                         [0.229, 0.224, 0.225]),
])
```

- **¿Por qué hay dos?**
  - `train_transforms` agrega variaciones aleatorias (*Data Augmentation*) para evitar *overfitting* (nota: en tórax usa `HorizontalFlip` con cuidado porque el corazón está a la izquierda).
  - `val_transforms` es **determinista** (sin nada aleatorio) para evaluar e inferir sobre la imagen real tal cual es.

---

## 2. Ejemplo Completo en PyTorch (`DenseNet-121` con Transfer Learning)

Estructura de carpetas esperada:
```text
datos/
├── train/ (sano/, cancer/)
└── val/   (sano/, cancer/)
```

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader
from torchvision import datasets, models, transforms
from PIL import Image

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# 1. Cargar datasets (usando train_transforms y val_transforms definidos arriba)
train_ds = datasets.ImageFolder("datos/train", transform=train_transforms)
val_ds   = datasets.ImageFolder("datos/val",   transform=val_transforms)

train_loader = DataLoader(train_ds, batch_size=32, shuffle=True)
val_loader   = DataLoader(val_ds,   batch_size=32, shuffle=False)

# 2. Modelo preentrenado + nueva capa binaria (1 salida)
model = models.densenet121(weights=models.DenseNet121_Weights.DEFAULT)
model.classifier = nn.Linear(model.classifier.in_features, 1)
model = model.to(device)

# 3. Pérdida (pos_weight compensa pocos positivos) y optimizador
criterion = nn.BCEWithLogitsLoss(pos_weight=torch.tensor([3.0]).to(device))
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-4)

# 4. Bucle de entrenamiento
for epoch in range(10):
    model.train()
    train_loss = 0.0
    for images, labels in train_loader:
        images = images.to(device)
        labels = labels.float().unsqueeze(1).to(device)

        optimizer.zero_grad()
        logits = model(images)
        loss = criterion(logits, labels)
        loss.backward()
        optimizer.step()
        train_loss += loss.item()

    print(f"Epoch {epoch+1}/10 - Loss: {train_loss/len(train_loader):.4f}")

torch.save(model.state_dict(), "modelo_radiografias.pt")
```

### Inferencia sobre una radiografía nueva
```python
model.eval()  # Desactiva Dropout y modo entrenamiento

def predecir_radiografia(ruta_imagen: str) -> float:
    img = Image.open(ruta_imagen)
    tensor = val_transforms(img).unsqueeze(0).to(device)
    with torch.no_grad():  # Ahorra memoria y acelera
        prob = torch.sigmoid(model(tensor)).item()
    return prob

print(f"Probabilidad de cáncer: {predecir_radiografia('nueva_radiografia.png'):.2%}")
```

---

## 3. Fine-Tuning Profesional en 2 Etapas (Hugging Face: `microsoft/rad-dino`)

Para entrenar en GPU (Google Colab T4/A100, Kaggle Notebooks o NVIDIA local):
```bash
pip install torch torchvision transformers scikit-learn pydicom pillow
```

La estrategia más estable consta de **2 etapas**:
1. **Etapa 1 — Linear Probing (congelar base):** Congelas el modelo preentrenado (`requires_grad = False`) y entrenas solo la cabeza clasificadora (3–5 épocas, `lr=1e-3`). Así no destruyes lo que el modelo ya sabía.
2. **Etapa 2 — Fine-Tuning completo (descongelar):** Descongelas el modelo y ajustas con un `learning rate` muy bajo (`1e-5` a `3e-5`, 10–20 épocas), guardando el checkpoint con mejor **AUC-ROC** en validación.

```python
import torch
import torch.nn as nn
from transformers import AutoImageProcessor, AutoModel

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

model_name = "microsoft/rad-dino"
processor = AutoImageProcessor.from_pretrained(model_name)
backbone = AutoModel.from_pretrained(model_name)

class CancerClassifier(nn.Module):
    def __init__(self, backbone):
        super().__init__()
        self.backbone = backbone
        self.head = nn.Sequential(
            nn.Dropout(0.3),
            nn.Linear(backbone.config.hidden_size, 1),
        )

    def forward(self, pixel_values):
        outputs = self.backbone(pixel_values=pixel_values)
        cls_embedding = outputs.last_hidden_state[:, 0]
        return self.head(cls_embedding)

model = CancerClassifier(backbone).to(device)

# Etapa 1: Congelar backbone y entrenar solo la cabeza
for param in model.backbone.parameters():
    param.requires_grad = False
optimizer = torch.optim.AdamW(model.head.parameters(), lr=1e-3)
# -> Correr 3-5 épocas...

# Etapa 2: Descongelar todo y ajustar con learning rate bajo
for param in model.backbone.parameters():
    param.requires_grad = True
optimizer = torch.optim.AdamW(model.parameters(), lr=2e-5, weight_decay=1e-2)
# -> Correr 10-20 épocas guardando el mejor AUC en validación...
```

---

## Ponlo en práctica

1. Practica con datasets públicos en Kaggle/PhysioNet: **NIH ChestX-ray14**, **CheXpert** o **VinDr-CXR**.
2. Recuerda verificar siempre tu modelo con **Grad-CAM** para confirmar que no esté haciendo trampa con marcas del hospital.
3. Siguiente módulo (MLOps y Producción): [01-arquitectura-desacoplada-y-ciclo-mlops.md](../04-mlops-y-produccion/01-arquitectura-desacoplada-y-ciclo-mlops.md).

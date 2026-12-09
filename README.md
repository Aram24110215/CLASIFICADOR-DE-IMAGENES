# CLASIFICADOR-DE-IMAGENES


## 📁 Estructura del Dataset
El modelo requiere que las imágenes estén organizadas en una carpeta raíz llamada `dataset` con la siguiente estructura de subcarpetas:
```text
dataset/
├── dataset_cartera/  (30 imágenes)
├── dataset_lentes/   (30 imágenes)
└── dataset_reloj/    (30 imágenes)
```

---

## 🛠️ Requisitos de Software y Librerías
El código está diseñado para ejecutarse en entornos de Python 3 (preferiblemente **Google Colab**, ya que incluye la mayoría de librerías instaladas por defecto y aceleración por GPU).

* **TensorFlow** (v2.x)
* **NumPy**
* **Matplotlib**
* **Scikit-learn**

---

## 🚀 Cómo "Compilar" y Ejecutar el Código

En Python, el código no se compila en un archivo ejecutable binario (como en C++ o Java), sino que se **interpreta y compila al vuelo** celda por celda en la máquina virtual. Sigue estos pasos para ejecutar el proyecto:

### Paso 1: Configurar y Estructurar los Datos
Ejecuta la primera celda de código para descomprimir el archivo `dataset.zip` y organizar las imágenes automáticamente en la estructura de carpetas necesaria.

### Paso 2: Cargar y Dividir el Dataset
La segunda celda lee el directorio de imágenes, las redimensiona a `224x224` píxeles para ser compatibles con MobileNetV2 y separa de forma aleatoria un **80% para entrenamiento** y un **20% para validación**.

### Paso 3: Definir y Compilar el Modelo
En esta etapa se configura la red neuronal:
1. Se importa **MobileNetV2** preentrenada con la base de datos *ImageNet*.
2. Se congelan sus capas (`base.trainable = False`) para mantener sus conocimientos previos de extracción de características.
3. Se añade una capa de reescalado para normalizar los píxeles a un rango de `[-1, 1]`.
4. Se define la capa de salida con activación `softmax` para 3 clases.

**La compilación real del modelo se realiza con la función `.compile()`:**
```python
modelo.compile(
    optimizer="adam", 
    loss="sparse_categorical_crossentropy", 
    metrics=["accuracy"]
)
```
* *Optimizer (Adam):* Se encarga de ajustar los pesos de la red de manera eficiente.
* *Loss (Pérdida):* Mide qué tan equivocado está el modelo durante el entrenamiento.
* *Metrics (Exactitud):* Monitorea el porcentaje de aciertos en cada época.

### Paso 4: Entrenamiento del Modelo
Ejecuta la celda del comando `.fit()`. Esto iniciará el entrenamiento del clasificador durante **8 épocas**. Aquí el modelo aprende a asociar los patrones visuales con las etiquetas correctas.

### Paso 5: Evaluación y Pruebas
* Ejecuta la celda de evaluación para visualizar las gráficas de rendimiento y la **Matriz de Confusión**.
* Usa la última celda de pruebas para subir un archivo local (imagen o `.zip`) y verificar cómo predice el modelo en tiempo real con nuevas fotos.

### Paso 5: Evaluación y Pruebas
* Ejecuta la celda de evaluación para visualizar las gráficas de rendimiento y la **Matriz de Confusión**.
* Usa la última celda de pruebas para subir un archivo local (imagen o `.zip`) y verificar cómo predice el modelo en tiempo real con nuevas fotos.

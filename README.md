# Análisis, Reproducción y Evaluación de `unitary/toxic-bert`

Proyecto Final de **Procesamiento de Lenguaje Natural (PLN)** — Facultad de Matemáticas, Universidad Autónoma de Yucatán (UADY).

* **Profesor:** Dr. Jorge Carlos Reyes Magaña
* **Integrantes del equipo:**
  * Alejandro Lopez Maldonado
  * Emily Victoria Rojas Meneses
  * Zyanya Valeria Unzueta Amador
  * Hector Ivan Vega Escobar

---

## Descripción del Proyecto

Este proyecto analiza, reproduce y evalúa el modelo [`unitary/toxic-bert`](https://huggingface.co/unitary/toxic-bert) (correspondiente al modelo `original` de la librería **Detoxify**), diseñado para la **clasificación de texto multietiqueta** de toxicidad en comentarios en inglés.

El modelo clasifica textos en **6 categorías independientes** mediante activación sigmoide:
1. `toxic`
2. `severe_toxic`
3. `obscene`
4. `threat`
5. `insult`
6. `identity_hate`

### Caso de Uso Propuesto
Sistema de apoyo a moderadores humanos en un **foro estudiantil universitario**, encargado de clasificar y priorizar comentarios entrantes según su nivel de riesgo y categoría de toxicidad, sin realizar bloqueos o censura automatizada.

---

## Estructura de la Libreta (`.ipynb`)

1. **Configuración y reproducibilidad (`0`):** Instalación de dependencias, fijación de semilla global (`SEED = 42`), registro de hardware/software y generación automática de `requirements.txt`.
2. **Descripción del modelo (`Parte 1`):** Ficha técnica (`bert-base-uncased`, 109.5 M de parámetros, AUC-ROC reportada de `0.98636`), propósito, usos previstos, limitaciones, sesgos detectados (falsos positivos por jerga positiva, incapacidad en español y caída de *recall* fuera de dominio) y caso de uso.
3. **Fundamento teórico (`Parte 2`):** Arquitectura Encoder-only de 12 capas Transformer, linaje, tokenización WordPiece (vocabulario de 30,522 subpalabras), detalles de preentrenamiento y ajuste fino (*Jigsaw Toxic Comment Classification Challenge*), métricas y vinculación con el curso.
4. **Implementación, reproducibilidad y resultados (`Parte 3`):** Ejecución, evaluación con métricas multietiqueta (AUC-ROC, Precisión, Recall, F1-score, Average Precision) y pruebas de error.
5. **Referencias:** Bibliografía académica y documentación oficial.

---

## Instalación y Ejecución

### 1. Requisitos previos
* Python 3.10 o superior (probado en Python 3.13.18).
* Se recomienda entorno con GPU o Google Colab, aunque la libreta también funciona en CPU.

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Ejecutar el proyecto
Abre el cuaderno Jupyter / Google Colab y selecciona **Entorno → Ejecutar todo** (*Runtime → Run all*).
* La libreta fija `SEED = 42` y se ejecuta de principio a fin sin requerir entradas manuales.
* Los resultados y artefactos generados se almacenan automáticamente en el directorio `results/`.

---

## Licencia y Créditos
* Modelo evaluado: [`unitary/toxic-bert`](https://huggingface.co/unitary/toxic-bert) (Laura Hanu & Unitary team, Licencia Apache-2.0).
# 🏛️ Detección de Fallas en Patrimonio Histórico con IA

## Proyecto de Tesis — Iglesia San Agustín, Arequipa, Perú
**Universidad Católica de Santa María**

---

## ¿Qué hace este proyecto?

Utiliza **Inteligencia Artificial (YOLOv8)** para detectar automáticamente fallas estructurales
y patologías visibles en imágenes de fachadas de patrimonio histórico, capturadas mediante **drones UAV**.

Las fallas que detecta incluyen:
- Grietas y fisuras en sillar
- Manchas de humedad
- Erosión superficial
- Pérdida de material
- Deterioro por contaminación

---

## Tecnologías utilizadas

| Herramienta | Uso |
|---|---|
| Python 3.x | Lenguaje base |
| YOLOv8 (Ultralytics) | Detección de objetos/anomalías |
| OpenCV | Procesamiento de imágenes |
| Google Colab | Entorno de ejecución (GPU gratuita) |
| Agisoft Metashape | Generación de modelos 3D (fase previa) |

---

## Cómo ejecutar el prototipo

1. Abre el notebook en Google Colab:
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](TU_LINK_AQUI)

2. Ejecuta las celdas en orden (Shift+Enter en cada una)

3. Para usar imágenes reales del dron, súbelas en la Celda 3B

---

## Estructura del proyecto
proyecto_fallas_patrimonio/
├── notebooks/
│   └── prototipo_deteccion_fallas.ipynb   ← Notebook principal
├── imagenes_prueba/                        ← Imágenes de prueba
├── resultados/                             ← Resultados generados
└── README.md

---

## Contexto académico

Este prototipo corresponde a la **Fase 4: Análisis con Machine Learning** del proyecto de tesis:

> *"Diseño de un modelo de Gestión para la optimización del mantenimiento de infraestructura
> en la Zona de Amortiguamiento del Centro Histórico de Arequipa mediante uso de Gemelos Digitales"*

La metodología completa integra:
**Dron UAV → Fotogrametría 3D → Detección ML → HBIM (Revit) → Gemelo Digital (Navisworks)**

---

## Estado actual

- [x] Prototipo funcional con imágenes de prueba
- [ ] Integración con imágenes reales del dron (2,042 imágenes disponibles)
- [ ] Fine-tuning con dataset etiquetado de patologías
- [ ] Integración con modelo HBIM

---

*Desarrollado como parte del proyecto de conservación del Centro Histórico de Arequipa — Patrimonio Cultural de la Humanidad (UNESCO)*

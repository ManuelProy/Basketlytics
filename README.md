# Basketball Pose Analytics

Análisis de jugadores de baloncesto a partir de estimación de pose sobre vídeo: detección de personas, extracción de puntos clave y visualización del movimiento.

## Qué incluye

- **Detección de pose con OpenPose**: instalación, inferencia sobre un vídeo y visualización del esqueleto.
- **Aplicación de demostración**: servidor Flask para subir un vídeo y ver el resultado, con acceso mediante QR desde el móvil.
- **Entrenamiento YOLOv5**: pipeline completo (detectar, validar, entrenar y visualizar) sobre un partido real del Socuellamos CB.

## Notebooks

| Notebook | Contenido |
|---|---|
| [`notebooks/pose-detection-app.ipynb`](notebooks/pose-detection-app.ipynb) | OpenPose + app Flask para analizar un vídeo |
| [`notebooks/yolov5-training-socuellamos.ipynb`](notebooks/yolov5-training-socuellamos.ipynb) | Entrenamiento y evaluación de YOLOv5 con un partido |

Los notebooks están sin outputs para mantener el repositorio ligero. Los resultados se regeneran ejecutándolos.

## Instalación

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

El notebook de OpenPose descarga el modelo y compila Caffe en Colab; sigue las celdas en orden. Para YOLOv5 se clona el repositorio oficial dentro de la sesión de Colab.

## Uso

```bash
jupyter lab notebooks/
```

Coloca los vídeos en `data/videos/` (ignorado por Git). Para la app, ejecuta la celda de Flask y abre la URL o escanea el QR.

## Estructura

```
├── notebooks/
│   ├── pose-detection-app.ipynb
│   └── yolov5-training-socuellamos.ipynb
├── data/                       # vídeos y fotogramas (no versionados)
├── .github/dependabot.yml
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Limitaciones

- Los notebooks dependen de Colab, GPU y descargas externas (OpenPose, YOLOv5, pesos).
- No hay seguimiento de jugadores entre fotogramas ni métricas deportivas agregadas.
- El modelo YOLOv5 se entrenó con un conjunto pequeño y no se ha validado en otros pabellones.
- Los resultados numéricos no están versionados; hay que reejecutar para obtenerlos.

## Licencia

MIT. Ver [`LICENSE`](LICENSE).

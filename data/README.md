# Datos

Los vídeos e imágenes no se versionan por tamaño. Coloca aquí:

```
data/
├── videos/          # partidos o clips de entrada (.mp4, .avi)
└── frames/          # fotogramas extraídos para anotar o inferir
```

Los notebooks esperan rutas locales; ajústalas en la primera celda. Para el entrenamiento YOLOv5 se recomienda exportar el dataset desde Roboflow o usar el formato YOLO con `images/` y `labels/`.

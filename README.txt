SoilPCA — demo de Iñaki Vázquez de la Fuente
Abre index.html en un navegador con internet (CDN de Plotly y SheetJS), o publica index.html en GitHub Pages. No requiere backend. Los datos no se envían a servidores por el código de la aplicación.
El ejemplo está integrado. Importa también el Excel adjunto. Asigna encabezado, primera fila de datos, identificador y roles. Calcula PCA y explora los gráficos.
Validación: bloques aleatorios, centrado, escalado e imputación ajustados en entrenamiento; error de reconstrucción de muestras retenidas en unidades preprocesadas. No es validación predictiva ni espacial. No se debe elegir el número de componentes solo por el mínimo RMSECV, que generalmente decrece al aumentar componentes.
Datos sintéticos. Prototipo, no herramienta validada para decisiones regulatorias. Las categorías de muestra colorean scores, las familias de analitos colorean loadings. Los datos bajo LOQ se tratan como ausentes; no hay tratamiento específico de censura.

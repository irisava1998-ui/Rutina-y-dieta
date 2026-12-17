# Dieta y entreno

App web estática (PWA) para llevar el control diario de dieta y entreno desde el iPhone. Sin servidor ni cuentas: todo funciona en el navegador.

## Uso en iPhone

1. Abre la URL de GitHub Pages en Safari.
2. Toca Compartir → «Añadir a pantalla de inicio».
3. Ábrela desde el icono: se verá como una app y, tras la primera visita, podrá abrir sin conexión.

## Qué incluye

- **Inicio:** saludo, tarjeta «Dieta de hoy» con anillo de kcal restantes y macros, siguiente sesión, peso, ciclo y accesos rápidos.
- **Dieta:** plantillas como planificado y check de «comido» por alimento o comida completa, progreso comido vs planificado, biblioteca editable, favoritos, historial y objetivos.
- **Entreno:** Mesociclo 11 visual (12 semanas, 5 días), posición guardada con siguiente sesión automática, registro por serie, última vez, progresión y récords.
- **Peso y Ciclo:** control de peso con gráfica y objetivo, y ciclo con calendario y predicción de regla/ventana fértil/ovulación. Registro diario de sangrado, dolor, síntomas, ánimo, energía, flujo cervical, test de ovulación, temperatura basal, notas y días de sexo (con corazón en el calendario). El análisis se recalcula al guardar: el sangrado de días seguidos propone confirmar el inicio de regla, un test positivo o una subida sostenida de temperatura ajustan la ovulación prevista y el flujo clara de huevo marca días fértiles probables. Importación opcional de un archivo de fechas (JSON/CSV/TXT) con vista previa, sin conexión con ninguna cuenta.
- **Nuevas rutinas:** subida de CSV/TXT con vista previa editable, pegar texto o duplicar el mesociclo y editarlo. Los PDF/XLSX no se interpretan automáticamente en esta versión: se guarda el nombre del archivo y se ofrece pegar el texto o duplicar.
- **Copia de seguridad:** exportar/importar todos los datos (dieta, entreno, peso y ciclo) en JSON.

## Aviso sobre los datos

Los registros se guardan **solo en el navegador de este dispositivo** (localStorage). No se sincronizan con la versión de Muse ni con otros dispositivos, y se pueden perder si se borran los datos de Safari. Exporta una copia JSON de vez en cuando.

Los valores del tomate triturado y de las carnes picadas son estimados: edítalos en la biblioteca con los datos de tus etiquetas.

Las predicciones del ciclo son estimativas: no son un método anticonceptivo ni un diagnóstico médico.

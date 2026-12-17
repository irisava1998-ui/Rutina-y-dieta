# Dieta y entreno

App web estática (PWA) para llevar el control diario de dieta y entreno desde el iPhone. Sin servidor ni cuentas: todo funciona en el navegador.

## Uso en iPhone

1. Abre la URL de GitHub Pages en Safari.
2. Toca Compartir → «Añadir a pantalla de inicio».
3. Ábrela desde el icono: se verá como una app y, tras la primera visita, podrá abrir sin conexión.

## Qué incluye

- **Inicio:** kcal y macros restantes de hoy, siguiente sesión y resumen de la semana.
- **Dieta:** registro por comidas, biblioteca de alimentos editable, favoritos, 5 plantillas de día, historial de 7/30 días y objetivos editables.
- **Entreno:** Mesociclo 11 (12 semanas, 5 días), registro por serie con peso/reps/RIR, última vez, progresión y récords.
- **Nuevas rutinas:** subida de CSV/TXT con vista previa editable, pegar texto o duplicar el mesociclo y editarlo. Los PDF/XLSX no se interpretan automáticamente en esta versión: se guarda el nombre del archivo y se ofrece pegar el texto o duplicar.
- **Copia de seguridad:** exportar/importar todos los datos en JSON.

## Aviso sobre los datos

Los registros se guardan **solo en el navegador de este dispositivo** (localStorage). No se sincronizan con la versión de Muse ni con otros dispositivos, y se pueden perder si se borran los datos de Safari. Exporta una copia JSON de vez en cuando.

Los valores del tomate triturado y de las carnes picadas son estimados: edítalos en la biblioteca con los datos de tus etiquetas.

# MicroTask Tracker — Historial de versiones

Desarrollado por BellaBlackStudio · [English](CHANGELOG.md)

Este historial público recoge los hitos de desarrollo previos al lanzamiento. La aplicación todavía no está disponible en Google Play.

## 0.3.2 — Cierre técnico y validación final
- Mejorado el espacio de desplazamiento en Tareas y Plataformas, la distribución adaptable de Estadísticas y la accesibilidad con fuentes grandes.
- Añadidos nombres localizados y accesibles para los colores de plataforma y refinada la terminología inglesa de tarifas en la interfaz y las exportaciones.
- Reforzada la validación de importes decimales y mejorados los encabezados largos de Excel, conservando valores históricos, cálculos y formatos de archivo.
- Ajustadas las reglas de copia de Android: los datos locales de Room y DataStore quedan excluidos de la nube y se mantiene la transferencia directa compatible; la copia y restauración JSON manual no cambian.
- Corregidos el encabezado inglés de distribución de ingresos, el diálogo completo de restauración y la traducción parcial indebida de nombres, títulos y categorías introducidos por la persona usuaria.
- Regeneradas y verificadas las capturas finales y las exportaciones de demostración en español e inglés, exclusivamente con datos ficticios.
- La validación automatizada de la Fase 4C superó 27/27 pruebas unitarias y 20/20 instrumentadas; Android Lint informó de 0 errores y 12 avisos informativos.
- Después de la Fase 4C se corrigió la APK para usar la firma debug original y se validó manualmente en un dispositivo físico sin pérdida de datos. También se verificaron el funcionamiento sin conexión, el uso básico con TalkBack y las exportaciones en español e inglés. Las baterías automatizadas no se repitieron tras la corrección exclusiva de firma.
- El desarrollo técnico está finalizado. Quedan pendientes la firma de producción, el AAB de lanzamiento, la ficha de Google Play y la publicación comercial.

## 0.3.1 — Mejoras de exportación
- Exportación nativa a Excel (.xlsx) sin conexión, con cinco hojas: Resumen, Tareas, Plataformas, Pagos y Estadísticas.
- CSV localizado con fechas, duraciones e importes legibles y protección contra inyección de fórmulas.
- 20 pruebas unitarias y 14 instrumentadas superadas; cero errores de Android Lint, según el informe de desarrollo.
- Apertura satisfactoria de los archivos de demostración españoles CSV y XLSX en Excel web.
- Pendiente: ajustes de encabezados del Excel y verificación del criterio de cálculo de rentabilidad por hora.

## 0.3.0 — Pulido de interfaz y validación
- Mejoras en Inicio, filtros de tareas, resumen de pagos y estadísticas.
- Resumen económico más claro, formatos localizados y editor de plataformas renovado con 12 colores y 8 iconos.
- Mejor identificación de gráficos y separación de monedas.
- 13 pruebas unitarias y 11 instrumentadas superadas durante la validación de la versión; cero errores de Android Lint.
- Integración posterior del icono adaptativo definitivo sin cambiar la numeración ni la lógica económica.

## 0.2.0 — Mejoras funcionales
- Ocho métodos de remuneración, incluyendo audio y unidades procesadas.
- Tarifas históricas y modificación manual explícita de importes.
- Precisión de segundos y migración de base de datos no destructiva.
- Interfaz en español e inglés, pantallas renovadas y exportaciones CSV/JSON ampliadas.
- Validación manual de edición, estados de pago, separación de monedas, persistencia y restauración.

## 0.1.0 — Prototipo funcional inicial
- Panel de actividad, gestión de plataformas y tareas, pagos y estadísticas.
- Cronómetro persistente con pausa y reanudación.
- Almacenamiento local sin conexión, temas claro y oscuro, CSV y copia/restauración JSON.

## Antes del lanzamiento público
- Crear y custodiar la clave de firma de producción y generar después el AAB de lanzamiento.
- Completar la ficha, el formulario Data safety y el proceso de publicación comercial en Google Play.

Contacto: bellablackstudio@gmail.com

<div align="center">
  <img src="MicroTaskTracker_Icon_Master.png" width="128" alt="Icono de MicroTask Tracker">
  <h1>MicroTask Tracker</h1>
  <p><strong>Cada tarea cuenta.</strong></p>
  <p>Tu tiempo. Tus tareas. Tus ingresos.</p>
  <p>Android · Kotlin · Jetpack Compose · Sin conexión</p>
  <p><a href="README.md">Read in English</a></p>
</div>

## Sobre la aplicación

MicroTask Tracker es una aplicación Android de productividad diseñada por **BellaBlackStudio** para trabajadores de microtareas, colaboradores en entrenamiento de IA, participantes en estudios remunerados y profesionales freelance. Reúne el tiempo trabajado, las tareas, los ingresos y el estado de los pagos en un solo lugar.

## Capturas de pantalla

Capturas reales de la versión 0.3.1 con datos ficticios de demostración. Las tarifas no son oficiales.

<table>
  <tr>
    <th>Inicio</th>
    <th>Cronómetro</th>
    <th>Cálculo de ingresos</th>
  </tr>
  <tr>
    <td><img src="screenshots/es/01_Dashboard.png" width="220" alt="Inicio"></td>
    <td><img src="screenshots/es/03_Timer.png" width="220" alt="Cronómetro"></td>
    <td><img src="screenshots/es/05_Earnings_Calculation.png" width="220" alt="Cálculo de ingresos"></td>
  </tr>
</table>

<table>
  <tr>
    <th>Pagos</th>
    <th>Estadísticas</th>
    <th>Plataformas</th>
  </tr>
  <tr>
    <td><img src="screenshots/es/06_Payments.png" width="220" alt="Pagos"></td>
    <td><img src="screenshots/es/07_Statistics.png" width="220" alt="Estadísticas"></td>
    <td><img src="screenshots/es/08_Platforms.png" width="220" alt="Plataformas"></td>
  </tr>
</table>

<table>
  <tr>
    <th>Modo oscuro</th>
    <th>Configuración</th>
  </tr>
  <tr>
    <td><img src="screenshots/es/10_Dark_Mode.png" width="220" alt="Modo oscuro"></td>
    <td><img src="screenshots/es/11_Settings.png" width="220" alt="Configuración"></td>
  </tr>
</table>

## Funcionalidades principales

- Plataformas personalizadas, categorías e historial de tareas.
- Cronómetro persistente con pausa y reanudación, y registro manual de tiempo.
- Ocho métodos de remuneración, incluidos por unidad y por hora o minuto de audio procesado.
- Registro independiente del tiempo trabajado y la duración del audio.
- Cálculo automático de ingresos, tarifas históricas y rentabilidad por hora.
- Estados de pago pendiente, aprobado, cobrado y rechazado.
- Panel de actividad y estadísticas con importes separados por moneda.
- Exportación a Excel (.xlsx) con cinco hojas: Resumen, Tareas, Plataformas, Pagos y Estadísticas.
- Exportación CSV localizada y creación y restauración de copias JSON.
- Interfaz en español e inglés; temas claro y oscuro.
- Funcionamiento sin conexión y sin registro obligatorio.

## Tecnologías

| Área | Tecnología |
| --- | --- |
| Plataforma | Android nativo (Android 8.0+) |
| Lenguaje | Kotlin |
| Interfaz | Jetpack Compose, Material 3 |
| Datos locales | Room, DataStore Preferences |
| Arquitectura | MVVM, repositorios, Coroutines y Flow |
| Compilación y versiones | Gradle, Git |

## Metodología de desarrollo

Proyecto de desarrollo asistido por IA que combina planificación de producto, decisiones UX, implementación iterativa con Codex, pruebas manuales, registro de incidencias y pruebas de regresión. BellaBlackStudio define los requisitos, revisa la interfaz y valida los recorridos de usuario.

## Calidad y estado

**Versión de desarrollo: 0.3.1** · Fase previa a publicación.

| Comprobación | Resultado |
| --- | --- |
| Pruebas unitarias | 20/20 superadas |
| Pruebas instrumentadas | 14/14 superadas |
| Android Lint | 0 errores; 12 avisos informativos |
| Exportaciones españolas CSV y XLSX | Apertura comprobada en Excel web |

Resultados según los informes de desarrollo y las comprobaciones manuales. Se han probado el registro y edición de tareas, el cronómetro, los cambios de estado de pago, la separación de monedas y la persistencia de datos.

Quedan pendientes ajustes de presentación del XLSX, revisión del criterio de rentabilidad, validación en dispositivos físicos, tablets y TalkBack. La aplicación aún no se ha publicado en Google Play.

## Privacidad y disponibilidad

La aplicación almacena sus registros localmente y no exige una cuenta. Es una herramienta de seguimiento independiente, no una plataforma de empleo ni un procesador de pagos, y no está afiliada a plataformas de microtareas.

Este repositorio es un escaparate público del producto. No distribuye el código fuente ni las compilaciones de depuración.

---

<div align="center"><strong>BellaBlackStudio</strong> · Cada tarea cuenta.</div>

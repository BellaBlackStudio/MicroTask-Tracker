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

Capturas definitivas de la versión 0.3.2 con datos ficticios de demostración. Las tarifas no son oficiales.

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
- Funcionamiento totalmente sin conexión y sin registro obligatorio.

## Ejemplos de exportación

Todos los archivos de ejemplo contienen exclusivamente datos ficticios de demostración.

- Español: [Excel (.xlsx)](samples/MicroTaskTracker_Demo_ES.xlsx) · [CSV](samples/MicroTaskTracker_Demo_ES.csv)
- Inglés: [Excel (.xlsx)](samples/MicroTaskTracker_Demo_EN.xlsx) · [CSV](samples/MicroTaskTracker_Demo_EN.csv)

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

**Versión 0.3.2** · Desarrollo técnico finalizado · Publicación comercial pendiente.

| Comprobación | Resultado |
| --- | --- |
| Pruebas unitarias | 27/27 superadas |
| Pruebas instrumentadas | 20/20 superadas |
| Android Lint | 0 errores; 12 avisos informativos |
| Validación funcional en dispositivo físico | Superada |
| Validación básica con TalkBack | Completada |
| Funcionamiento sin conexión | Verificado |
| Actualización sin pérdida de datos | Verificada |
| Exportaciones en español e inglés | Verificadas |

Los resultados automatizados anteriores corresponden a la Fase 4C. Posteriormente se corrigió la APK para utilizar la firma debug original y se completó su validación manual en un dispositivo físico; las baterías automatizadas no se repitieron después de esa corrección exclusiva de firma. La actualización conservó plataformas, tareas y preferencias, y la validación manual final confirmó la localización corregida, los textos introducidos por la persona usuaria, los cálculos económicos y las exportaciones.

Consulta el [historial público de versiones](CHANGELOG_ES.md) para ver todos los cambios.

## Privacidad y disponibilidad

La aplicación almacena sus registros localmente, funciona sin conexión a Internet y no exige una cuenta. Es una herramienta de seguimiento independiente, no una plataforma de empleo ni un procesador de pagos, y no está afiliada a plataformas de microtareas.

Lee la [Política de privacidad en español](Privacy_Policy_ES.md) o la [Privacy Policy en inglés](Privacy_Policy_EN.md).

Este repositorio es un escaparate público del producto. No distribuye código fuente, archivos APK, claves de firma ni compilaciones de depuración. La aplicación todavía no se ha publicado en Google Play.

Contacto: [bellablackstudio@gmail.com](mailto:bellablackstudio@gmail.com)

---

<div align="center"><strong>BellaBlackStudio</strong> · Cada tarea cuenta.</div>

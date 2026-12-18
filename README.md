# FitDiario

Aplicación web multipágina desarrollada con **HTML5** y **CSS3** como proyecto de la 1.ª evaluación de **Lenguaje de Marcas** (1.º DAW — IES Enrique Tierno Galván). Está pensada para registrar sesiones de entrenamiento, consultar el historial y revisar métricas de recomposición corporal.

## Estructura del proyecto

- `FIT_DIARIO/index.html`: portada principal del diario.
- `FIT_DIARIO/html/registrar.html`: formulario para registrar sesiones (`select`, `radio`, `checkbox` y botones de envío/reinicio).
- `FIT_DIARIO/html/sesiones.html`: vista de sesiones registradas.
- `FIT_DIARIO/html/sobre-el-proyecto.html`: contexto y enfoque del proyecto.
- `FIT_DIARIO/css/estilos.css`: hoja de estilos externa.
- `FIT_DIARIO/imagenes/`: recursos gráficos (`Progreso.jpg`, `Registro.jpg`, `recomposicion.jpg`).
- `FIT_DIARIO/audio/lofi.mp3`: pista de audio ambiental para estudio/entrenamiento.

## Cómo visualizarlo en local

1. Clona o descarga el repositorio.
2. Abre `FIT_DIARIO/index.html` en tu navegador (o usa Live Server en VS Code / VSCodium).

## Estado y notas

- Proyecto maquetado en HTML5/CSS3 sin backend ni persistencia real en `registrar.html` (`action="#"`).
- Se excluye `.vscode/` mediante `.gitignore` para mantener el repositorio limpio.

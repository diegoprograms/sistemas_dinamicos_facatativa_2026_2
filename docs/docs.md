# Documentación de investigación

Actualizado el 1 de octubre de 2026.

## Contenido y estado

- [Marco teórico de Producción](../subsistemas/produccion/marco_teorico.md):
  formulación inicial para estimar la cosecha de fríjol seco por periodo y
  definir su conexión con el inventario.

- [notas.md](notas.md): bitácora por fecha para ideas, preguntas, observaciones
  y posibles tareas; separada de las decisiones aprobadas.

- [conexiones.md](conexiones.md): flujo entre frontend, backend, almacenamiento
  y pruebas, con archivos responsables, endpoints y conexiones pendientes.

- [variables.md](variables.md): inventario de once bloques de datos posibles y
  detalle de fenología, único conjunto disponible reportado por el equipo.
- [article.md](article.md): borrador del problema y metodología; contiene el
  estado histórico del prototipo al 10 de septiembre de 2026. Referencias,
  resultados, discusión y conclusiones están pendientes.
- [equations.md](equations.md): ecuaciones preliminares, aún por calibrar y validar.
- [decisions.md](decisions.md): decisiones metodológicas aprobadas o provisionales.
- [diagrams](diagrams/diagrams.md): espacio para diagramas del sistema.

## Conexiones

Esta carpeta orienta conceptualmente a [backend](../backend/backend.md),
[frontend](../frontend/frontend.md), [data](../data/data.md) y
[notebooks](../notebooks/notebooks.md). No hay carga automática de sus Markdown
desde el código: modificar una variable aquí no modifica formularios ni modelos.

## Pendientes

Ajustar el esquema fenológico a los archivos disponibles y documentar sus
fuentes. Seleccionar progresivamente las variables futuras, desarrollar el
modelo y mantener coherencia entre artículo, ecuaciones y código.
Las definiciones permanecen aquí; las mediciones pertenecen al almacenamiento
de datos. El [README principal](../README.md) resume el estado de todo el proyecto.

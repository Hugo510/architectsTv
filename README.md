# Architects TV

Práctica académica de Android con Jetpack Compose. En el teléfono, el equipo organiza el cronograma, mueve tareas en el tablero kanban y adjunta evidencias y planos. En Android TV, el grupo puede revisar el proyecto en una pantalla compartida.

## Módulos

| Módulo | Responsabilidad |
| --- | --- |
| feature-data | Acceso a los datos de los proyectos |
| feature-domain | Operaciones y reglas de cada funcionalidad |
| shared-domain | Modelos compartidos entre pantallas |
| feature-projection | Selección y proyección del proyecto |
| feature-ui-tv | Presentación para Android TV |

Para revisar el flujo, abre el proyecto en Android Studio, sincroniza Gradle y selecciona un dispositivo móvil y un emulador de Android TV. Crea un proyecto en el móvil y comprueba en la TV qué información recibe la vista de proyección.

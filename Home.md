# 🚀 v1.5.12 🎉 - 03 de octubre de 2025

En esta versión, el equipo colaboró para fortalecer la experiencia de la persona usuaria, mejorando la interfaz, la accesibilidad y la estabilidad de los componentes. El objetivo principal fue optimizar la interacción y asegurar que cada funcionalidad aporte valor real a quienes utilizan el sistema.

### 🆕 Nuevas Funcionalidades
- Se agregó la opción de habilitar o inhabilitar el input, permitiendo mayor control y accesibilidad en formularios.
- Nuevo template para las semanas Tec, facilitando la visualización y organización de información relevante.
- Se implementó la posibilidad de determinar la posición de los filtros en la tabla, mejorando la personalización y usabilidad.
- Se añadió la característica de mostrar más de un dígito en el contador de notificaciones, mostrando '99+' cuando se excede el valor de 100.
- Se agregó soporte para componentes personalizados en el modal nativo, ampliando las posibilidades de integración.
- Se implementó la opción de mezclar notificaciones del servicio y del input alert en el Alert Center, centralizando la gestión de alertas.
- Se añadió la funcionalidad de limpiar el estado de selección en la tabla, facilitando la gestión de datos.
- Se agregó la opción de filtrar listados en el dropdown, mejorando la búsqueda y selección de opciones.
- Se implementó la funcionalidad de mostrar el foco en el checkbox en estado indeterminado, mejorando la accesibilidad.
- Se añadió la opción de mostrar el icono de notificaciones en el header móvil, manteniendo a las personas informadas.
- Se agregó la opción de cambiar el texto del badge en la tarjeta de actividad estudiantil, permitiendo mayor personalización.
- Se implementó la opción de mostrar el icono expandido o contraído en la Home Card, facilitando la navegación.
- Se añadió la posibilidad de controlar la navegación por click en el selector de aplicaciones frecuentes, mejorando la experiencia de acceso.

### ✅ Problemas Resueltos
- Se corrigió el comportamiento de selección con los radios en la Filter Card, asegurando una interacción precisa.
- Se solucionó el problema de selección intermitente en el dropdown multiselect, garantizando una experiencia consistente.
- Se corrigió el problema de emisión de eventos del footer en el Alert Center, mejorando la comunicación de acciones.
- Se resolvió el problema de actualización de datos en el componente Academic Progress, asegurando información actualizada.
- Se corrigió el problema de visualización horizontal en bmb-list-group y bmb-list-group-item, optimizando la presentación de listas.
- Se corrigió el funcionamiento de los filtros para la tabla, permitiendo una gestión eficiente de datos.
- Se corrigió el funcionamiento errático de las tabs en el Alert Center, mejorando la navegación entre alertas.
- Se corrigió el problema de emisión de eventos completos en Notification Card y Home Card, asegurando la trazabilidad de acciones.
- Se corrigió el problema de compatibilidad con Safari en el componente Grades, garantizando acceso desde cualquier navegador.
- Se corrigió el problema de renderizado de la tabla, asegurando la correcta visualización de datos.
- Se corrigió el comportamiento del focus next en los inputs de TOTP, facilitando la autenticación.
- Se corrigió el problema de la semana 53 en años bisiestos en el Date Picker, mostrando fechas correctas.
- Se corrigió el problema de selección de filas en la tabla, permitiendo la interacción esperada.

### ⚡ Optimizaciones
- Se mejoró la experiencia responsiva en múltiples componentes, asegurando una visualización óptima en todos los dispositivos.
- Se optimizó la estructura de documentación en Storybook, facilitando el acceso a información relevante.
- Se actualizaron las dependencias y la gestión de saltos de línea, mejorando la estabilidad del proyecto.
- Se implementó la nueva estrategia para mostrar el dropdown, mejorando el rendimiento y la interacción.
- Se mejoró la accesibilidad de los componentes de tipo Input, Checkbox y Tag, promoviendo la inclusión.
- Se optimizó la gestión de notificaciones y alertas, centralizando la experiencia de comunicación.
- Se mejoró la navegación por teclado en el componente Check External Link, facilitando el acceso para todas las personas.
- Se optimizó el manejo de estados y la estructura de los componentes, mejorando la mantenibilidad y escalabilidad del sistema.

### 📘 Mejoras Documentación
- Se actualizó la documentación de componentes clave como Accordion, Calendar y User Summary, facilitando la adopción y el uso correcto.

---

# La versión 1.2.5 está aquí 

La actualización cuenta con 6 nuevos componente y 1 componente actualizado, puedes ver todos los cambios aquí: [v1.2.5](https://github.com/ti-tecnologico-de-monterrey-oficial/tec-design-system-ng/wiki/What's-new).

---

## Dependencias

Habrá un cambio importante en las dependencias en Bamboo:

* Las versiones de Bamboo **1.0.x** y **1.1.x** utilizan como base la versión de **Angular 17**.
* Las versiones de Bamboo **1.2.x** utilizan como base la versión de **Angular 18**.
* Las versiones **1.3.x** en adelante serán agnósticas a la versión de Angular requiriendo un mínimo de versión **Angular 17** ya que hacemos uso de _Signals_ dentro de la librería.

Eliminaremos la dependencia de **Angular Material** por lo que en teoría seria mas fácil mantener actualizada la versión de Bamboo dentro de sus proyectos.

---

## Bienvenido

Aquí puedes verificar todos los recursos oficiales de Bamboo.

- [Guía de instalación](https://github.com/ti-tecnologico-de-monterrey-oficial/tec-design-system-ng/wiki/Bienvenido).
- [Documentación](https://bamboo.tec.mx/latest/te-damos-la-bienvenida/bamboo-GkY8UT7J).
- [Storybook](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/foundations-colors--documentation).

# Informe interno de accesibilidad — MEDI lens

**Fecha de revisión:** 16 de diciembre de 2026  
**Referencia:** WCAG 2.2 nivel AA

Este informe es documentación interna del proyecto. No forma parte de la declaración pública de accesibilidad.

## Alcance y método

Se ejecutó axe en 14 rutas públicas, a 320 y 1280 píxeles, en tema claro y oscuro: 56 combinaciones de ruta, ancho y tema. Se revisó también la navegación con teclado, el enlace para saltar al contenido, el menú móvil, su cierre con Escape y el retorno del foco al botón que lo abre.

En el árbol accesible de Chromium, los campos Nombre, Email y Mensaje del formulario de contacto aparecen con sus nombres y el envío vacío queda bloqueado por los campos obligatorios. La lectura completa del sitio con lector de pantalla está pendiente.

## Resultados de axe

En las combinaciones revisadas, axe solo informó la regla `color-contrast`. Reportó 247 resultados agregados en tema claro y 32 en tema oscuro. Los resultados pueden repetirse entre rutas y anchos, por lo que no representan elementos únicos ni criterios distintos.

Ejemplos medidos:

- Naranja corporativo #F25939 sobre fondos claros: ratios de **3,05:1**, **2,99:1** y **3,35:1**, según el texto y su fondo.
- Texto blanco en botones naranjas #F25939: **3,35:1**.
- **Resuelto:** el texto del pie sobre blanco usa ahora el gris neutro #767676, con contraste **4,54:1**.
- Texto blanco en algunas insignias sobre verde #009800 y naranja #CC6600: **3,82:1** y **3,84:1**.
- En modo oscuro, texto naranja de estado sobre #342628: **4,3:1**.

Estos resultados incumplen el criterio de contraste mínimo de texto 1.4.3 de WCAG 2.2 AA. Se mantienen los colores corporativos, conforme a la indicación del proyecto.

## Otras comprobaciones

- No se detectó desbordamiento horizontal a 320 píxeles en las rutas revisadas.
- La navegación por teclado comprobada respondió correctamente.
- No se declara conformidad WCAG 2.2 AA hasta resolver las barreras de contraste y completar una evaluación manual de todos los criterios y flujos.
## Tipografía, reflujo y zonas pulsables

Comprobaciones complementarias:

- **Reflujo a 320 px:** en el barrido previo de rutas no se detectó desbordamiento horizontal.
- **Ampliación de texto al 200% (1.4.4):** se comprobó con zoom de Chrome en la página `/accesibilidad`. En la vista observada no se apreció pérdida de contenido ni desplazamiento horizontal. Esta comprobación puntual no cubre todas las rutas ni todos los controles; el criterio no queda confirmado para todo el sitio.
- **Espaciado del texto (1.4.12):** pendiente de prueba con los valores de usuario requeridos: interlineado 1,5; espacio entre párrafos 2 veces el tamaño de letra; espaciado entre letras 0,12 veces y entre palabras 0,16 veces el tamaño de letra. El CSS base usa interlineado 1,6 en el cuerpo y 1,7 en párrafos de contenido, pero esto por sí solo no confirma que la página soporte esos ajustes sin pérdida.
- **Tamaño mínimo de objetivo (2.5.8):** revisión por muestreo de CSS: el botón de menú es de 42 × 42 px, los enlaces sociales llegan a 26 × 26 px en reglas responsivas y los controles principales de formulario tienen altura mínima de 44–48 px. Los ejemplos revisados superan 24 × 24 CSS px; falta medir todos los objetivos interactivos y comprobar las excepciones de separación del criterio. Por tanto, el criterio queda pendiente de verificación completa.

WCAG 2.2 AA no establece un tamaño mínimo general de fuente ni exige 44 × 44 px para todos los objetivos; el mínimo de 2.5.8 es 24 × 24 CSS px, sujeto a excepciones. El tamaño 44 × 44 px corresponde al criterio AAA 2.5.5.

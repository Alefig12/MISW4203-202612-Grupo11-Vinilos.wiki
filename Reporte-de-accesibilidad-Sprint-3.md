Link para ver el reporte generado de accesibilidad: [Reporte accesibilidad](https://uniandes-my.sharepoint.com/:f:/g/personal/j_cepeday_uniandes_edu_co/IgBPynSpA2vPRqc7RcuIqfe9AcEikpx96nxFztKrQHo7ucs?e=IrMMlV)

# Resumen

Se realizó una evaluación de accesibilidad sobre la aplicación Vinilos utilizando la herramienta Accessibility Scanner.
El análisis permitió identificar diversas oportunidades de mejora orientadas a fortalecer la experiencia de usuarios con necesidades de accesibilidad, especialmente en aspectos visuales y de interacción.
En términos generales, la aplicación presenta una base funcional adecuada, con oportunidades específicas en:

- Mejora del contraste visual
- Adaptabilidad del contenido a configuraciones del usuario
- Optimización de etiquetas accesibles

# Principales hallazgos


## Contraste de texto:
Se identificaron varios elementos cuyo contraste podría optimizarse para facilitar la lectura, especialmente en textos de navegación, botones y contenidos informativos. Ajustar estos valores permitiría mejorar la legibilidad y alinearse con estándares de accesibilidad.


## Adaptabilidad del texto:
Algunos componentes presentan dimensiones fijas que limitan la correcta visualización del contenido cuando el usuario incrementa el tamaño de fuente. Hacer los layouts más flexibles mejoraría la experiencia en distintos escenarios.


## Exposición de texto a accesibilidad:
Se encontraron elementos visuales que podrían beneficiarse de una mejor definición de etiquetas accesibles (contentDescription), permitiendo su correcta interpretación por herramientas como TalkBack.


## Claridad en descripciones accesibles:
Algunos elementos comparten la misma descripción, por lo que diferenciarlas ayudaría a una navegación más clara para usuarios con lectores de pantalla.

# Conclusiones

Las oportunidades identificadas son consistentes en diferentes pantallas, lo que sugiere que muchas mejoras pueden abordarse de manera centralizada a través de estilos y componentes reutilizables.

- Alta prioridad: Optimización del contraste de texto
- Prioridad media: Mejora en la adaptabilidad del texto (layouts flexibles)
- Prioridad media - baja: Ajustes en etiquetas accesibles y Mejora en la diferenciación de descripciones
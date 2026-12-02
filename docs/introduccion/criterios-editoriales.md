# Criterios de redacción y seguridad de las fichas

<div class="clinical-card" markdown="1">

**Objetivo editorial:** cada ficha debe permitir localizar la actuación inmediata en el primer vistazo, sin leer explicaciones extensas.

</div>

## Principio de diseño: responder a una duda de guardia

La unidad de contenido es **un capítulo clínico práctico** con un título reconocible, índice de accesos rápidos y apartados numerados. Priorizar situaciones como «¿qué hacer ante...?» «¿cómo preparo...?», «¿cada cuánto controlo...?» o «¿cuándo traslado...?».

Las fichas estarán adaptadas a la capacidad asistencial de una unidad neonatal de nivel IIB y a sus circuitos locales de derivación. Los recursos o actuaciones de mayor complejidad se señalarán como estabilización y traslado cuando corresponda.

## Orden de lectura obligatorio

1. **Título de protocolo.** Breve y fácil de encontrar en el buscador.
2. **Índice de accesos rápidos.** Botones que enlazan a apartados numerados de la misma página.
3. **Datos que cambian la conducta.** Horas de vida, semanas de gestación, peso, síntomas, pruebas y otros parámetros relevantes.
4. **Qué hacer ahora.** Algoritmo o instrucciones numeradas: valoración, pruebas indicadas y tratamiento.
5. **Dosis, preparación y administración.** Concentraciones, diluciones, velocidades y máximos cuando sean necesarios, verificados.
6. **Cuándo repetir controles y modificar la pauta.** Horarios, objetivos y medidas ante persistencia o empeoramiento.
7. **Cuándo escalar o trasladar.** Signos de alarma, necesidad de UCIN y estabilización previa, según medios disponibles.
8. **Ampliación y referencias.** Justificación esencial, controversias, fuentes, versiones y responsable de validación.

No anteponer revisiones fisiopatológicas, definiciones extensas o antecedentes históricos a la respuesta. Incluir bibliografía al final, sin dificultar la lectura inmediata.

## Presentación y navegación

Utilizar **encabezados de nivel 2 numerados** y enlaces internos en un elemento `<nav class="protocol-shortcuts">` inmediatamente bajo el título; el índice del PDF se genera a partir de esos encabezados. Los títulos deben corresponder a preguntas o tareas concretas y ser fáciles de buscar con o sin tildes.

Preferir tablas breves, pasos numerados, criterios explícitos y algoritmos de lectura vertical compatibles con móvil. Distinguir claramente las circunstancias en las que no se debe aplicar una pauta.

**Tablas:** no fijar la primera columna ni ninguna otra columna mediante posicionamiento sticky, en ordenador, tableta o móvil. Las tablas de dos columnas deben adaptarse al ancho disponible mediante distribución flexible según el contenido, sin imponer anchos que partan los nombres de fármacos o términos clínicos. Permitir saltos de línea entre palabras, nunca dentro de ellas; evitar cortes arbitrarios y guiones automáticos. Si el ancho intrínseco de las columnas supera la pantalla, permitir el desplazamiento horizontal de toda la tabla. Las tablas más anchas deben desplazarse horizontalmente en bloque, sin columnas inmóviles que oculten contenido. Aplicar esta regla a todos los capítulos y comprobar la legibilidad en pantallas pequeñas.

Las recomendaciones de primera pantalla deberán ser útiles sin depender de una calculadora o de un enlace externo. Las funciones interactivas solo complementarán las instrucciones verificadas.

**Índice progresivo:** publicar únicamente protocolos con contenido clínico desarrollado. Cada nuevo capítulo debe incorporarse al índice de inicio, a la navegación de MkDocs y al índice de su área; crear o activar el área solo cuando contenga al menos un protocolo. No mostrar categorías vacías, títulos de capítulos futuros ni marcadores de contenido pendiente. El manual PDF debe incluir exclusivamente los capítulos clínicos publicados en la navegación. Los criterios editoriales y las páginas de trabajo se conservan en el repositorio, fuera de la navegación asistencial.

**Indicaciones explícitas:** evitar instrucciones aisladas como «realizar cuando esté indicado», «según proceda» o «si precisa». Especificar los criterios clínicos, analíticos y temporales que determinan la actuación, las situaciones en que no se indica y las contraindicaciones o motivos de aplazamiento relevantes. Si el detalle está en otro apartado, enlazarlo e incluir los criterios esenciales en la actuación inmediata. No imponer umbrales numéricos sin respaldo científico.

## Seguridad farmacológica

Comprobar independientemente indicación, peso, edad gestacional y posnatal, dosis, intervalo, vía, concentración final, diluyente, velocidad, máximos, compatibilidades y ajustes según función renal cuando aplique.

Las cantidades expresadas mediante fórmulas deben incluir unidades, ejemplo de preparación y comprobación independiente de dosis y concentraciones. No extrapolar dosis pediátricas a recién nacidos ni inventar umbrales ante ausencia de fuentes.

## Vigilancia, escalada y adecuación local

Cada ficha indicará el seguimiento concreto y las condiciones que obligan a reevaluación precoz. Separar lo realizable en una unidad IIB de las actuaciones que requieren UCIN o traslado; consensuar los circuitos con el centro de referencia.

## Control documental

Antes de considerar una ficha vigente se exige revisión clínica local, responsable identificado, fecha y bibliografía contrastada. Resolver las discrepancias y lagunas mediante revisión de la evidencia y formular una pauta operativa única, concreta y coherente. Evitar comentarios sobre el proceso de redacción, atribuciones a sociedades científicas dentro de las instrucciones clínicas y expresiones como «adaptación propuesta» o «no especificado en la fuente». Recoger las fuentes en la bibliografía y comunicar las decisiones clínicas relevantes al revisor fuera del cuerpo asistencial. No inventar pautas ni omitir advertencias de seguridad que cambien la conducta.

El historial de Git no sustituye la aprobación asistencial. No publicar datos personales de pacientes ni circuitos institucionales confidenciales.

## Fuentes prioritarias

- Protocolos de la Sociedad Española de Neonatología 2023: punto de partida obligatorio de cada capítulo. [SENeo: publicaciones y recomendaciones](https://seneo.es/publicaciones).
- [Guía española de estabilización y reanimación neonatal 2026](https://www.sciencedirect.com/science/article/pii/S1695403326000123).
- Otras guías nacionales e internacionales actualizadas, contrastadas y adaptadas a las condiciones reales del centro.

**Edición editorial:** noviembre de 2026.

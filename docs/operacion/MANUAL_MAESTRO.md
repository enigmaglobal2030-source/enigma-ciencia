# MANUAL MAESTRO DE OPERACIÓN — ENIGMA CIENCIA

> [!CAUTION]
> **DOCUMENTO CENTRAL Y PROTEGIDO — NO BORRAR.**
> Este manual pertenece exclusivamente a ENIGMA CIENCIA. Ningún agente, colaborador o proceso automático puede borrarlo, moverlo, renombrarlo, sustituirlo por otra versión, vaciarlo ni eliminar secciones. Cualquier modificación requiere autorización explícita de Will Molina, debe conservar el historial y tramitarse mediante una rama y un Pull Request. Si parece obsoleto, duplicado o en conflicto, detenerse y solicitar instrucciones: nunca eliminarlo.


**Estado:** manual operativo oficial de ENIGMA CIENCIA; documento central, controlado y protegido.  
**Repositorio:** `enigma-ciencia` (repositorio oficial del proyecto).  
**Rama de referencia de producción:** `main`  
**Última actualización:** 11 de diciembre de 2026.

Este documento es la referencia operativa del proyecto. Debe consultarse antes de investigar, redactar, modificar archivos, preparar publicaciones o ejecutar tareas técnicas. La memoria de una IA o una conversación anterior nunca sustituye la comprobación del estado real del repositorio.

## 1. Principios obligatorios

1. Verdad antes que complacencia; precisión antes que rapidez.
2. No inventar datos, fuentes, estudios, declaraciones, resultados, fechas, enlaces ni estados técnicos.
3. Separar hechos comprobados, evidencia disponible, hipótesis, interpretaciones y aspectos desconocidos.
4. En ciencia y medicina, identificar el nivel real de evidencia: in vitro, animales, preclínica, fase clínica, revisión por pares, aprobación regulatoria o uso asistencial.
5. No presentar un resultado preliminar como tratamiento demostrado ni un prototipo como producto comercial disponible.
6. Si no hay evidencia suficiente, decirlo expresamente y detener la afirmación.
7. No afirmar que una acción se ejecutó o verificó sin evidencia observable.

## 2. Flujo editorial y científico

### 2.1 Recepción y selección
- Recibir el tema, noticia o propuesta.
- Evaluar relevancia, novedad, impacto potencial y solidez documental.
- Priorizar avances con consecuencias científicas, médicas, tecnológicas o sociales relevantes.
- Descartar o reformular afirmaciones sensacionalistas, engañosas o sin respaldo suficiente.

### 2.2 Investigación
- Buscar primero fuentes primarias: artículo científico, registro de ensayo, organismo regulador, universidad, centro de investigación, empresa responsable o documentación técnica original.
- Contrastar con fuentes independientes y medios fiables cuando corresponda.
- Comprobar fecha del anuncio, fecha del estudio y estado actual del desarrollo; no confundirlas.
- Verificar cifras, unidades, población, tamaño de muestra, comparadores, desenlaces y limitaciones.
- Registrar enlaces directos y atribuir cada afirmación relevante.
- Si una fuente no puede abrirse o verificarse, no presentarla como consultada.

### 2.3 Redacción
- Escribir en español claro, preciso y accesible para una audiencia adulta amplia.
- Evitar tecnicismos innecesarios; explicar los imprescindibles.
- Mantener tono informativo, sobrio y comprensible.
- Estructura editorial habitual: título en mayúsculas; contexto o entrada breve; explicación del avance; sección **¿Qué se ha logrado?**; sección **RIGOR CIENTÍFICO:** con estado, límites y preguntas abiertas; cierre y fuentes.
- Medicina y salud: mínimo 2.000 palabras. No hay máximo fijo si la complejidad lo exige.
- Otros temas científicos y tecnológicos: entre 1.200 y 1.800 palabras.
- No completar la extensión con relleno: cada párrafo debe aportar información verificable, contexto o explicación.
- Los titulares deben despertar expectativa sin presentar promesas como resultados demostrados. Las limitaciones de estudios en laboratorio o animales se explican en el cuerpo y en **RIGOR CIENTÍFICO:**. Cuando existan ensayos en seres humanos, indicar la fase clínica en el titular cuando sea relevante, sin confundirla con aprobación o disponibilidad.
- Los titulares no se escriben íntegramente en mayúsculas: solo se usan mayúsculas en la primera letra, en nombres propios y en siglas. Regla vigente desde el 11 de diciembre de 2026 (ver sección 18).
- No ocultar información esencial ni atribuir capacidades que no estén respaldadas por pruebas.

### 2.4 Originalidad del contenido — ADVERTENCIA OBLIGATORIA

> [!WARNING]
> **ADVERTENCIA: ORIGINALIDAD OBLIGATORIA DEL CONTENIDO**
> 
> Todos los artículos publicados en ENIGMA CIENCIA deben ser redactados al 100 % con textos originales. Se prohíbe explícitamente:
> 
> - Copiar párrafos completos o parciales directamente de las fuentes consultadas tal cual aparecen en ellas.
> - Transcribir frases de artículos científicos, comunicados institucionales, blogs, medios o cualquier otra fuente sin reelaborarlas con palabras propias.
> - Parafrasear superficialmente una fuente sin aportar una compresión y redacción original propia de ENIGMA CIENCIA.
> 
> **REQUISITO:** Todo el contenido editorial debe proceder de la propia redacción de ENIGMA CIENCIA. Las fuentes se consultan para comprender el tema, extraer datos verificables y contextualizar; nunca para copiar su lenguaje ni su estructura de presentación.
> 
> **PROHIBICIÓN DE REDIRECCIONES:** No se permitirá incluir hipervínculos, redirecciones ni enlaces internos a otras páginas dentro del cuerpo de los artículos. Las referencias a fuentes externas y sus créditos figurarán en la sección **Fuentes** al pie del artículo, no como enlaces incrustados en el texto editorial.
> 
> **Incumplimiento:** los artículos que reproduzcan contenido copiado de fuentes, que presenten párrafos no originales o que incluyan redirecciones no autorizadas no serán publicados hasta su corrección integral. Esta regla aplica a todos los artículos nuevos y a cualquier revisión o actualización de artículos existentes.

## 3. Imágenes y miniaturas

### Regla técnica confirmada para la portada
- La portada busca las miniaturas en la ruta **`img/`**.
- No asumir que **`public/img/`** es la ruta correcta para las imágenes de portada.
- Antes de entregar una publicación, comprobar la ruta exacta que consume el código de la portada y que el archivo exista en esa ubicación.
- Verificar la carga de la miniatura tanto en la portada como en la página individual del artículo.
- Si la miniatura no carga, revisar primero ruta, nombre, extensión, mayúsculas/minúsculas y referencia utilizada.
- Si el fallo es solo de ubicación, corregir únicamente la ubicación o referencia necesaria. No modificar contenido editorial, datos ni código ajeno al problema.
- No declarar la imagen verificada solo porque el archivo exista en GitHub; comprobar que se sirve correctamente en el sitio.

### Criterios visuales
- Estilo documental, científico y fotorrealista; evitar imágenes engañosas.
- La imagen debe representar fielmente el tema. Si es ilustrativa o conceptual, indicarlo en el pie o texto alternativo.
- Mantener legibilidad y coherencia visual de marca.
- No alterar el logotipo oficial ni inventar sellos, cifras o textos dentro de la imagen.
- Comprobar dimensiones, peso, formato, nombre y ruta antes de publicar.

## 4. Flujo técnico de publicación

1. Consultar el estado real de `main`, las ramas y los archivos relacionados antes de empezar.
2. Crear una rama de trabajo independiente basada en el `main` actualizado.
3. Modificar únicamente los archivos necesarios para la tarea.
4. Revisar el diff completo: nombres, cantidad de archivos, rutas, contenido y posibles cambios colaterales.
5. No aceptar cambios masivos o inesperados. Si aparecen, detenerse e investigar.
6. Abrir un Pull Request (PR) con descripción clara de lo que cambia y lo que no cambia.
7. Revisar el preview de Vercel y comprobar los elementos afectados.
8. Informar al responsable del proyecto de los resultados, límites y verificaciones realizadas.
9. **No fusionar el PR, modificar `main` ni desplegar a producción sin autorización explícita del responsable.**
10. Después de una fusión autorizada, comprobar el estado del despliegue de producción y la URL individual y la portada afectadas.

### Regla de mínimo cambio
Resolver el problema concreto con el menor cambio posible. No aprovechar una corrección puntual para refactorizar, actualizar dependencias, cambiar estilos o modificar contenido no relacionado.

### Seguridad de producción
- `main` es la rama de producción.
- Un preview de Vercel no equivale a producción.
- Un PR abierto no equivale a publicación.
- Un merge exitoso no demuestra por sí solo que la página final cargue correctamente.
- No compartir secretos, tokens, claves API ni datos privados en archivos, commits o PR.


## 5. GOBIERNO EDITORIAL, PERMISOS Y COORDINACIÓN MULTIAGENTE

### 5.1 Independencia de agentes

El proyecto no limita la publicación editorial a un único agente. ChatGPT, Manus, Claude u otro agente pueden preparar o publicar contenido editorial cuando Will Molina haya dado autorización explícita para el artículo o tarea correspondiente.

Los permisos se conceden por tarea, no por identidad permanente del agente. Que un agente tenga autorización para una acción no significa que tenga autorización automática para las demás.

### 5.2 Separación entre publicación editorial y modificación técnica

Se deben distinguir dos categorías:

**A. PUBLICACIÓN EDITORIAL**

Un agente puede trabajar sobre los archivos y elementos relacionados con el artículo, sus fuentes y su miniatura, siempre dentro del alcance autorizado. La publicación editorial puede incluir:

- Añadir o actualizar una entrada en `data/articulos.json`.
- Añadir o actualizar la miniatura correspondiente en `img/`.
- Generar o actualizar el HTML del artículo utilizando el generador existente.
- Regenerar la portada utilizando el generador existente.
- Regenerar `sitemap.xml` y `robots.txt` cuando el proceso normal del proyecto lo requiera.
- Actualizar el título, bajada, categoría, fecha, fuentes, estado editorial, slug, imagen y texto del artículo autorizado.
- Preparar un commit, push, Pull Request o despliegue únicamente cuando Will haya autorizado expresamente esas acciones.

La autorización editorial no permite modificar la lógica del sitio, las plantillas, el diseño, las dependencias ni la configuración técnica.

**B. MODIFICACIÓN TÉCNICA DEL SITIO**

Se considera modificación técnica cualquier cambio en:

- `build.js`
- `package.json`
- `package-lock.json`
- `vercel.json`
- `styles.css`
- `tailwind.css`
- `sw.js`
- Plantillas HTML o funciones de generación.
- JavaScript de filtros, buscador o navegación.
- Rutas, configuración de Vercel o configuración de build.
- Estructura de carpetas.
- Sistema de imágenes.
- Configuración de AdSense.
- Políticas institucionales, salvo autorización específica.
- Dependencias o herramientas del proyecto.
- Cualquier archivo cuya modificación pueda afectar artículos distintos del autorizado.

Ningún agente puede realizar una modificación técnica basándose únicamente en una autorización editorial. Para modificar código, diseño, configuración o infraestructura se necesita autorización técnica explícita de Will Molina.

### 5.3 Permisos por tarea

Will puede autorizar de forma independiente:

- Investigación.
- Auditoría científica.
- Redacción.
- Preparación de una ficha.
- Creación de una miniatura.
- Publicación editorial.
- Commit.
- Push.
- Merge.
- Despliegue en producción.
- Modificación del código.

Ejemplos de interpretación:

- “Prepara el artículo” no autoriza a publicarlo.
- “Publica este artículo” autoriza el contenido editorial de ese artículo, pero no modificar el código.
- “Haz commit de este artículo” autoriza el commit de los archivos editoriales relacionados.
- “Haz push y deploy de este artículo” autoriza esas acciones para los cambios editoriales indicados, pero no modificar la plantilla o el generador.
- “Corrige el sistema de miniaturas” constituye autorización técnica limitada a ese problema.
- “Revisa la web” no autoriza cambios.
- “Optimiza el código” requiere autorización técnica específica y no autoriza publicar artículos nuevos.

### 5.4 Coordinación entre múltiples agentes

ChatGPT, Manus, Claude u otro agente autorizado pueden publicar artículos, pero no deben trabajar simultáneamente sobre la misma versión del repositorio sin coordinación.

Antes de publicar, cada agente debe:

1. Consultar el estado remoto de `origin/main` y la rama de trabajo.
2. Actualizar su copia con los cambios remotos, sin descartar trabajo ajeno.
3. Comprobar si otro agente publicó o modificó archivos desde la última revisión.
4. Revisar el diff completo.
5. Confirmar que solo se modifican los archivos editoriales autorizados.
6. Comprobar que no se modifica código protegido.
7. Detenerse si aparecen conflictos, cambios masivos o modificaciones inesperadas.
8. No ejecutar `git reset --hard`, `git clean`, operaciones destructivas de `git restore` ni `git push --force`.
9. Informar a Will si dos publicaciones intentan modificar simultáneamente la portada, el JSON o el sitemap.

### 5.5 Registro y bloqueo de publicación

Cada publicación debe contar con una ficha o registro que indique:

- Agente responsable.
- Artículo autorizado.
- Archivos editoriales autorizados.
- Archivos protegidos que no puede modificar.
- Estado de la publicación.
- Commit o Pull Request.
- Verificaciones realizadas.
- Autorización concreta de Will.

Si un agente detecta una publicación activa de otro agente, debe esperar, actualizarse o solicitar coordinación. No debe sobrescribir cambios remotos.

### 5.6 Regla principal

Cualquier agente puede publicar contenido editorial si Will lo autoriza para esa tarea. Ningún agente puede modificar el código, el diseño, la infraestructura o la lógica del sitio sin autorización técnica explícita.


## 6. Verificación y comunicación del estado

Usar estados precisos y no intercambiables:

- **Propuesto:** aún no se ha ejecutado.
- **En preparación:** hay trabajo en una rama o entorno de prueba.
- **PR abierto:** cambios propuestos, pendientes de revisión.
- **Preview verificado:** se comprobó el despliegue de prueba indicado.
- **Aprobado para producción:** existe autorización explícita.
- **Fusionado:** GitHub confirma que el PR se integró a la rama base.
- **Despliegue exitoso:** Vercel informa estado correcto para el commit correspondiente.
- **Verificado en producción:** se abrió y comprobó la URL final y los elementos relevantes.

Al informar, incluir enlaces, rama, PR, archivos modificados y comprobaciones efectivamente realizadas. Si algo no pudo verificarse, declararlo.

## 7. Continuidad entre sesiones y agentes de IA

Al iniciar una sesión o delegar trabajo:
1. Leer este manual.
2. Consultar el estado actual del repositorio, rama y PR relevantes.
3. Revisar los archivos reales antes de afirmar cómo funciona una parte del sitio.
4. Recuperar el último registro de continuidad disponible, si existe.
5. Confirmar qué está terminado, qué está pendiente y qué requiere autorización.

Al cerrar una sesión de trabajo:
- Registrar lo completado y enlazar commits/PR.
- Registrar errores encontrados y la solución comprobada.
- Registrar decisiones y asuntos pendientes.
- Indicar el siguiente paso concreto.
- No registrar como hecho una hipótesis o una tarea que solo se propuso.

### Formato de ficha de continuidad

```text
FECHA:
OBJETIVO:
ESTADO:
TRABAJO COMPLETADO:
ARCHIVOS MODIFICADOS:
RAMA / COMMIT / PR:
VERIFICACIONES REALIZADAS:
ERRORES Y SOLUCIONES:
PENDIENTES:
SIGUIENTE PASO:
AUTORIZACIÓN PENDIENTE:
```

## 8. Registro inicial de decisiones y lecciones

### Publicación del artículo 306 — fibra óptica de núcleo hueco
- Se publicó tras autorización explícita.
- La publicación se trabajó en una rama independiente y mediante PR.
- Se verificó el merge, el despliegue de Vercel, la portada y la URL individual.
- URL: https://enigmaciencia.com/articulo/fibra-optica-nucleo-hueco-china-enlace-1000-km
- La lección de ruta de miniatura queda formalizada en la sección 3: la portada necesitaba el recurso en `img/`, no en `public/img/`. La solución fue ubicar el archivo en la ruta correcta sin modificar otros contenidos.

## 9. Gobierno del manual

- Este manual es un documento vivo y versionado en GitHub.
- Toda modificación futura debe realizarse en una rama y revisarse mediante PR.
- Las nuevas reglas se incorporan cuando el responsable las confirma o cuando una solución ha sido comprobada.
- Si dos instrucciones entran en conflicto, detenerse, señalar el conflicto y solicitar aclaración; no elegir silenciosamente.
- Este manual no concede permiso para publicar, fusionar ni modificar producción. La autorización explícita sigue siendo obligatoria.


## 10. Control de calidad editorial antes de entregar un artículo

Antes de presentar un borrador para aprobación, el agente responsable debe completar esta revisión:

1. **Identidad de la noticia:** confirmar qué ocurrió, quién lo realizó, dónde y cuándo.
2. **Fuente primaria:** abrir y leer el estudio, registro, comunicado institucional o documentación técnica original. No basta con leer titulares o resúmenes de terceros.
3. **Cifras:** comprobar unidades, denominadores, porcentajes absolutos o relativos, intervalos de confianza, fechas, tamaño de muestra y grupo comparador cuando existan.
4. **Tipo de evidencia:** identificar si se trata de simulación, demostración técnica, laboratorio, animales, estudio observacional, ensayo clínico y su fase, revisión por pares, aprobación regulatoria o uso asistencial.
5. **Alcance:** distinguir lo que los investigadores observaron de las explicaciones propuestas, inferencias, proyecciones y promesas futuras.
6. **Limitaciones:** incluir las limitaciones que cambien la interpretación del resultado, no una advertencia genérica.
7. **Fuentes:** enlazar la fuente primaria y las fuentes adicionales que respalden afirmaciones relevantes. No incluir fuentes que no se hayan abierto y comprobado.
8. **Originalidad:** revisar los artículos existentes para evitar duplicados o repetir una noticia sin aportar una actualización sustancial.
9. **Lenguaje:** eliminar exageraciones, afirmaciones absolutas, adjetivos promocionales y tecnicismos no explicados.
10. **Extensión:** contar caracteres o palabras según la regla editorial vigente que Will confirme.
11. **Revisión final:** comprobar título, bajada, cuerpo, sección de rigor, fuentes, categoría, fecha y coherencia entre texto e imagen.

El borrador debe entregarse con su estado claramente identificado: **borrador**, **pendiente de verificación**, **pendiente de aprobación** o **aprobado**. Nunca presentarlo como publicado si solo fue redactado.

## 11. Ficha de verificación científica

Para cada noticia, mantener una ficha interna de trabajo con:

- Afirmación central que se quiere publicar.
- Fuente primaria consultada y enlace directo.
- Fecha de publicación del estudio y fecha del anuncio, si son distintas.
- Autores, institución y revista, cuando corresponda.
- Identificador de ensayo o registro, cuando exista.
- Diseño, fase, población, tamaño de muestra y duración.
- Resultado principal y cómo fue medido.
- Comparador y magnitud del efecto.
- Efectos adversos o riesgos relevantes, si se investigaron.
- Limitaciones reconocidas por los autores.
- Estado regulatorio y disponibilidad real.
- Afirmaciones descartadas por falta de evidencia.
- Nivel de confianza editorial y asuntos que siguen sin resolverse.

La ficha es un instrumento de control; no tiene que publicarse completa en el artículo.

## 12. Reglas específicas para miniaturas e imágenes editoriales

### 12.1 Requisitos técnicos y de contenido

- La miniatura editorial del sitio debe prepararse en formato horizontal **16:9**.
- La imagen debe ser documental, científica y fotorrealista, y representar fielmente el tema del artículo.
- Evitar estética artificial, dramatización engañosa, escenas imposibles presentadas como fotografías reales y elementos que atribuyan al estudio resultados que no obtuvo.
- Comprobar que el sujeto principal sea reconocible y que la composición funcione en la portada y en la página individual.
- Comprobar dimensiones, peso, formato, nombre de archivo, mayúsculas/minúsculas y ruta.
- La ruta confirmada para las miniaturas de portada es `img/`. No asumir que `public/img/` es intercambiable.
- Verificar la imagen servida en la web; la existencia del archivo en GitHub no basta.
- Si la imagen es conceptual, recreada o generada con IA, identificarla como ilustración cuando corresponda y no hacerla pasar por una fotografía documental del acontecimiento real.

### 12.2 Texto sobre la imagen — DECISIÓN CONFIRMADA

La miniatura debe ser una imagen documental limpia, sin titulares, frases, nombres de artículos, bandas, recuadros, etiquetas ni textos adicionales sobre la escena.

No se debe añadir ningún texto, logo ni pie institucional sobre la imagen.

### 12.3 Imagen limpia, sin logo ni pie — DECISIÓN CONFIRMADA

Las miniaturas de la web son imágenes limpias: sin logo, sin pie institucional y sin textos. Esta regla se tomó el 3 de diciembre de 2026 por decisión de Will Molina. El pie con logo y los textos de marca pertenecen a la página de Facebook y no se aplican a los artículos de la web.

### 12.4 Control de miniatura

Antes de aprobarla, comprobar:

- [ ] Proporción 16:9 y dimensiones finales requeridas por el sitio.
- [ ] Correspondencia fiel con el tema.
- [ ] Sin datos, titulares o elementos visuales engañosos.
- [ ] Legibilidad y composición en tamaño pequeño y móvil.
- [ ] Archivo ubicado en `img/`.
- [ ] Referencia correcta en `data/articulos.json`.
- [ ] Carga comprobada en portada y artículo individual.

## 13. Revisión del artículo ya publicado y correcciones

- Una revisión de calidad no autoriza por sí sola a modificar el artículo publicado.
- Primero se entrega un diagnóstico: defecto, evidencia, corrección propuesta y archivos potencialmente afectados.
- La corrección editorial debe limitarse al artículo autorizado y sus recursos asociados.
- No modificar el generador, las plantillas ni el diseño para resolver un defecto de contenido.
- Si el defecto afecta a la presentación común de varios artículos, tratarlo como modificación técnica y solicitar autorización técnica específica.
- Después de una corrección autorizada, revisar el diff y comprobar el preview antes de solicitar aprobación de producción.

## 14. Paquete de entrega para aprobación de Will

Cada artículo debe presentarse para revisión con:

1. Título.
2. Bajada, cuando corresponda al formato editorial.
3. Texto completo.
4. Conteo de palabras del cuerpo del artículo.
5. Categoría y fecha propuesta.
6. Fuentes primarias y enlaces directos.
7. Estado de evidencia y limitaciones.
8. Miniatura propuesta o estado de la miniatura.
9. Resultado de la revisión de duplicados.
10. Dudas o datos que no pudieron verificarse.

La entrega debe indicar expresamente que es un borrador y que no se ha publicado.

## 15. Decisiones editoriales confirmadas y pendientes

### 15.1 Extensión editorial — DECISIÓN CONFIRMADA

La regla de extensión se expresa en palabras, y se aplica igual a medicina y a tecnología:
- **Medicina y salud:** mínimo 2.000 palabras. No hay máximo fijo si la complejidad lo exige.
- **Otros temas científicos y tecnológicos:** entre 1.200 y 1.800 palabras.

La regla de máximo 200 palabras no se aplica a los artículos del sitio web. Si se utiliza para publicaciones de redes sociales u otros formatos, debe identificarse como una regla independiente de esos formatos y no reducir la extensión de los artículos web.

El agente debe comprobar y comunicar el conteo de palabras antes de entregar cada artículo para aprobación. El conteo corresponde solo al cuerpo editorial: no incluye el título, el pie de imagen, las fuentes ni los metadatos o etiquetas de publicación.

### 15.2 Bajada y cierre — DECISIÓN PENDIENTE

La estructura de la sección 2 menciona contexto o entrada breve, pero no define si cada artículo debe llevar una bajada independiente ni fija una fórmula de cierre.

No añadir llamadas a la acción de redes sociales a los artículos del sitio salvo instrucción editorial expresa. Si la bajada o el cierre resultan determinantes para una publicación, solicitar confirmación antes de imponer una regla nueva.

### 15.3 Miniaturas y marca — DECISIÓN CONFIRMADA

Se confirma el formato horizontal 16:9 y la imagen documental sin textos ni logo sobre la escena. No se utiliza pie institucional en la web. Antes de producir o publicar cada miniatura, comprobar formato, ruta y correspondencia con el tema.

## 16. Registro de decisiones confirmadas por Will

- **Identidad:** este manual, sus contenidos, procedimientos e identidad visual pertenecen únicamente a ENIGMA CIENCIA.
- **Extensión:** medicina y salud, mínimo 2.000 palabras; otros temas científicos y tecnológicos, entre 1.200 y 1.800 palabras. El conteo excluye título, pie de imagen y fuentes. No aplicar el límite de 200 palabras a los artículos del sitio.
- **Miniaturas:** formato horizontal 16:9, imagen documental/fotorrealista, limpia, sin textos, sin logo y sin pie institucional. Decisión de Will Molina del 3 de diciembre de 2026.
- **Protección:** el manual es un documento central y protegido. No se puede borrar, mover, renombrar, sustituir ni vaciar sin autorización explícita de Will Molina.
- **Titulares y políticas de Google:** titulares sin texto íntegramente en mayúsculas; cumplimiento de las políticas de Google como condición de publicación (sección 18). Confirmado por el responsable del proyecto el 11 de diciembre de 2026, tras una revisión de AdSense.

**Fin del Manual Maestro de Operación — ENIGMA CIENCIA.**


## 17. Instrucción operativa «PUBLICA» — autorización editorial integral por artículo

### 17.1 Condición de entrada

Cuando Will entregue un tema acompañado de la instrucción explícita **PUBLICA**, se entenderá que:

- El tema ya pasó por una auditoría científica/editorial previa.
- Las fuentes principales ya fueron localizadas y verificadas por Will o por el agente que preparó el expediente.
- El material entregado constituye la base documental de la redacción.
- Will autoriza al agente que recibe la instrucción a completar la publicación editorial de ese artículo, sin solicitar confirmaciones intermedias para cada paso ordinario.

El agente no debe reiniciar desde cero la búsqueda de noticias ni repetir una auditoría completa si el expediente está completo y no presenta contradicciones. Debe leer y utilizar las fuentes y conclusiones aportadas.

### 17.2 Comprobación editorial proporcional

La autorización no elimina el control de calidad. El agente debe realizar una comprobación final enfocada en:
1. Que el texto no exceda lo que sostienen las fuentes entregadas.
2. Que cifras, fechas, nombres, unidades y estado de evidencia se hayan trasladado correctamente.
3. Que no se hayan convertido hipótesis, proyecciones o resultados preliminares en hechos demostrados.
4. Que el artículo cumpla la extensión y estructura del Manual.
5. Que las fuentes principales estén enlazadas correctamente y correspondan a las afirmaciones.
6. Que no exista un duplicado sustancial en el sitio.
7. Que la miniatura represente fielmente el tema y cumpla las reglas institucionales.

Solo se ampliará la investigación cuando falte una fuente esencial, haya una contradicción material, una afirmación importante no esté respaldada o el estado del tema pueda haber cambiado de forma relevante. Si el problema no puede resolverse con las fuentes entregadas, se detendrá únicamente ese punto y se informará con precisión; no se inventarán datos ni se bloqueará el resto del trabajo por dudas menores que puedan expresarse como límites.

### 17.3 Alcance de la autorización

La instrucción **PUBLICA**, vinculada a un tema concreto, constituye autorización expresa de Will para completar el flujo editorial de ese artículo, incluyendo:
- Redacción y edición final.
- Preparación de miniatura y recursos editoriales.
- Cambios limitados a la entrada correspondiente de `data/articulos.json`, su miniatura en `img/` y los archivos editoriales generados por el proceso normal del sitio.
- Commit y push de los cambios editoriales.
- Creación y revisión del Pull Request.
- Merge a `main` y despliegue de producción del artículo, una vez superados los controles del proceso.

Esta autorización no permite modificar código, plantillas, diseño, configuración, infraestructura, dependencias, el Manual Maestro ni artículos ajenos. Cualquier cambio técnico requiere autorización técnica específica. La modificación del propio Manual requiere autorización expresa independiente.

### 17.4 Flujo sin confirmaciones innecesarias

Al recibir **PUBLICA**, el agente debe:
1. Leer el Manual Maestro y consultar el estado remoto actual de `main`.
2. Revisar el expediente y los enlaces aportados, sin rehacer la investigación completa si están verificados.
3. Comprobar duplicados y metadatos.
4. Redactar el artículo con las reglas de extensión y estructura vigentes.
5. preparar la miniatura limpia y verificar formato, ruta y correspondencia visual.
6. Actualizar solo los archivos editoriales del artículo autorizado.
7. Revisar el diff completo, generar el preview y comprobar portada y página individual.
8. Fusionar y desplegar el cambio editorial autorizado si todas las verificaciones son satisfactorias.
9. Verificar la URL pública y comunicar el resultado con enlaces y estado real.

No solicitar aprobaciones repetidas para título, cuerpo, miniatura o pasos rutinarios cuando Will ya haya usado **PUBLICA**. Preguntar solo si falta un dato indispensable, existe una contradicción material, se requiere una decisión editorial no definida o una operación técnica queda fuera del alcance autorizado.

### 17.5 Imposibilidad técnica o fallo de verificación

La autorización **PUBLICA** no obliga a fingir que una operación se completó. Si las herramientas disponibles no permiten subir un archivo binario, generar el sitio, acceder al preview o verificar el despliegue:
- No declarar el artículo publicado.
- No sustituir silenciosamente la miniatura por otra.
- No modificar código para sortear el problema.
- Informar el bloqueo concreto y el único paso necesario para resolverlo.
- Continuar automáticamente cuando el bloqueo quede resuelto, sin volver a pedir autorizaciones ya concedidas.

El estado final debe distinguir entre PR abierto, merge realizado, despliegue exitoso y verificación efectiva en producción.

## 18. Cumplimiento de las políticas de Google

Regla vigente desde el 11 de diciembre de 2026. Antes de publicar cualquier artículo, o de modificar titulares, textos o metadatos ya publicados, comprobar que no contradice las políticas de Google (AdSense y Búsqueda):

1. **Titulares:** no escritos íntegramente en mayúsculas. Solo se usan mayúsculas en la primera letra, nombres propios y siglas (FDA, ARN, CAR-T, ADN, etc.). Sin exageraciones ni tono sensacionalista.
2. **Afirmaciones de salud:** no presentar en el titular resultados de estudios en animales, células o laboratorio como si fueran efectos en personas o tratamientos disponibles. Los resultados preliminares se indican como tales (ver §1.4 a §1.5 y §2.3).
3. **Contenido sin valor añadido:** no publicar un tema ya cubierto sin aportar una actualización sustancial. Si ya existe una pieza sobre el mismo tema, se actualiza esa pieza en lugar de crear otra (ver §10.8).
4. **Identidad del editor:** el nombre de la publicación y del responsable debe ser coherente en portada, páginas legales y datos estructurados.
5. **Anuncios:** no colocar anuncios que se confundan con enlaces de navegación, ni con etiquetas engañosas, ni en páginas creadas solo para mostrar anuncios.
6. **Incumplimiento:** si una pieza incumple alguno de estos puntos, no se publica ni se fusiona hasta corregirla. La corrección se registra en el PR correspondiente.

Referencias oficiales: Políticas del Editor de Google (support.google.com/publisherpolicies/answer/10502938) y Políticas del programa de AdSense (support.google.com/adsense/answer/48182).

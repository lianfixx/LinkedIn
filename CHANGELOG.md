# Registro de cambios

Lo más reciente arriba. Formato en `ia/PROTOCOLO.md`, sección 3.

## 2026-12-31 · Catorce aptitudes fuera del perfil
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, en el chat de Claude Code: sí a quitar las 14 aptitudes de programación, datos y mercadotecnia; no a mover los destacados; la foto la manda él.
- Cambios: en LinkedIn, con su sesión, se quitaron Python, Java, Julia, Scala en Spark, Programación, Desarrollo de software, Bases de datos, Ciencia de datos, Gestión de Riesgos y Ciencia de Datos, Matemáticas Avanzadas, Modelo computacional, y Desarrollo, Segmentación y Análisis de audiencias. Quedan 30. Los destacados no se tocan por decisión suya.
- Archivos: `cuenta/perfil.json`, `red/estado.json` y este registro.
- Verificación: lista de aptitudes releída en el perfil (30 de 44, sin ninguna de las 14); `python3 ia/verificar.py ci` → aprobado.
- Pendiente: foto real de Emi; publicaciones dudosas y las nueve por corregir.

## 2026-12-30 · «Acerca de» nuevo en el perfil
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 30/12/2026, en el chat de Claude Code: «me gusta la otra versión», al elegir entre dos textos para el «Acerca de».
- Cambios: en LinkedIn, con su sesión, se reemplazó el «Acerca de» por el que eligió (tres párrafos cortos: formación, experiencia e intereses, y cómo usa la inteligencia artificial). Salen Enlace Universitario Banxico 2026 como cargo vigente y MILLA ABOGADOS. El texto queda en `cuenta/perfil.json`, porque ya es público.
- Archivos: `cuenta/perfil.json`, `red/estado.json` y este registro.
- Verificación: «Acerca de» y titular releídos en el perfil después de guardar; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: foto (la actual trae una marca de agua), aptitudes que no corresponden, destacados y publicaciones dudosas o por corregir.

## 2026-12-30 · Titular nuevo en el perfil
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 30/12/2026, en el chat de Claude Code: «Me quedo con el titular B», y pedir otra versión de dos frases del «Acerca de».
- Cambios: en LinkedIn, con su sesión, el titular pasó de «Abogado en Formación | Enlace Universitario Banxico 2026» a «Licenciado en Derecho y maestrante en Alta Dirección» (elección suya, avisado de que sigue en titulación). El «Acerca de» no se tocó: espera su sí al texto exacto. En `cuenta/voz.md` queda su corrección de estilo.
- Archivos: `cuenta/perfil.json`, `cuenta/voz.md`, `red/estado.json` y este registro.
- Verificación: titular releído en el perfil después de guardar; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: sí de Emi al «Acerca de»; foto, aptitudes y publicaciones dudosas.

## 2026-12-30 · Perfil sin servicio social; decisiones de Emi sobre partidos y titular
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 30/12/2026, en el chat de Claude Code: «Déja lo de Licenciado en Derecho, quita los partidos políticos, quita lo del Servicio Social en Linkedin» y pedir un titular y un «Acerca de» breves y minimalistas; después, «la dos no la quites» (la publicación de la visita guiada de octubre de 2025).
- Cambios: en LinkedIn, con su sesión, se borró la publicación del programa de formación de un partido (4/3/2026) y se eliminó el puesto de servicio social de Experiencia, con el aviso a la red apagado. La publicación de la visita guiada se queda por decisión suya. El titular, el «Acerca de» y la portada no se tocaron: los textos nuevos esperan su sí. En `cuenta/perfil.json` queda la decisión nueva, que reemplaza la del 13/11 de no mover el perfil.
- Archivos: `cuenta/perfil.json`, `red/estado.json` y este registro.
- Verificación: se releyeron en LinkedIn la sección Experiencia y las dos publicaciones; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: sí de Emi al titular y al «Acerca de»; foto, aptitudes y las demás publicaciones dudosas.

## 2026-12-30 · Revisión del perfil y diez publicaciones borradas por orden de Emi
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 30/12/2026, en el chat de Claude Code: revisar su LinkedIn «post por post», «elimina aquellos post cero que ver, que me hagan ver mal, ejemplo uno que hice con IA acerca de los sticker» y razonar cómo mejorar el perfil y la descripción. Durante el trabajo: «no me muevas la portada, no me gustó esa».
- Cambios: se leyeron las 38 publicaciones (25 propias y 13 compartidas) y todo el perfil. Se respaldaron texto e imágenes visibles en `cuenta/privado/` (no se sube). Tres revisiones independientes y una verificación coincidieron en diez que no van y se borraron en LinkedIn con su sesión, una por una: la de los stickers, la de multas de tránsito, el aviso automático de un curso de LinkedIn Learning y siete compartidas de otros sin comentario suyo (siglas en inglés, carta poder, dos de consejos de empleo, dos de derecho de otro país y una frase del día). No se editó el perfil ni la portada. Las demás dudas y los textos nuevos esperan su respuesta en el chat.
- Dato para lo pendiente del 19/11: enlaces de los posts del mapa (`https://www.linkedin.com/feed/update/urn:li:activity:7528827066960695296/`, 18/11 8:30, 93 impresiones) y de The Economist (`https://www.linkedin.com/feed/update/urn:li:activity:7529193260431441920/`, 19/11 8:45, 113 impresiones).
- Archivos: `cuenta/perfil.json`, `red/estado.json` y este registro.
- Verificación: LinkedIn confirmó cada borrado y la tarjeta desapareció. La relectura completa de la actividad quedó sin terminar, porque LinkedIn redirige a una página de error al bajar rápido. `python3 ia/verificar.py ci` → aprobado.
- Pendiente: respuestas de Emi; anotar mapa y The Economist con `publicado`; revisión semanal de fuentes vencida; corregir los posts del 13 y 16/11, porque Hacienda publicó los sectores en el DOF del 27/11 (Acuerdo 177/2026).

## 2026-12-14 · Post del cierre como Enlace Universitario Banxico publicado
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 14/12/2026, en el chat de Claude Code: un post para LinkedIn con su reconocimiento EUB 2026 y un correo breve de agradecimiento a Banxico Educa; después, el enlace del post ya publicado y dos puntos más para el correo.
- Cambios: pieza `2026-W51-eub` (pilar carrera) redactada solo con hechos de los correos de Banxico Educa y de sus posts anteriores. Emi la publicó desde su cuenta el 14/12 a las 18:10 con cambios propios: quitó la pregunta final y los hashtags y subió la constancia como documento PDF de 1 página. Se guardó el texto tal como salió, se aprobó con huella aa1d32634cff y se anotó con `publicado`. Registrada en el panel de redes (clave `2026-W51-eub`). El correo de agradecimiento quedó como borrador en su Gmail, sin enviar: no forma parte de este repositorio.
- Archivos: `cuenta/publicados.jsonl`, `red/estado.json` y este registro.
- Verificación: `revisar --contra-x` → sin errores; post leído en LinkedIn con la sesión de Emi; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: métricas a los 7 días (21/12); enlaces de los posts del mapa (18/11) y de The Economist (19/11).

## 2026-11-19 · Posts del mapa y de The Economist salieron; métricas del video
- Agente: Claude Code (sesión en la nube)
- Solicitud: tareas programadas por esta sesión para revisar lo publicado.
- Cambios: en la actividad del perfil se ven publicados el post del mapa (18/11, 73 impresiones) y el de The Economist (19/11, 33 impresiones a las 9 h, con la portada y su crédito en el texto alternativo). Emi los subió con cambios propios al texto aprobado («Estudié derecho» en vez de «Soy abogado», «implemento IA», «no mi criterio»; en el de The Economist, «quién firma,» con salto de línea y «por mi» sin acento). Todavía no se anotan con `publicado`: falta el enlace de cada post, y box se trabó al buscarlo. Se anotaron las métricas del video del 13/11: 55 impresiones, 1 reacción y 1 comentario (el de fuentes de Emi). El documento del 16/11 va en 39 impresiones.
- Archivos: `cuenta/publicados.jsonl`, `red/estado.json` y este registro.
- Verificación: `python3 ia/verificar.py ci` → aprobado.
- Pendiente: enlaces de los dos posts; anotarlos con el texto tal como salió.

## 2026-11-18 · Post de The Economist aprobado para el jueves 19
- Agente: Claude Code (sesión en la nube)
- Solicitud: encargo de Emi a la Matriz de Redes (18/11) de un post sobre la portada «The World Ahead 2027» de The Economist; en el chat de Claude Code eligió la opción B, el jueves 19 (excepción suya al tope de 2 por semana) y compartir el post de The Economist con su texto.
- Cambios: pieza `2026-W47-economist` aprobada (huella 2dbb89d562ef). Se revisó cómo se ve en LinkedIn con su inspector de publicaciones: el enlace del tuit no trae imagen y la página oficial solo trae el logo. Por eso se comparte el post de The Economist en LinkedIn («Compartir con tus ideas»): la imagen es de ellos, con su crédito, y no se sube su portada como propia. Lo compartido no se puede programar, así que sale en vivo. Anotada en «programados» y en el panel de redes.
- Archivos: `cuenta/programados.json`, `red/estado.json` y este registro.
- Verificación: `revisar --contra-x` → sin errores; inspector de LinkedIn leído con la sesión de Emi; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: el enlace cuando salga el 19 a las 8:30.
- Cambio (mismo día): Emi pidió «tú sin miedo publica la foto tal cual». La pieza pasa a formato imagen con la portada original de The Economist (bajada del tuit oficial, 1181×1577), con crédito en el texto alternativo. Se aprobó de nuevo (huella adada91577fc). Box no pudo adjuntar la foto (error 9), así que Emi la programa desde su teléfono.

## 2026-11-17 · Post del mapa aprobado; Emi lo publica él
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 17/11/2026, en el chat de Claude Code: cambiar las láminas de la campaña por una versión de su post de X del 17/11 («Va con imagen y apruebo texto»).
- Cambios: pieza `2026-W47-mapa` (imagen de su Matriz General, recortada sin despacho ni MILLA; texto adaptado, no copiado de X) aprobada con huella fedf66cfbcae para el miércoles 18/11 a las 8:30. No se pudo programar desde box (la pestaña de LinkedIn se cerró con el error 9 varias veces, por poca memoria y otra sesión en el mismo Chrome). Emi la publica desde su teléfono con el texto y la imagen que se le entregaron. Se anotó en «programados» y en el panel de redes (clave `2026-W47-mapa`). El documento de 8 láminas queda fuera; la Matriz lo movió al 1/12.
- Archivos: `cuenta/programados.json`, `red/estado.json` y este registro.
- Verificación: `revisar --contra-x` → sin errores; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: el enlace del post cuando salga; la pieza de The Economist (lunes 23) espera que Emi elija A o B.

## 2026-11-16 · Documento de pagos digitales publicado
- Agente: Claude Code (sesión en la nube)
- Solicitud: tarea programada por esta misma sesión el 14/11/2026 para anotar la pieza cuando saliera.
- Cambios: `2026-W47-pagos-doc` salió a las 10:30 (centro de México) con el programador de LinkedIn: https://www.linkedin.com/feed/update/urn:li:activity:7528132303097692160/ . Se anotó con `linkedin.py publicado` y pasó de «programados» a «publicados» en `red/estado.json`. También se registró como publicada en el panel de redes (`/api/claude/externa`, clave `2026-W47-pagos-doc`).
- Archivos: `cuenta/publicados.jsonl`, `red/estado.json` y este registro.
- Verificación: texto y PDF (6 páginas, título completo) leídos en la actividad del perfil con la sesión de Emi → coinciden con lo aprobado; el panel respondió con la pieza actualizada; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: métricas el 23/11/2026; las del video, el 20/11/2026.

## 2026-11-15 · Registro en el panel de redes
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 15/11/2026, en el chat de Claude Code: «Si», a registrar cada pieza programada o publicada directo en el panel de la Matriz de Redes.
- Cambios: paso nuevo en `references/entrega.md`: `POST /api/claude/externa` con la clave = id de la pieza. Se comprobó que el panel ya tenía las dos piezas de LinkedIn con su clave (`2026-W46-pagos-a` publicada con su enlace y `2026-W47-pagos-doc` programada para el 16/11 a las 10:30), así que no se registró nada de nuevo.
- Archivos: `skills/linkedin-pro/references/entrega.md` y este registro.
- Verificación: `GET /api/claude/estado` → 200; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: registrar el documento como publicado, con su enlace, el 16/11.

## 2026-11-15 · «programados» en red/estado.json
- Agente: Claude Code (sesión en la nube)
- Solicitud: mensaje de la sesión de la Matriz de Redes (15/11/2026): Emi pidió que el panel de redes tenga datos frescos; la revisión de las 13:17 y 21:17 lee `red/estado.json` y pidió agregar lo programado.
- Cambios: comando `linkedin.py programado ARCHIVO ID` (solo piezas aprobadas con fecha futura) que guarda metadatos en `cuenta/programados.json`: id, fecha, pilar, formato, huella y dónde se programó; nunca el texto, porque el repositorio es público. `estado` publica la lista en «programados» y quita las piezas que ya se anotaron como publicadas. Prueba nueva. `SKILL.md` y `entrega.md` lo explican. Anotada la pieza `2026-W47-pagos-doc` (lunes 16/11, 10:30).
- Archivos: `skills/linkedin-pro/scripts/{linkedin,test_linkedin}.py`, `skills/linkedin-pro/SKILL.md`, `skills/linkedin-pro/references/entrega.md`, `cuenta/programados.json`, `red/estado.json` y este registro.
- Verificación: `python3 ia/verificar.py ci` → aprobado (72 pruebas).
- Pendiente: el registro directo en el panel (POST a la API del panel) espera la confirmación de Emi.

## 2026-11-14 · Documento de pagos digitales programado
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, en el chat de Claude Code: «Me parece bien, aunque prefiero el Lunes, busca la hora perfecta (Adjunta las imágenes en pdf por favor al post)»; «Sí» al texto sin dos puntos y «si» al título de 57 caracteres.
- Cambios: pieza `2026-W47-pagos-doc` (documento PDF de 6 láminas, pilar opinión, huella 612d43e2bf52) programada con el programador nativo de LinkedIn desde la sesión de Emi en box, para el lunes 16/11/2026 a las 10:30 (centro de México). Box usa UTC, así que en el programador se puso 16:30. Hora elegida por criterio: el 16 es día feriado y la gente entra más tarde; no hay hora oficial.
- Archivos: este registro (la pieza y el PDF siguen en `cuenta/privado/`, sin subir).
- Verificación: texto leído en el editor antes de programar → coincide con el aprobado; título 57/58; LinkedIn confirmó «Publicación programada».
- Pendiente: el 16/11, anotar el enlace con `linkedin.py publicado` y poner las fuentes oficiales en el primer comentario si Emi lo pide.

## 2026-11-13 · Límite del título de documento (58 caracteres)
- Agente: Claude Code (sesión en la nube)
- Solicitud: al programar las láminas de pagos digitales, el editor de LinkedIn mostró que «Título del documento» admite 58 caracteres; el título aprobado tenía 63.
- Cambios: `data/limites.json` (documento) pasa de `max_titulo: null` a 58, con la fuente de dónde se observó; el ejemplo de `assets/semana.ejemplo.json` tenía un título de 62 caracteres y se acortó.
- Archivos: `skills/linkedin-pro/data/limites.json`, `skills/linkedin-pro/assets/semana.ejemplo.json` y este registro.
- Verificación: `python3 ia/verificar.py ci` → aprobado; `revisar` marca ahora el título de 63 caracteres.
- Pendiente: que Emi apruebe el título corto antes de programar la pieza.

## 2026-11-13 · Estilo de láminas y tono aprobados por Emi
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 13/11/2026, en el chat de Claude Code, sobre la muestra nueva de láminas: «en vez de poner mi nombre pon solo MILLA y recuerda que no deben dar hueva leer, polémicas, con algo de humor, pero serias, creíbles, profesionales y que generen interacción. HASTA AHORA ESTÁN PERFECTAS EN ESTA PRIMERA VERSIÓN».
- Cambios: tres correcciones de Emi anotadas en `cuenta/voz.md` (estilo base de láminas, firma «MILLA», tono de toda pieza). Las láminas (6, sobre la Ley de Economía Digital para Pagos Digitales y Electrónicos, con los arts. 13, 15 y 16 y el transitorio tercero citados del DOF) quedan en `cuenta/privado/`, sin subir.
- Archivos: `cuenta/voz.md` y este registro.
- Verificación: `python3 ia/verificar.py ci` → aprobado; textos citados cotejados con dof.gob.mx el 13/11/2026.
- Pendiente: texto del post de las láminas, aprobación de Emi y fecha (semana 47).
- Añadido (mismo día): Emi pidió no usar dos puntos («suena muy IA, lo quiero fluido»); anotado en `cuenta/voz.md`.

## 2026-11-13 · Primer post publicado: video del DOF (pagos digitales); Panel leído
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 13/11/2026, en el chat de Claude Code: «trata de conectar con el panel por favor, tienes mi autorización de todo. Y sí publica».
- Cambios: (1) Pieza `2026-W46-pagos-a` (video de 56 s sobre la Ley de Economía Digital para Pagos Digitales y Electrónicos, DOF 04/11/2026, y dos criterios del Pleno de la SCJN) publicada a mano desde box con la sesión de Emi a las 12:52 (centro de México), con el texto aprobado (huella 6a76d07ef0fb) y el primer comentario con las fuentes oficiales: https://www.linkedin.com/feed/update/urn:li:activity:7527081695200595968/ . Anotada con `linkedin.py publicado`. (2) Panel de LinkedIn leído: cifras agregadas de 7 días en `cuenta/perfil.json` (`panel_7_dias`); se corrige que el 47 de visitas al perfil no era de 7 días.
- Archivos: `cuenta/publicados.jsonl`, `cuenta/perfil.json`, `red/estado.json` y este registro.
- Verificación: texto del post y del comentario releídos en la página publicada → coinciden; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: métricas del post el 20/11/2026; enlaces del SJF sin verificar desde aquí (Incapsula), conviene que Emi los abra.

## 2026-11-13 · Petición a Vox aplicada; muestra de láminas de la campaña
- Agente: Claude Code (sesión en la nube)
- Solicitud: aviso de la sesión de Vox Studio (13/11/2026) de que aplicó la petición; Emi pidió («Sí») la muestra de láminas con su post de Banxico como modelo.
- Cambios: (1) `puente/PETICION-vox.md` marcada como aplicada (commit `99bcd0c` de Vox Studio, aún fuera de su `main`). (2) Muestra de 8 láminas (PDF 1080×1350) en `cuenta/privado/laminas/`, que no se sube: estilo del cartel de Banxico de Emi (fondo marino, franja amarilla, rayas, tarjetas) con su paleta personal y la institucional que pidió combinar; maquetas con datos inventados y rotulados; sin decir que algo lo hizo una IA.
- Archivos: `puente/{PETICION-vox,README}.md` y este registro.
- Verificación: `python3 ia/verificar.py ci` → aprobado; láminas revisadas en hoja de contacto (sin textos encimados).
- Pendiente: correcciones de Emi a la muestra; MP4 del video del DOF.

## 2026-11-13 · Claude publica con el sí final de Emi; petición a Vox enviada
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 13/11/2026, en el chat de Claude Code: «que lo publique Claude (con previa confirmación final mía)»; «no muevas nada» del titular, «Acerca de» y experiencia; destacados: «no sé si quitarla»; petición a Vox Studio: «Sí, autorizo ahora mismo».
- Cambios: (1) Modo de entrega: Claude publica o programa a mano desde box solo tras el sí final de Emi al bloque de `entregar` de esa pieza (`entrega.md`, `SKILL.md`, `ia/REGLAS.md`, `AGENTS.md`, `CLAUDE.md`, `cuenta/perfil.json`). (2) El perfil no se toca. (3) `puente/PETICION-vox.md` enviada a la sesión que mantiene Vox Studio.
- Archivos: los citados, `puente/README.md`, `red/estado.json` y este registro.
- Verificación: `python3 ia/verificar.py ci` → aprobado.
- Pendiente: archivo MP4 del video del DOF para publicarlo; que Vox Studio aplique la petición.
- Errata (mismo día): `AGENTS.md` y `CLAUDE.md` aún decían que Emi publica él; corregido en el commit siguiente.

## 2026-11-13 · Tarea semanal de revisión de fuentes
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi eligió el 13/11/2026 una revisión semanal de fuentes.
- Cambios: tarea programada en la cuenta de Claude de Emi, «LinkedIn · revisión semanal de fuentes», cada lunes a las 13:19 (centro de México), con aviso al teléfono; abre una sesión nueva que sigue el encargo 6 de `prompts.md`. Primera ejecución: 16/11/2026. Vive en la cuenta de Emi, no en este repositorio. README actualizado.
- Archivos: `README.md` y este registro.
- Verificación: tarea creada → aprobado; su primera ejecución → no probada todavía. Las sesiones que abre no llevan el repositorio conectado: si no pueden subir, dejan un «Registro pendiente».
- Pendiente: ver si la primera ejecución puede subir a `main`; si no, añadir `lianfixx/linkedin` al entorno de la tarea.

## 2026-11-13 · Publicación en GitHub
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 13/11/2026: el repositorio `lianfixx/LinkedIn` ya existe (creado por Emi con Muse, con un README inicial).
- Cambios: se integró la historia completa de linkedin-pro sobre el commit inicial del repositorio (el README inicial queda sustituido por el de la skill) y se subió a `main`.
- Archivos: todos los del repositorio.
- Verificación: `python3 ia/verificar.py ci` → aprobado antes del push; workflow «Control de la skill» en GitHub → aprobado (Python 3.10 y 3.12).
- Pendiente: ver la entrada de arriba.

## 2026-11-13 · Sesión de LinkedIn en box (solo lectura) y línea base del perfil
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 13/11/2026, en el chat de Claude Code: «Intenta sí o sí iniciar con box, hazlo»; abrió él mismo la sesión en box «main» («listo»). Sobre nombres vetados: «de nadie».
- Cambios: (1) La regla de no iniciar sesión cambia: la sesión de box sirve para leer perfil, posts y estadísticas a ritmo de persona; publicar, interactuar o editar requiere orden expresa; nunca se pide ni guarda la contraseña (`ia/REGLAS.md`, `SKILL.md`, `entrega.md`, `medicion.md`, `portabilidad.md`, `AGENTS.md`, `CLAUDE.md`, `ia/INSTRUCCIONES_PROYECTO.md`; en `CLAUDE.md`, leer con `browser_fetch` en box). (2) Perfil y analítica leídos: `cuenta/perfil.json` y `cuenta/diagnosticos/2026-11.md` con cifras agregadas (2,874 impresiones y 47 interacciones en 365 días). Sin nombres de terceros ni del despacho. (3) No hay nombres por vetar.
- Archivos: los citados, `red/estado.json` y este registro.
- Verificación: lectura del perfil, de la experiencia y de «Análisis de contenido» en box → hecha (la pestaña de experiencia se cerró por memoria del navegador; se leyó antes); `python3 ia/verificar.py ci` → aprobado.
- Pendiente: aclarar «Licenciado en Derecho» frente a «Pasante» antes del titular; decisión de Emi sobre sus destacados.

## 2026-11-13 · Decisiones de Emi, nombres vetados por huella y propuesta de titular
- Agente: Claude Code (sesión en la nube)
- Solicitud: Emi, 13/11/2026, en el chat de Claude Code: Muse crea el repositorio; sí a la lectura semanal de páginas públicas, al sello automático en `main` y a que sus métricas vayan en el repositorio público; preguntó si una IA puede entrar a su cuenta (box o API); no entendió lo de los nombres vetados; pidió la mejor propuesta de titular, natural y que no se le pueda criticar.
- Cambios: (1) Las tres autorizaciones quedan en `ia/REGLAS.md`, `SKILL.md`, `medicion.md` y `cuenta/perfil.json`. (2) `linkedin.py vetar "Nombre"` guarda solo la huella del nombre en `cuenta/vetados.json` y el revisor la busca en cada pieza (prueba nueva). (3) Propuesta de titular en `perfil.md` con tres opciones y la condición de tener título para decir «Abogado» (Código Penal Federal, art. 250, verificado en el texto vigente de la Cámara de Diputados). (4) Voz real observada en dos posts públicos suyos (`cuenta/voz.md`) y perfil observado: 212 seguidores y 20 posts.
- Archivos: `skills/linkedin-pro/scripts/{linkedin.py,test_linkedin.py}`, `skills/linkedin-pro/references/{perfil,pilares,redaccion,medicion}.md`, `skills/linkedin-pro/SKILL.md`, `ia/REGLAS.md`, `cuenta/{perfil.json,voz.md}`, `red/estado.json` y este registro.
- Verificación: 71 pruebas → aprobado; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: repositorio (Muse); título y cédula para el titular; copia de datos de LinkedIn (Profile.csv y Shares.csv); nombres por vetar.

## 2026-11-13 · Segunda pasada de la auditoría
- Agente: Claude Code (sesión en la nube)
- Solicitud: encargo del 13/11/2026: corregir todo lo que encuentre la auditoría independiente; el revisor volvió a atacar las correcciones.
- Cambios: siete hallazgos más (E-1 a E-7, en `docs/AUDITORIA-2026-11-13.md`): menos falsos positivos de anzuelo y captación, nuevos anzuelos y fórmulas de captación y de clientes detectados, precio de servicio como error salvo que describa el mercado, `publicado` no acepta fechas anteriores a la aprobación, `sellar --leidas-a-mano` exige `--lector` y guarda quién y cuándo, etiqueta de certeza corregida y apellido Castorena documentado.
- Archivos: `skills/linkedin-pro/scripts/{linkedin.py,test_linkedin.py}`, `skills/linkedin-pro/references/{mitos,pilares,prompts}.md`, `skills/linkedin-pro/SKILL.md`, `docs/AUDITORIA-2026-11-13.md`, `red/estado.json` y este registro.
- Verificación: 70 pruebas → aprobado con Python 3.13 y 3.9; `python3 ia/verificar.py ci` → aprobado.
- Pendiente: los de la entrada «correcciones de la auditoría».

## 2026-11-13 · Regla de Emi sobre la IA y post del video del DOF
- Agente: Claude Code (sesión en la nube)
- Solicitud: respuestas de Emi del 13/11/2026 retransmitidas por la sesión «Matriz de Redes»: regla absoluta «Jamás en nada digas que lo armó una IA»; colores, estilo, nombrar las IA que usa, sin enlace a GitHub, cierre para equipos legales; video del DOF con subtítulos y urgencia de publicarlo hoy.
- Cambios: (1) Regla nueva en `pilares.md`, `redaccion.md`, `SKILL.md` e `ia/REGLAS.md`; `linkedin.py` marca como error decir que una pieza o herramienta la hizo una IA y publicar medios sintéticos de una persona real; se quitó el aviso `nota_ia`, que contradecía la regla. (2) Dos versiones del post para el video del DOF entregadas a la Matriz de Redes para que Emi elija y reescriba (borrador en `cuenta/privado/`, no se sube). (3) `cuenta/perfil.json` con las respuestas de la campaña de lanzamiento.
- Archivos: `skills/linkedin-pro/scripts/{linkedin.py,test_linkedin.py}`, `skills/linkedin-pro/references/{pilares,redaccion}.md`, `skills/linkedin-pro/SKILL.md`, `ia/REGLAS.md`, `cuenta/perfil.json`, `red/estado.json` y este registro.
- Verificación: 67 pruebas → aprobado; `python3 ia/verificar.py ci` → aprobado; los dos borradores del post → `revisar` sin errores.
- Pendiente: que Emi elija el texto, lo publique y mande el enlace; láminas de la campaña.

## 2026-11-13 · linkedin-pro 1.0.0: correcciones de la auditoría independiente
- Agente: Claude Code (sesión en la nube)
- Solicitud: encargo del 13/11/2026: auditoría adversarial independiente y corregir todo lo que encuentre. Además, datos que Emi dio a la sesión «Matriz de Redes» ese día y que esa sesión retransmitió: se presenta como abogado que estudia la Maestría en Alta Dirección, titular propuesto, aprobación en paquete semanal, tono fuerte permitido, frase «la IA reemplaza tareas, no criterio».
- Cambios: 37 hallazgos corregidos (detalle en `docs/AUDITORIA-2026-11-13.md`). Entre ellos: la huella de aprobación cubre toda la pieza; `aprobar` exige `--reescrito`, admite varias piezas (paquete semanal), compara con X y no reaprueba lo publicado; `publicado` solo acepta piezas aprobadas, fecha pasada y enlace de post; nuevos patrones de anzuelos, captación, clientes, Castorena (hashtag y dominio), lista privada de nombres vetados, encuestas políticas, insultos y partido, con menos falsos positivos; sin crashes con tipos raros; `sellar` ya no sella páginas cambiadas o sin leer; 13 fuentes más (54 en total); citas corregidas (Srinivasan, Buffer, Metricool, Van der Blom, boletín); GitHub ya no descarga páginas de LinkedIn; control de enlaces de todos los Markdown; fecha del centro de México en los dos scripts; privacidad de métricas y de terceros. Fuentes del feed ampliadas con señales oficiales, ingeniería 2025-2026, editores y transparencia DSA. `cuenta/perfil.json` registra la presentación y el modo de aprobación.
- Archivos: `skills/linkedin-pro/scripts/{linkedin.py,test_linkedin.py}`, `skills/linkedin-pro/references/*.md`, `skills/linkedin-pro/data/{fuentes.json,limites.json}`, `skills/linkedin-pro/SKILL.md`, `ia/{verificar.py,test_verificar.py,REGLAS.md}`, `.github/workflows/{control.yml,fuentes.yml}`, `cuenta/{perfil.json,referencias.md}`, `red/estado.json`, `docs/AUDITORIA-2026-11-13.md`, `README.md` y este registro.
- Verificación: 65 pruebas de `linkedin.py` y 5 de `verificar.py` → aprobado con Python 3.13 y 3.9; `python3 ia/verificar.py ci` → aprobado; `fuentes revisar --red` → sin cambios en 54 fuentes; workflows de GitHub → no ejecutados hasta el primer push.
- Pendiente: (a) Emi: crear `lianfixx/LinkedIn` y autorizar a la sesión a conectarlo. (b) Emi: confirmar la lectura semanal de páginas públicas de LinkedIn por la tarea de fuentes, el sello automático en `main` y que sus métricas vayan en el repositorio público. (c) Emi: capturas del perfil completo, nombres vetados en `cuenta/privado/nombres-vetados.txt` (archivo local, no se sube) y respuestas de la campaña de lanzamiento. (d) Crear la tarea semanal de fuentes cuando exista el repositorio. (e) Enviar a Vox Studio `puente/PETICION-vox.md` si Emi lo autoriza.

## 2026-11-13 · linkedin-pro 1.0.0: skill de LinkedIn con fuentes oficiales y certeza por regla
- Agente: Claude Code (sesión en la nube)
- Solicitud: encargo del 13/11/2026 para construir la skill de LinkedIn de Emi con el método de x-viral (`lianfixx/X`). Respuestas de Emi el mismo día en el chat de Claude Code: perfil `linkedin.com/in/emiliano-milla`; solo perfil personal; optimizar el perfil como primer entregable; objetivos de autoridad en IA + Derecho y de red y oportunidades; captar clientes de MILLA «ahora no»; pilares 60/25/15 (IA + Derecho, carrera y maestría, opinión); gym solo con lección profesional; todos los formatos; 2 piezas por semana; tono profesional y cercano con algo de humor; revisión semanal de fuentes; nombre `linkedin-pro`.
- Cambios: (1) Investigación en tres agentes: feed y transparencia, formatos y perfil, y estudios de terceros y mitos, con fuentes primarias de LinkedIn leídas el 13/11/2026. (2) Skill `linkedin-pro` con diez referencias; cada afirmación sobre LinkedIn marcada como [oficial], [terceros] o [criterio], y el control falla si falta. (3) `linkedin.py`: revisión de borradores y semanas (anzuelos, captación, límites de Emi, límites técnicos de cada formato, duplicados también contra X, cadencia y balance), compuerta de aprobación ligada a la huella del contenido, entrega lista para copiar, registro de publicados y métricas por captura, aprendizajes, vigilancia de fuentes por frases marca, `red/estado.json` para la Matriz de Redes (contrato `redes-estado/0.1`, acordado con esa sesión) y puente con Vox Studio. (4) Estado inicial en `cuenta/`, puente y petición para Vox Studio en `puente/`. (5) Puentes `.claude/skills/` y `.agents/skills/`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, instrucciones de proyecto, protocolo común, reglas propias, control y dos workflows.
- Archivos: todos los del repositorio (creación).
- Verificación: ver la entrada de arriba («correcciones de la auditoría») y `docs/AUDITORIA-2026-11-13.md`.
- Pendiente: ver la entrada de arriba.

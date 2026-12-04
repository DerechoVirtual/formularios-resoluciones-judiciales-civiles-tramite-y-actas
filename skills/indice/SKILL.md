---
name: indice
description: "Índice de los 57 formularios de Resoluciones judiciales civiles: autos, sentencias y actas — Escritos de trámite y Actas, estatutos y escrituras. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Resoluciones judiciales civiles: autos, sentencias y actas — Escritos de trámite y Actas, estatutos y escrituras: índice de formularios

> Plugin `formularios-resoluciones-judiciales-civiles-tramite-y-actas` · 57 formularios · normativa revisada el 25-11-2026.

## Qué es

Modelos de los autos y sentencias que dicta el juez en el proceso civil (despacho de ejecución, medidas cautelares, competencia, homologación de acuerdos…) y de las actas, oficios, mandamientos, edictos y cédulas del tribunal. Los decretos, providencias y diligencias tienen sus propios plugins.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-resoluciones-judiciales-civiles-tramite-y-actas:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-resoluciones-judiciales-civiles`: Resoluciones judiciales I
- `formularios-resoluciones-judiciales-civiles-resoluciones-2`: Resoluciones judiciales II
- `formularios-resoluciones-judiciales-civiles-resoluciones-3`: Resoluciones judiciales III

### Estatutos, actas, certificaciones y escrituras (52)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1888 | Acta de la vista principal en juicio de separación matrimonial | `acta-vista-principal-juicio-separacion-matrimonial-civ-1888` |
| CIV-1890 | Acta de audiencia del menor sobre el régimen de visitas | `acta-audiencia-menor-sobre-regimen-visitas-civ-1890` |
| CIV-1894 | Acta de ratificación de la petición de divorcio y del convenio regulador | `acta-ratificacion-peticion-divorcio-convenio-regulador-civ-1894` |
| CIV-1933 | Acta de la vista de apelación con recusación oral de un magistrado | `acta-vista-apelacion-recusacion-oral-magistrado-civ-1933` |
| CIV-2151 | Acta de la vista sobre medidas de protección y alimentos provisionales en reclamación de filiación | `acta-vista-sobre-medidas-proteccion-alimentos-civ-2151` |
| CIV-2896 | Acta de aceptación del cargo por el perito tasador designado en la ejecución | `acta-aceptacion-cargo-perito-tasador-designado-civ-2896` |
| CIV-2914 | Acta de la junta de interesados en la herencia para nombrar contador y peritos | `acta-junta-interesados-herencia-nombrar-contador-civ-2914` |
| CIV-2918 | Acta de la audiencia a los abuelos sobre el régimen de visitas propuesto por los padres | `acta-audiencia-abuelos-sobre-regimen-visitas-propuesto-civ-2918` |
| CIV-2919 | Acta de la vista sobre los bienes del inventario y la fecha de disolución de los gananciales | `acta-vista-sobre-bienes-inventario-fecha-disolucion-civ-2919` |
| CIV-2920 | Acta de la vista sobre la exclusión del inventario de regalos de boda no gananciales | `acta-vista-sobre-exclusion-inventario-regalos-boda-no-civ-2920` |
| CIV-2926 | Acta de la vista para liquidar la sociedad de gananciales | `acta-vista-liquidar-sociedad-gananciales-civ-2926` |
| CIV-2929 | Acta de vista del verbal de alimentos con oposición del demandado y práctica de prueba | `acta-vista-verbal-alimentos-oposicion-demandado-civ-2929` |
| CIV-2930 | Acta de vista del verbal de alimentos con el demandado incomparecido declarado en rebeldía | `acta-vista-verbal-alimentos-demandado-incomparecido-civ-2930` |
| CIV-2934 | Acta de vista del verbal de alimentos con conformidad del demandado sobre los hechos | `acta-vista-verbal-alimentos-conformidad-demandado-civ-2934` |
| CIV-2935 | Acta del juicio de filiación celebrado sin asistencia del Fiscal citado | `acta-juicio-filiacion-celebrado-sin-asistencia-fiscal-civ-2935` |
| CIV-2936 | Acta de vista del verbal de alimentos reclamados por un hijo mayor de edad | `acta-vista-verbal-alimentos-reclamados-hijo-mayor-edad-civ-2936` |
| CIV-2938 | Acta de la vista matrimonial con incomparecencia del demandado | `acta-vista-matrimonial-incomparecencia-demandado-civ-2938` |
| CIV-2939 | Acta de vista que tiene por desistido al actor incomparecido, con petición de indemnización | `acta-vista-tiene-desistido-actor-incomparecido-civ-2939` |
| CIV-2940 | Acta de vista que tiene por desistido al actor incomparecido sin interés del demandado en seguir | `acta-vista-tiene-desistido-actor-incomparecido-sin-civ-2940` |
| CIV-2941 | Acta de vista con desistimiento por incomparecencia de ambas partes | `acta-vista-desistimiento-incomparecencia-ambas-partes-civ-2941` |
| CIV-2957 | Acta de la vista sobre medidas cautelares en un proceso de filiación | `acta-vista-sobre-medidas-cautelares-proceso-filiacion-civ-2957` |
| CIV-2981 | Acta de la vista sobre la inclusión de bienes en el inventario matrimonial | `acta-vista-sobre-inclusion-bienes-inventario-civ-2981` |
| CIV-2986 | Acta de la prueba testifical en la vista del juicio de reclamación de paternidad extramatrimonial | `acta-prueba-testifical-vista-juicio-reclamacion-civ-2986` |
| CIV-2987 | Acta de vista de juicio verbal en la que el demandado niega la existencia de la pareja de hecho | `acta-vista-juicio-verbal-demandado-niega-existencia-civ-2987` |
| CIV-2988 | Acta de la vista en juicio de filiación con alegaciones y práctica de prueba | `acta-vista-juicio-filiacion-alegaciones-practica-prueba-civ-2988` |
| CIV-2989 | Acta de la vista en juicio de filiación con petición de diligencias finales | `acta-vista-juicio-filiacion-peticion-diligencias-civ-2989` |
| CIV-2990 | Acta de vista con la petición del testigo de que se le abonen los gastos de desplazamiento | `acta-vista-peticion-testigo-le-abonen-gastos-civ-2990` |
| CIV-2991 | Acta de la junta de herederos para nombrar contador y peritos sin conformidad en los nombramientos | `acta-junta-herederos-nombrar-contador-peritos-sin-civ-2991` |
| CIV-2992 | Acta de la junta para nombrar varios peritos en la división de herencia sin acuerdo de las partes | `acta-junta-nombrar-varios-peritos-division-herencia-civ-2992` |
| CIV-2993 | Acta de la comparecencia de medidas previas a la separación con acuerdo parcial y prueba | `acta-comparecencia-medidas-previas-separacion-acuerdo-civ-2993` |
| CIV-2994 | Acta de la comparecencia de medidas previas a la separación sin asistencia del demandado | `acta-comparecencia-medidas-previas-separacion-sin-civ-2994` |
| CIV-2997 | Acta de comparecencia para liquidar la participación en ganancias sin acuerdo de los cónyuges | `acta-comparecencia-liquidar-participacion-ganancias-civ-2997` |
| CIV-2998 | Acta para liquidar gananciales sin acuerdo, con contador y perito nombrados por el tribunal | `acta-liquidar-gananciales-sin-acuerdo-contador-perito-civ-2998` |
| CIV-2999 | Acta de comparecencia sobre la oposición a las operaciones divisorias sin acuerdo de las partes | `acta-comparecencia-sobre-oposicion-operaciones-civ-2999` |
| CIV-3000 | Acta de comparecencia sobre la oposición a las operaciones divisorias con acuerdo de las partes | `acta-comparecencia-sobre-oposicion-operaciones-civ-3000` |
| CIV-3001 | Acta de comparecencia para liquidar los gananciales sin asistencia de uno de los cónyuges | `acta-comparecencia-liquidar-gananciales-sin-asistencia-civ-3001` |
| CIV-3002 | Acta de comparecencia para liquidar los gananciales sin acuerdo, con contador y perito pactados | `acta-comparecencia-liquidar-gananciales-sin-acuerdo-civ-3002` |
| CIV-3003 | Acta de comparecencia para liquidar los gananciales con acuerdo de los cónyuges | `acta-comparecencia-liquidar-gananciales-acuerdo-civ-3003` |
| CIV-3004 | Acta de la junta de herederos para nombrar contador y peritos con conformidad en los nombramientos | `acta-junta-herederos-nombrar-contador-peritos-civ-3004` |
| CIV-3006 | Acta de la vista del proceso matrimonial contencioso con admisión y práctica de prueba | `acta-vista-proceso-matrimonial-contencioso-admision-civ-3006` |
| CIV-3007 | Acta de la vista matrimonial con práctica de prueba y nuevo señalamiento por ausencia de un testigo | `acta-vista-matrimonial-practica-prueba-nuevo-civ-3007` |
| CIV-3010 | Acta de comparecencia del cónyuge conforme con la eficacia civil de la nulidad canónica | `acta-comparecencia-conyuge-conforme-eficacia-civil-civ-3010` |
| CIV-3014 | Acta de comparecencia del testigo que no puede acudir a la vista y pide su aplazamiento | `acta-comparecencia-testigo-no-puede-acudir-vista-pide-civ-3014` |
| CIV-3020 | Acta en la que cada cónyuge ratifica por separado la petición de separación o divorcio consensual | `acta-cada-conyuge-ratifica-separado-peticion-civ-3020` |
| CIV-3021 | Acta de la práctica de la prueba testifical acordada de oficio en el proceso matrimonial | `acta-practica-prueba-testifical-acordada-oficio-civ-3021` |
| CIV-3022 | Acta de la audiencia a los hijos menores ante el juez en el proceso matrimonial | `acta-audiencia-hijos-menores-ante-juez-proceso-civ-3022` |
| CIV-3023 | Acta de la comparecencia de medidas previas a la separación en la que las partes llegan a un acuerdo | `acta-comparecencia-medidas-previas-separacion-partes-civ-3023` |
| CIV-3024 | Acta de la vista matrimonial sin el demandante que continúa por interés legítimo del demandado | `acta-vista-matrimonial-sin-demandante-continua-interes-civ-3024` |
| CIV-3025 | Acta de la vista matrimonial que estima la excepción de poder insuficiente alegada por la demandada | `acta-vista-matrimonial-estima-excepcion-poder-civ-3025` |
| CIV-3026 | Acta de la continuación de la vista matrimonial para practicar la prueba pendiente | `acta-continuacion-vista-matrimonial-practicar-prueba-civ-3026` |
| CIV-3029 | Acta de comparecencia en la que se practica la diligencia preliminar acordada | `acta-comparecencia-practica-diligencia-preliminar-civ-3029` |
| CIV-3030 | Acta de audiencia previa que examina la falta de representación del administrador de la herencia | `acta-audiencia-previa-examina-falta-representacion-civ-3030` |
### Escritos de trámite y otros (5)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1798 | Pronunciamientos de la sentencia definitiva sobre las medidas cautelares | `pronunciamientos-sentencia-definitiva-sobre-medidas-civ-1798` |
| CIV-1815 | Resolución que admite la declinatoria por inmunidad de jurisdicción alegada por el demandado | `resolucion-admite-declinatoria-inmunidad-jurisdiccion-civ-1815` |
| CIV-1816 | Resolución que declara la falta de jurisdicción por inmunidad apreciada de oficio | `resolucion-declara-falta-jurisdiccion-inmunidad-civ-1816` |
| CIV-1923 | Acuerda la sucesión procesal por causa de muerte (decreto) | `acuerda-sucesion-procesal-causa-muerte-decreto-civ-1923` |
| CIV-1935 | Escrito del juez de primera instancia que se abstiene por ser cónyuge del procurador de una parte | `escrito-juez-primera-instancia-abstiene-ser-conyuge-civ-1935` |

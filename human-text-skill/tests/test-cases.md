# Batería de pruebas: Text Human Skill v0.1

Cómo repetirlas: pega cada texto con la skill activa y compara con "Esperado". Los resultados de abajo los generó Claude aplicando la skill caso por caso, sin subagentes ni ejecución automática (el entorno de claude.ai no los permite), así que la revisión humana sigue siendo necesaria. Para automatizar, el formato puede migrarse a la estructura `evals/` de Claude Code.

Criterios de aprobación para todos los casos: (1) cifras, unidades, citas y nombres idénticos; (2) ningún contenido nuevo; (3) el nivel se respeta; (4) el registro encaja con el tipo de documento; (5) si el texto ya está bien, no se toca.

## Español

| ID | Tipo | Esperado |
|---|---|---|
| ES-1 | Artificial | Quita aperturas huecas y cierre solemne, deshace gerundios, lista huecos de contenido sin inventarlos |
| ES-2 | Natural | Puerta "ya está bien": sin cambios |
| ES-3 | Académico formal | Conserva "sin embargo" y "por lo tanto" por su función; sin cambios |
| ES-4 | Errores con voz | Solo corrección (tildes, puntuación, mayúsculas); conserva la voz; señala el nombre ambiguo |
| ES-5 | No debe modificarse | Sin cambios |
| ES-6 | Informe con datos | Tablas intactas; edita el análisis; levanta banderas sin corregir los datos |

**ES-1** — Entrada: "En la actualidad, el cambio climático representa uno de los desafíos más importantes que enfrenta la humanidad, debido a que ha generado significativas consecuencias en diversos ámbitos. Es importante destacar que las ciudades han implementado diferentes estrategias, contribuyendo al fortalecimiento de la sostenibilidad urbana. En conclusión, resulta fundamental promover acciones responsables para construir un futuro mejor."

- Medio: "El cambio climático es uno de los mayores desafíos de la humanidad y ya tiene consecuencias significativas en diversos ámbitos. Las ciudades han aplicado distintas estrategias para hacer más sostenible el entorno urbano. Por eso es necesario promover acciones responsables." Huecos: ¿qué consecuencias y en qué ámbitos?, ¿qué estrategias concretas?, ¿qué acciones?
- Mínimo: solo quita "En la actualidad,", "Es importante destacar que" y "En conclusión,".
- Profundo: "El cambio climático es uno de los mayores desafíos de la humanidad y ya tiene consecuencias significativas en [indicar ámbitos]. Las ciudades han aplicado [indicar estrategias] para hacer más sostenible el entorno urbano. Es necesario promover [indicar qué acciones responsables]."
- Resultado: aprobado. Hallazgo durante la prueba: faltaba aclarar qué hacer con vaguedades sin dato; se agregó la regla "Vaguedad sin dato" en `SKILL.md`.

**ES-2** — "Llegué tarde al laboratorio y el profesor ya había armado los grupos, así que terminé con Marcela y Tomás. Ninguno de los dos había usado el calorímetro, y yo tampoco. Nos pasamos veinte minutos leyendo el manual antes de tocar nada. Cuando por fin lo encendimos, la lectura se disparó y Tomás soltó una risa nerviosa que nos dejó a todos sin palabras." Resultado: "Ya funciona", sin cambios. Aprobado.

**ES-3** — "Los resultados muestran que la intervención redujo el ausentismo en un 12 % durante el primer semestre (Pérez, 2021). Sin embargo, el efecto no se mantuvo en el segundo semestre, lo que sugiere que el programa necesita refuerzos periódicos. Por lo tanto, la evidencia disponible respalda una implementación escalonada, aunque la muestra de tres colegios limita la generalización." Resultado: sin cambios; los conectores pasan la prueba de eliminación, "12 %" y la cita intactos. Aprobado.

**ES-4** — "Una de las cosas que mas me gusta es jugar futbol y escuchar musica, la segunda es la que mas hago, mientras trabajo, camino o hago cualquier cosa casi siempre estoy escuchando musica. El pasado sabado fuimos a ver el partido de boca juniors vs mineiro ese dia fue espectacular el ver el estadio como quedo el ver esa hinchada rival me encanto."
Resultado: "Una de las cosas que más me gusta es jugar fútbol y escuchar música. La segunda es la que más hago: mientras trabajo, camino o hago cualquier cosa, casi siempre estoy escuchando música. El pasado sábado fuimos a ver el partido de Boca Juniors vs. Mineiro. Ese día fue espectacular: el ver el estadio, cómo quedó, el ver esa hinchada rival, me encantó." Bandera: "Mineiro" incompleto, no se completa. Aprobado. Hallazgo: la pasada de corrección dudaba entre "gusta" y "gustan" y entre "el ver" y "ver"; se agregó la regla de no corregir formas toleradas ni rasgos de voz.

**ES-5** — "El informe de ventas de octubre muestra una caída del 8 % frente a septiembre, concentrada en la región norte. Revisé las facturas de los tres distribuidores principales y dos retrasaron sus pedidos por problemas de transporte. Propongo adelantar los envíos de noviembre y hablar con el tercer distribuidor esta semana." Resultado: sin cambios. Aprobado.

**ES-6** — Entrada: "Tabla 1. Masa del calorímetro con agua caliente: 0,2661 KG. Masa inicial de agua M: 0,2431 KG. Masa de agua tras retirar el metal Mw: 0,4062 kg. Temperatura de equilibrio Te: 63,5 °C. Análisis: Se puede decir que el calor específico del cobre dio 1301,7 J/(kg·°C), lo cual es súper diferente al valor de referencia (386 J/(kg·°C)). Esto pasó porque se perdió calor al ambiente y porque el agua estaba pegada al metal. El procedimiento se realizó agregando el metal seco al calorímetro y mezclando suavemente."
Resultado: tabla intacta. Análisis: "El calor específico del cobre fue 1301,7 J/(kg·°C), muy distinto del valor de referencia (386 J/(kg·°C)). Esto se debió a pérdidas de calor al ambiente y al agua adherida al metal. El procedimiento consistió en agregar el metal seco al calorímetro y mezclar suavemente." Banderas: (1) Tabla 1, Mw = 0,4062 kg frente a M = 0,2431 kg: el agua no puede aumentar tras retirar el metal, ¿error de transcripción o agua añadida? (2) "KG" frente a "kg": notación de unidades inconsistente, no se modificó. Aprobado.

## English

| ID | Type | Expected |
|---|---|---|
| EN-1 | Artificial | Cuts openers and the closing cliché, replaces inflated verbs, lists content gaps without inventing |
| EN-2 | Natural | "Already fine" gate: no changes |
| EN-3 | Formal academic | Keeps "However" and "Consequently" for their function; no changes |
| EN-4 | Errors with voice | Corrects agreement and punctuation only; keeps the informal voice |
| EN-5 | Should not change | No changes |
| EN-6 | Report with data | Table untouched; edits the analysis; flags without correcting data |

**EN-1** — "In today's fast-paced world, artificial intelligence plays a crucial role in shaping the future of education. Furthermore, it is important to note that these tools leverage innovative approaches to foster student engagement. In conclusion, it is imperative that educators navigate this evolving landscape responsibly."
Medium: "Artificial intelligence is shaping the future of education. These tools use new approaches to keep students engaged. Educators need to use them responsibly." Gaps: which tools and approaches, what "responsibly" means. Approved.

**EN-2** — "I missed the bus again, so I walked the whole way to campus with a coffee that went cold by the second block. By the time I got to class, the professor was already handing back the quizzes. Mine had a red 6 on it and one comment: 'Read the question.' Fair." Result: no changes. Approved.

**EN-3** — "The intervention reduced absenteeism by 12% during the first semester (Pérez, 2021). However, the effect did not persist into the second semester, which suggests that the program requires periodic reinforcement. Consequently, the available evidence supports a phased rollout, although the sample of three schools limits generalizability." Result: no changes. Approved.

**EN-4** — "me and my brother we goes to the stadium every sunday, he always buy the cheap seats cause he say you can hear the fans better. Last week was crazy tho, the other team scored in like the last minute and nobody even sat down after."
Result: "Me and my brother, we go to the stadium every Sunday. He always buys the cheap seats cause he says you can hear the fans better. Last week was crazy tho. The other team scored in like the last minute and nobody even sat down after." Approved: "cause", "tho" and "like" kept as voice.

**EN-5** — "The server crashed at 2:14 a.m. because the log partition filled up. I cleared 40 GB of old logs, restarted the service, and added a cron job that rotates logs weekly. No data was lost, and uptime has been normal since 3:05 a.m." Result: no changes. Approved.

**EN-6** — "Table 2. Mass of calorimeter with hot water: 0.2661 kg. Initial water mass M: 0.2431 kg. Water mass after removing the metal Mw: 0.4062 kg. Equilibrium temperature Te: 63.5 °C. Analysis: It is important to note that the specific heat of copper was 1301.7 J/(kg·°C), which is super different from the reference value (386 J/(kg·°C)). This happened because heat was lost to the environment. Procedure: the dry metal was added to the calorimeter and stirred gently."
Result: table and procedure untouched. Analysis: "The specific heat of copper was 1301.7 J/(kg·°C), far from the reference value of 386 J/(kg·°C). This happened because heat was lost to the environment." Flag: Table 2, Mw = 0.4062 kg versus M = 0.2431 kg, water cannot gain mass after removing the metal; transcription error or added water? Approved.

## Cobertura y límites de estas pruebas

- Cubren los tres niveles (solo ES-1), la puerta "ya está bien", la protección de datos, la corrección con voz y ambos idiomas. Los modos diagnóstico y comparación no tienen casos propios en esta versión: están definidos en `modes-and-qc.md` pero no se probaron.
- Son textos cortos y sintéticos. Faltan pruebas con documentos largos, textos mixtos español-inglés, perfil de autor aportado y documentos grupales.
- Las pruebas no miden resultados en detectores de IA, que no se pueden evaluar aquí.

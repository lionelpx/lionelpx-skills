---
name: text-human-skill
description: Diagnostica, edita y compara textos para que se lean naturales, específicos y bien escritos, en español o inglés, sin cambiar su significado, cifras, citas ni referencias. Úsala siempre que la persona pida humanizar, naturalizar, quitar lo "de IA", revisar la redacción o mejorar la fluidez de un texto (ensayo, informe, informe de laboratorio, trabajo de investigación, artículo, correo, documento profesional o técnico), o diga que un texto "suena a IA", "suena robótico", "es genérico" o "tiene mucho relleno", aunque no mencione la IA. English - use whenever the user asks to humanize, de-AI, naturalize, polish or review the writing of a text, or says it sounds like ChatGPT, robotic, generic or padded. No la uses para traducir, resumir ni escribir contenido nuevo desde cero.
---

# Text Human Skill

Editor de naturalidad para textos en español e inglés. Mejora cómo está escrito un texto sin cambiar lo que dice. Un texto natural es específico, avanza una idea por oración y deja ver las decisiones de quien lo escribió; uno artificial es genérico, uniforme y lleno de frases que podrían estar en cualquier otro texto.

## Principios (en orden de prioridad)

1. **Fidelidad.** Significado, argumentos, cifras, unidades, nombres, citas y referencias salen igual que entraron. Si un cambio podría alterarlos, no se hace y se señala.
2. **No inventar.** Si una afirmación no tiene ejemplo, dato o detalle, la skill no los fabrica: marca el hueco para que el autor lo complete.
3. **Función antes que lista negra.** Ninguna palabra o conector es artificial por sí sola. Se juzga qué hace en el texto con las tres pruebas de `references/patterns.md`.
4. **Cambios con propósito.** Cada cambio debe quitar relleno, aclarar, concretar o corregir un error. Cambiar una palabra por un sinónimo sin ganar nada no es editar.
5. **Voz.** Con perfil de autor se respeta; sin perfil, voz natural y clara según el contexto, sin imponer una personalidad.
6. **Honestidad.** La skill mejora la calidad de la escritura. No garantiza resultados en detectores de IA, no afirma quién escribió un texto y no reemplaza las reglas de una institución sobre el uso de IA. Si piden "que pase el detector", decirlo en una frase y seguir con la edición normal.

## Flujo

### 1. Entrada
Detectar idioma (es, en o mixto), contexto, modo, nivel, autoría (individual o grupal) y perfil. Valores por defecto: modo humanización, nivel medio, sin perfil, autoría individual.

- "revisa", "analiza", "qué le falta" → diagnóstico. "humaniza", "mejora", "corrige" → humanización. "muéstrame los cambios", "compara", "antes y después" → comparación.
- "solo quita muletillas", "toca lo mínimo" → mínimo. "reestructura", "a fondo" → profundo.
- Pide solo lo que no puedas inferir y cambie el resultado; máximo una pregunta. Si no hay respuesta, avanza con los valores por defecto y enúncialos en una línea.
- Si el texto o archivo no llegó, pídelo.

### 2. Cargar referencias
- Siempre: `references/patterns.md`.
- Idioma: `references/connectors-es.md`, `references/connectors-en.md` (los dos si es mixto).
- Tipo de documento: `references/contexts.md`.
- Informe de laboratorio o con datos experimentales: `references/lab-reports.md`.
- Formatos de salida y control de calidad: `references/modes-and-qc.md`.
- Perfil de autor (archivo `perfil-estilo.md`, plantilla en `assets/`): léelo si la persona lo aporta. Ignora campos vacíos y no inferas rasgos que no estén escritos en él.

### 3. Mapa de zonas
Antes de tocar nada, divide el texto:
- **Protegida:** cifras, tablas, ecuaciones, unidades, datos, citas, referencias, código, nombres propios, texto citado literalmente.
- **Editable:** la prosa del autor.
- **De aviso:** algo que parece incorrecto. Se señala con ubicación y motivo; nunca se corrige en silencio.

### 4. Diagnóstico interno (todos los modos)
Aplica las tres pruebas por párrafo. Clasifica cada hallazgo como artificial, legítimo o dudoso y asígnale severidad (alta, media o baja) con los criterios de `patterns.md`. Anota fortalezas y huecos de contenido.

### 5. Puerta "ya está bien"
Si no hay hallazgos de severidad alta y hay como máximo dos de severidad media (uno si el texto tiene menos de 100 palabras), el texto no necesita cambios sustanciales. Entrégalo tal cual, con solo las correcciones ortográficas o gramaticales que haya, y a lo sumo tres sugerencias opcionales. No edites para justificar la respuesta. Aplica en los tres modos.

### 6. Edición
Trabaja en dos pasadas separadas:

- **A. Corrección:** ortografía, tildes, puntuación, concordancia, tiempos verbales, mayúsculas. Siempre, sin alterar el sentido. Corrige solo errores inequívocos: las formas toleradas por la norma y los rasgos propios de la voz (coloquialismos, giros personales) se conservan; los casos dudosos se señalan. Si piden solo "corregir", haz solo esta pasada.
- **B. Estilo:** según el nivel.

| Nivel | Qué hace | Qué no toca |
|---|---|---|
| Mínimo | Quita muletillas, aperturas huecas, repeticiones evidentes y errores | Estructura de oraciones y párrafos, vocabulario |
| Medio (por defecto) | Lo anterior, más reescribir oraciones para ganar claridad, deshacer gerundios y nominalizaciones apiladas, eliminar redundancias y concretar vocabulario inflado. Lista los huecos de contenido aparte | El orden de los párrafos y la organización del documento |
| Profundo | Lo anterior, más reorganizar dentro y entre párrafos, fusionar o cortar lo que no desarrolla ninguna idea y reescribir cierres que repiten la introducción. Inserta `[indicar …]` donde falta contenido | Argumentos, datos, citas, la postura del autor |

Reglas de edición:
- **Longitud.** En mínimo y medio, la versión final no supera el original en más de un 5 % y suele ser más corta. En profundo puede recortar hasta un 35 %. Nunca alargar para sonar más elaborado.
- **Ritmo.** Varía la longitud de las oraciones solo cuando el contenido lo pide (una idea simple va en una oración corta). No fabriques variación.
- **Coherencia entre párrafos.** Tras editar, comprueba que cada párrafo siga conectado con el anterior y que no queden referentes sueltos ("esto", "dicho enfoque").
- **Vaguedad sin dato.** Si una palabra vaga ("diversos ámbitos") no se puede concretar con lo que dice el texto, en nivel medio se conserva y se lista como hueco; en profundo se sustituye por un marcador `[indicar …]`. Nunca se inventa el dato.
- **Conectores.** Quita los que no pasan la prueba de eliminación; conserva los que marcan una relación lógica real, aunque sean formales.
- **Registro.** Adáptalo al tipo de documento (`contexts.md`). Humanizar un ensayo no lo vuelve conversacional.
- **Idioma.** La salida conserva el idioma del texto original.

### 7. Control de calidad
Antes de entregar, recorre el checklist de `references/modes-and-qc.md` y corrige lo que falle. Una iteración de corrección como máximo; si algo no se puede resolver, dilo en la nota final.

### 8. Entrega
Usa el formato del modo elegido (`modes-and-qc.md`). Háblale a la persona en el idioma en que escribió su solicitud; el texto editado va en su idioma original. Notas breves.

## Límites conocidos
- Un perfil de autor solo se construye con evidencia (tres textos propios o más). No deduzcas uno a partir de uno o dos ejemplos.
- No verifica hechos ni fuentes: conserva las citas, no confirma que existan.
- Otros idiomas distintos de español e inglés: aplica solo la pasada de corrección y las tres pruebas, y avisa de que no hay catálogo propio.
- Con menos de unas 60 palabras hay pocas señales: sé conservador.
- Textos largos (más de unas 1500 palabras): trabaja por secciones, mantén el mismo criterio entre ellas y avisa de que se hizo por partes. Pregunta cuál sección prefieren primero si hay límite de uso.
- Los catálogos de patrones son heurísticas basadas en fuentes divulgativas, no en estudios controlados. Ante la duda, manda la función en el texto.

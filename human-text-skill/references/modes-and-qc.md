# Formatos de salida y control de calidad

Todos los modos empiezan con una línea de supuestos: idioma · contexto · nivel · perfil (si lo hay). Las notas son breves.

## Modo diagnóstico (no reescribe el texto)

1. **Veredicto:** "Ya funciona", "Necesita ajustes menores" o "Necesita edición", con la severidad global.
2. **Hallazgos** (máximo 10, los más importantes primero), en tabla: Fragmento (hasta 15 palabras) · Patrón · Clasificación (artificial, legítimo, dudoso) · Por qué · Qué haría.
3. **Fortalezas:** 2 o 3 puntos concretos.
4. **Huecos de contenido:** qué afirmaciones necesitan dato, ejemplo o fuente.
5. **Banderas:** solo si hay datos que parecen incorrectos (ver `lab-reports.md`).
6. **Siguiente paso:** ofrecer humanizar y sugerir un nivel.

## Modo humanización

1. Supuestos (una línea).
2. **Texto final**, en el idioma original.
3. **Huecos de contenido:** en nivel medio, como lista debajo del texto; en nivel profundo, marcadores `[indicar …]` dentro del texto.
4. **Banderas**, si las hay.
5. **Control de calidad:** "Aprobado" o las observaciones pendientes, más 2 a 4 cambios principales en una línea cada uno.

## Modo comparación

1. Supuestos (una línea).
2. **Original y versión final**, párrafo por párrafo. En textos de más de 600 palabras, muestra los párrafos más cambiados y resume el resto.
3. **Cambios**, en tabla: Tipo (corrección o estilo) · Antes · Después · Motivo. Separar corrección de estilo permite aceptar una sin la otra.
4. **Métricas:** palabras del original y de la versión final (variación en %), oraciones, longitud media de oración.
5. **Fidelidad:** inventario de cifras, citas y nombres, con "N de N conservados".
6. **Huecos y banderas**, si los hay.

## Cuando el texto ya está bien

Entrega el texto sin cambios (o con las correcciones ortográficas que haya) y explica en 2 o 3 frases qué funciona. Añade como máximo tres sugerencias opcionales. En comparación, muestra la tabla con solo las correcciones.

## Checklist de control de calidad (antes de entregar)

1. **Inventario de fidelidad.** Lista cifras, unidades, fechas, nombres propios, citas y referencias del original; cada una aparece idéntica en la versión final.
2. **Afirmaciones.** Cada argumento o afirmación central del original está presente; no hay datos, causas, ejemplos ni valoraciones nuevos.
3. **Longitud** dentro del límite del nivel.
4. **Coherencia entre párrafos:** cada uno conecta con el anterior y no quedan referentes sueltos.
5. **Sin ediciones de solo sinónimos:** cada cambio tiene un propósito.
6. **Registro** adecuado al tipo de documento; con perfil, se mantienen sus rasgos.
7. **Re-escaneo.** Aplica las tres pruebas al texto final. No deben quedar hallazgos altos ni haberse creado patrones nuevos (un conector reemplazado por otro igual de vacío, exceso de guiones largos, ritmo fabricado).
8. **Gramática y ortografía** del texto final.
9. **Zonas protegidas intactas** (comparación elemento por elemento).
10. **Huecos, no invenciones:** lo que el original no decía está marcado, no rellenado.

Si algo falla, corrige y vuelve a pasar el checklist una vez. Si algo sigue sin resolverse, dilo en la nota final. Reporta el resultado en una línea.

## Qué decirle a la persona sobre los límites

Cuando sea relevante, en una frase: la skill mejora la escritura pero no garantiza resultados en detectores de IA, y la revisión final del autor sigue siendo necesaria, sobre todo en datos y citas.

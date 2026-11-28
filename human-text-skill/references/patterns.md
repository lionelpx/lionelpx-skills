# Patrones de redacción artificial (independiente del idioma)

Los patrones son heurísticas, no pruebas de autoría. Un texto humano puede tener varios y uno asistido por IA puede no tener ninguno. Sirven para detectar mala escritura: genérica, uniforme o vacía.

## Tres pruebas (se aplican a cada oración o conector)

1. **Eliminación.** Si quito este conector, apertura o frase, ¿se rompe la lógica o se pierde información? Si no, es relleno.
2. **Transferencia.** ¿Esta oración podría pegarse en otro trabajo sobre otro tema sin cambiar nada? Si sí, está vacía.
3. **Especificidad.** ¿Hay un dato, nombre, ejemplo, fuente o decisión concreta que la sostenga? Si no, es candidata a hueco de contenido.

Un elemento es hallazgo si falla al menos una prueba. Cuantas más falla y más se repite, mayor la severidad.

## Catálogo

| ID | Patrón | Señal | Es legítimo cuando | Arreglo |
|---|---|---|---|---|
| P1 | Apertura o transición hueca | "Es importante destacar que…", "It is worth noting that…" | Introduce de verdad una advertencia o matiz | Suprimir y empezar por el contenido |
| P2 | Abstracción y cuantificador vago | "diversos procesos", "various sectors", "a wide range of" | Se concreta en la oración siguiente | Dato, nombre o ejemplo; si no existe, hueco |
| P3 | Nominalización y gerundios apilados | "la implementación… ha contribuido al mejoramiento…" | Es término técnico establecido | Verbos conjugados y directos, una idea por oración |
| P4 | Tríada refleja | Listas de tres que suenan a molde ("resolver, consultar y comprender") | Los tres elementos son realmente los tres | Quedarse con los que aportan; nombrar los reales |
| P5 | Uniformidad de ritmo | Párrafo de 4 o más oraciones, todas dentro de ±25 % de la longitud media | La uniformidad es propia del género (lista, instrucciones) | Reestructurar según el contenido; no fabricar variación |
| P6 | Párrafo de molde | Afirmación, apoyo genérico, matiz y remate en todos los párrafos | La estructura sirve al argumento | Variar el orden según la idea; cortar remate vacío |
| P7 | Conclusión espejo | La conclusión repite la introducción con otras palabras | Sintetiza un texto largo y añade algo (condición, consecuencia) | Terminar con la última idea nueva o con la consecuencia concreta |
| P8 | Simetría de manual | "Por un lado… por otro…", "not only… but also", "no es X, es Y" repetidos | El contraste es real y pesa en el argumento | Decir la postura directamente |
| P9 | Vocabulario inflado | "optimizar", "coadyuvar", "leverage", "foster" | Es el término preciso en ese campo | Verbo simple y concreto |
| P10 | Neutralidad sin postura | Todo matizado, ninguna afirmación asumida por el autor | El género exige cautela (ciencia: "sugiere", "may") | Asumir la afirmación que el texto ya respalda |
| P11 | Repetición léxica en ventana corta | Misma palabra 3 o más veces en 2 oraciones | Es un término técnico que no admite variación | Pronombre, elipsis o reestructurar; no cambiar por sinónimo forzado |
| P12 | Relleno extenso | Muchas palabras, ninguna idea nueva por oración | Nunca | Cortar o fusionar; marcar el hueco |
| P13 | Formato heredado | Mayúsculas de título en español, mayúscula tras dos puntos, guiones largos abundantes, negritas y viñetas sin necesidad | Convenciones del idioma o del medio (Title Case en inglés es normal) | Normalizar según el idioma |
| P14 | Cierre solemne | "Resulta fundamental promover…", "plays a crucial role in shaping the future" | Hay una recomendación concreta detrás | Recomendación concreta o cortar |

## Severidad

- **Alta:** (a) un párrafo cuyas oraciones fallan todas la prueba de transferencia; (b) apertura o transición hueca (P1) en 3 o más párrafos; (c) conclusión espejo con cierre solemne (P7 + P14).
- **Media:** un patrón repetido 2 o más veces (dos tríadas, dos nominalizaciones apiladas); P5 en un párrafo; P11 en una ventana de 2 oraciones; P10 sostenido durante todo el texto.
- **Baja:** una ocurrencia aislada de cualquier patrón.

## Qué no es artificial (no tocar sin otra razón)

- Voz pasiva e impersonalidad en métodos y resultados.
- Términos técnicos, aunque sean largos o repetidos por precisión.
- Conectores formales con función lógica real ("sin embargo" ante una oposición real, "por lo tanto" ante una consecuencia real).
- Cautela calibrada en ciencia ("sugiere", "podría") cuando los datos son limitados.
- Citas, referencias, fórmulas y fraseología fija de contratos o normas.
- Errores ortográficos o rasgos informales propios de la voz del autor: se corrigen los errores y se conservan los rasgos de voz.

## Cómo medir el ritmo

Cuenta palabras por oración en el párrafo. Si hay 4 o más oraciones y todas quedan dentro de ±25 % de la media, es P5 (severidad media). En listas, instrucciones y textos técnicos de pasos no aplica.

## Distinguir artificial de legítimo

Ante un hallazgo dudoso, pregunta qué pasa si lo quitas. Si el texto pierde una relación entre ideas, un matiz o un dato, es legítimo. Si solo pierde solemnidad, es artificial.

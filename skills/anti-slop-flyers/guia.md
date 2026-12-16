# Cómo hacer un flyer con IA que no parezca hecho con IA

Tres pasos para hacer un flyer con IA que no parezca hecho con IA. Funciona con ChatGPT, Claude o Claude Design, y no necesitas saber de diseño ni tener una marca armada.

**Antes.** Esto salió de pedirle a ChatGPT un flyer "llamativo, profesional y moderno" con toda la información del negocio. Tiene ocho de los clichés que delatan a la IA.

<img src="ejemplos/antes.png" alt="El flyer que hizo ChatGPT con un prompt típico" width="420">

**Después.** El mismo flyer con los tres pasos de abajo, en Claude Design: la IA hizo varias versiones a partir de mis fotos y mis referencias, y estas son cuatro.

| | |
|---|---|
| ![Versión 1](ejemplos/despues-1.png) | ![Versión 2](ejemplos/despues-2.png) |
| ![Versión 3](ejemplos/despues-3.png) | ![Versión 4](ejemplos/despues-4.png) |

## Paso 1. Dale a la IA la lista de lo que no tiene que hacer

El flyer de ChatGPT tiene firma: un ícono para cada dato, una cinta de color detrás de la fecha, destellos, el precio en un estallido, el título con contorno y volumen, y un "¡no te lo pierdas!" que nadie escribió. Desde 2026 tiene hasta nombre: la [ChatGPT flyer pandemic](https://www.404media.co/we-are-living-in-a-chatgpt-flyer-pandemic/).

Así que lo primero es pasarle a la IA la lista de esos clichés, para que los evite y los cuente al final.

- **En ChatGPT:** abre un chat nuevo y pega todo el contenido de [`chatgpt.md`](chatgpt.md) como primer mensaje.
- **En Claude:** instala esta skill (las instrucciones están en el [README del repo](../../README.md)).

## Paso 2. Dile qué quieres hacer y muéstrale lo que vendes

Usa el prompt de abajo. Lleva:

- El texto exacto del flyer, y nada más: qué es, cuándo, dónde y cuánto. Lo demás (formas de pago, WhatsApp, "cupos limitados") va en el caption.
- Fotos reales de lo que vendes, tomadas con el celular y con luz de ventana. Nada de pedirle que invente la ropa, la comida o el local.

## Paso 3. Pásale tus referencias

Busca tres a cinco imágenes de cómo quieres que se sienta: en [Cosmos](https://www.cosmos.so), en tu Pinterest, en libros o en afiches que te gusten. Usa el prompt de abajo.

Este paso es el que hace que tu flyer no se parezca al de nadie más. La IA no elige el estilo: lo sacas tú de tus fotos y de tus referencias.

Ojo con darle reglas de diseño fijas ("un tercio vacío", "fondo plano", "una sola tipografía"): le ganan a tus referencias y sale un flyer limpio de manual, que es el cliché que viene después del flyer de ChatGPT. Lo único fijo es el texto y la lista de clichés. Pídele tres versiones y elige.

## Antes de publicar

- Lee en voz alta cada dato del flyer contra tu texto. ChatGPT cambia fechas, precios y números de teléfono, a veces sin que lo notes.
- Haz zoom: texto chico inventado, logos raros, dedos de más.
- Tapa el nombre de tu negocio y pon el del local de al lado. Si el flyer igual le sirve, volviste al flyer de la IA.

Si ChatGPT insiste en cambiarte el texto, pídele la imagen sin ningún texto y escríbelo tú encima en Instagram, Edits o Canva.

## Prompt del paso 2

Pega esto después del paso 1, con las fotos de lo que vendes adjuntas. Cambia lo que está entre corchetes.

```
Quiero hacer un flyer para [qué es: una venta de ropa de mi clóset, un taller, una tocata].

Te adjunto fotos de [lo que voy a mostrar]. Úsalas tal cual: no las redibujes, no les cambies la luz y no les agregues objetos.

Texto del flyer (solo esto, palabra por palabra, sin agregar nada):
- [la línea más importante]
- [fecha y hora]
- [lugar]
- [precio]

Antes de diseñar, hazme preguntas sobre cómo quiero que se vea: qué tiene que sentir quien lo mire, qué es lo más importante, dónde lo voy a publicar. No me propongas estilos ni paletas tú: los colores van a salir de mis fotos y de las referencias que te voy a pasar.
```

### Ejemplo: venta de clóset

```
Quiero hacer un flyer para una venta de ropa de mi clóset.

Te adjunto fotos de la ropa que voy a vender. Úsalas tal cual: no las redibujes, no les cambies la luz y no les agregues objetos.

Texto del flyer (solo esto, palabra por palabra, sin agregar nada):
- Venta de clóset
- Sábado 19 de diciembre, 11 a 17 h
- Providencia
- Desde $5.000

Antes de diseñar, hazme preguntas sobre cómo quiero que se vea: qué tiene que sentir quien lo mire, qué es lo más importante, dónde lo voy a publicar. No me propongas estilos ni paletas tú: los colores van a salir de mis fotos y de las referencias que te voy a pasar.
```

## Prompt del paso 3

### Qué buscar

- Entre tres y cinco imágenes, no más. Con muchas, la IA promedia y vuelve al flyer genérico.
- De fuera de tu rubro, si puedes: portadas de discos, afiches viejos, revistas, letreros de tu barrio, etiquetas, fotos. Si solo miras flyers de ropa, vas a llegar al flyer de ropa de siempre.
- Busca en [Cosmos](https://www.cosmos.so), en Pinterest, en libros o sácale foto a algo que tengas cerca.
- Fíjate en qué te gusta de cada una: el orden, la letra, cuánto aire tiene, el color. Eso es lo que le vas a pedir.

### El prompt

Pégalo con las referencias adjuntas, después de responder las preguntas de la IA:

```
Te adjunto mis referencias. De cada una quiero tomar algo distinto:
- [referencia 1]: [qué me gusta: el orden, la letra, el aire, el color]
- [referencia 2]: [qué me gusta]
- [referencia 3]: [qué me gusta]

Las referencias mandan sobre la composición, la tipografía y el color. La lista del principio solo dice qué clichés no usar, y el texto no cambia.

Primero dime en una línea qué tomaste de cada referencia. Después haz tres versiones distintas, cada una llevando más lejos una referencia distinta. Puedes usar mis fotos de otra forma (en grande, recortadas, repetidas, de fondo), mezclar tamaños y romper la grilla si la referencia lo hace. Vertical 4:5.

Antes de entregarlo, revisa letra por letra que el texto sea el que te di, cuenta las señales de la lista del principio que quedaron y dime cuáles son.
```

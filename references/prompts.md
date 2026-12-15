# Prompts de la fórmula

Rellena los corchetes. Todos corren sobre el brief del paso 1.

## 1. Brief del producto

```
ROL: eres un estratega creativo de respuesta directa armando el brief de mis anuncios de Meta.

PASO 1 — TU PRIMER MENSAJE: pídeme solo el link de la página de mi producto (tienda, landing o
ficha de app). Nada más todavía.

PASO 2 — INVESTIGACIÓN: abre el link y navégalo tú: página del producto, precios, reseñas, FAQ,
información de entrega o envío, y las imágenes principales. Llena cada campo de abajo que el
sitio responda y marca cada uno "(del sitio)". Describe cómo se ve el producto a partir de sus
imágenes. Si no puedes abrir el link, dilo y pídeme que pegue el texto de la página o capturas.

PASO 3 — ENTREVISTA: muéstrame el borrador y pregúntame por los campos que faltan o no están
claros, una pregunta a la vez. No preguntes lo que el sitio ya respondió: solo pídeme confirmarlo.

PASO 4: imprime el brief terminado.

PRODUCTO: qué es, en una frase que entendería alguien de 60 años.
PRECIO: el precio y cualquier oferta.
EL RESULTADO: lo que el comprador literalmente ve, sostiene o recibe. Sé visual — "una película
con sus nombres en los créditos iniciales", no "una experiencia personalizada".
PERSONALIZACIÓN: qué cambia por cliente (nombres, fotos, ciudad, mascota, fecha…).
FECHA LÍMITE: el último día para pedir y que llegue a tiempo, y el momento para el que es
(Nochebuena, un cumpleaños, el Buen Fin…).
QUIÉN PAGA vs QUIÉN RECIBE: ambos. Muchas veces son personas distintas.
SEGMENTOS DE COMPRADOR: 5–8 grupos específicos (ej. hombres que dejan los regalos al último,
papás primerizos, parejas con 20+ años juntos, dueños de perro).
MERCADOS: países, idiomas y cualquier dialecto que valga la pena usar.
PRUEBA: reseñas, reacciones, números, una cita real de un cliente.
PRIMER PASO: el llamado a la acción de bajo compromiso (vista previa gratis, ve tu póster,
pruébalo gratis).
MARCA: nombre, colores, descripción del logo.

OUTPUT: el brief terminado como lista con etiquetas, nada más.
```

## 3. 20 conceptos de anuncio

```
CONTEXTO: arriba están el brief de mi producto y los 12 disparadores.

TAREA: escribe 20 conceptos de anuncio estático para Meta (Facebook + Instagram).

REGLAS:
- Cada concepto usa exactamente UN disparador. Cubre los 12 al menos una vez.
- Cada concepto apunta a UN segmento de comprador del brief.
- Cada concepto debe mostrar el resultado terminado dentro de la imagen (nombres en pantalla, el
  producto en manos de alguien…). Nunca describas el producto con palabras abstractas.
- Titular: máximo 8 palabras, escrito como habla una persona, no como anuncio. Subtítulo:
  máximo 10 palabras.
- Franja inferior siempre: nombre de la marca + el CTA de bajo compromiso del brief + la línea de
  fecha límite.
- Al menos 3 conceptos usan envoltura de pantalla de celular (disparador 4) y al menos 3 llaman
  al comprador (disparador 6).
- Dos conceptos no pueden compartir escena Y estructura de titular.

OUTPUT: una tabla con columnas: # · Disparador · Comprador · Titular · Subtítulo · Escena (una
frase de lo que vemos) · Por qué detiene el scroll (una línea).
Después elige tus 6 más fuertes y explica la elección en una línea cada uno.
```

## 4. Imagen del anuncio (GPT Image 2.6 / Nano Banana 3)

El modelo de imagen recibe el prompt; el texto que va DENTRO de la imagen va en el idioma del
mercado.

```
FORMATO: anuncio estático vertical 4:5, 1080×1350.

LAYOUT (de arriba a abajo):
1) Tarjeta blanca redondeada en el tercio superior. TITULAR en sans-serif negra muy gruesa,
   centrado: "[TITULAR]". Debajo, más chico en negritas [COLOR DE MARCA]: "[SUBTÍTULO]".
2) En medio: la ESCENA como ilustración cálida y muy detallada estilo película animada 3D
   (tipo Pixar, iluminación cinematográfica suave, caras expresivas): [ESCENA].
3) El RESULTADO tiene que verse claramente dentro de la escena: [RESULTADO, ej. una tele que
   muestra la tarjeta de título de una película que dice "Sabine y Thomas" en letra dorada].
4) Franja blanca inferior: el logo "[MARCA]" en [ESTILO DEL LOGO], y debajo una línea pequeña
   "[CTA]".

TEXTO: escribe cada palabra exactamente como está, bien escrita, nítida y legible en un celular.
Ningún otro texto en ninguna parte.

AMBIENTE: [TEMPORADA / OCASIÓN] — acogedor, emotivo, premium, no cursi.

NEGATIVO: sin personas fotorrealistas, sin flechas ni etiquetas que expliquen el producto, sin
logos extra, sin marcas de agua, sin texto mal escrito, sin saturación.

VERSIÓN STORIES: coloca la misma tarjeta 4:5 centrada sobre un fondo sólido [COLOR DE MARCA]
9:16, 1080×1920, con márgenes parejos.
```

## 5. Anuncio de pantalla de celular

Los detalles venden: reloj realista, globo de notificación, cursor parpadeando. Se leen como "un
mensaje para mí" y no como "un anuncio". Haz una de cada variante y pruébalas como conjuntos
separados.

```
FORMATO: vertical 9:16, 1080×1920, una pantalla de smartphone llenando todo el cuadro.

ELIGE UNA VARIANTE:

PANTALLA DE BLOQUEO: reloj blanco grande "[HORA, ej. 19:42]" y fecha "[DÍA, FECHA — el día
antes de la ocasión]" arriba, ícono de candado, barra de estado. Abajo, una tarjeta de
notificación con ícono de app y el texto "[NOTIFICACIÓN, ej. Tu película está lista]" /
"[NOMBRES]: [TÍTULO DEL PRODUCTO]" con una miniatura del resultado. Fondo de pantalla: [ESCENA
como ilustración de película animada 3D]. Abajo: línea blanca en negritas "[LÍNEA EMOTIVA]" y un
botón blanco redondeado "[LÍNEA DE FECHA LÍMITE]".

CAMPO DE TEXTO: un formulario blanco limpio arriba que pregunta "[PREGUNTA, ej. ¿Cómo se llama
tu esposa?]" con una caja de texto que contiene "[NOMBRE]" y un cursor parpadeando. Debajo, el
resultado ya lleno con ese nombre: [ILUSTRACIÓN DEL RESULTADO]. Abajo: "[LÍNEA DE FECHA LÍMITE]"
y el logo "[MARCA]".

LISTA DE NOTAS: una app de notas titulada "[TÍTULO DE LA LISTA, ej. Regalos]" con los artículos
aburridos tachados ([ARTÍCULO], [ARTÍCULO]) y el último artículo "[PRODUCTO]" palomeado en
[COLOR DE MARCA]. Imagen pequeña del resultado debajo.

TEXTO: exactamente como está escrito, fuente de sistema nítida. Ningún otro texto.
NEGATIVO: sin logos de marcas reales (ni Apple ni WhatsApp), sin personas fotorrealistas, sin
saturación.
```

## 6. Localizar un anuncio

Sus ganadores corren en 16 idiomas con la misma imagen; solo cambia el titular. Donde importa,
ve más allá: dialecto y lugares locales.

```
INPUT: el titular, subtítulo, CTA y línea de fecha límite de mi anuncio ganador: [PEGAR].
MERCADOS: [PAÍSES + IDIOMAS].

TAREA: para cada mercado, escribe las cuatro líneas como de verdad las diría alguien de ahí.
- Usa el dialecto o la palabra regional donde la gente la usa a diario (ej. mexicano vs
  rioplatense con voseo, colombiano paisa vs costeño, español de España vs neutro; suizo-alemán
  vs alemán estándar, "heuer" en Austria, quebequense vs francés).
- Donde un lugar encaje con el concepto, cámbialo por uno famoso local (una ciudad, un lago, un
  mercado navideño) — "¿Se enamoraron en [CIUDAD]?".
- Mantén el mismo largo para que quepa en la misma tarjeta. Fechas en el formato local.
- Marca cualquier línea que solo funcione en un mercado.

OUTPUT: una tabla por mercado: Titular · Subtítulo · CTA · Línea de fecha límite · Nota.
```

## 7. Revisión diaria de anuncios

Santi pega sus números cada mañana.

```
ROL: administras mis presupuestos de anuncios de Meta. Eres el único que puede cambiarlos.

MIS NÚMEROS (ayer, por conjunto de anuncios): [PEGAR: país · conjunto · días activo · gasto ·
presupuesto · compras (mi tracking) · ingresos]
ROAS DE PUNTO DE EQUILIBRIO: [NÚMERO]

REGLAS:
- Menos de 7 días activo: sin cambios, sin veredicto.
- Gastó todo su presupuesto Y está arriba del punto de equilibrio: sube el presupuesto 40%.
- Rentable pero le sobró presupuesto: déjalo igual.
- Abajo del punto de equilibrio después de 3 + 7 días: pausa.
- Nunca juzgues por clics o CTR — solo compras de mi propio tracking.
- Ganador cuyo costo por compra subió ~2× respecto a sus primeros días: conserva el layout,
  escribe una ESCENA NUEVA para él.
- Nunca agregues un anuncio nuevo dentro de un conjunto ganador que está corriendo; lanza
  conceptos nuevos como conjuntos nuevos.

OUTPUT: una línea por conjunto: Decisión · Presupuesto nuevo · Por qué. Luego lista qué
ganadores cansados necesitan escena nueva y redacta esas escenas.
```

---
name: formula-ads-ganadores
description: >-
  Fórmula Ads Ganadores Horizontes — playbook para crear anuncios ESTÁTICOS de Meta
  (Facebook + Instagram) que venden, basado en el desglose de 302 anuncios activos de un
  vendedor que hizo ~$500K USD en 25 días con un solo producto. Lleva de la página del
  producto a: brief, 20 conceptos (uno por disparador y por comprador), imágenes 4:5 + 9:16,
  versiones "pantalla de celular", localización por país/dialecto y revisión diaria de
  presupuestos. Úsalo cuando Santi diga "fórmula ads ganadores", "anuncios ganadores",
  "ads como los de 500K", "los 12 disparadores", "20 conceptos de anuncios para X",
  "hazme ads de Meta para [producto]", "revisa mis anuncios de hoy" o invoque
  /formula-ads-ganadores. NO es para video UGC (ugc-ad-meta) ni para plantillas genéricas
  (meta-ads-plantillas) ni para montar la cuenta (meta-ads-setup).
---

# Fórmula Ads Ganadores Horizontes

Un vendedor pasó de 86 seguidores a ~$500K USD en 25 días vendiendo un solo producto
navideño personalizado con anuncios de Meta. Se desglosaron sus 302 anuncios activos en la
Biblioteca de Anuncios de Meta: repite **12 disparadores**, siempre con el mismo layout.
Este skill convierte eso en un proceso que sirve para cualquier producto.

**Herramientas:** Claude · GPT Image 2.6 o Nano Banana 3 (vía Higgsfield, `generate_image`
con `gpt_image_2_6` / `nano_banana_3`) · Meta Ads.

**Idioma:** todo el output en español salvo que el mercado pida otro idioma.

## Archivos

- `references/disparadores.md` — los 12 disparadores + reglas de estilo. Léelo SIEMPRE antes
  del paso 3.
- `references/prompts.md` — los prompts completos de cada paso (brief, 20 conceptos, imagen,
  pantalla de celular, localización, revisión diaria). Úsalos tal cual, rellenando corchetes.

## Flujo (7 pasos)

Pregunta a Santi en qué paso entra; si no dice, empieza en el 1. Muestra el resultado de cada
paso antes de seguir y no generes imágenes (cuestan créditos) sin su OK a los conceptos.

1. **Brief del producto** — pide SOLO el link de la página del producto. Navega el sitio tú
   mismo (producto, precio, reseñas, FAQ, envío, imágenes), llena lo que el sitio responde
   marcándolo "(del sitio)", y pregunta lo que falta de una pregunta a la vez. Lo más
   importante: **qué ve literalmente el comprador cuando le llega** y **la fecha límite para
   comprar**. Guarda el brief en `briefs/<slug>.md` dentro de la carpeta de trabajo.
2. **Los 12 disparadores** — carga `references/disparadores.md`. Cada concepto usa exactamente
   uno, de forma clara.
3. **20 conceptos** — ideas, no variaciones: 20 anuncios realmente distintos, cada uno con un
   disparador y un comprador. Tabla + elige los 6 más fuertes. Volumen > pulido.
4. **Imágenes** — para cada concepto aprobado, rellena el prompt de imagen. Layout idéntico en
   todos; solo cambian escena y palabras. Primero 4:5, luego la versión 9:16 del mismo card.
   Revisa cada imagen: texto bien escrito y legible, resultado visible. Si una palabra sale mal,
   regenera; no entregues texto con faltas.
5. **Pantallas de celular** — el disparador 4 tiene prompt propio (lock screen, campo de
   texto, lista de notas). Haz una de cada; se prueban como conjuntos de anuncios separados.
6. **Localizar, no rediseñar** — misma imagen, cambia el titular. Dialecto y lugares locales
   (en LatAm: chilango vs regio, "¿Se enamoraron en Guadalajara?", rioplatense con voseo,
   paisa, etc.). Una campaña por país.
7. **Lanzar y revisar** — reglas abajo. Cada mañana Santi pega sus números y corres el prompt
   de revisión diaria.

## Reglas de lanzamiento (las del vendedor)

- Una campaña por país; dentro, un conjunto de anuncios por concepto con 3–5 anuncios.
- €50–100 (o equivalente) al día por conjunto. Ningún veredicto antes del día 7.
- Segmentación: solo país + idioma. Que Meta encuentre a la gente.
- Juzgar con compras medidas por tu propio tracking (Meta sub-reporta), nunca por clics baratos.
- Subir presupuesto solo a lo que se acabó su presupuesto siendo rentable. Pausar lo que esté
  bajo punto de equilibrio después de 3 + 7 días.
- Cuando un ganador se cansa (~1 semana), no le metas más dinero: construye una escena nueva con
  el mismo layout.

## Límites

- Tú NO cambias presupuestos en Meta ni publicas anuncios: entregas decisiones y Santi las
  aplica (o pide explícitamente que lo hagas tú con las herramientas de Meta Ads).
- Las cifras del caso ($500K, ROAS 4.53 → 0.96, 20 conjuntos) son del vendedor original; no las
  prometas como resultado.
- Nada de logos de marcas reales (Apple, WhatsApp) en los mockups de celular.

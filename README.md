# Fórmula Ads Ganadores · Horizontes IA

Skill para Claude Code que convierte la página de tu producto en anuncios estáticos de Meta
(Facebook + Instagram) siguiendo los 12 disparadores que se repiten en 302 anuncios de un
vendedor que hizo ~$500K USD en 25 días con un solo producto.

**Qué hace:** brief del producto → 20 conceptos (un disparador y un comprador cada uno) →
imágenes 4:5 + 9:16 → versiones de pantalla de celular → localización por país y dialecto →
revisión diaria de presupuestos.

## Instalación

```bash
git clone https://github.com/santmun/formula-ads-ganadores ~/.claude/skills/formula-ads-ganadores
```

Reinicia Claude Code y escribe `/formula-ads-ganadores`, o pide "hazme anuncios de Meta para
[tu producto]".

## Archivos

- `SKILL.md` — el flujo de 7 pasos y las reglas de lanzamiento.
- `references/disparadores.md` — los 12 disparadores y las reglas de estilo.
- `references/prompts.md` — los prompts listos para rellenar.

Para generar imágenes usa GPT Image 2.6 o Nano Banana 3 (por ejemplo vía Higgsfield). Los
prompts también funcionan pegados directo en Claude o ChatGPT.

## Créditos

Adaptación al español de "The $500K Playbook", el desglose de los anuncios de Joshua (#1 en el
hackathon de Higgsfield). Las cifras son de ese caso y no son una promesa de resultados.

Hecho por [Horizontes IA](https://horizontesia.com).

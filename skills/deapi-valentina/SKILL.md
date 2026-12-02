---
name: deapi-valentina
description: Conector free/barato de deAPI para generación e image-to-image de Valentina con máxima consistencia. Usa $5 créditos gratis (sin tarjeta). Actívalo para txt2img o img2img de Valentina cuando se necesite API real. Integra Core Lock + Outfit Library completa. Triggers — deapi, deapi valentina, usa deapi, fallback api, genera con deapi.
---

# deAPI Valentina Connector

Skill pragmático para generar y editar imágenes de Valentina usando la API real de deAPI ($5 créditos gratis al registrarse, sin tarjeta).

## Core Lock (siempre)
Valentina, Argentine woman 23, 172cm, long dark wavy hair (loose or high ponytail with black scrunchie), intense blue eyes, dense freckles, winged eyeliner, full lips, pronounced hourglass body, high round glutes, long legs, olive skin with natural glow.

## Outfit Library (llamar por nombre)
1. Black Crochet → black sheer crochet lace long-sleeve high-neck bodysuit
2. Dark Street → black lace-up crop top + denim lace-up shorts + combat boots + red lipstick
3. Denim Oversize → crochet bodysuit + oversized distressed denim jacket + wide jeans
4. Western → lace-up crop + side-lace shorts + cowboy boots
5. Satin Zip → shiny black satin long-sleeve bodysuit with gold zippers
6. Halter Lace → black h alter crop + lace-panel shorts + layered necklaces
7. Ivory Crochet → cream ivory crochet short-sleeve bodysuit
8. Matte Red → matte red ribbed one-piece thin straps
9. Sequin → black sequin long-sleeve bodysuit
10. Corset Lace → black off-shoulder lace corset bodysuit
11. Red Lingerie → red lace bra + panties + garter belt

## Prompt Template
```
Valentina, Argentine woman 23, 172cm, long dark wavy hair [ponytail with black scrunchie / loose], intense blue eyes, dense freckles, winged eyeliner, [OUTFIT], pronounced hourglass body, [pose], photorealistic, soft studio lighting, highly detailed skin and fabric, masterpiece
```

## API rápida (v2)
- Base: `https://api.deapi.ai`
- Auth: `Authorization: Bearer <API_KEY>`
- Text-to-Image: `POST /api/v2/images/generations`
- Image-to-Image / Edit: `POST /api/v2/images/edits`
- Status: `GET /api/v2/jobs/{request_id}`
- Modelos recomendados: `Flux_2_Klein_4B_BF16` o `Flux1schnell` (baratos y buenos)

## Flujo
1. Usuario se registra en deapi.ai → obtiene $5 créditos + API key.
2. Guardar la key de forma segura (no hardcodear en el skill).
3. Construir prompt con Core Lock + Outfit + pose.
4. Llamar endpoint → poll job → descargar result_url.

## Reglas
- Priorizar consistencia facial y corporal.
- Default outfit: Black Crochet o Red Lingerie.
- Registrar resultados importantes en memoria del proyecto.
- No gastar créditos sin confirmación del usuario en lotes grandes.

## Limitaciones
- Requiere API key del usuario (una sola vez).
- Créditos free: $5 (válidos 30 días) + límite diario en cuenta free.

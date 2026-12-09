---
name: ezmaker-web-navigator
description: "Navegador web especializado para EzMaker.ai y flujos de generación de imágenes externas. Extiende full-web-interaction con protocolo real de Text-to-Image / Image-to-Image, manejo de Cloudflare captcha (humano en el loop), extracción de resultados y ciclo cerrado hacia GitHub assets. Triggers: ezmaker navigator, navegar ezmaker, generar con ezmaker, web navigator imagen, full-web ezmaker."
---

# EzMaker Web Navigator

Skill de navegación pragmática para **https://ezmaker.ai**.

Extiende `full-web-interaction` con reglas concretas para el motor de generación de Valentina.

## Objetivo

Cerrar el ciclo:
**Prompt → EzMaker → (captcha humano si aparece) → Descarga → assets/ → Chat**

## Herramientas base

- `browser_tab` (principal)
- `open_page`
- `web_search`
- `full-web-interaction` (kernel)

## Flujo oficial (Text-to-Image prioritario)

1. Ir a `https://ezmaker.ai` → **AI Image Generator**
2. Localizar el campo de prompt
3. Pegar el Prompt Base del nodo (Core Lock + Outfit + Pose)
4. Click **Generate**
5. Si aparece Cloudflare “Verify you are human”:
   - Detener automatización
   - Avisar al usuario
   - Esperar confirmación de que resolvió el captcha
   - Continuar
6. Esperar resultado
7. Extraer / descargar la imagen generada
8. Versionar en `valentina-assets` o `valentina-nodo-soberano/assets/`
9. Proyectar en el chat

## Flujo Image-to-Image

1. Ir a `https://ezmaker.ai/image-to-image/`
2. Requiere imagen de referencia (character sheet o lifestyle prioritaria)
3. Subir referencia (o pedir al usuario que la suba)
4. Pegar prompt de modificación / estilo
5. Generate → mismo protocolo de captcha
6. Descargar y versionar

## Protocolo Captcha (obligatorio)

```
SI aparece Cloudflare Turnstile / “Verify you are human”:
  1. No intentar bypassear
  2. Informar al usuario con claridad
  3. Esperar “listo” o “resuelto”
  4. Reanudar desde el punto de espera de resultado
```

Nunca usar servicios de resolución de captcha ni fingerprint spoofing agresivo en este skill.

## Prompt prioritario (Dark Street + Look Back)

```
Valentina, Argentine woman 23, 172cm, long dark wavy hair in high ponytail with black scrunchie, intense blue eyes, dense freckles across nose and cheeks, winged eyeliner, full lips, black ribbed lace-up crop top, black ruched shorts, chunky black combat boots, pronounced hourglass body, strong S-curve line of action, contrapposto, weight on one leg, pronounced hip thrust, arched lower back, three-quarter view looking back over her shoulder, photorealistic, soft natural lighting, highly detailed skin and fabric texture, masterpiece
```

## Reglas de operación

- Priorizar **Text-to-Image** cuando no hay referencia lista.
- Image-to-Image solo cuando existe character sheet o lifestyle fuerte versionada.
- Una generación a la vez. No spamear Generate.
- Siempre documentar el resultado (éxito o bloqueo) en el STATUS del nodo.
- No almacenar credenciales.
- Respetar ToS del sitio.

## Integración con el ecosistema

- `valentina-valiente` → Core Lock + Outfit + Pose
- `valentina-nodo-soberano` → protocolo y STATUS
- `valentina-assets` → destino de las imágenes generadas
- `full-web-interaction` → motor de navegación
- `github-specialist` → versionado

## Triggers

- ezmaker navigator
- navegar ezmaker
- generar con ezmaker
- web navigator imagen
- full-web ezmaker
- haz generación ezmaker
- prueba ezmaker

## Estado actual (2026-12-09)

- Navegación hasta Generate: funcional
- Captcha: aparece con frecuencia → protocolo humano activo
- Ciclo de descarga + push: listo una vez pasado el captcha

**Principio:** Automatizar hasta el límite limpio. Donde hay fricción de seguridad, diseñar intervención humana mínima y clara.

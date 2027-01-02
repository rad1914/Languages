---
id: "eb5000fe-e83f-4e92-a7f0-40a5a606a478"
title: "YouTube Studio Upload Scheduling Investigation (kiosk Chrome)"
description: "Investigación y handoff de implementación del flujo de subida a YouTube Studio vía kiosk Chrome: mapeo del DOM de los pasos de subida, gap de visibilidad Pública y programar/hora (Schedule/time no localizados), y estado del script parcial youtube-upload-schedule.js."
status: "active"
created_at: "2027-01-02T04:13:57.190Z"
updated_at: "2027-01-02T04:13:57.190Z"
content_hash: "4be9e53aee64be5beb1c3c600962a5d1371ca6cc4dec45939e6b5598b2401e37"
source_paths:
  - "scripts/tiktok-flow/youtube-upload-schedule.js"
  - "gemini-video"
session_ids:
  - "mnemon-review-v1-13e99688-774b-4ef7-96c6-bc3e399fdf36"
memory_body_ids:
  []
---

# YouTube Studio Upload Scheduling Investigation (kiosk Chrome)

## Objetivo
Subir los 3 videos generados por Gemini a YouTube Studio con visibilidad **Public** y horario programado (09:30, 15:33, 19:30, GMT-6 Ciudad de México), análogo al flujo ya completo de TikTok.

## Entorno
- Headless Chromium kiosk en `DISPLAY=:0`, CDP puerto `9222`, perfil `/root/.config/chrome-profile-persistent`, pestaña `gemini.google.com` abierta.
- Node v26.15.1 + Puppeteer 26.3.0.
- Videos fuente: `/root/Documents/gemini-video/` (`fotosintesis_ninos_90s_60fps.mp4`, `tardigrados_resistentes_90s_60fps.mp4`, `aurora_boreal_90s_60fps.mp4`).
- Toolkit: `/root/Documents/scripts/tiktok-flow/`.

## Qué funcionó (verificado en checkpoint)
1. Interstitial de navegador no soportado descartado.
2. Menú Crear abierto → `TP-YT-PAPER-ITEM` "Subir videos" (`id=text-item-0`) clickeado.
3. Archivo subido: `/root/Documents/gemini-video/fotosintesis_ninos_90s_60fps.mp4` (input `id=file-loader`, `type=file`).
4. Paso "Visibilidad" alcanzado (`BUTTON` "Visibilidad", `id=step-badge-3`).
5. Visibilidad "Public" reportada como seteada en prueba previa (no confirmada en inspección DOM posterior).
6. `BUTTON` "Guardar" (`id=done-button`, `type=filled`) clickeado; "YouTube upload process completed for 09:30" reportado.

## Qué falló / gap pendiente
- **Título:** `WARNING: Could not set title` — campo `id=textbox` (`aria="Agrega un título..."`) presente pero no poblado de forma confirmada.
- **Descripción:** `WARNING: Could not set description` — campo `id=textbox` (`aria="Cuéntales a los usuarios..."`) presente pero no poblado de forma confirmada.
- **Schedule:** `WARNING: Could not select Schedule option` — no se encontró selector de "Programar" en el paso Visibilidad.
- **Hora 09:30:** `WARNING: Could not set schedule time` — no se encontró input de hora.
- Tras clic "Mostrar más" (aria="Ocultar configuración avanzada", `id=toggle-button`) se revelaron 171 elementos del DOM, pero **no aparecieron opciones claras de Público/No listado/Privado ni de Programar como `input`/`button` estándar** accesibles vía `querySelector`.
- Error de sintaxis en un intento de inspección (`page.;` incompleto) — script de inspección corrupto, no bloqueante.

## Mapeo del DOM de YouTube Studio (relevante)
- `step-badge-0` = Detalles
- `step-badge-1` = Elementos de video
- `step-badge-2` = Verificación inicial
- `step-badge-3` = Visibilidad
- `done-button` = Guardar (filled)
- `text-item-0` = Subir videos (menú Crear)
- `file-loader` = input de archivo (`type=file`)
- Dos campos `id=textbox` role=textbox: título y descripción
- `ytcp-uploads-dialog-close-button`, `error-retry-button`, `back-button` (`id=back-button`), `next-button` (`id=next-button`, Siguiente)
- Radio buttons: contenido para niños, restricción de edad, promoción pagada, uso de IA, remixes
- Dropdowns: playlists, idioma del video, certificación de subtítulos, fecha de grabación, ubicación, licencia, categoría, comentarios, moderación, quién puede comentar

## Scripts del toolkit (estado)
- `/root/Documents/scripts/tiktok-flow/youtube-upload-schedule.js` — **parcial**: funcional hasta el paso de Visibilidad y clic de Guardar; **necesita trabajo para el selector de Schedule/hora** de YouTube Studio.
- `/root/Documents/scripts/tiktok-flow/tiktok-upload-schedule.js` — funcional (TikTok, visibilidad Friends, horarios programados).
- `/root/Documents/scripts/tiktok-flow/tiktok-verify.js` — funcional (verifica posts de TikTok).
- `/root/Documents/scripts/tiktok-flow/gemini-capsule.js` — funcional (genera videos vía Gemini + CDP).

## Estado TikTok (referencia, ya completo)
Los 3 videos están subidos y programados en TikTok Studio con visibilidad **Friends** y horarios 09:30 / 15:33 / 19:30. Documentado en `72218ca9-acdf-46ce-bfff-c7d27bf808d3` (TikTok Studio Scheduled Posting Flow) y `799c14d9-7b83-4458-bb44-674cc52c0150` (TikTok Studio Private Upload Flow).

## Próximos pasos recomendados
1. Seguir investigando el DOM de YouTube Studio para localizar los selectores de Schedule/hora (posiblemente dentro de un diálogo o sección avanzada no capturada en los 171 elementos listados).
2. Si no se localizan, dejar YouTube como pendiente y considerar el pipeline de TikTok como completo.

## Fuente
Checkpoint completado del revisor Mnemon (eventos 807–849), memoria comprometida en revisión `059e89db...`.

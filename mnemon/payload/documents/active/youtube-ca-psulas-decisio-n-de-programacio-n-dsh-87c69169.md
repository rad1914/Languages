---
id: "87c69169-ac8e-47d2-a7f6-7623717dc37f"
title: "YouTube cápsulas: decisión de programación DSH y estado post-reinicio"
description: "YouTube cápsulas: decisión de programación DSH (schedule_create 9:00/13:00/20:00, visibilidad Público programado) y estado de sesión post-reinicio del kiosk (YouTube→signin, Gemini deslogueado). Complementa el documento de recuperación de reinicio."
status: "active"
created_at: "2026-12-31T21:25:44.918Z"
updated_at: "2026-12-31T21:25:44.918Z"
content_hash: "3040597c6e535184c90e0c3f74ce5a0e7e5fe1da5a6a04c3e2a1c8ee7d0e2e88"
source_paths:
  - "scripts/tiktok-flow/README.md"
session_ids:
  - "mnemon-review-v1-5a7673c8-2d92-4855-9591-8802776de46d"
memory_body_ids:
  []
---

Complementa (no sustituye) el documento "Kiosk Chrome/Xorg Reboot Recovery & Toolkit Consolidation" (id `13ae14ed-3732-4930-9f4e-b42b0e2149d9`), que documenta el toolkit `/root/Documents/scripts/tiktok-flow/` y el wipe de `/tmp` en reinicios.

## Estado del kiosk tras el último reinicio (verificado 2026-12-31 ~21:2x UTC)
- Xorg `:0` y Chromium kiosk relanzados con `--user-data-dir=/tmp/chrome-profile-persistent --kiosk --remote-debugging-port=9222`, apuntando a `https://studio.youtube.com/channel/UC0X2-8767HW9XgrV4DzACSw/videos/upload`.
- La sesión Google NO sobrevivió al reinicio (confirmado en 3 chequeos repetidos):
  - YouTube Studio → redirige a `accounts.google.com/v3/signin/identifier` (página de signin).
  - Gemini `gemini.google.com/app` carga pero en modo deslogueado ("Sign in to save activity").
- Consecuencia: cualquier subida/programación en YouTube requiere re-login manual (o flujo de recuperación) antes de que la automatización CDP pueda actuar. `/tmp/chrome-profile-persistent` no es almacenamiento de sesión fiable entre reinicios.

## Decisión del usuario (respuestas al formulario, 2026-12-31)
- "schedule dsh" → **Crear tareas programadas DSH (`schedule_create`) para subir/publicar los 3 videos en YouTube a las mismas horas que TikTok: 9:00 / 13:00 / 20:00**.
- "Visibilidad en YouTube para las cápsulas" → **Público programado** (usando el "Programar" integrado de YouTube), no "No listado" ni subir como borrador.
- El agente anotó que los slots de hoy (9:00/13:00) ya habían pasado y planeó programar para **2027-01-01 09:00/13:00/20:00 America/Mexico_City**. Verificar hora local y fecha vigentes antes de crear las tareas.
- Nota: los horarios son hora local America/Mexico_City; los tiempos en TikTok Studio se muestran en GMT+0 (ver README del toolkit), así que las "mismas horas" no son directamente intercambiables entre plataformas sin ajustar TZ.

## Pendiente al cierre del checkpoint (NO hecho)
- Las tareas DSH `schedule_create` no se han creado todavía; falta re-login de Google y decidir mecánica de subida (el toolkit actual solo cubre TikTok; no hay script de upload para YouTube Studio).
- Preguntas abiertas al usuario al final del checkpoint: (a) dejar `Documents/.env` con credenciales o moverlas fuera, (b) borrar videos ya publicados de `/root/Downloads/`. No asumir respuesta; preguntar de nuevo si reaparece el tema.
- El upload interrumpido de `magnetares_60fps.mp4` (guardado privado en YouTube Studio) sigue pendiente de decisión de visibilidad (ver doc referenciado).

## Higiene / duplicación observada
El checkpoint contiene el reescrito del toolkit y la "actualización" de MEMORY.md duplicados; la segunda edición de MEMORY.md fue un no-op (from == to). El toolkit en disco y README.md quedaron verificados íntegros (tamaños coinciden, README sin sobrescribir). No reintroducir rutas a /tmp ni credenciales en memoria en futuros pases.

## Fuentes
- `/root/Documents/scripts/tiktok-flow/README.md` (verificado íntegro, 40 líneas)
- Evidencia CDP/DOM citada en el checkpoint (Dec 31 2026); sin credenciales reproducidas aquí.

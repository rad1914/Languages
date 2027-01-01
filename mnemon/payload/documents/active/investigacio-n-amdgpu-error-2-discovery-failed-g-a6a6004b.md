---
id: "a6a6004b-3ae2-43ab-821f-37f7f55caa2b"
title: "Investigación amdgpu error -2 discovery failed (GPU 0000:03:00.0)"
description: "Hallazgos de la revisión de registros del sistema sobre el fallo recurrente del driver amdgpu (código -ENOENT) en el dispositivo PCI 0000:03:00.0, con posible relación al parámetro amdgpu.discovery=0 en la línea de arranque del kernel."
status: "active"
created_at: "2027-01-01T19:32:02.218Z"
updated_at: "2027-01-01T19:32:02.218Z"
content_hash: "787354a1ae5b05cd43f79fa71b838fc447dbfa9825e8e3475cf6ad7d242a58c8"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-7b0d3ec8-1a3b-43ee-8c05-12cde073f88f"
memory_body_ids:
  []
---

# Investigación amdgpu: error "discovery failed: -2" (0000:03:00.0)

## Resumen

- **Ocurrencias totales:** 21
- **Dispositivo afectado:** `0000:03:00.0` (todas las 21 en el mismo dispositivo)
- **Fechas:** 30 de diciembre (12) y 31 de diciembre (9) de 2026
- **Error:** `discovery failed: -2` → `probe with driver amdgpu failed with error -2`
- **Código de error:** `-ENOENT` ("no such file or directory")
- **Consecuencia:** la GPU no se inicializa

## Detalle cronológico

**30 de diciembre de 2026 (12):**

| Hora |
|------|
| 00:26:53 |
| 00:27:39 |
| 00:29:40 |
| 00:40:47 |
| 00:40:48 |
| 01:54:54 |
| 01:58:10 |
| 02:01:00 |
| 02:14:19 |
| 02:17:31 |
| 02:21:08 |
| 02:39:48 |

**31 de diciembre de 2026 (9):**

| Hora |
|------|
| 18:25:34 |
| 18:36:07 |
| 18:47:46 |
| 18:50:17 |
| 19:02:18 |
| 19:07:41 |
| 19:22:30 |
| 19:34:54 |
| 20:02:04 |

## Formato de cada entrada (ejemplo)

```
Dec 31 18:25:34 arch kernel: amdgpu 0000:03:00.0: [drm] *ERROR* discovery failed: -2
Dec 31 18:25:34 arch kernel: amdgpu 0000:03:00.0: probe with driver amdgpu failed with error -2
```

## Contexto de hardware y kernel

- **Línea de arranque del kernel:** incluye `amdgpu.discovery=0` (en `/var/log/Xorg.0.log.old`, 2026-12-30), que puede estar forzando el fallo de discovery.
- **Tarjeta AMD secundaria (funcional pero sin display):** `0000:04:00.0`, Radeon HD 8670 / R5 340X OEM / R7 250/350/350X OEM `[1002:6610]`, driver `amdgpu` en uso, módulos `radeon, amdgpu`. Inicializó kernel modesetting (VRAM 2048M DDR3, GART 1024M, DRM 3.64.0, minor 0) pero mostró `Cannot find any crtc or sizes` (no se detectaron salidas de display).
- **Gráfica activa de la sesión X:** Intel HD Graphics 630 (`00:02.0`, driver `i915`). `/var/log/Xorg.0.log` no menciona amdgpu.
- **Otros mensajes relacionados:** `Cannot find any crtc or sizes` repetido en `0000:04:00.0` y `0000:06:00.0` entre 19:52 y 20:17 del 31 de diciembre.
- **Firmware instalado:** `linux-firmware-amdgpu (20261224-1)` el 2026-12-28 19:45:57 (`/var/log/pacman.log`).
- **journalctl (arranque 2026-12-28):** mismas secuencias de inicialización de amdgpu en `0000:01:00.0`, con enlace de audio `snd_hda_intel` como componente de amdgpu_dm.
- **Arranques 28 y 29 de diciembre:** no hay registros de este error.

## Conclusión preliminar

El error `-2` (`-ENOENT`) en `discovery failed` se repitió de forma persistente solo en `0000:03:00.0`, sin ocurrencias en otros dispositivos ni en arranques anteriores al 30 de diciembre. El parámetro `amdgpu.discovery=0` en la línea de arranque es candidato a causa raíz y debería probarse eliminándolo o cambiándolo a `amdgpu.discovery=1`.

## Fuente

Revisión de punto de control completado (maintenance pass): journalctl, dmesg, /var/log/pacman.log, /var/log/Xorg.0.log, /var/log/Xorg.0.log.old, lspci.

---
id: "317d502d-65b9-4a99-8def-a4428e6e3563"
title: "DynamiCrafter 256: dependencias, verificación y plan de conversión OpenVINO (CPU)"
description: "Entorno aislado Python 3.9.25 para DynamiCrafter 256: versiones de dependencias, correcciones aplicadas, verificación de imports, decisión del usuario (Opción A, sin descargar checkpoint aún) y próximo paso: clonar DynamiCrafter y seguir tutorial de Intel para convertir 5 componentes a OpenVINO IR. Vincula al diagnóstico de hardware existente."
status: "active"
created_at: "2027-01-01T20:58:47.237Z"
updated_at: "2027-01-01T20:58:47.237Z"
content_hash: "a5a5ddd6e8fb963dfaedcf46147d8812757777aef25564dec1c1c2bda5506c7f"
source_paths:
  - "dynamicrafter-test/pyproject.toml"
  - "dynamicrafter-test/.python-version"
session_ids:
  - "mnemon-review-v1-a5446c4a-8d1c-425c-9099-abc5fffe8b5c"
memory_body_ids:
  []
---

# DynamiCrafter 256: dependencias, verificación y plan de conversión OpenVINO (solo CPU)

## Origen
Revisión de punto de control completado (maintenance pass), eventos 359–537. Entorno aislado: `/root/Documents/dynamicrafter-test/.venv` (Python 3.9.25, Arch Linux, usuario root).

## Documento relacionado (no se modifica)
- [`823986d2-3dd0-456b-a7f1-df0822e03f3f` — Entorno DynamiCrafter: diagnóstico de hardware y OpenVINO (solo CPU)](documents/active/entorno-dynamicrafter-diagno-stico-de-hardware-y-823986d2.md): i7-7700K, Intel HD 630 Gen9.5 sin backend OpenVINO (OpenCL 0 plataformas, sin paquete legacy), AMD R5 340 sin backend confirmado, RAM ~11 GiB, disco 194 GiB libres. Ese documento cubre el diagnóstico de hardware; este agrega dependencias, verificación, decisión y siguiente paso.

## Dependencias instaladas (pip en el venv, Python 3.9.25)
| Paquete | Versión | Notas |
|---|---|---|
| pip | 26.0.1 | Actualizado desde 23.0.1 |
| torch | 2.2.2+cpu | CPU-only desde https://download.pytorch.org/whl/cpu |
| torchvision | 0.17.2+cpu | |
| openvino | 2025.3.0-19807 | Inferencia CPU ya verificada: shape (1,3,224,224) → OK |
| nncf | 2.18.0 | |
| numpy | 1.26.4 | Bajado de 2.0.2: torch 2.2.2 falla con NumPy 2.x |
| opencv-python | 5.1.0 | Declara numpy>=2; conflicto documentado con torch 2.2.2, funcionó con 1.26.4 |
| open_clip | 2.22.0 | El paquete `open_clip_torch` no existe como import; import correcto: `open_clip` |
| transformers | 4.57.6 | |
| huggingface_hub | 0.36.2 | |
| av | 15.1.0 | PyAV |
| timm | 1.0.30 | FutureWarning en `timm.models.layers` (menor) |
| kornia | 0.8.2 | |
| pytorch_lightning | 2.6.0 | |
| omegaconf, einops | — | Instalados |

## Verificación de imports (OK)
PyTorch 2.2.2+cpu, torchvision 0.17.2+cpu, OpenVINO 2025.3.0, NNCF 2.18.0, NumPy 1.26.4, OpenCV 5.1.0, OpenCLIP OK, Transformers 4.57.6, HuggingFace Hub 0.36.2, PyAV 15.1.0, TIMM 1.0.30; CPU threads 4 de 8; CUDA no disponible (esperado).

## Correcciones aplicadas
1. `numpy` 2.0.2 → 1.26.4: torch 2.2.2 no inicializa NumPy 2.x (`_ARRAY_API not found` al importar `torch.nn`). `opencv-python` requiere numpy>=2: conflicto pendiente, pero las verificaciones pasaron con 1.26.4.
2. `open_clip_torch` no es importable; se usa `open_clip` (instalado mediante el spec `open_clip_torch==2.22.0`).

## Estado de GPU (sin cambios desde el diagnóstico)
- Intel HD 630 (Gen9.5/Kaby Lake): `intel-compute-runtime` instalado, OpenCL reporta 0 plataformas; `intel-compute-runtime-legacy` no existe en repos. No detectable vía OpenVINO.
- AMD R5 340: driver `amdgpu` funcional, sin backend DynamiCrafter/OpenVINO confirmado.

## Decisión del usuario (evento 478)
**Opción A:** intentar exportar un modelo pequeño a OpenVINO y hacer una prueba de inferencia mínima en CPU. **No** descargar el checkpoint de ~10,4 GB todavía.

## Siguiente paso (pendiente, no iniciado)
1. Clonar repositorio de DynamiCrafter.
2. Seguir tutorial oficial de Intel: [DynamiCrafter + OpenVINO](https://docs.openvino.ai/2024/notebooks/dynamicrafter-animating-images-with-output.html) (modelo 256×256, conversión de 5 componentes a OpenVINO IR, ruta de CPU explícita).
3. Planear carga de pesos por componente para no saturar los ~6,7 GiB de RAM libres de 11 GiB antes de descargar el checkpoint.

## Cuello de botella
RAM: ~6,7 GiB libres de 11 GiB. Disco no es problema: 194 GiB libres en `/dev/sdb2` y 870 GiB libres en `/mnt/sdk` (cifrado).

## Archivos de referencia del entorno
`/root/Documents/dynamicrafter-test/.venv`, `dynamicrafter-test/pyproject.toml`, `dynamicrafter-test/.python-version` (3.9).

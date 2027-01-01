---
id: "823986d2-3dd0-456b-a7f1-df0822e03f3f"
title: "Entorno DynamiCrafter: diagnóstico de hardware y OpenVINO (solo CPU)"
description: "Investigación de entorno para ejecutar DynamiCrafter 256 en i7-7700K + Intel HD 630 + AMD R5 340. Inferencia verificada solo en CPU vía OpenVINO; las dos GPU no tienen backend de IA confirmado. Decisión de descarga del checkpoint pendiente."
status: "active"
created_at: "2027-01-01T20:21:55.314Z"
updated_at: "2027-01-01T20:21:55.314Z"
content_hash: "d07d4609df2e7806a7765db3dea4d7415876ce6405a31e0e969c8d7dec0b56b8"
source_paths:
  - "dynamicrafter-test/pyproject.toml"
  - "dynamicrafter-test/.python-version"
session_ids:
  - "mnemon-review-v1-41f61885-a6f8-4401-87c8-4b0bf968537e"
memory_body_ids:
  []
---

# Entorno DynamiCrafter: diagnóstico y estado de entrega

## Resumen
Se preparó un entorno aislado para probar DynamiCrafter 256 en este hardware. La única inferencia de IA verificada es **CPU vía OpenVINO**. Ninguna de las dos GPU tiene un backend de IA confirmado, y el checkpoint de ~10,4 GB **no se descargó** (pendiente de decisión del usuario: Opción A = exportar modelo pequeño a OpenVINO y prueba mínima en CPU; Opción B = desistir; Opción C = alternativa más ligera).

## Hardware detectado
| Componente | Identificador | Driver | Notas |
|---|---|---|---|
| CPU | Intel Core i7-7700K @ 4.20GHz | — | 4 núcleos / 8 hilos, AVX2, FMA; motor principal de respaldo |
| GPU Intel | card1 = `0000:00:02.0`, `8086:5912` | `i915` | Intel HD 630, Gen9.5 (Kaby Lake); `/dev/dri/card1`, `renderD129` |
| GPU AMD | card0 = `0000:04:00.0`, `1002:6610` | `amdgpu` | AMD R5 340; `/dev/dri/card0`, `renderD128`; sin cambios en driver |
| RAM | ~11 GiB | — | Justa; offloading por bloques si la implementación lo permite |
| Swap | 4 GiB | — | Último recurso, no sustituto de VRAM |
| Kernel | Arch 7.3.11-arch1-2 | — | Ejecución como `root` (acceso a `/dev/dri/*` sin grupos video/render) |

## Software
| Elemento | Versión | Estado |
|---|---|---|
| Python global | 3.14.10 | Demasiado reciente para DynamiCrafter; no se toca |
| Gestor de entornos | `uv` 0.14.0-1 (Arch `extra`) | Instalado |
| Entorno aislado | `/root/Documents/dynamicrafter-test/.venv` | Python 3.9.25, creado con `uv`; `pyproject.toml` y `.python-version` (3.9) presentes |
| OpenVINO | 2025.3.0-19807 | Instalado en el venv (`openvino`, `numpy<2.3`) |
| intel-compute-runtime | 26.44.40734.8-1 | Instalado (Level Zero + OpenCL) |
| clinfo | — | Instalado para diagnóstico |

## Qué funciona (evidencia del checkpoint)
- `openvino` importa en Python 3.9.25; `Available devices: ['CPU']`.
- Inferencia de prueba en CPU superada: tensor de entrada `(1,3,224,224)`, salida `(1,3,224,224)`, "CPU inference: OK".
- Disco: 194 GiB libres; RAM libre ~6,7 GiB de 11 GiB.

## Qué no funciona y por qué
- **Intel HD 630 vía OpenVINO GPU**: no detectada. `intel-compute-runtime` instalado, pero OpenCL reporta **0 plataformas**. Gen9.5 (Kaby Lake) queda fuera del soporte del runtime moderno de Intel; `intel-compute-runtime-legacy` **no existe** en los repos de Arch. No se instala a ciegas.
- **AMD R5 340 para IA**: controlador `amdgpu` funcional y Vulkan `radv` OK, pero sin backend de DynamiCrafter/OpenVINO confirmado. Se mantiene intacto; no se instala ROCm ni se modifica amdgpu.
- **OpenVINO API 2026**: `openvino.runtime` está deprecado; usar `openvino`. Algunas pruebas fallaron por uso de API antigua (`Result` con `Parameter`, `available_devices` inexistente); la prueba final válida usa la API nueva y compila para CPU.

## Arquitectura realista resultante
```
i7-7700K (8 hilos, AVX2, FMA)  →  Motor principal de inferencia CPU
RAM 11 GiB                      →  Carga de pesos y offloading
Swap 4 GiB                      →  Último recurso
GPU Intel HD 630 / AMD R5 340   →  Sin aceleración de IA disponible
```

## Próximos pasos pendientes de decisión del usuario
1. Elegir Opción A / B / C (último mensaje del asistente sin respuesta aún).
2. Si Opción A: exportar un modelo pequeño al formato IR de OpenVINO y hacer inferencia mínima en CPU antes de descargar los ~10,4 GB del checkpoint.
3. Medir RAM antes de cualquier descarga del modelo.

## Fuente
Revisión de punto de control completado (maintenance pass): eventos de entorno, `lspci`, `/sys/class/dri`, `pacman -Si`, instalación de `uv` y `openvino`, pruebas de inferencia OpenVINO, `clinfo`. Rutas del proyecto: `dynamicrafter-test/`.

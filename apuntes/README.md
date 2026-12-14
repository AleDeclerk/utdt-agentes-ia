# Apuntes personales · Arquitectura de Agentes IA (UTDT 2026)

Todo el material del curso en un solo lugar, para consultar después.

Son notas personales de un alumno. El material del curso es de la UTDT y de Matías Zabaljauregui.

## Qué hay

| Carpeta | Contenido |
|---|---|
| [`resumenes/`](resumenes/README.md) | Un resumen por clase (1 a 17; el de la 17 sale solo de las slides), con un índice, las ideas que se repiten en el curso y las tareas pedidas |
| [`transcripciones/`](transcripciones/) | Transcripciones automáticas de Zoom de las clases 1 a 16 (las grabaciones de la 17 y la 18 vencieron antes de poder bajarlas): `.vtt` original y `.txt` con una línea por intervención |
| [`campus/`](campus/) | Todos los archivos del campus: slides por clase y, en `general/`, calendario, folleto e información útil |
| [`pre-curso/`](pre-curso/) | Copia del autodiagnóstico de requisitos previos (licencia MIT, de `matiaszabal/utdt-slides`) |
| [`notas/`](notas/) | **[La arquitectura completa](notas/arquitectura-completa.md) (clave: las tres capas y el ciclo)**, [el ciclo de vida de un agente en producción](notas/ciclo-de-vida-de-un-agente.md) (las ocho fases, de la spec a la observación), [el ciclo de vida según agents-cli de Google](notas/ciclo-de-vida-agents-cli.md), [material público del docente fuera del campus](notas/material-publico-del-docente.md), [calendario y logística](notas/calendario-y-logistica.md) y [problemas de setup ya resueltos](notas/setup-y-problemas.md) |
| [`scripts/`](scripts/) | `vtt2txt.py`: pasa el `.vtt` de Zoom al `.txt` de una línea por intervención (`python3 scripts/vtt2txt.py <archivo.vtt> > <archivo.txt>`) |

El resto del repo es el código del curso, tal como lo publica Matías, más un commit propio que cambia los modelos de los labs a Gemini 3.x.

## Cómo traer lo nuevo de Matías

El repo del curso es el remote `upstream`:

```bash
git pull upstream master
```

## Material relacionado

- Práctica de Python intermedio (type hints, excepciones, decoradores, asyncio): repo privado `AleDeclerk/python-intermediate-prep`.

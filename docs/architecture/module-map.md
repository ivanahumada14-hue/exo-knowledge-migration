# Mapa de módulos y motor heredado

Este mapa evita confundir scripts existentes con una arquitectura modular ya implementada.

| Módulo objetivo | Responsabilidad | Piezas heredadas | Estado |
|---|---|---|---|
| Recepción | Registro de fuente, origen y hash | tools/ingest.py | Mezclado dentro de ingest |
| Normalización | Conversión y preparación | tools/file_to_md.py, tools/pdf2md.py | Utilidades separables |
| Extracción | Propuestas de conocimiento | tools/ingest.py, tools/_utils.py | Acoplado a LLM y escritura |
| Validación | Esquema, evidencia, duplicados | tools/lint.py, tools/health.py | Parcial |
| Consolidación | Aplicación versionada | tools/ingest.py, wiki/ | Sin frontera segura |
| Consulta | Recuperación de contexto | tools/query.py | Tiene limitaciones |
| Proyecciones | Wiki y grafo | tools/build_graph.py, wiki/, graph/ | Derivado; inferencias separables |
| Auditoría | Integridad y calidad | tools/health.py, tools/lint.py, wiki/log.md | Parcial |
| Adaptadores | Servicios externos | tools/_utils.py | Sin capa formal |

## Clasificación por script
- **ingest.py:** combina lectura, contexto, llamada a LLM y escritura.
- **_utils.py:** utilidades y llamadas a modelos; revisar acoplamientos.
- **file_to_md.py / pdf2md.py:** conversión de formatos.
- **query.py:** recuperación y síntesis; depende mucho del índice y de títulos.
- **build_graph.py:** mezcla enlaces explícitos e inferencia semántica.
- **health.py:** controles estructurales deterministas.
- **lint.py:** combina controles estructurales y semánticos.
- **refresh.py:** reingesta ante cambios; necesita diff e historial.
- **heal.py:** crea páginas por frecuencia de menciones; mantener experimental y no ejecutar automáticamente.

## Regla de migración
No mover archivos para que la estructura parezca modular. Primero extraer funciones puras, definir entradas/salidas, añadir pruebas y luego moverlas con adaptadores de compatibilidad.

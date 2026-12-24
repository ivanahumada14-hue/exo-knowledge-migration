# Motor heredado — inventario y límites

Este inventario describe componentes reutilizables como referencia; no implica que sean parte del núcleo futuro.

| Componente | Función observada | Decisión |
|---|---|---|
| ingest.py | Lee fuente, prepara contexto, llama al modelo y actualiza páginas | Conservar y separar etapas |
| _utils.py | Utilidades compartidas y llamadas a modelos | Revisar acoplamientos |
| query.py | Selecciona páginas y sintetiza respuesta | Referencia de recuperación |
| build_graph.py | Construye nodos/aristas desde enlaces e inferencias | Proyección experimental |
| health.py | Verificaciones estructurales | Base de auditoría |
| lint.py | Enlaces, orfandad y controles semánticos | Dividir estructura y semántica |
| refresh.py | Reingesta según cambios de fuente | No automatizar sin diff e historial |
| heal.py | Crea páginas a partir de frecuencia de menciones | Experimental; no automatizar |
| file_to_md.py | Conversión a Markdown | Utilidad de normalización |
| pdf2md.py | Conversión PDF/arXiv | Utilidad de normalización |

## Riesgos que motivan la separación
- La ingestión puede escribir contenido del modelo sin aprobación independiente.
- La consulta depende demasiado del índice y los títulos.
- La inferencia de relaciones puede ser costosa e incompleta.
- La densidad mínima de enlaces puede fomentar enlaces artificiales.
- La actualización de fuentes necesita diferencias e historial.
- La reparación automática puede convertir menciones en entidades innecesarias.

No ejecutar heal automáticamente. No usar refresh sobre fuentes reales sin revisar diferencias. No tratar ingest como consolidación segura.

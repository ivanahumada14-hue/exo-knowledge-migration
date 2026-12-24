# Línea de base

## Origen
El laboratorio parte de exo-knowledge-migration, basado en el proyecto upstream SamurAIGPT/llm-wiki-agent. El historial Git de esta rama conserva el punto de partida.

Commit base de main al crear la rama: a4bcfccc606295a1eb8734e7898f4eb3a0b682fa.

## Estado observado
- Scripts en tools/ sin límites de módulo formales.
- Ingestión, extracción y escritura mezcladas.
- Consulta basada inicialmente en índice/títulos, con expansión limitada.
- Grafo construido desde enlaces explícitos e inferencia semántica.
- health y lint tienen alcances parcialmente superpuestos.
- heal puede crear páginas por menciones y queda limitado por política.
- wiki contiene archivos base, pero no una colección consolidada de páginas.
- graph no contenía una proyección completa.

## Prueba anterior
Una prueba de preparación procesó bloques de una exportación y detectó interacciones y segmentos, pero la llamada al modelo no terminó por una dependencia faltante en aquel entorno. No se generó una wiki consolidada.

## Verificación
Se realizó revisión estática del código y documentación. No se ejecutó la suite completa ni se certificó el motor. Esta rama organiza responsabilidades y contratos; no afirma que los módulos nuevos funcionen como software.

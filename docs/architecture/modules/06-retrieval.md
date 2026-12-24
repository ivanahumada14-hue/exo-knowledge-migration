# Módulo 06 — Consulta y recuperación

**Estado:** función existente con limitaciones conocidas.

Recupera fuentes y conocimiento relevante combinando búsqueda textual, semántica y expansión por relaciones cuando resulte justificable.

**Entrada:** consulta, filtros temporales/de dominio y conocimiento validado.

**Salida:** contexto recuperado con referencias a fuentes y entidades, más respuesta que preserve incertidumbre.

**No hace:** modificar entidades, aprobar propuestas ni ocultar contradicciones.

**Herencia:** tools/query.py. La selección inicial depende mucho de títulos e índice y puede omitir contenido relevante.

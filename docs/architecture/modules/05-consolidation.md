# Módulo 05 — Consolidación

**Estado:** límite definido; implementación pendiente.

Aplica propuestas aprobadas al modelo de entidades y relaciones, detectando si el elemento ya existe y conservando historial.

**Entrada:** propuestas aprobadas, entidades existentes y decisión de revisión.

**Salida:** cambio versionado, relación con evidencia, revisor y motivo.

**No hace:** sobrescribir silenciosamente, borrar historia, fusionar por nombre parecido ni convertir inferencias en hechos.

**Herencia:** tools/ingest.py y las páginas wiki mezclan extracción y consolidación; la frontera aún no existe.

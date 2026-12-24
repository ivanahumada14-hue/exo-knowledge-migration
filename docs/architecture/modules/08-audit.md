# Módulo 08 — Auditoría

**Estado:** controles parciales disponibles.

Comprueba integridad estructural, trazabilidad, cobertura de fuentes, cambios, fallos, coste y calidad de propuestas.

**Entrada:** registros de todas las etapas, fuentes, entidades, relaciones y operaciones.

**Salida:** informes deterministas y, cuando se solicite, hallazgos semánticos identificados como tales.

**No hace:** reparar ni cambiar datos automáticamente como efecto secundario.

**Herencia:** tools/health.py, tools/lint.py y wiki/log.md. La verificación estructural debe seguir siendo barata y separada del análisis semántico.

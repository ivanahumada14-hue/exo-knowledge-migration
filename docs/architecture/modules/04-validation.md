# Módulo 04 — Validación

**Estado:** parcial en scripts heredados; falta un validador de propuestas.

Revisa contrato, referencias de evidencia, rutas, enlaces, duplicados, ambigüedades y contradicciones. Separa controles deterministas de revisiones semánticas asistidas por IA.

**Entrada:** extracción provisional y catálogo existente.

**Salida:** informe y estado: aprobado, necesita revisión o rechazado.

**No hace:** consolidar ni modificar entidades. La similitud no debe fusionar registros automáticamente.

**Herencia:** tools/health.py y tools/lint.py. health es principalmente estructural; lint mezcla verificaciones deterministas y semánticas.

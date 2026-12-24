# Ciclo de vida de una fuente

1. **Registrar:** asignar source_id, origen, tipo, fecha de captura y hash si corresponde.
2. **Preservar:** conservar el original sin modificaciones. Si no se guarda por privacidad o tamaño, registrar la razón y referencia autorizada.
3. **Normalizar:** crear una representación legible vinculada al original.
4. **Extraer:** generar propuestas de entidades, relaciones, afirmaciones, eventos y decisiones con referencias de evidencia.
5. **Validar:** comprobar esquema, citas, duplicados, ambigüedades, contradicciones y seguridad.
6. **Revisar:** aceptar, rechazar o dejar pendiente cada propuesta.
7. **Consolidar:** aplicar solo lo aprobado, manteniendo historial.
8. **Consultar:** recuperar contexto desde datos validados, incluida su temporalidad.
9. **Proyectar y auditar:** generar vistas derivadas y comprobar integridad.

## Estados mínimos
received, normalized, extracted, needs_review, approved, consolidated, rejected y failed.

Un error no debe borrar resultados ni evidencia de etapas anteriores. La etapa fallida debe dejar diagnóstico y no avanzar silenciosamente.

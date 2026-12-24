# Contrato de extracción — versión 0.1

## Propósito
Definir el intercambio entre una fuente y los módulos de validación/revisión. El contrato representa **propuestas**, no entidades canónicas de Nexo.

Esquema formal: schemas/extraction-record.v0.1.schema.json. Ejemplo: examples/contracts/extraction-record.v0.1.json.

## Incluye
- Identidad y procedencia de la fuente.
- Candidatos a entidades y relaciones.
- Afirmaciones clasificadas.
- Acontecimientos con temporalidad.
- Decisiones y su estado.
- Evidencia asociada a cada elemento.
- Estado de revisión.

## Reglas
1. Cada elemento extraído tiene al menos una referencia de evidencia.
2. Las citas deben ser breves y ubicables.
3. No inventar IDs canónicos; usar IDs de candidato hasta consolidar.
4. Distinguir lo explícito de lo inferido.
5. No convertir una intención en una decisión tomada.
6. No eliminar contradicciones: registrarlas.
7. Separar identidad estable de actividad temporal.
8. No asumir que nombres parecidos representan la misma entidad.
9. La confianza prioriza revisión; no demuestra veracidad.
10. El contrato no autoriza escrituras en Convex ni en Nexo operativo.

## Fuera de alcance
No define el esquema final de entidades, resolución de identidad, embeddings ni API de integración. Dependen de pruebas reales y del modelo vigente de Nexo.

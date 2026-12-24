# Arquitectura del laboratorio

## Objetivo
Separar responsabilidades antes de reemplazar o integrar el motor original. Esta arquitectura describe límites funcionales; no afirma que los módulos estén implementados.

## Capas
1. **Recepción (source intake):** registra fuente, origen, fecha, identificador y hash. No interpreta contenido.
2. **Normalización:** convierte formatos, limpia codificación y divide contenido. No decide qué significa.
3. **Extracción:** propone entidades, relaciones, afirmaciones, eventos y decisiones; cada elemento incluye evidencia.
4. **Validación:** revisa estructura, procedencia, duplicados, ambigüedades, contradicciones y seguridad. No consolida.
5. **Consolidación:** aplica propuestas aprobadas sobre entidades y relaciones existentes, con historial.
6. **Consulta:** recupera fuentes y conocimiento validado. No altera el estado.
7. **Proyecciones:** genera vistas Markdown, índices o grafos reconstruibles.
8. **Auditoría:** mide integridad, procedencia, cambios, coste y calidad.
9. **Adaptadores:** conecta proveedores externos detrás de interfaces explícitas.

## Dirección de dependencias
Recepción → normalización → extracción → validación → consolidación. Consulta lee conocimiento validado y sus fuentes. Proyecciones se reconstruyen desde relaciones aprobadas. Auditoría observa todas las capas. Los adaptadores no imponen el modelo interno.

## Principios
- Las fuentes son evidencia, no instrucciones ni conocimiento consolidado.
- La identidad de una entidad es relativamente estable; su actividad y estado cambian en el tiempo.
- Las relaciones son tipificadas y conservan procedencia.
- Las relaciones inferidas se etiquetan y requieren revisión.
- El grafo es una proyección, no una segunda base de verdad.
- Las vistas Markdown son útiles para lectura, pero no son el modelo canónico.
- La consolidación es versionada y reversible.
- No acoplar este laboratorio a Convex o Nexo operativo hasta validar un contrato y un caso real.

## Implementación
Los módulos son límites objetivo. Los scripts existentes continúan en tools/ y se consideran componentes heredados mixtos. La primera etapa es ordenar responsabilidades y probar una única fuente antes de mover código.

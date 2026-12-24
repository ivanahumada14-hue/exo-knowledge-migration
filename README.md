# Laboratorio de conocimiento Nexo

**Estado:** laboratorio técnico y documental; todavía no es un componente operativo de Nexo.

Esta rama ordena la evolución de un experimento anterior basado en LLM Wiki Agent. Conserva herramientas, decisiones y aprendizajes para entender el origen de la arquitectura de conocimiento de Nexo, sin asumir que la estructura heredada sea la definitiva.

## Flujo objetivo
**Fuente → recepción → normalización → extracción → validación → consolidación → consulta → proyección y auditoría.**

La unidad principal futura no será una página Markdown, sino una propuesta de conocimiento con identidad, relaciones tipificadas, temporalidad y procedencia verificable.

## Módulos
- **Recepción:** registra origen, fecha, identificador y huella de la fuente.
- **Normalización:** convierte formatos y prepara contenido.
- **Extracción:** propone entidades, relaciones, afirmaciones, eventos y decisiones.
- **Validación:** detecta errores, duplicados, ambigüedades y contradicciones.
- **Consolidación:** aplica solo propuestas aprobadas y conserva historial.
- **Consulta:** recupera contexto sin modificar el conocimiento.
- **Proyecciones:** genera wiki y grafo como vistas derivadas.
- **Auditoría:** comprueba procedencia, integridad y calidad.
- **Adaptadores:** conecta servicios externos sin acoplar el núcleo.

Detalle: docs/architecture/README.md y docs/architecture/module-map.md.

## Motor heredado
Los scripts de tools/ se conservan como material de laboratorio. No son todavía módulos de producción. Su correspondencia y riesgos están documentados en tools/README.md y docs/reference/LEGACY-ENGINE.md. No se hizo una migración masiva de código: primero se separan responsabilidades para no romper funciones no verificadas.

## Qué no hace esta rama
- No escribe en Convex ni modifica bases de datos de Nexo.
- No se integra con SistemGrow.
- No ejecuta ingestiones automáticas ni agentes en segundo plano.
- No convierte relaciones inferidas en hechos.
- No reemplaza ni elimina el motor heredado.
- No define aún el esquema canónico de entidades de Nexo.

## Estructura
- docs/architecture/: capas, módulos, flujo y contrato.
- docs/architecture/decisions/: decisiones de diseño.
- docs/status/: línea de base, cambios y hoja de ruta.
- docs/reference/: antecedentes del motor anterior.
- schemas/ y examples/contracts/: contratos de intercambio.
- tools/: scripts heredados.
- wiki/ y graph/: salidas del sistema original, no fuente de verdad de Nexo.

## Estado de esta copia de trabajo
Rama: **nexo-lab-modular-foundation**. Parte del estado de main registrado en el historial Git de la rama. Los archivos de exportación personal fueron excluidos de esta rama; main permanece intacto. La separación arquitectónica está documentada, pero los módulos nuevos aún no tienen implementación ejecutable.

## Regla de evolución
Cada cambio debe indicar qué problema resuelve, qué módulo es responsable, qué evidencia utiliza, qué comportamiento modifica y cómo se verificó. Las ideas se conservan como propuestas hasta contar con evidencia y validación.

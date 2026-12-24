# Claude Code — Laboratorio Nexo

Lee README.md, AGENTS.md y docs/architecture/README.md antes de actuar.

Este repositorio documenta un laboratorio evolutivo, no un sistema de producción. Respeta los límites de AGENTS.md: no modificar main, no ejecutar ingestiones masivas ni heal/refresh, no alterar fuentes originales, no escribir en Convex y no consolidar propuestas sin revisión.

Los scripts de tools/ pertenecen al motor heredado. No reorganizarlos ni cambiar sus rutas hasta que existan pruebas de compatibilidad y una decisión documentada.

Clasifica cada cambio según docs/architecture/modules/. Toda extracción debe conservar procedencia; las inferencias deben permanecer diferenciadas de datos explícitos. Registra cambios, verificaciones y limitaciones en docs/status/CHANGELOG.md.

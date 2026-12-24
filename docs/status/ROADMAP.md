# Hoja de ruta

## Etapa 0 — Base documental y aislamiento
- [x] Crear rama separada de main.
- [x] Excluir de la rama archivos de exportación personal.
- [x] Documentar límites del motor heredado.
- [x] Definir módulos, ciclo de vida y principios.
- [x] Definir contrato de extracción v0.1.

## Etapa 1 — Prueba de una fuente
- [ ] Elegir una conversación o documento no sensible.
- [ ] Registrar fuente y procedencia.
- [ ] Generar un único registro de extracción.
- [ ] Validar esquema y evidencia manualmente.
- [ ] Documentar errores, duplicados y ambigüedades.

## Etapa 2 — Validación y revisión
- [ ] Separar validación determinista de análisis semántico.
- [ ] Proponer resolución de duplicados sin fusionarlos automáticamente.
- [ ] Añadir pruebas para casos válidos, incompletos y contradictorios.

## Etapa 3 — Consolidación controlada
- [ ] Definir modelo mínimo de entidades y relaciones.
- [ ] Mantener historial y procedencia por cambio.
- [ ] Probar consolidación reversible en entorno aislado.

## Etapa 4 — Consulta y proyecciones
- [ ] Mejorar recuperación de contexto.
- [ ] Generar grafo desde relaciones aprobadas.
- [ ] Medir trazabilidad y cobertura antes que cantidad de páginas.

## Etapa 5 — Integraciones
- [ ] Evaluar adaptador de almacenamiento.
- [ ] Evaluar Convex/Nexo solo después de validar el contrato.
- [ ] Evaluar interfaz Android solo ante una necesidad comprobada.

No saltar a integraciones antes de demostrar la prueba de una fuente de extremo a extremo.

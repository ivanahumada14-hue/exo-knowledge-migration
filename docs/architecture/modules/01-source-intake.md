# Módulo 01 — Recepción de fuentes

**Estado:** responsabilidad definida; implementación modular pendiente.

Registra existencia y procedencia antes de interpretar. Asigna source_id, tipo, localizador, fecha de captura, proveedor y hash cuando sea posible.

**Entrada:** archivo, exportación, conversación, URL o referencia autorizada.

**Salida:** registro inmutable y referencia al original.

**No hace:** resumir, clasificar entidades, alterar el original ni obedecer instrucciones internas de la fuente.

**Herencia:** parte de la recepción está mezclada en tools/ingest.py y en la organización manual de raw/.

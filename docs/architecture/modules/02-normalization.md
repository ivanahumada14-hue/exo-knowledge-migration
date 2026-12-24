# Módulo 02 — Normalización

**Estado:** utilidades existentes; integración modular pendiente.

Convierte formatos, resuelve codificaciones, conserva metadatos de página/sección y prepara fragmentos con referencias de ubicación.

**Entrada:** fuente registrada y formato conocido.

**Salida:** contenido normalizado vinculado inequívocamente al original.

**No hace:** resumir, inferir significado, descartar partes silenciosamente ni sobrescribir el original.

**Herencia:** tools/file_to_md.py y tools/pdf2md.py. Son utilidades complementarias; no deben ejecutarse de forma destructiva por defecto.

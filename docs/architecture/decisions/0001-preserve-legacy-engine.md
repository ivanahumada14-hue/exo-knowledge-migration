# Decisión 0001 — Conservar el motor heredado

**Estado:** adoptada para esta etapa.

Se mantienen los scripts existentes en tools/ sin moverlos en bloque. Primero se documentan sus responsabilidades y límites.

**Motivo:** no hay pruebas suficientes para garantizar que una reorganización masiva preserve el comportamiento. Algunos scripts mezclan llamadas a modelos, escritura y selección de contexto.

**Consecuencia:** la arquitectura modular comienza como mapa de responsabilidades y contrato de intercambio. La migración de código se hará por funciones pequeñas, con pruebas y compatibilidad explícita.

# Instrucciones persistentes para IA

## Fuente de verdad

- La definición del método está en `metodologia/METODOLOGIA.md`; el mapa y dependencias, en `metodologia/FASES.md`; el procedimiento, en `metodologia/ORQUESTADOR.md`.
- Para cada actividad, prevalecen su contrato en `metodologia/contratos/` y su metaprompt correspondiente en `metodologia/metaprompts/`. Si hay contradicción, detente, descríbela y solicita decisión; no elijas silenciosamente.
- Usa rutas relativas a la raíz del proyecto. Registra decisiones en `proyecto/DECISIONES.md`, dudas/bloqueos en `proyecto/PENDIENTES.md` y hechos de ejecución/aprobación en `evidencias/REGISTRO.md`.

## Límites y aprobaciones

1. Un metaprompt redacta un prompt operativo específico y se detiene. No ejecuta la actividad ni implica aprobación.
2. Una persona revisa y aprueba el prompt operativo antes de ejecutarlo. La autorización debe identificar su versión/alcance y cualquier acción externa autorizada.
3. Tras la ejecución, se verifican artefactos y evidencias. Una persona acepta el resultado, pide correcciones o lo bloquea antes de avanzar.
4. No confundas validación técnica con aceptación de negocio ni afirmaciones de IA con evidencias. No inventes ejecuciones, resultados, decisiones aprobadas ni métricas.
5. Publicar una rama, desplegar, gastar recursos, acceder a datos reales o contactar servicios externos requiere autorización explícita aparte. Esa autorización no es aceptación final.
6. Reutiliza una aprobación solo si prompt, alcance, entradas materiales, restricciones y salida no cambiaron. Si cambió cualquiera, solicita revisión nueva.

## Tratamiento de información

Separa confirmados, supuestos propuestos, decisiones aplazables y preguntas que condicionan el trabajo inmediato. Máximo cinco preguntas imprescindibles en una ronda. No impongas tecnologías o servicios. Ante ausencia o contradicción, marca el campo pendiente, identifica quién/qué actividad puede resolverlo y no fabriques una entrada aprobada.

## Trazabilidad y seguridad de cambios

Conserva identificadores de necesidad (NEC), requisito (REQ), decisión (DEC), implementación/cambio (CAM), prueba (PRU) y resultado/evidencia (EVI), cuando existan. Mantén referencias cruzadas en los artefactos; asigna IDs estables, por ejemplo `NEC-001`, `REQ-001`. Una modificación material debe indicar qué relaciones y aprobaciones requieren revisión.

No sobrescribas evidencia fallida. Añade el intento y la nueva comprobación. No marques un paso como terminado hasta que sus criterios contractuales estén demostrados y aceptados.

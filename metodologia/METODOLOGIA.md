# Metodología adaptable

## Propósito y conceptos

El ciclo transforma progresivamente una necesidad en resultados verificables y mantenibles. Cada actividad consume entradas identificables, produce artefactos y conserva evidencias de verificaciones y decisiones.

- **Contrato de actividad:** entradas necesarias, productor/origen, salidas, límites y aceptación.
- **Metaprompt:** instrucción para que la IA redacte un prompt operativo específico conforme al contrato y contexto.
- **Prompt operativo:** plan concreto de trabajo que una persona revisa y aprueba antes de ejecutar.
- **Artefacto:** resultado de trabajo (brief, requisitos, diseño, código, pruebas o documentación).
- **Evidencia:** registro comprobable de revisión o ejecución; una afirmación no es evidencia.

Dos controles humanos son obligatorios: aprobación previa del prompt y aceptación posterior del resultado. Crear archivos no verifica su contenido; una prueba técnica satisfactoria no resuelve por sí sola una decisión de negocio.

## Organización y criterio de adaptación

La idea no fue proporcionada. El paquete por tanto define una ruta genérica, no un alcance de producto. Hay ocho actividades pequeñas y secuenciales para hacer visibles las puertas de decisión: descubrimiento, planificación, requisitos, diseño, incremento, verificación/entrega, evolución y cierre. Se pueden repetir por incremento; no se omiten controles. La selección tecnológica se aplaza hasta que el contexto la justifique.

## Actividades y puertas

El detalle vinculante está en `FASES.md` y los contratos. Una actividad solo está lista cuando sus entradas mínimas tienen estado utilizable. Después de generar el prompt operativo, se detiene para aprobación. Tras ejecución, el responsable revisa salidas y evidencias; solo entonces acepta, pide correcciones o registra bloqueo. El responsable de negocio decide alcance, prioridades y aceptación; responsables técnicos proponen y verifican decisiones técnicas; una persona autorizada aprueba acciones externas.

## Controles transversales

- Mantener brief, decisiones, pendientes y registro actualizados durante todo el ciclo.
- Mantener trazabilidad NEC → REQ → DEC/CAM → PRU → EVI, según aplique.
- Gestionar cambios: evaluar impacto en requisitos, diseño, código, pruebas, documentación, aprobaciones y entregas antes de incorporarlos.
- Gestionar calidad, privacidad, seguridad, accesibilidad, mantenibilidad y riesgos según lo que se conozca; determinar aplicabilidad, no asumir requisitos.
- Registrar defectos y verificaciones fallidas. Corregir y volver a comprobar; no borrar el historial.

## Verificación y evidencias

La verificación depende de la salida: revisión documental para brief/requisitos/diseño; comprobaciones ejecutables apropiadas para código y pruebas; inspección del paquete y evidencia de publicación para una entrega. Define comandos/entorno solo después de elegir tecnologías. Registra qué se comprobó, por quién/cuándo, método, resultado, enlaces/archivos, limitaciones y aprobación humana. No simules resultados.

## Reanudación y automatización

Para reanudar, lee este método, `FASES.md`, brief, decisiones, pendientes y registro; inspecciona el estado real de artefactos; reconcilia el último evento aceptado con la actividad siguiente y sus entradas. Si el registro contradice los archivos, detente y resuelve la discrepancia. Lleva a otra conversación los contratos, metaprompt, prompt aprobado y artefactos de entrada relevantes.

El flujo predeterminado es supervisado. Automatizar generación, pruebas o cambios exige autorización separada que defina operaciones, repositorios/datos permitidos, límites, revisiones, secretos, condiciones de parada y tratamiento de fallos. Automatización no equivale a aprobación humana.

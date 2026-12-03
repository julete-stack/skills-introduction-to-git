# Orquestador

## Seleccionar siguiente actividad

1. Inspecciona `evidencias/REGISTRO.md`, `proyecto/BRIEF.md`, `proyecto/DECISIONES.md`, `proyecto/PENDIENTES.md` y los artefactos existentes, no solo el resumen conversacional.
2. Determina la última actividad con aceptación humana registrada y verifica que sus artefactos siguen presentes y corresponden a la versión aceptada.
3. Consulta `FASES.md`; elige la siguiente actividad cuyas dependencias estén aceptadas. Si no hay idea o brief, empieza A00.
4. Comprueba en el contrato entradas mínimas, productor y estado requerido. Si falta una entrada, anota el bloqueo y deriva a su productor o a una decisión humana. No la inventes.
5. Proporciona a la IA el metaprompt, el contrato, las instrucciones y el contexto/artefactos necesarios. La IA genera el prompt operativo y se detiene.
6. Persona revisa alcance, entradas, salidas, verificaciones y límites; registra aprobación/ajustes. Solo después se ejecuta.
7. Verifica cada salida según contrato. Conserva evidencias reales; registra fallo y corrección como nuevos eventos. Persona acepta, solicita correcciones o bloquea.
8. Actualiza artefactos, trazabilidad, decisiones, pendientes y registro; entonces selecciona la siguiente actividad.

## Registro mínimo por actividad

ID, fecha, versión/alcance, prompt operativo y estado de aprobación, ejecutor, entradas/versiones, acciones autorizadas, salidas/rutas, verificaciones/evidencias, defectos/correcciones, decisión humana posterior (aceptado/correcciones/bloqueado), responsable y actividad siguiente. «Ejecutado» y «aceptado» son estados distintos.

## Reutilización y acciones externas

Se puede reutilizar la aprobación del prompt mientras siga idéntico el objetivo, alcance, entradas materiales, restricciones y acciones. Si cambia un elemento, solicita nueva revisión. Publicación, despliegue, gasto o acceso real requieren autorización explícita previa que acote la acción; recopila evidencia después y pide aceptación final por separado.

## Reanudación

Al cambiar de conversación, comparte este orquestador, instrucciones, mapa, contrato y metaprompt activos, brief/decisiones/pendientes, último registro y artefactos de entrada. Compara los registros con el repositorio. Si hay discrepancia, estado ambiguo o evidencia ausente, no avances; registra y resuelve primero. El último punto válido es el último resultado con aceptación humana y evidencias comprobables.

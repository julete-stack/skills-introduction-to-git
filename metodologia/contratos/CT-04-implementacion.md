# Contrato CT-04 — Implementación incremental

1. **Objetivo:** implementar un incremento acotado y trazable. 2. **Exclusiones:** cambios fuera del alcance, despliegue o publicación sin permiso.
3. **Entradas mínimas:** requisitos afectados aceptados, diseño/DEC aplicables aceptados, prompt operativo aprobado; contexto de repo/entorno si disponible. 4. **Opcionales:** convenciones y herramientas existentes verificadas.
5. **Salidas:** cambios en `src/` (o ubicación justificada), pruebas pertinentes en `tests/`, documentación actualizada; registro de CAM ligado a REQ/DEC/PRU en `documentacion/` o el registro de cambio acordado.
6. **Restricciones:** preservar el trabajo existente; no instalar/ejecutar acciones externas sin aprobación; no declarar pruebas no corridas.
7. **Aceptación:** cambio limitado y revisable; criterios de requisito cubiertos; pruebas adecuadas añadidas/actualizadas y deuda/limitaciones visibles.
8. **Verificación:** inspección de diff y ejecución de pruebas apropiadas en entorno descrito; guardar comandos, versión/entorno y salida real. Si no ejecutable, marcar pendiente, no pasar puerta.
9. **Aprobación:** revisión técnica y aceptación del incremento; defectos vuelven a corrección con historial.
10. **Consumidores:** A05.

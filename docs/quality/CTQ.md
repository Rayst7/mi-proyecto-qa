## Matriz CTQ - Critical to Quality
markdown
| ID | Necesidad del usuario/negocio | CTQ | Métrica | Umbral aceptable | 
Evidencia | Prioridad | Issue |
|---|---|---|---|---|---|---|---|
| CTQ-001 | El usuario necesita iniciar sesión sin fricción | Autenticación 
confiable | % de intentos exitosos | >= 98% en pruebas funcionales | Test login 
+ PR | Must | #1 |
| CTQ-002 | El cliente espera respuesta rápida | Tiempo de respuesta | p95 de 
endpoint crítico | <= 2 segundos | Evidencia de ejecución | Should | #2 |
| CTQ-003 | El sistema deberá ser mantenible | Calidad estática | Linter sin 
errores críticos | 0 errores bloqueantes | GitHub Actions | Must | #3 |
## Reglas de trazabilidad- Cada CTQ deberá tener un issue asociado.- Cada issue deberá indicar evidencia esperada.- Ningún CTQ Must podrá cerrarse sin cumplir el DoD.

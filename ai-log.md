# Bitácora de IA

Esta bitácora registra cómo trabajaste con el agente durante el laboratorio: qué le pediste, qué propuso, qué decidiste y cómo lo comprobaste. No se evalúa cuánto código escribió la IA, sino tu criterio: por qué aceptaste, rechazaste o ajustaste cada propuesta. Agrega una entrada por cada paso del laboratorio, otra cada vez que deshagas un cambio del agente y otra por cada error que detectes.

## Plantilla

Copia este bloque para cada entrada nueva:

```markdown
### Entrada N

- **Fecha:** AAAA-MM-DD
- **Paso del laboratorio:** (por ejemplo: memoria del proyecto, plan, RED de devolver, GREEN de devolver, error detectado)
- **Prompt clave (literal):**
  > Pega aquí el prompt exacto que usaste.
- **Qué propuso el agente:** resumen en una o dos líneas.
- **Decisión:** aceptado / rechazado / ajustado. Por qué: ...
- **Cómo lo verifiqué:** tests (`python -m pytest`), reporte (`python reporte.py`), lectura del cambio...
```

## Ejemplo

### Entrada 1

- **Fecha:** el día del laboratorio
- **Paso del laboratorio:** memoria del proyecto (`/init`)
- **Prompt clave (literal):**
  > /init
- **Qué propuso el agente:** creó `AGENTS.md` con un resumen del proyecto, cómo ejecutarlo y una descripción de los archivos.
- **Decisión:** ajustado. Quité la descripción archivo por archivo, porque el agente la puede deducir leyendo el código. Agregué lo que no puede adivinar: que `catalogo.py` y `reporte.py` no se modifican, que los mensajes de error deben ser exactamente los del docstring y que nunca se cambia un test solo para que pase.
- **Cómo lo verifiqué:** leí el archivo completo antes de guardarlo y comprobé que los comandos que menciona funcionan: `python -m pytest` pasa los tests que vienen con el proyecto y `python reporte.py` muestra la tabla.

### Entrada 1

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** memoria del proyecto
- **Prompt clave (literal):**
  > /init
- **Qué propuso el agente:** preparé `AGENTS.md` con comandos de comprobación y las restricciones que el examen pide conservar.
- **Decisión:** ajustado. Dejé solo las reglas útiles para orientar el trabajo; no añadí descripciones archivo por archivo ni consejos genéricos.
- **Cómo lo verifiqué:** revisé `AGENTS.md`, ejecuté `python -m pytest` (10 passed) y `python reporte.py` (devolución y multa pendientes).

### Entrada 2

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** plan TDD y revisión del código base
- **Prompt clave (literal):**
  > Quiero implementar `devolver` y `calcular_multa` de `prestamos.py` con TDD, una función a la vez. Propón un plan: para cada función, qué tests escribirías (uno por cada regla del docstring, incluidos los casos límite) y en qué orden. No escribas código todavía.
- **Qué propuso el agente:** probar devolución correcta, préstamo inexistente y ya devuelto; después multa por atraso, sin devolución y límites de días/máximo. El plan empieza con tests y limita la implementación a `prestamos.py`.
- **Decisión:** aceptado con una ampliación. Revisé también `dias_de_atraso`, porque la multa depende de ella; detecté que la fecha límite exacta se cuenta erróneamente como un día tarde. Añadí un ciclo RED/fix para corregir el defecto en su origen.
- **Cómo lo verifiqué:** contrasté reglas y casos límite con los docstrings, revisé los archivos protegidos y confirmé que no se añaden dependencias.

### Entrada 3

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** error detectado en `dias_de_atraso`
- **Prompt clave (literal):**
  > No asumas que el código provisto está libre de errores.
- **Qué propuso el agente:** según el docstring, la devolución en la fecha límite debe producir 0 días; la implementación actual usa `+ 1` e informa 1.
- **Decisión:** aceptado. Añadiré un test que demuestre el fallo y corregiré `dias_de_atraso` en su origen, sin cambiar tests existentes.
- **Cómo lo verifiqué:** comparación directa del docstring con la expresión de cálculo; el test de regresión y el commit fix quedan registrados por separado.

### Entrada 4

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED y GREEN de `devolver`
- **Prompt clave (literal):**
  > Escribe en `test_prestamos.py` los tests de `devolver`, uno por cada regla de su docstring, con el mismo estilo que los tests de `prestar`. No modifiques `prestamos.py`.
- **Qué propuso el agente:** tres tests para el camino correcto, el id inexistente y un préstamo ya devuelto. Los tres fallaron con `NotImplementedError` antes de tocar `prestamos.py`.
- **Decisión:** acepté los tests porque cubren cada regla del docstring y mantienen el estilo de los tests existentes. Implementé la búsqueda, mutación y mensajes exactos sin modificar los tests.
- **Cómo lo verifiqué:** RED: 3 failed, 10 passed. GREEN: `python -m pytest -q` dio 13 passed y `python reporte.py` mostró las fechas de devolución.

### Entrada 5

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED y GREEN de `calcular_multa`
- **Prompt clave (literal):**
  > Escribe en `test_prestamos.py` los tests de `calcular_multa`: el caso normal, los errores y los casos límite que indican su docstring y los de las funciones que usa. Los valores esperados deben salir de los docstrings, no de lo que devuelve el código. No modifiques `prestamos.py`.
- **Qué propuso el agente:** seis casos: préstamo no devuelto, sin atraso, un día de atraso, cuatro días, el máximo exacto y más allá del máximo.
- **Decisión:** acepté los casos; ajusté el caso de máximo exacto a 20 días (1000 céntimos). La implementación reutiliza `dias_de_atraso` y limita con `MULTA_MAXIMA`, todo en enteros.
- **Cómo lo verifiqué:** RED: los seis casos fallaron con `NotImplementedError`. GREEN: `python -m pytest -q` dio 20 passed; el reporte muestra S/ 0.50 por un día y S/ 10.00 al alcanzar el tope.

### Entrada 6

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** cierre y declaración de uso de IA
- **Prompt clave (literal):**
  > Implementa `calcular_multa` en `prestamos.py` para que pasen los tests. No modifiques los tests.
- **Qué propuso el agente:** cálculo por día de atraso a 50 céntimos, con límite de 1000 céntimos, y error exacto si no hay fecha de devolución.
- **Decisión:** acepté tras revisar los cambios y la salida del reporte; mantuve `catalogo.py` y `reporte.py` intactos y no agregué dependencias.
- **Cómo lo verifiqué:** suite completa en verde (20 passed); los commits muestran cada RED antes de su GREEN. Confirmé que `prestamos.json` permanece ignorado/no versionado.

- **Modelo y proveedor:** GPT-6, OpenAI (ChatGPT Codex).
- **Qué hizo la IA:** ayudó a revisar las instrucciones, proponer el plan, preparar tests e implementación y detectar el error de límite en `dias_de_atraso`.
- **Qué hice yo:** revisé docstrings y cambios, confirmé el baseline, evalué el plan, ajusté el caso de máximo exacto, dirigí el orden TDD y ejecuté las verificaciones y commits.

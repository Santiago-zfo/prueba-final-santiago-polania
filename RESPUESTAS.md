# Preguntas y Respuestas sobre Git y GitHub

### a. ¿Qué diferencia hay entre fork, clone y rama?

* **Fork:** Copiar el proyecto de otra persona a *tu cuenta* en la nube (GitHub).
* **Clone:** Descargar el proyecto de internet a *tu computadora*.
* **Rama (Branch):** Crear una copia interna del proyecto para probar o hacer cambios sin dañar el código principal.

### b. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?

* **`git revert`:** Cuando ya subiste el cambio a internet y quieres deshacerlo creando un commit nuevo sin borrar el historial (ideal en equipo).
* **`git reset --soft`:** Cuando te equivocaste en un commit *local* (sin subir) y quieres deshacerlo dejando tus archivos listos para volver a guardarlos bien.

### c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?

* **Nueva funcionalidad:** **`1.3.0`** (sube el número del medio).
* **Corrección de error:** **`1.2.1`** (sube el último número).

### d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?

* **¿Para qué sirve?** Para pedir que revisen tus cambios y los unan al proyecto principal.
* **¿Por qué lo revisa otro?** Para detectar errores que tú pasaste por alto, mantener la calidad y que el equipo sepa qué cambió.

### e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?

* **¿Qué no se sube?** Contraseñas/claves privadas (como archivos `.env`), archivos basura del sistema y carpetas muy pesadas (como `node_modules`).
* **¿Cómo se evita?** Anotando sus nombres dentro de un archivo llamado **`.gitignore`**.
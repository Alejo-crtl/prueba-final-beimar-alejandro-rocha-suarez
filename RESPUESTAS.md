# v1.0.0 - Prueba final

### a. ¿Qué diferencia hay entre fork, clone y rama?
* **Fork:** Es una copia completa de un repositorio remoto de otra persona o cuenta hacia mi propia cuenta en la nube (como GitHub). Sirve para trabajar de forma independiente sin afectar el proyecto original.
* **Clone:** Es descargar una copia local de un repositorio remoto a mi computadora para poder editar los archivos y trabajar sin conexión.
* **Rama (Branch):** Es una línea paralela de desarrollo dentro del mismo repositorio. Permite crear nuevas funciones o corregir errores de forma aislada antes de unir los cambios a la rama principal (`main`).

### b. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?
* **`git revert`:** Se usa cuando los cambios ya fueron subidos a un repositorio compartido (`push`) y necesito deshacer un commit específico de forma segura. Crea un nuevo commit que invierte los cambios anteriores sin borrar el historial.
* **`git reset --soft`:** Se usa en mi repositorio local (antes de hacer `push`) cuando quiero deshacer uno o varios commits recientes para corregir el mensaje o agrupar cambios, manteniendo todos los archivos modificados listos en el área de preparación (*staging*).

### c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?
Siguiendo el estándar de Versionado Semántico (`MAJOR.MINOR.PATCH`):
* **Si se agrega una funcionalidad** (compatible con versiones anteriores), sube el número central (*MINOR*) y se reinicia el último: pasa a la versión **`1.3.0`**.
* **Si se corrige un error** sin agregar nuevas funciones, sube el último número (*PATCH*): pasa a la versión **`1.2.1`**.

### d. ¿Para qué sirve un Pull Request y por qué debe revisarlo otra persona?
* **¿Para qué sirve?:** Es una solicitud formal para integrar los cambios de una rama hacia otra (por ejemplo, de `docs/respuestas` a `main`). Permite discutir el código, ejecutar pruebas automáticas y dejar registro de los cambios antes de fusionarlos.
* **¿Por qué debe revisarlo otra persona?:** Porque una segunda mirada ayuda a detectar errores que el autor pasó por alto, asegura que el código sea claro y siga las buenas prácticas del equipo, y permite que otros desarrolladores conozcan cómo funciona el proyecto.

### e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?
* **Qué archivos no subir:** Contraseñas, llaves API o archivos de configuración con datos sensibles (como `.env`), carpetas de dependencias pesadas (`node_modules/`), archivos compilados o binarios temporales y archivos ocultos del sistema operativo (como `.DS_Store`).
* **Cómo se evita:** Creando un archivo llamado **`.gitignore`** en la raíz del proyecto y escribiendo dentro los nombres, extensiones o rutas de los archivos y carpetas que Git debe ignorar.

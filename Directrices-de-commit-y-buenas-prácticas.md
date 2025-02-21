# Directrices para Mensajes de Commit

Para mantener un historial de commits limpio y comprensible, este repositorio sigue la convención de [[Conventional Commits](https://www.google.com/url?sa=E&source=gmail&q=https://www.conventionalcommits.org/en/v1.0.0/)](https://www.google.com/url?sa=E&source=gmail&q=https://www.conventionalcommits.org/en/v1.0.0/).  Los mensajes de commit deben estructurarse siguiendo este formato para facilitar la generación de changelogs automáticos, la comprensión rápida de los cambios y el mantenimiento del proyecto a largo plazo.

## Formato del Mensaje de Commit

Cada mensaje de commit debe constar de un **tipo**, un **ámbito** opcional y una **descripción**.  Opcionalmente, puede incluir un **cuerpo** más extenso y un **pie de página**.

```
<tipo>[ámbito opcional]: <descripción corta del commit>

[cuerpo del commit opcional]

[pie de página opcional]
```

### Tipos de Commit (Prefijos)

Se deben utilizar los siguientes prefijos semánticos para indicar el tipo de commit:

  * **`feat`**:  (feature - característica)  Para commits que añaden una **nueva funcionalidad** al código.
      * *Ejemplo:* `feat: Implementar la autenticación de usuarios con OAuth 2.0`
  * **`fix`**: (fix - corrección) Para commits que **corregen un error o bug**.
      * *Ejemplo:* `fix: Corregir error de validación en el formulario de registro`
  * **`docs`**: (documentation - documentación) Para commits que **afectan a la documentación** (creación, actualización, mejoras).
      * *Ejemplo:* `docs: Actualizar la documentación de la API para el endpoint de usuarios`
  * **`style`**: (style - estilo)  Para commits que **no cambian la lógica del código**, solo el formato o estilo (espacios, indentación, etc.).
      * *Ejemplo:* `style: Aplicar formateo de código con Prettier`
  * **`refactor`**: (refactor - refactorización) Para commits que **refactorizan el código** sin añadir funcionalidades ni corregir errores. Mejora la estructura o legibilidad.
      * *Ejemplo:* `refactor: Extraer la lógica de validación de usuarios a un servicio separado`
  * **`perf`**: (performance - rendimiento) Para commits que **mejoran el rendimiento** del código.
      * *Ejemplo:* `perf: Optimizar la consulta a la base de datos para obtener los posts más recientes`
  * **`test`**: (test - pruebas) Para commits que **añaden o modifican pruebas** (unitarias, integración, etc.).
      * *Ejemplo:* `test: Añadir pruebas unitarias para el servicio de autenticación`
  * **`build`**: (build - construcción/compilación) Para commits que **afectan el proceso de build, dependencias o herramientas de compilación**.
      * *Ejemplo:* `build: Actualizar la versión de Webpack a la última versión`
  * **`ci`**: (continuous integration - integración continua) Para commits que **afectan la configuración de integración continua o scripts de CI**.
      * *Ejemplo:* `ci: Configurar GitHub Actions para despliegue automático a producción`
  * **`chore`**: (chore - tarea/mantenimiento) Para commits que **no entran en las categorías anteriores**. Tareas de mantenimiento general.
      * *Ejemplo:* `chore: Actualizar dependencias de npm a las últimas versiones`
  * **`revert`**: (revert - reversión) Para commits que **revierten un commit anterior**.
      * *Ejemplo:* `revert: feat: Implementar la autenticación de usuarios con OAuth 2.0`

### Ámbito (Scope) Opcional

El **ámbito** es opcional y debe ir entre paréntesis `()` después del tipo. Indica a qué parte del proyecto afecta el commit (módulo, componente, vista, etc.).

  * *Ejemplo:* `feat(usuarios): Implementar la funcionalidad de registro de nuevos usuarios`
  * *Ejemplo:* `fix(autenticacion): Corregir error de inicio de sesión`

### Descripción Corta

La **descripción corta** es obligatoria y debe ser una descripción concisa del cambio.  Debe estar en **inglés** y en **minúsculas**, sin punto final.

  * Usar el imperativo, por ejemplo: "fix bug" en lugar de "fixed bug" o "fixes bug".
  * Limitar a 50 caracteres.

### Cuerpo del Commit (Opcional)

El **cuerpo del commit** es opcional pero recomendado para commits más complejos. Debe proporcionar más detalles sobre el cambio, la motivación y el contexto.

  * Separar del encabezado con una línea en blanco.
  * Usar **español** para la descripción detallada.
  * Puede tener varias líneas.
  * Justificar el *qué* y el *por qué* del cambio.

### Pie de Página (Footer) Opcional

El **pie de página** es opcional, pero es útil para:

  * **BREAKING CHANGES:**  Si el commit introduce un cambio que rompe la compatibilidad, debe incluir `BREAKING CHANGE:` seguido de una descripción del cambio y la guía de migración.
  * **Referencias a Issues/Tickets:**  Referenciar issues o tickets relacionados (ej. `Fixes #123`, `Relacionado con JIRA-456`).

### Ejemplo de Mensaje de Commit

```
feat(vista-usuario): Implementar la vista de perfil de usuario

Se ha creado la vista para mostrar el perfil de usuario.
Incluye la información básica del usuario, como nombre, correo electrónico y biografía.
Se ha añadido un botón para editar el perfil.

Fixes #34
```

-----

# Estrategia de Ramificación

Para gestionar el desarrollo de funcionalidades y correcciones de manera organizada, utilizamos el siguiente modelo de ramificación:

  * **`alpha` (Ramas de Desarrollo Individual):**

      * Cada desarrollador crea su propia rama `alpha` a partir de `beta` para trabajar en nuevas funcionalidades o correcciones.
      * Los commits en las ramas `alpha` siguen las [[Directrices para Mensajes de Commit](https://www.google.com/url?sa=E&source=gmail&q=#directrices-para-mensajes-de-commit)](https://www.google.com/url?sa=E&source=gmail&q=#directrices-para-mensajes-de-commit).
      * Son ramas de trabajo personal, donde se desarrollan los cambios de forma aislada.

  * **`beta` (Rama de Pruebas/Integración):**

      * Es la rama de pruebas principal.
      * **Solo se permiten Pull Requests a la rama `beta`**.
      * Los Pull Requests a `beta` deben englobar varias funcionalidades o correcciones relacionadas. Se recomienda evitar Pull Requests para cambios muy pequeños.
      * La rama `beta` debe ser estable y reflejar el estado actual del desarrollo para pruebas.

  * **`main` (Rama de Producción):**

      * Es la rama de producción, reflejando el código que está actualmente en producción o listo para ser desplegado.
      * **Solo se permiten Pull Requests desde la rama `beta` a `main`**.
      * Los Pull Requests a `main` solo se realizarán una vez que las funcionalidades en `beta` hayan sido completamente testeadas, pulidas y aprobadas.
      * El objetivo de `main` es ser siempre estable y representativa de la versión productiva.

**Flujo de Trabajo Típico:**

1.  Un desarrollador crea una rama `alpha` a partir de `beta`.
2.  Desarrolla funcionalidades y realiza commits en su rama `alpha` siguiendo las [[Directrices para Mensajes de Commit](https://www.google.com/url?sa=E&source=gmail&q=#directrices-para-mensajes-de-commit)](https://www.google.com/url?sa=E&source=gmail&q=#directrices-para-mensajes-de-commit).
3.  Una vez que tiene un conjunto de funcionalidades o correcciones completas y probadas en su rama `alpha`, crea un **Pull Request de `alpha` a `beta`**.
4.  Se revisa el código del Pull Request y se realizan pruebas en la rama `beta`.
5.  Si todo es correcto, se aprueba el Pull Request y se mergea a `beta`.
6.  Cuando se decide liberar una nueva versión a producción, se crea un **Pull Request de `beta` a `main`**.
7.  Tras la revisión y aprobación final, se mergea a `main` y se realiza el despliegue a producción.

-----

# Buenas Prácticas

Para contribuir de manera efectiva y mantener la calidad del código, se recomienda seguir estas buenas prácticas:

  * **Mensajes de Commit Claros y Descriptivos:**  Asegúrate de que los mensajes de commit sigan las [[Directrices para Mensajes de Commit](https://www.google.com/url?sa=E&source=gmail&q=#directrices-para-mensajes-de-commit)](https://www.google.com/url?sa=E&source=gmail&q=#directrices-para-mensajes-de-commit) y sean lo más claros y descriptivos posible, facilitando la comprensión del historial del proyecto.
  * **Revisión de Código Previa al Pull Request:**  Antes de crear un Pull Request, revisa cuidadosamente tu código para identificar y corregir errores evidentes, problemas de estilo o posibles mejoras. Utiliza herramientas de linting y formateo si están configuradas en el proyecto.
  * **Inclusión de Pruebas (Tests):**  Cuando sea relevante y posible, incluye pruebas unitarias y/o de integración para las nuevas funcionalidades o correcciones que implementes. Esto ayuda a asegurar la calidad del código y prevenir regresiones en el futuro.
  * **Mantener la Rama `alpha` Actualizada:**  Regularmente, haz merge de los cambios de la rama `beta` a tu rama `alpha` (`git merge beta` en tu rama `alpha`). Esto te ayudará a mantener tu rama de desarrollo actualizada con los últimos cambios y a evitar conflictos complicados al crear Pull Requests a `beta`.

Siguiendo estas directrices y buenas prácticas, contribuimos a un desarrollo más organizado, colaborativo y eficiente en este repositorio.

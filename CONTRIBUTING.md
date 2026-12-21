# Guía de contribución

Pautas de trabajo para el repositorio **aquasportsfuerteventura**. Somos dos personas, así que el objetivo es que cualquiera pueda entender qué se está haciendo, por qué y en qué estado está, sin necesidad de preguntar.

## Principios

- `main` siempre está **estable y desplegable**.
- Todo cambio, por pequeño que sea, entra mediante **Pull Request**.
- Cambios **pequeños y frecuentes** antes que uno grande y eterno.
- **Código en inglés** (variables, funciones, comentarios) y **documentación y textos del sitio en español**.
- Ante la duda, se pregunta en el issue o en el PR antes de escribir código.

---

## 1. Issues: todo empieza aquí

Cada tarea, idea o error tiene su **issue** antes de tocar código.

### Título

Claro y en español, describiendo el resultado esperado:

- ✅ `Añadir formulario de contacto`
- ✅ `El menú se desborda en móvil`
- ❌ `Arreglar cosas`

### Etiquetas obligatorias

Cada issue lleva **una etiqueta de tipo** y **una de prioridad**:

| Grupo     | Etiquetas                                                                                  | Cuándo usarlas                                      |
| :-------- | :----------------------------------------------------------------------------------------- | :-------------------------------------------------- |
| Tipo      | `tipo: feature`, `tipo: fix`, `tipo: docs`, `tipo: chore`, `tipo: refactor`                 | Qué es el trabajo                                   |
| Prioridad | `prioridad: alta`, `prioridad: media`, `prioridad: baja`                                    | Cuándo debe hacerse                                  |
| Estado    | `estado: en progreso`, `estado: en revisión`, `estado: bloqueado`                           | En qué punto está (se añade al avanzar)             |

### Contenido mínimo

- **Contexto**: qué pasa o qué se quiere conseguir.
- **Resultado esperado**: cómo sabremos que está terminado.
- **En un `fix`**, además: pasos para reproducirlo, comportamiento actual y comportamiento esperado.

Al empezar a trabajar: **asígnate el issue** y ponle `estado: en progreso`.

---

## 2. Ramas

Seguimos **GitHub Flow**: una rama corta por issue, creada desde `main` actualizado.

```sh
git switch main
git pull
git switch -c feat/formulario-reservas
```

| Prefijo     | Uso                                              | Ejemplo                      |
| :---------- | :----------------------------------------------- | :--------------------------- |
| `feat/`     | Nueva funcionalidad                              | `feat/formulario-reservas`   |
| `fix/`      | Corrección de un error                           | `fix/menu-movil`             |
| `docs/`     | Solo documentación                               | `docs/pautas-trabajo`        |
| `refactor/` | Reorganización interna sin cambiar el resultado  | `refactor/componente-hero`   |
| `chore/`    | Mantenimiento, dependencias, configuración       | `chore/actualizar-astro`     |

Reglas:

- Minúsculas, palabras separadas por guiones, sin acentos ni ñ.
- **Una rama = un issue**. No mezclar tareas.
- Se borra al mergear el PR.

---

## 3. Commits

Usamos **Conventional Commits con descripción en español**:

```text
<tipo>(<ámbito opcional>): <descripción>
```

- Descripción en **imperativo**, en minúscula y sin punto final.
- El ámbito es opcional e indica la parte afectada (`reservas`, `home`, `ci`...).
- Commits pequeños, cada uno con sentido propio.

### Tipos

| Tipo       | Para qué                                             |
| :--------- | :--------------------------------------------------- |
| `feat`     | Nueva funcionalidad                                  |
| `fix`      | Corrección de un error                               |
| `docs`     | Cambios en documentación                             |
| `style`    | Formato, espacios, comas (sin cambiar el código)     |
| `refactor` | Reorganización interna sin cambiar comportamiento    |
| `perf`     | Mejora de rendimiento                                |
| `test`     | Añadir o corregir tests                              |
| `build`    | Cambios en dependencias o build                      |
| `ci`       | Cambios en la configuración de CI                    |
| `chore`    | Tareas de mantenimiento que no encajan arriba        |
| `revert`   | Revertir un commit anterior                          |

### Ejemplos

```text
feat: añadir formulario de contacto
fix(home): corregir enlace roto del menú
docs: explicar el flujo de ramas
chore: actualizar dependencias de Astro
```

### Cambios que rompen compatibilidad

Añade `!` después del tipo y explica el motivo en el cuerpo:

```text
feat!: cambiar el formato de las rutas de actividades

BREAKING CHANGE: las URLs antiguas /deporte pasan a /actividades.
```

---

## 4. Pull Requests

### Antes de abrir

- La rama está actualizada con `main`.
- `npm run check` y `npm run build` pasan en local.
- Has probado el cambio con `npm run dev`.

### Al abrir

- **Título** con el mismo formato que un commit: `feat: añadir formulario de contacto`. Al hacer squash, este título será el mensaje del commit en `main`, así que debe ser correcto.
- **Rellena la plantilla**: qué cambia, issue relacionado (`Closes #12`), tipo, cómo probarlo y checklist.
- Añade las etiquetas `tipo:` y `prioridad:`.
- Si aún no está listo pero quieres feedback, ábrelo como **draft**.

### Tamaño

- Ideal: menos de ~400 líneas cambiadas.
- Si es más grande, divídelo en PRs que se puedan revisar por separado.

### Revisión

- **Nadie mergea su propio PR sin que la otra persona lo haya revisado.**
- El revisor deja comentarios o sugerencias; el autor responde o aplica cambios.
- Se resuelven todas las conversaciones antes de mergear.
- Si hay desacuerdo, se decide en el issue y se deja constancia allí.

### Merge

- Únicamente **Squash and merge**.
- Se borra la rama después de mergear.
- No se mergea con el CI en rojo ni con conflictos pendientes.

---

## 5. Integración continua (CI)

En cada PR y en cada push a `main` se ejecuta el workflow [`.github/workflows/ci.yml`](./.github/workflows/ci.yml):

1. `npm ci` — instala las dependencias exactas del `package-lock.json`.
2. `npm run check` — comprueba tipos y errores en los archivos Astro.
3. `npm run build` — verifica que el sitio compila.

El PR solo se puede mergear cuando el check **Comprobaciones** está en verde.

---

## 6. Checklist del revisor

- [ ] Entiendo el cambio y está relacionado con el issue enlazado.
- [ ] He probado el cambio en local si afecta al comportamiento.
- [ ] Los nombres y comentarios del código están en inglés; los textos del sitio, en español.
- [ ] No hay secretos, archivos `.env`, `dist/` ni `.astro/` en el diff.
- [ ] La documentación se ha actualizado si hacía falta.
- [ ] El CI está en verde y las conversaciones están resueltas.

---

## 7. Configuración del repositorio (una sola vez)

Estos ajustes los hace una persona con permisos de administración en GitHub.

### Proteger `main`

En GitHub: **Settings → Branches → Add branch protection rule** (o *Add classic branch protection rule*) para `main`:

- ✅ Require a pull request before merging.
- ✅ Require approvals: **1** (recomendado).
- ✅ Require status checks to pass: selecciona **Comprobaciones**.
- ✅ Require conversation resolution before merging.
- ✅ Do not allow bypassing the above settings.

Con esto, GitHub bloquea los push directos a `main`.

### Crear las etiquetas

Con [GitHub CLI](https://cli.github.com/) instalado y autenticado (`gh auth login`), desde la raíz del repositorio:

```sh
# Tipo
gh label create "tipo: feature"  --color 0E8A16 --description "Nueva funcionalidad" --force
gh label create "tipo: fix"      --color D73A4A --description "Corrección de un error" --force
gh label create "tipo: docs"     --color 0075CA --description "Documentación" --force
gh label create "tipo: chore"    --color FBCA04 --description "Mantenimiento, dependencias, configuración" --force
gh label create "tipo: refactor" --color 5319E7 --description "Reorganización sin cambiar comportamiento" --force

# Prioridad
gh label create "prioridad: alta"  --color B60205 --description "Urgente" --force
gh label create "prioridad: media" --color FBCA04 --description "Normal" --force
gh label create "prioridad: baja"  --color 0E8A16 --description "Cuando haya tiempo" --force

# Estado
gh label create "estado: en progreso" --color 1D76DB --description "Se está trabajando en ello" --force
gh label create "estado: en revisión" --color 5319E7 --description "Pendiente de revisión" --force
gh label create "estado: bloqueado"   --color B60205 --description "Esperando algo o alguien" --force
```

También se pueden crear a mano desde **Issues → Labels → New label** con los mismos nombres y colores.

---

## 8. Seguridad

- **Nunca** se suben secretos, claves ni tokens. Van en `.env`, que está en `.gitignore`.
- Si necesitáis compartir la plantilla de variables, usad `.env.example` con valores vacíos.
- Si se sube un secreto por error, se avisa de inmediato y se rota la clave.

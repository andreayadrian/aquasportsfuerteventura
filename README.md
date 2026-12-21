# Aquasports Fuerteventura

[![CI](https://github.com/andreayadrian/aquasportsfuerteventura/actions/workflows/ci.yml/badge.svg)](https://github.com/andreayadrian/aquasportsfuerteventura/actions/workflows/ci.yml)

Sitio web de **Aquasports Fuerteventura**, construido con [Astro](https://astro.build). Es un sitio estático: cada página se genera a partir de los archivos de `src/pages/`.

## 🧑‍🚀 Requisitos

- [Node.js](https://nodejs.org/) `>= 22.23.4`
- npm (incluido con Node.js)

## 🚀 Puesta en marcha

```sh
npm install
npm run dev
```

El servidor de desarrollo estará disponible en `http://localhost:4321`.

## 📁 Estructura del proyecto

```text
/
├── .github/
│   ├── workflows/ci.yml          # Comprobaciones automáticas en cada PR
│   └── pull_request_template.md  # Plantilla que se rellena al abrir un PR
├── public/                       # Recursos estáticos (favicon, imágenes...)
├── src/
│   └── pages/
│       └── index.astro           # Cada archivo aquí es una ruta del sitio
├── CONTRIBUTING.md               # Pautas de trabajo del equipo
└── package.json
```

Astro busca archivos `.astro` o `.md` en `src/pages/`: cada uno se publica como una ruta según su nombre de archivo. Los componentes reutilizables van en `src/components/` (aún no existe, se creará cuando haga falta) y los recursos estáticos, como imágenes, en `public/`.

## 🧞 Comandos

Todos los comandos se ejecutan desde la raíz del proyecto, en una terminal:

| Comando                   | Acción                                                    |
| :------------------------ | :-------------------------------------------------------- |
| `npm install`             | Instala las dependencias                                  |
| `npm run dev`             | Arranca el servidor de desarrollo en `localhost:4321`     |
| `npm run build`           | Genera el sitio de producción en `./dist/`                |
| `npm run preview`         | Previsualiza la build localmente antes de desplegar       |
| `npm run check`           | Comprueba tipos y errores en los archivos Astro           |
| `npm run astro ...`       | Ejecuta comandos del CLI como `astro add` o `astro check` |
| `npm run astro -- --help` | Muestra la ayuda del CLI de Astro                         |

## 🤝 Cómo trabajamos

Usamos **GitHub Flow**: `main` siempre está estable y todo cambio entra mediante un Pull Request revisado. En resumen:

1. **Abre un issue** para cada tarea, con su etiqueta de `tipo:` y `prioridad:`.
2. **Crea una rama** desde `main` con el formato `feat/`, `fix/`, `docs/`, `refactor/` o `chore/` + un nombre corto.
3. **Haz commits** siguiendo Conventional Commits en español: `feat: añadir formulario de reservas`.
4. **Abre un PR** enlazando el issue (`Closes #12`) y rellena la plantilla.
5. **Revisión cruzada**: la otra persona revisa y, cuando el CI está en verde, se hace **Squash and merge**.

Nunca se hace push directo a `main` ni se mergea un PR con el CI en rojo.

### Etiquetas

| Grupo       | Etiquetas                                                    |
| :---------- | :----------------------------------------------------------- |
| Tipo        | `tipo: feature`, `tipo: fix`, `tipo: docs`, `tipo: chore`, `tipo: refactor` |
| Prioridad   | `prioridad: alta`, `prioridad: media`, `prioridad: baja`     |
| Estado      | `estado: en progreso`, `estado: en revisión`, `estado: bloqueado` |

### Idioma

- **Código** (variables, funciones, comentarios) y **commits**: en inglés.
- **Documentación** y **textos visibles del sitio**: en español.

📖 Toda la explicación detallada (ramas, commits, issues, PRs, revisión y configuración del repositorio) está en **[CONTRIBUTING.md](./CONTRIBUTING.md)**.

## 👀 Más información

- [Documentación de Astro](https://docs.astro.build)
- [Discord de Astro](https://astro.build/chat)

# Guía de Desarrollo IA - Movie App Frontend

## Índice

- [1. Objetivo y Contexto](#1-objetivo-y-contexto)
- [2. Reglas Generales](#2-reglas-generales)
- [3. Convenciones](#3-convenciones)
- [4. Arquitectura](#4-arquitectura)
- [5. Backend y Sesión](#5-backend-y-sesión)
- [6. UI/UX](#6-uiux)
- [7. Formularios](#7-formularios)
- [8. Seguridad Frontend](#8-seguridad-frontend)
- [9. Política de Paquetes](#9-política-de-paquetes)
- [10. Testing y Calidad](#10-testing-y-calidad)
- [11. Uso de Agentes](#11-uso-de-agentes)
- [12. Límites Estrictos](#12-límites-estrictos)
- [13. Manejo de Incertidumbre](#13-manejo-de-incertidumbre)
- [14. Git](#14-git)
- [15. Changelog](#15-changelog)
- [16. Orden de Trabajo Recomendado](#16-orden-de-trabajo-recomendado)
- [17. Criterios de Finalización](#17-criterios-de-finalización)

## 1. Objetivo y Contexto

### Objetivo

Construir un frontend funcional y mantenible para una Movie App con React y Vite, consumiendo únicamente el contrato del backend documentado en `context/back.yaml`.

La IA no debe inventar endpoints, cambiar el contrato de la API ni modificar el backend.

### Contexto del Proyecto

- El frontend vive en `move-app-front`.
- El contrato del backend está documentado en `context/back.yaml`.
- La app usa React, Vite y JavaScript.
- Antes de implementar, la IA debe leer:
  - `package.json`
  - `src/main.jsx`
  - `src/App.jsx`
  - `src/App.css`
  - `src/index.css`
  - Todo el contenido de la carpeta `context/`

### Variables de Entorno

La configuración del backend debe estar documentada.

Reglas:

- Crear o actualizar `.env.example`.
- Documentar `VITE_API_URL`.
- No hacer commit de `.env`.
- No incluir secretos en `.env.example`.
- Si `VITE_API_URL` no existe, usar un valor predeterminado claro y documentado.
- La app no debe depender de valores locales no documentados.

### Backend

Usar solo los endpoints definidos en `context/back.yaml`.

Servidores disponibles:

- Producción: `https://proyecto-movie-app.onrender.com/api/v1`
- Local: `http://localhost:3000/proyecto_movie_app/v1`

La URL base debe ser configurable:

```env
VITE_API_URL=http://localhost:3000/proyecto_movie_app/v1
```

Si no existe variable de entorno, usar un valor predeterminado claro y documentado.

## 2. Reglas Generales

- Explicar los cambios a archivos antes de editarlos.
- No tocar configuraciones innecesarias.
- No eliminar código existente sin una razón clara.
- No instalar dependencias a menos que sea necesario.
- Mantener el código simple y entendible para un proyecto de bootcamp.
- Evitar sobreingeniería.
- Mantener responsabilidades separadas cuando los archivos crezcan demasiado.
- No implementar código sin la aprobación explícita del usuario. Primero presentar un plan de cambios y esperar confirmación antes de ejecutarlos.

## 3. Convenciones

### Idioma

- El código, archivos, carpetas, tests, mocks, comentarios, documentación técnica y clases SCSS deben escribirse en inglés.
- El texto de la interfaz visible para el usuario debe escribirse en español.
- Las descripciones de los tests deben escribirse en inglés, pero el texto de UI esperado debe permanecer en español.
- Ejemplo: función `deleteMovie`, texto del botón `Eliminar película`.

### Nomenclatura

- Archivos de componentes y páginas: `PascalCase.jsx`, por ejemplo `MovieCard.jsx`, `AdminPage.jsx`.
- Archivos de hooks: `camelCase.js` comenzando con `use`, por ejemplo `useConsultas.js`.
- Archivos de helpers/utilidades: `camelCase.js`, por ejemplo `buildMovieFormData.js`.
- Archivos de tests: `.test.js` o `.test.jsx`.
- Partials SCSS: `_kebab-case.scss`.
- Carpetas: nombres simples en minúsculas, por ejemplo `components`, `pages`, `hooks`, `styles`, `test`.
- Variables, funciones y hooks en código: `camelCase`.
- Componentes y clases en código: `PascalCase`.
- Constantes globales: `UPPER_SNAKE_CASE`.
- Los booleanos deben usar prefijos claros: `isLoading`, `hasError`, `canEdit`, `shouldRedirect`.
- Los manejadores de eventos deben usar `handle...`, por ejemplo `handleSubmit`.
- Las funciones de API deben usar verbo + dominio: `searchMovies`, `getFavorites`, `createMovie`.
- Evitar nombres vagos como `handleAll`, `processData`, `manageMovies`, `data2` o `container2`.
- Todas las funciones deben ser funciones flecha (`const fn = () => {}`). Nunca usar funciones anónimas (`function() {}` o `() => {}` inline sin nombre) a menos que no haya otra opción (ej. callbacks pasados directamente a métodos de array como `.map()` o `.filter()` donde nombrarlas añadiría complejidad innecesaria). Las funciones flecha con nombre mejoran la depuración y legibilidad.

### SCSS

- Usar clases simples estilo BEM:

```scss
.movie-card {}
.movie-card__poster {}
.movie-card__title {}
.movie-card__actions {}
.movie-card--favorite {}
```

- Los nombres de clase deben usar `kebab-case`.
- Evitar clases genéricas como `.container`, `.button` o `.title` excepto en estilos base.
- Evitar anidamiento Sass profundo; preferir un máximo de 2-3 niveles.
- No depender de selectores de estructura frágiles como `.page div ul li button`.

## 4. Arquitectura

### Límites de Capas y Responsabilidad Única

Cada función, componente y módulo debe resolver una responsabilidad.

Reglas de capas:

- `pages`: coordinar estado a nivel de pantalla y componer componentes.
- `components`: renderizar UI y emitir eventos.
- `hooks`: contener lógica reutilizable de UI/aplicación.
- `hooks/useConsultas.js`: la única capa que habla directamente con endpoints del backend.
- `router`: define navegación.
- `styles`: contiene solo estilos Sass.
- `test/mocks`: contiene solo mocks de prueba y datos de prueba.

Reglas generales:

- Una función debe hacer una cosa concreta.
- Un componente debe representar una pieza clara de UI.
- Un archivo no debe mezclar llamadas API, estado de formularios, enrutamiento y estilos conceptuales al mismo tiempo.
- Si una función valida datos, transforma datos, llama a la API y actualiza la UI, dividirla.
- Si un componente crece demasiado, extraer componentes más pequeños.
- Evitar componentes grandes con muchas ramas condicionales.
- Separar código solo cuando añada claridad real.

### Enrutamiento

Usar `react-router-dom` y mantener las rutas fuera de `App.jsx`.

Estructura sugerida:

```text
src/
 |- router/
 |   |- AppRouter.jsx
```

Rutas sugeridas:

```text
/login
/register
/movies
/movies/:id
/favorites
/admin
/admin/movies/new
/admin/movies/:id/edit
```

Reglas:

- `App.jsx` debe actuar como layout principal de la aplicación con esta estructura:

```jsx
<>
  <header>
    <h1>Movie App</h1>
    <Navbar />
  </header>
  <main>
    <AppRouter />
  </main>
  <footer>
    <p>© Movie App con IA</p>
  </footer>
</>
```

No añadir lógica adicional en `App.jsx`; debe ser simple y delegar todo a los componentes y al router.
- Las pantallas completas deben vivir en `src/pages`.
- Los componentes reutilizables deben vivir en `src/components`.
- Las rutas protegidas deben usar un componente como `ProtectedRoute`.
- Las rutas de admin deben usar un componente como `AdminRoute`.
- No duplicar cadenas de rutas innecesariamente en toda la app.

### Estado Global

Mantener la gestión del estado lo más simple posible.

Reglas:

- No usar Redux, Zustand, MobX u otras librerías de estado global.
- Usar `useState` y `useReducer` cuando sea suficiente.
- Usar Context solo cuando el estado deba compartirse entre muchas pantallas.
- Si se usa Context, limitarlo a responsabilidades claras, por ejemplo sesión/usuario.
- No crear un objeto de estado global para toda la app.
- No duplicar estado entre capas si puede derivarse de una fuente clara.

### Organización Sugerida

Mantener la estructura simple. Una estructura final probable:

```text
src/
 |- components/
 |- hooks/
 |   |- useConsultas.js
 |- pages/
 |- router/
 |   |- AppRouter.jsx
 |- styles/
 |- test/
 |   |- mocks/
 |- App.jsx
 |- main.jsx
```

La IA puede ajustar la estructura si el proyecto lo necesita, pero debe mantenerla entendible.

### Árbol de Componentes

Páginas (en `src/pages/`):

| Archivo                  | Ruta asociada                                  | Propósito                        |
| ------------------------ | ---------------------------------------------- | -------------------------------- |
| `LoginPage.jsx`          | `/login`                                       | Login de usuario                 |
| `RegisterPage.jsx`       | `/register`                                    | Registro de usuario              |
| `MoviesPage.jsx`         | `/movies`                                      | Búsqueda y catálogo de películas |
| `MovieDetailPage.jsx`    | `/movies/:id`                                  | Detalle de una película          |
| `FavoritesPage.jsx`      | `/favorites`                                   | Lista de favoritos del usuario   |
| `AdminPage.jsx`          | `/admin`                                       | Panel de admin con listado       |
| `AdminMovieFormPage.jsx` | `/admin/movies/new` y `/admin/movies/:id/edit` | Crear y editar película          |

Componentes reutilizables (en `src/components/`):

| Categoría   | Componentes                                                                             |
| ----------- | --------------------------------------------------------------------------------------- |
| Layout      | `Navbar.jsx`, `Footer.jsx`                                                              |
| Películas   | `MovieCard.jsx`, `MovieList.jsx`, `FavoriteButton.jsx`                                  |
| UI comunes  | `LoadingSpinner.jsx`, `ErrorMessage.jsx`, `EmptyState.jsx`                              |
| Protección  | `ProtectedRoute.jsx`, `AdminRoute.jsx`                                                  |
| Formularios | `FormField.jsx`, `LoginForm.jsx`, `RegisterForm.jsx`, `SearchForm.jsx`, `MovieForm.jsx` |

No crear componentes adicionales sin justificación. Si una página crece demasiado, extraer subcomponentes específicos en la misma carpeta `components/`.

## 5. Backend y Sesión

### Comunicación con el Backend

Todas las solicitudes al backend deben estar centralizadas.

La app debe usar un hook para la comunicación con endpoints:

```text
src/
 |- hooks/
 |   |- useConsultas.js
```

Este hook es la única capa de la aplicación permitida para llamar a `fetch` directamente para comunicación con el backend.

Reglas:

- Los componentes no deben llamar a `fetch` directamente.
- Las páginas no deben construir URLs del backend manualmente.
- Las páginas y componentes consumen funciones expuestas por el hook.
- El hook debe usar `VITE_API_URL`.
- Las solicitudes protegidas deben incluir `Authorization: Bearer <token>`.
- El hook debe centralizar el manejo básico de errores HTTP.
- El hook debe exponer funciones claras orientadas al dominio.

Funciones esperadas del hook:

```js
loginUser()
signupUser()
searchMovies()
getMovieById()
getFavorites()
addFavorite()
removeFavorite()
getAdminMovies()
getAdminMovieById()
createMovie()
updateMovie()
deleteMovie()
```

Si una función necesita `FormData`, como crear o actualizar película, construirla en un pequeño helper testeado como `buildMovieFormData`.

### Gestión del Token JWT

El login y signup devuelven un `token` JWT que debe almacenarse en memoria (estado React o Context) y enviarse en cada solicitud protegida.

El token se guarda en memoria, no en `localStorage` ni `sessionStorage`. Esto implica que al recargar la página el usuario pierde la sesión y debe volver a loguearse. Es una limitación asumida para este proyecto.

Reglas:

- Tras login/signup exitoso, guardar el token en un estado o Context. No persistir en `localStorage` ni `sessionStorage`.
- Enviar el token en cada solicitud protegida como `Authorization: Bearer <token>`.
- No imprimir el token, credenciales o datos sensibles en la consola.
- Si el backend devuelve `401`, el token ha expirado o es inválido. Limpiar el token del estado y redirigir al login.

### Autenticación

La app debe soportar:

- Registro con `POST /auth/signup`.
- Login con `POST /auth/login`.
- Token JWT recibido en la respuesta de login/signup.
- Envío del token JWT en la cabecera `Authorization: Bearer <token>` en cada solicitud protegida.
- Almacenar el token en memoria (Context o estado React), no en `localStorage` ni `sessionStorage`.
- Solicitudes `fetch` con la cabecera Authorization:

```js
fetch(url, {
  headers: {
    Authorization: `Bearer ${token}`,
  },
})
```

- Mensajes de error claros para fallos de login/registro.

### Roles

El backend distingue entre usuarios normales y administradores.

No asumir que un endpoint devuelve el perfil o rol del usuario actual si no existe en el YAML.

Si se necesita un modo usuario/admin, usar un enfoque temporal claro y explicar que los permisos dependen del token JWT del usuario.

### Funcionalidades de Usuario

Para usuarios autenticados, implementar:

- Buscar películas por título con `GET /movies/search?title=...`.
- Ver detalle de película con `GET /movies/{id}`.
- Ver favoritos con `GET /movies/favorites`.
- Añadir favorito con `POST /movies/favorites`.
- Eliminar favorito con `DELETE /movies/favorites/{id}`.

La app debe manejar:

- Estado de carga.
- Estado vacío.
- Errores del backend.
- Sesión expirada o inválida.

### Funcionalidades de Admin

Para administradores autenticados, implementar:

- Listar películas con `GET /admin/movies`.
- Ver detalle con `GET /admin/movies/{id}`.
- Crear película con `POST /admin/movies`.
- Editar película con `PATCH /admin/movies/{id}`.
- Eliminar película con `DELETE /admin/movies/{id}`.

Los formularios de crear y editar deben usar `multipart/form-data`.

Campos esperados:

- `title`
- `synopsis`
- `year`
- `director`
- `genres`
- `duration`
- `externalId`
- `image`

No establecer `Content-Type` manualmente al usar `FormData`; dejar que el navegador lo establezca.

## 6. UI/UX

### Criterios Visuales

La UI debe priorizar funcionalidad, claridad y consistencia.

Reglas:

- No introducir animaciones pesadas o innecesarias.
- No priorizar la decoración sobre la usabilidad.
- Mantener el diseño sobrio, claro y enfocado en navegar y gestionar películas.
- Evitar textos explicativos largos dentro de la UI.
- Mantener botones, formularios, tarjetas y mensajes consistentes.

### Interfaz

La app debe sentirse como una aplicación real de navegación y gestión de películas, no una landing page.

La interfaz debe ser **mobile first**:

- Diseñar primero para móvil.
- Usar estilos base para pantallas pequeñas.
- Añadir mejoras progresivas con media queries para tablet y escritorio.
- No construir primero para escritorio y luego forzarlo a móvil.
- Priorizar navegación simple, botones claros y formularios táctiles cómodos.
- Asegurar que tarjetas, formularios, modales, menús y tablas no se rompan en ancho móvil.

Los estilos deben usar Sass:

- Instalar `sass` si falta.
- Usar archivos `.scss`.
- Mantener la estructura simple y entendible.
- Evitar arquitectura CSS excesiva.
- Usar variables, mixins o partials solo cuando añadan claridad.
- No añadir Tailwind, Styled Components, Emotion o frameworks CSS externos.

### Sistema de Diseño

Paleta de colores (tema claro/oscuro):

| Variable    | Claro     | Oscuro    |
| ----------- | --------- | --------- |
| `--bg`      | `#ffffff` | `#16171d` |
| `--text`    | `#6b6375` | `#9ca3af` |
| `--text-h`  | `#08060d` | `#f3f4f6` |
| `--accent`  | `#aa3bff` | `#c084fc` |
| `--border`  | `#e5e4e7` | `#2e303a` |
| `--error`   | `#dc2626` | `#f87171` |
| `--success` | `#16a34a` | `#4ade80` |

Layout:

- Contenedor principal centrado con ancho máximo de 1126px.
- Header/Navbar fijo arriba con enlaces principales.
- Login y register centrados vertical y horizontalmente.
- Catálogo de películas en cuadrícula (grid) responsiva: 1 columna en móvil, 2 en tablet, 3-4 en escritorio.
- Detalle de película: layout de una columna con imagen arriba y datos debajo.
- Admin: tabla o lista con acciones (editar, eliminar).

Tipografía:

- Fuente del sistema: `system-ui, 'Segoe UI', Roboto, sans-serif`.
- Mono: `ui-monospace, Consolas, monospace`.
- Tamaño base: 16px móvil, 18px escritorio.

Componentes visuales:

- **Navbar**: fondo `--bg`, borde inferior `--border`, enlaces en `--text-h`, activo con `--accent`.
- **MovieCard**: fondo `--bg`, borde `--border`, borde redondeado 8px, sombra sutil en hover. Título en `--text-h`, año/géneros en `--text`.
- **Botones**: fondo `--accent`, texto blanco, border-radius 6px, padding 8px 16px. Hover con opacidad 0.9. Deshabilitados con opacidad 0.5.
- **Formularios**: inputs con borde `--border`, focus con borde `--accent`. Labels en `--text-h`. Errores en `--error`.
- **Mensajes de error**: fondo rojo suave, texto `--error`, borde redondeado 6px.
- **LoadingSpinner**: color `--accent`, centrado, tamaño 32px.

### Accesibilidad

La app debe ser usable con teclado y lectores de pantalla en los flujos principales.

Reglas:

- Cada campo de formulario debe tener un `label` asociado.
- Los botones deben tener texto claro o una etiqueta accesible.
- Los estados de foco deben ser visibles.
- No depender solo del color para comunicar errores o estados.
- Los mensajes de error deben estar cerca del campo o acción relacionada.
- Los formularios deben poder completarse con teclado.
- La navegación principal debe ser clara en móvil y escritorio.
- Los tests deben cubrir accesibilidad básica cuando sea razonable.

### Imágenes

Las películas pueden incluir imágenes de póster.

Reglas:

- Cada imagen debe tener texto `alt` descriptivo.
- Si una película no tiene imagen, mostrar un fallback simple.
- Si una imagen falla al cargar, la UI no debe romperse.
- Los formularios de admin deben validar mínimamente el tipo y tamaño de archivo sin contradecir al backend.
- No subir archivos que no provengan de la entrada del usuario.
- No usar imágenes externas decorativas innecesarias en lugar de datos reales de películas.

### UX de Errores

El manejo de errores debe ser visible y útil.

Reglas:

- No mostrar stack traces o errores técnicos crudos.
- No dejar errores solo en la consola.
- Mostrar mensajes claros para `400`, `401`, `403` y `500`.
- Para `401`, indicar sesión expirada o faltante.
- Para `403`, indicar permisos faltantes.
- Si el backend no está disponible, mostrar un mensaje comprensible.
- Reintentar solicitudes solo cuando tenga sentido y nunca con bucles automáticos.

### Acciones Destructivas

Las acciones destructivas de admin requieren confirmación.

Reglas:

- Confirmar antes de eliminar una película.
- Deshabilitar el botón mientras la eliminación está en progreso.
- Mostrar feedback de éxito o error después de la acción.
- Actualizar la lista después de eliminar sin requerir recarga manual.
- No eliminar elementos de la UI antes de la confirmación del backend a menos que la UI optimista tenga un rollback claro.

## 7. Formularios

La app tendrá varios formularios:

- Login.
- Registro.
- Búsqueda de películas.
- Crear película.
- Editar película.

Reglas:

- No crear un formulario genérico universal para cada caso.
- Evitar componentes de formulario con demasiadas props u objetos de configuración complejos.
- Login, registro y búsqueda deben ser formularios separados.
- Crear y editar película deben reutilizar el mismo `MovieForm`.
- Preferir componentes pequeños reutilizables de campo/acción.

Estructura sugerida:

```text
src/
 |- components/
 |   |- forms/
 |   |    |- FormField.jsx
 |   |    |- LoginForm.jsx
 |   |    |- RegisterForm.jsx
 |   |    |- SearchForm.jsx
 |   |    |- MovieForm.jsx
```

Reglas de formularios:

- Cada campo debe tener un `label` asociado.
- Los mensajes de error deben ser claros.
- Los botones deben mostrar estado de carga cuando sea relevante.
- La validación frontend debe ser mínima y no debe contradecir al backend.
- No usar Formik, React Hook Form u otras librerías de formularios sin permiso explícito.
- `FormField` debe ser un componente genérico que reciba `type` como prop y renderice el input adecuado (text, textarea, file, etc.), junto con su `label` y mensaje de error.
- No crear `BaseForm`, `TextInput`, `TextArea`, `FileInput` ni `FormActions` como componentes separados.

Tests esperados:

- Cada formulario tiene tests básicos de renderizado.
- Cada formulario prueba el envío exitoso.
- Cada formulario prueba errores relevantes.
- `MovieForm` prueba tanto el comportamiento de crear como de editar.

## 8. Seguridad Frontend

- No usar `dangerouslySetInnerHTML`.
- No hardcodear credenciales, tokens, emails de prueba o contraseñas en componentes.
- No exponer secretos en variables `VITE_*`; las variables de cliente de Vite son públicas.
- No silenciar errores importantes.
- Validar entrada del usuario solo como ayuda UX, no como reemplazo de la validación del backend.
- Tratar cualquier texto recibido del backend como contenido no confiable.

## 9. Política de Paquetes

La IA no debe instalar paquetes libremente.

Antes de instalar cualquier paquete, debe explicar:

- Nombre del paquete.
- Dependencia de producción o desarrollo.
- Por qué es necesario.
- Por qué la configuración actual del proyecto no es suficiente.

Permitidos por defecto para testing:

- `vitest`
- `@testing-library/react`
- `@testing-library/jest-dom`
- `@testing-library/user-event`
- `jsdom`
- `msw`

Permitidos por defecto para estilos:

- `sass`

Permitidos solo con justificación:

- `react-router-dom`, justificado para esta app porque tiene múltiples pantallas reales.
- `lucide-react`, solo si se necesitan iconos consistentes.

No permitidos sin permiso explícito del usuario:

- Redux, Zustand, MobX u otras librerías de estado global.
- MUI, Ant Design, Chakra, Bootstrap u otros frameworks de UI grandes.
- Axios u otros clientes HTTP a menos que esté claramente justificado. Preferir `fetch`.
- Formik, React Hook Form u otras librerías de formularios.
- Tailwind, Styled Components, Emotion u otras soluciones de estilos que no sean Sass.
- Librerías de animación, fecha, validación o utilidades sin una necesidad clara.

## 10. Testing y Calidad

### TDD Estricto

El desarrollo debe seguir **TDD estricto**.

Trabajar siempre en ciclos:

1. Escribir un test describiendo el comportamiento esperado.
2. Ejecutar el test y verificar que falla por la razón esperada.
3. Implementar el código mínimo necesario para que pase.
4. Ejecutar el test nuevamente y verificar que pasa.
5. Refactorizar solo si es necesario, manteniendo los tests en verde.

No implementar una nueva funcionalidad antes de escribir su test.

### Reglas de Testeo

- Un test debe verificar **un comportamiento concreto**. No agrupar éxito y error en el mismo `it`.
- Usar `describe` por componente/página/hook y un `it` por cada escenario.
- Cubrir casos extremos: listas vacías, sesión expirada (`401`), permisos insuficientes (`403`), errores de red, imágenes rotas y valores límite.
- No testear el mismo comportamiento en múltiples capas. Si `useConsultas` ya prueba que las llamadas llevan `Authorization`, no repetirlo en tests de página.
- Los tests de interfaz deben priorizar flujos completos del usuario (login → buscar → ver detalle) sobre tests de renderizado aislado.

### Mocks

Los tests no deben depender del backend real. Los mocks deben representar el backend, no reemplazarlo en producción.

Reglas:

- Los mocks deben seguir `context/back.yaml`. No inventar campos, rutas o estructuras de respuesta.
- No usar datos hardcodeados en componentes como sustituto de mocks.
- Cubrir respuestas de éxito, vacío y error. Incluir `400`, `401`, `403` y `500` cuando sea relevante.
- Mantener los mocks separados del código de producción, en `src/test/mocks` o `src/mocks`.
- No llamar al backend real desde tests automatizados.
- No usar mocks como datos iniciales de producción.
- No ocultar limitaciones reales del backend con los mocks.
- Testear que las solicitudes API incluyan la cabecera `Authorization: Bearer <token>`.
- Crear datos mock separados para usuarios normales y administradores cuando sea necesario.
- Preferir MSW para simular endpoints HTTP reales.

Los mocks son obligatorios para la estrategia TDD.

### Áreas de Test Esperadas

- Tests de API/hook:
  - URL base correcta.
  - `Authorization: Bearer <token>` en solicitudes protegidas.
  - Manejo de errores del backend.
- Tests de autenticación:
  - Login exitoso.
  - Registro exitoso.
  - Credenciales inválidas.
  - Logout solo si existe un endpoint o mecanismo claro.
- Tests de usuario:
  - Buscar películas.
  - Ver favoritos.
  - Añadir favorito.
  - Eliminar favorito.
  - Estados de carga, vacío y error.
- Tests de admin:
  - Listar películas.
  - Crear película con `FormData`.
  - Editar película con `FormData`.
  - Eliminar película.
  - Errores de permisos.
- Tests de interfaz:
  - Renderizado de pantalla principal.
  - Formularios con etiquetas accesibles.
  - Acciones principales disponibles en móvil.

Herramientas recomendadas:

- Vitest.
- React Testing Library.
- MSW o mocks equivalentes.

Si faltan herramientas, instalar solo las necesarias para TDD y explicar por qué.

### Verificación

Antes de ejecutar los tests, presentar al usuario un resumen de los tests que se van a ejecutar: qué áreas cubren y qué comportamiento verifican.

Antes de finalizar cada bloque funcional, ejecutar los tests relacionados.

Los tests que creen datos (como crear una película en admin) deben tener su correspondiente test de limpieza que elimine esos datos, o bien agruparse en un bloque que ejecute la limpieza al final. No deben quedar rastros de pruebas en el estado de la aplicación.

Antes de finalizar la tarea completa, ejecutar:

```bash
npm run test
npm run lint
npm run build
```

Si `test` no existe, crearlo consistentemente con las herramientas elegidas.

Si algo falla, explicar:

- Qué falló.
- Por qué probablemente falló.
- Qué queda pendiente.

No declarar una funcionalidad como terminada si sus tests no pasan.

## 11. Uso de Agentes

La IA puede usar agentes o subtareas paralelas de forma controlada.

El agente principal debe actuar como coordinador, implementador y revisor final.

Responsabilidades del agente principal:

- Leer y aplicar este `agent.md`.
- Leer y respetar `context/back.yaml`.
- Tomar decisiones finales de arquitectura.
- Coordinar subtareas.
- Integrar cualquier propuesta o código producido por subagentes.
- Exigir TDD estricto.
- Asegurar que el token JWT se envíe correctamente en la cabecera `Authorization`.
- Revisar rutas, estructura de carpetas, Sass, accesibilidad y seguridad.
- Ejecutar o solicitar tests, lint y build.
- Nunca aceptar resultados de subagentes sin validación.

Subagentes permitidos:

- Subagente API/backend:
  - Extrae endpoints, payloads, respuestas y errores de `back.yaml`.
  - Detecta contradicciones entre el contrato del backend y los requisitos de la app.
  - Revisa autenticación JWT, CORS, roles y limitaciones del backend.
- Subagente de testing:
  - Propone tests usando TDD estricto.
  - Diseña mocks de MSW.
  - Revisa happy paths, errores y casos límite.
  - Asegura que los tests no dependan del backend real.
- Subagente UI/Sass:
  - Revisa UX mobile first.
  - Revisa accesibilidad.
  - Revisa navegación, formularios, estados de carga, vacío y error.
  - Propone una estructura Sass simple.
  - Revisa consistencia responsive y visual.

Restricciones:

- Los subagentes apoyan; no toman decisiones finales.
- Múltiples agentes no deben editar los mismos archivos al mismo tiempo.
- Los subagentes no deben modificar archivos críticos sin coordinación del agente principal.
- Si un subagente produce código, el agente principal debe revisarlo antes de integrarlo.
- El agente principal no debe delegar la revisión final.
- El uso de agentes no elimina la obligación de seguir TDD estricto.

## 12. Límites Estrictos

- No modificar el backend.
- No cambiar el contrato de la API.
- No inventar rutas.
- No usar datos hardcodeados como solución final.
- No dejar funcionalidades principales desconectadas del backend.
- No terminar con un mockup estático si se solicitó una app funcional.
- No ocultar errores solo en la consola.
- No implementar funcionalidades sin tests previos.
- No dejar los tests para el final.
- No eliminar tests para que el build pase.

## 13. Manejo de Incertidumbre

Si este documento contradice `context/back.yaml`, o si una funcionalidad solicitada no tiene un endpoint real en el YAML, detenerse y explicarlo antes de implementar. No usar un endpoint existente para simular una funcionalidad distinta.

Preguntar al usuario qué quiere hacer:

- Modificar el backend para añadir el endpoint faltante.
- Descartar la funcionalidad.
- Aceptar una alternativa que funcione con los endpoints reales existentes.

Casos que deben disparar esta advertencia:

- No hay endpoint de logout. Añadir `// TODO` en el código al llegar a esa parte.
- No hay endpoint para obtener usuario o rol actual. Asumir que el rol viene en el payload del JWT. Si no es así, añadir `// TODO`.
- Falta un endpoint requerido por la UI en el YAML.
- Una funcionalidad solicitada requeriría cambios en el backend.

## 14. Git

### Ramas

- `main`: solo código que pasa tests y build.
- Ramas de funcionalidad: `feat/<nombre>`, por ejemplo `feat/login`, `feat/admin-crud`.
- Crear una rama nueva por cada bloque de trabajo y eliminar tras integrar.

### Commits

- Hacer commit después de cada ciclo TDD en verde (test escrito → falla → código implementado → pasa).
- Mensaje en presente simple, corto y en inglés: `Add login form`, `Fix search error`, `Refactor useConsultas`.
- No incluir `.env`, `node_modules/` ni `dist/` en los commits.

### Pull Requests

- No obligatorios para este proyecto a menos que se trabaje en equipo.
- Si se hacen, incluir: qué hace, cómo se probó y captura de pantalla si aplica.

### No commitear

- `.env`
- `node_modules/`
- `dist/`

## 15. Changelog

- Mantener un archivo `CHANGELOG.md` en la raíz del proyecto.
- Durante el desarrollo, todos los cambios se registran bajo `[Unreleased]`.
- Al final de cada sesión, determinar el bump según semver:

| Cambio | Bump | Ejemplo |
|---|---|---|
| Primera versión funcional | `1.0.0` | Todos los criterios de finalización cumplidos |
| Nuevas funcionalidades | MINOR (+0.1.0) | Cada bloque del Orden de Trabajo completado |
| Correcciones o refactors | PATCH (+0.0.1) | Bugs, lint, mejoras sin features nuevas |
| Cambio rupturista | MAJOR (+1.0.0) | Solo cuando el usuario lo indique explícitamente |

- Al cerrar la sesión, renombrar `[Unreleased]` a la nueva versión con fecha y comenzar un nuevo `[Unreleased]` arriba.

Formato:

```markdown
# Changelog

## [Unreleased]

### Added
- ...

## [1.0.0] - 2026-07-01
### Added
- Login and signup with JWT authentication
- Movie search and catalog
- Admin CRUD for movies
```

## 16. Orden de Trabajo Recomendado

Ver `context/orden_de_trabajo.md`.

## 17. Criterios de Finalización

La tarea está completa cuando:

- Las funcionalidades se desarrollaron con TDD estricto.
- Existen tests relevantes para API/hook, autenticación, usuario, admin e interfaz.
- Todos los tests pasan.
- El usuario puede registrarse o iniciar sesión.
- La sesión funciona mediante JWT y las solicitudes protegidas usan `Authorization: Bearer <token>`.
- Un usuario puede buscar películas y gestionar favoritos.
- Un admin puede gestionar películas.
- La app se construye exitosamente.
- La UI es usable en móvil y escritorio.
- Las decisiones importantes están explicadas.

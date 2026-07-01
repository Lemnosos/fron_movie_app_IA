# Orden de Trabajo Recomendado

Trabajar en pequeños bloques verificables, usando TDD estricto en cada bloque. Cada bloque implica el ciclo completo: escribir tests → verificar que fallan → implementar el código → verificar que pasan.

1. Revisar `back.yaml` y archivos principales del frontend.
2. Preparar configuración de testing:
   - Vitest.
   - React Testing Library.
   - jsdom.
   - MSW.
   - `npm run test`.
3. Crear mocks basados en YAML:
   - Auth.
   - Películas de usuario.
   - Favoritos.
   - Admin.
   - Errores principales.
4. Crear y testear `useConsultas`.
5. Implementar autenticación con tests.
6. Implementar panel de admin con tests.
7. Implementar experiencia de usuario con tests.
8. Aplicar Sass mobile first.
9. Ejecutar verificación final:
   - `npm run test`
   - `npm run lint`
   - `npm run build`

No pasar al siguiente bloque mientras el bloque actual tenga tests fallando.

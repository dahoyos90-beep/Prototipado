# Lista de Tareas de Corrección y Remediación (tasks.md)

**Proyecto:** SG-SST Manager (Prototipo)  
**Fecha de Actualización:** 23 de noviembre de 2026  
**Guía de Uso:** Ejecutar las tareas de manera secuencial. Cada tarea es atómica y cuenta con sus archivos afectados, la acción precisa a realizar y el criterio de aceptación para marcar la casilla `[X]`.

---

## Bloque 1: Dependencias, Tooling y Configuración (T1 - T4)

- [X] **T1: Resolver dependencia faltante en ESLint para eliminar error de ejecución**
  * **Archivos afectados:** `eslint.config.mjs`, `package.json`
  * **Acción:** Reconfigurar `eslint.config.mjs` para que utilice los parsers y plugins instalados en `devDependencies` (`@typescript-eslint/parser` y `@typescript-eslint/eslint-plugin`) o instalar el paquete unificado `typescript-eslint` correspondiente, garantizando que el comando `npx eslint .` ejecute sin arrojar `ERR_MODULE_NOT_FOUND`.
  * **Criterio de aceptación:** El comando `npx eslint .` se ejecuta correctamente y analiza los archivos TypeScript del proyecto sin errores fatales de importación de módulos. *(Completado: eslint.config.mjs reconfigurado con @typescript-eslint/parser y tsPlugin; npx eslint . ejecuta con código 0).*

- [X] **T2: Agregar scripts estándar de desarrollo y calidad en `package.json`**
  * **Archivos afectados:** `package.json`
  * **Acción:** Incorporar en la sección `"scripts"`:
    * `"lint": "eslint ."`
    * `"lint:fix": "eslint . --fix"`
    * `"typecheck": "tsc --noEmit"`
    * `"format": "prettier --write ."`
    * `"format:check": "prettier --check ."`
  * **Criterio de aceptación:** Los comandos `npm run typecheck`, `npm run lint` y `npm run format:check` se ejecutan sin errores de script no encontrado. *(Completado: scripts agregados y validados).*

- [X] **T3: Ajustar el script `start` para portabilidad en Windows y entornos multiplataforma**
  * **Archivos afectados:** `package.json`
  * **Acción:** Modificar el script `"start": "npm run watch & npx serve ."` para evitar el uso del operador `&` que genera problemas en PowerShell/CMD de Windows. Documentar o configurar una alternativa segura (ej. compilación inicial previa y levantamiento del servidor o uso de herramientas paralelas compatibles).
  * **Criterio de aceptación:** `npm run start` o su alternativa documentada arranca el servidor local sin errores sintácticos de terminal en PowerShell. *(Completado: configurado como "npm run build && npx serve ." y añadido script "serve").*

- [X] **T4: Desinstalar la dependencia no utilizada `xlsx`**
  * **Archivos afectados:** `package.json`, `package-lock.json`
  * **Acción:** Remover el paquete `xlsx` de `dependencies` en `package.json` y actualizar `package-lock.json`, dado que la exportación fue completamente asumida por `src/exportar-excel.ts`.
  * **Criterio de aceptación:** `xlsx` ya no figura en `package.json` y el comando `npm run build` sigue compilando sin fallas. *(Completado: paquete xlsx desinstalado con npm uninstall).*

---

## Bloque 2: Corrección de Rutas Rotas e Inyección de CSS (T5 - T9)

- [X] **T5: Corregir inyección de CSS errónea en Convivencia Detalle (M21)**
  * **Archivos afectados:** `modules/M21-Gestion-Comite-Convivencia/convivencia-detalle.ts`
  * **Acción:** Modificar la lógica de carga dinámica de CSS para verificar si `convivencia-detalle.css` ya se encuentra enlazado en el `<head>` del documento antes de inyectar `CSS_HREF`, o ajustar la ruta contextual para evitar que intente cargar `/modules/M21.../modules/M21.../convivencia-detalle.css`.
  * **Criterio de aceptación:** Al abrir `convivencia-detalle.html` en el navegador, la consola no registra ningún error HTTP 404 ni se duplica la etiqueta `<link>`. *(Completado: id asignado en HTML y comprobación preventiva en TS).*

- [X] **T6: Corregir inyección de CSS errónea en Indicadores Detalle (M23)**
  * **Archivos afectados:** `modules/M23-Gestion-Indicadores/indicador-detalle.ts`
  * **Acción:** Evitar la inyección redundante de `indicador-detalle.css` cuando la página ya corre como documento standalone con el archivo CSS vinculado estáticamente.
  * **Criterio de aceptación:** Al abrir `indicador-detalle.html`, no se producen errores 404 en la consola del navegador. *(Completado: id asignado en HTML y comprobación preventiva en TS).*

- [X] **T7: Corregir inyección de CSS errónea en Registro de Accidentes (M25)**
  * **Archivos afectados:** `modules/M25-Gestion-Siniestralidad/registro-accidentes.ts`
  * **Acción:** Evitar la inyección redundante de `registro-accidentes.css` cuando el archivo ya está enlazado en el `<head>` de `registro-accidentes.html`.
  * **Criterio de aceptación:** Al abrir `registro-accidentes.html`, no se producen errores 404 en la pestaña de red de las herramientas de desarrollador.

- [X] **T8: Corregir inyección de CSS errónea en Estadística de Accidentalidad (M25)**
  * **Archivos afectados:** `modules/M25-Gestion-Siniestralidad/estadistica-accidentalidad.ts`
  * **Acción:** Evitar la inyección redundante de `estadistica-accidentalidad.css` verificando si ya existe el elemento `<link>` en el DOM.
  * **Criterio de aceptación:** Al abrir `estadistica-accidentalidad.html`, la consola permanece limpia de errores de red 404.

- [X] **T9: Asegurar la resolución de ruta en `modal-advertencia.ts`**
  * **Archivos afectados:** `src/interfaces/modal-advertencia.ts`
  * **Acción:** Ajustar la constante `MODAL_HTML_PATH` para que la petición `fetch` resuelva correctamente sin importar si la página que lo solicita se encuentra en la raíz (`/`) o en un subdirectorio modular.
  * **Criterio de aceptación:** El modal de advertencia se inyecta y visualiza sin errores de carga en cualquier vista del sistema.

---

## Bloque 3: Limpieza de Archivos Huérfanos y Vacíos (T10 - T12)

- [X] **T10: Eliminar archivos vacíos de 0 bytes en M18 (Gestión Comités)**
  * **Archivos afectados:** 
    * `modules/M18-Gestion-Comites/gestion-comites.css`
    * `modules/M18-Gestion-Comites/gestion-comites.html`
    * `modules/M18-Gestion-Comites/gestion-comites.ts`
    * `dist/modules/M18-Gestion-Comites/gestion-comites.js`
  * **Acción:** Eliminar los 4 archivos huérfanos que quedaron vacíos tras la migración a `comites-listado.*`.
  * **Criterio de aceptación:** Los archivos vacíos ya no existen en el árbol del proyecto y la compilación `npm run build` finaliza limpiamente.

- [X] **T11: Depurar o archivar prototipos preliminares en la raíz**
  * **Archivos afectados:** 
    * `borrador-matriz.html`
    * `borrador-matriz-detalle.html`
    * `borrador-matriz-detalle2.html`
  * **Acción:** Eliminar los borradores preliminares huérfanos de la raíz del proyecto.
  * **Criterio de aceptación:** La raíz del proyecto queda limpia de borradores HTML huérfanos. *(Completado: los 3 archivos fueron eliminados).*

- [X] **T12: Gestionar el directorio vacío `assets/fonts/`**
  * **Archivos afectados:** `assets/fonts/`
  * **Acción:** Eliminar la carpeta vacía o crear un archivo `.gitkeep` explicativo que documente el uso de fuentes tipográficas del sistema operativo.
  * **Criterio de aceptación:** El directorio cuenta con propósito claro o es retirado del control de versiones.

---

## Bloque 4: Refactorización y Consistencia Arquitectónica (T13 - T14)

- [X] **T13: Reubicar controladores de UI fuera de `src/interfaces/`**
  * **Archivos afectados:** 
    * `src/interfaces/modal-advertencia.ts` -> mover a `src/components/modal-advertencia.ts`
    * `src/interfaces/modal-seleccion-empresa.ts` -> mover a `src/components/modal-seleccion-empresa.ts`
    * `src/app.ts`, `src/interfaces/index.ts`
  * **Acción:** Reubicar los archivos con lógica de interfaz DOM en la carpeta `src/components/` o `src/`, actualizando todas las sentencias `import` que apunten a ellos. Mantener en `src/interfaces/` exclusivamente definiciones de tipos e interfaces de TypeScript.
  * **Criterio de aceptación:** `npm run build` y `npm run typecheck` completan con 0 errores y los modales continúan abriéndose normalmente.

- [X] **T14: Normalizar nombre del logotipo institucional sin espacios**
  * **Archivos afectados:** 
    * `assets/images/Logo Sg-sst Manager 2.jpg` -> `assets/images/logo-sg-sst-manager.jpg`
    * `index.html`, `login.html`, `register.html`, `css/auth.css`, `css/global.css`
  * **Acción:** Renombrar el archivo de imagen para eliminar los espacios en blanco y actualizar las referencias en los archivos HTML y hojas de estilo CSS.
  * **Criterio de aceptación:** La imagen del logo carga correctamente en la barra de navegación y en las pantallas de inicio de sesión y registro sin requerir codificación `%20`.

---

## Bloque 5: Accesibilidad y Sincronización de Sesión (T15 - T16)

- [X] **T15: Incorporar atributos de accesibilidad (`aria-label`) en botones de acción**
  * **Archivos afectados:** Vistas de tablas y modales en `src/`, `modules/`
  * **Acción:** Revisar botones que contienen únicamente iconos o emojis e incorporarles atributos `aria-label` descriptivos y `title` para mejorar la compatibilidad con lectores de pantalla y directrices WCAG 2.1.
  * **Criterio de aceptación:** Los botones de acciones rápidas (editar, eliminar, ver detalle, cerrar) cuentan con descripciones accesibles legibles en el DOM.

- [X] **T16: Implementar verificación de sesión activa en vistas Standalone**
  * **Archivos afectados:** 
    * `modules/M13-Gestion-Matriz-Peligros-Riesgos/matriz-detalle.ts`
    * `modules/M18-Gestion-Comites/comite-detalle.ts`
    * `modules/M21-Gestion-Comite-Convivencia/convivencia-detalle.ts`
    * `modules/M23-Gestion-Indicadores/indicador-detalle.ts`
    * `modules/M25-Gestion-Siniestralidad/registro-accidentes.ts`
    * `modules/M25-Gestion-Siniestralidad/estadistica-accidentalidad.ts`
  * **Acción:** Añadir al inicio del arranque de cada vista independiente una comprobación de `haySesionActiva()` y `verificarInactividad()`. Si la sesión no es válida, redirigir a `../../login.html`.
  * **Criterio de aceptación:** Si un usuario abre directamente una vista standalone sin una sesión activa en `localStorage`, es redirigido de inmediato a la pantalla de login.

---

## Bloque 6: Verificación y Validación Final (T17)

- [X] **T17: Validación integral del sistema**
  * **Archivos afectados:** Todos los archivos del proyecto
  * **Acción:**
    1. Ejecutar `npm run typecheck` (`tsc --noEmit`) comprobando 0 errores.
    2. Ejecutar `npm run lint` comprobando que las reglas de calidad se cumplan.
    3. Probar el flujo completo de usuario en navegador local: Login -> Selección de empresa -> Navegación en los módulos del SPA -> Apertura de las 6 vistas standalone -> Comprobación de 0 errores en la consola de JavaScript.
  * **Criterio de aceptación:** Toda la suite de herramientas pasa en verde y no se observa ninguna anomalía visual ni en consola.

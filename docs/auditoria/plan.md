# Plan de Solución y Remediación Técnica (plan.md)

**Proyecto:** SG-SST Manager (Prototipo)  
**Fecha de Planificación:** 23 de noviembre de 2026  
**Objetivo:** Definir la metodología, arquitectura de solución y procedimientos paso a paso para resolver cada uno de los 15 errores, dependencias faltantes, rutas rotas e inconsistencias detectadas en la auditoría técnica (`spec.md`).

---

## 1. Estrategia Global de Solución

La remediación se ejecutará de manera incremental y controlada, asegurando que:
1. No se rompa la compatibilidad con el navegador (ejecución ESM nativa sin bundler).
2. Se mantenga en 0 el número de errores en TypeScript con `strict: true`.
3. Se resuelva la dependencia faltante de ESLint (`typescript-eslint`) y se restaure el linting.
4. Se eliminen todas las solicitudes erróneas de red (HTTP 404) en la consola del navegador.
5. Se conserve la estructura de persistencia en `localStorage` sin alterar esquemas existentes.

El plan se divide en **cinco fases de ejecución secuencial**:

---

## 2. Fases del Plan de Remediación

### Fase 1: Dependencias, Tooling y Configuración de Calidad
**Problemas a resolver:** Errores 1, 2, 3 y 4 de `spec.md`.

* **1.1 Resolución de la Dependencia Faltante en ESLint:**
  * **Diagnóstico:** `eslint.config.mjs` utiliza `import tseslint from "typescript-eslint"`, pero el paquete no está instalado.
  * **Solución Técnica:** 
    * Adaptar `eslint.config.mjs` para emplear los plugins y parsers existentes (`@typescript-eslint/parser` y `@typescript-eslint/eslint-plugin`) o instalar el paquete unificado `typescript-eslint` mediante `npm install -D typescript-eslint`.
    * Garantizar que la ejecución de `npx eslint .` sea limpia y exitosa.
* **1.2 Incorporación de Scripts Estándar en `package.json`:**
  * Agregar los siguientes scripts en la sección `"scripts"`:
    * `"lint": "eslint ."`
    * `"lint:fix": "eslint . --fix"`
    * `"typecheck": "tsc --noEmit"`
    * `"format": "prettier --write ."`
    * `"format:check": "prettier --check ."`
* **1.3 Portabilidad del Script `"start"` en Windows:**
  * Sustituir `"npm run watch & npx serve ."` por un script portable o documentar el flujo seguro de dos terminales para evitar bloqueos por el operador Unix `&` en PowerShell/CMD.
* **1.4 Eliminación de Dependencia Redundante:**
  * Remover `"xlsx": "^0.18.5"` de `dependencies` en `package.json` y actualizar `package-lock.json`, ya que la exportación está resuelta mediante el generador nativo en `src/exportar-excel.ts`.

---

### Fase 2: Corrección de Rutas Rotas e Inyección de CSS (Eliminación de Errores 404)
**Problemas a resolver:** Errores 5, 6, 7, 8 y 9 de `spec.md`.

* **2.1 Análisis de la Falla:**
  * Las páginas standalone (`convivencia-detalle.html`, `indicador-detalle.html`, `registro-accidentes.html`, `estadistica-accidentalidad.html`) ya enlazan su respectivo CSS estáticamente en la cabecera HTML mediante rutas relativas válidas (ej. `<link rel="stylesheet" href="convivencia-detalle.css" />`).
  * Los archivos TypeScript correspondientes intentan inyectar dinámicamente un `<link>` con `href="modules/.../archivo.css"`. Al estar la página abierta directamente en esa subcarpeta, el navegador busca dentro de la misma subcarpeta, provocando un error 404 y duplicando el elemento `<link>` en el DOM.
* **2.2 Solución:**
  * En cada uno de los archivos controladores TypeScript:
    1. `modules/M21-Gestion-Comite-Convivencia/convivencia-detalle.ts`
    2. `modules/M23-Gestion-Indicadores/indicador-detalle.ts`
    3. `modules/M25-Gestion-Siniestralidad/registro-accidentes.ts`
    4. `modules/M25-Gestion-Siniestralidad/estadistica-accidentalidad.ts`
  * Modificar la función que inyecta el CSS para que verifique si el estilo ya existe en el DOM antes de intentar insertarlo, evitando inyecciones de rutas absolutas o descontextualizadas.
* **2.3 Protección en `src/interfaces/modal-advertencia.ts`:**
  * Sustituir la ruta estática `const MODAL_HTML_PATH = 'modal-advertencia.html'` por una ruta absoluta o contextual respecto a la raíz del sitio, previniendo fallos al invocar el modal desde vistas anidadas.

---

### Fase 3: Limpieza de Archivos Huérfanos y Vacíos
**Problemas a resolver:** Errores 10 y 11 de `spec.md`.

* **3.1 Eliminación de Archivos Vacíos de 0 bytes en M18:**
  * Eliminar de forma segura los archivos obsoletos:
    * `modules/M18-Gestion-Comites/gestion-comites.css`
    * `modules/M18-Gestion-Comites/gestion-comites.html`
    * `modules/M18-Gestion-Comites/gestion-comites.ts`
    * `dist/modules/M18-Gestion-Comites/gestion-comites.js`
  * Confirmar que `src/app.ts` mantenga el mapeo `'M18-Gestion-Comites': 'comites-listado'`.
* **3.2 Limpieza del Directorio `assets/fonts/`:**
  * Eliminar la carpeta vacía o crear un `.gitkeep` explicativo que documente el uso de fuentes tipográficas nativas del sistema (`Segoe UI`, `Roboto`).

---

### Fase 4: Reorganización y Consistencia Arquitectónica
**Problemas a resolver:** Errores 12 y 13 de `spec.md`.

* **4.1 Reubicación de Controladores de UI fuera de `src/interfaces/`:**
  * `modal-advertencia.ts` y `modal-seleccion-empresa.ts` contienen manipulación directa del DOM y no son contratos de tipos.
  * **Plan de refactorización:**
    1. Reubicarlos hacia `src/components/` o `src/`.
    2. Actualizar las sentencias `import` en `src/app.ts` y demás consumidores.
    3. Recompilar con `tsc` y asegurar que se mantengan en 0 los errores de compilación.
* **4.2 Normalización de Nombres de Archivos en `assets/`:**
  * Renombrar `assets/images/Logo Sg-sst Manager 2.jpg` a un formato sin espacios (ej. `logo-sg-sst-manager.jpg`).
  * Actualizar las referencias correspondientes en `index.html`, `login.html`, `register.html` y hojas de estilo CSS.

---

### Fase 5: Accesibilidad (A11y), Semántica y Sincronización de Sesión
**Problemas a resolver:** Errores 14 y 15 de `spec.md`.

* **5.1 Accesibilidad en Botones Interactivos:**
  * Identificar botones que contienen únicamente iconos o emojis (en tablas, modales y barras de herramientas) e incorporarles atributos `aria-label` descriptivos y `title` (ej. `aria-label="Editar usuario"`, `aria-label="Cerrar modal"`).
* **5.2 Sincronización de Sesión en Páginas Standalone:**
  * Incorporar al arranque de cada vista independiente una comprobación de `haySesionActiva()` y `verificarInactividad()`. Si la sesión ha expirado en la pestaña principal, redirigir a `../../login.html`.

---

## 3. Validación Final y Verificación Cruzada
* Ejecutar la compilación estricta de TypeScript: `npm run typecheck` (`tsc --noEmit`).
* Ejecutar el análisis estático de código: `npm run lint` (`eslint .`).
* Ejecutar el formateador de código: `npm run format:check` (`prettier --check .`).
* Probar la navegación completa en el navegador asegurando cero errores 404 de CSS en consola.

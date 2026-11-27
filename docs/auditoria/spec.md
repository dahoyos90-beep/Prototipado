# Especificación Técnica y Diagnóstico de Auditoría (spec.md)

**Proyecto:** SG-SST Manager (Prototipo)  
**Fecha de Auditoría:** 23 de noviembre de 2026  
**Entorno de Ejecución:** Node.js v24.18.0 / Windows (PowerShell)  
**Estado de Dependencias:** Verificado mediante `npm install` (árbol sincronizado).  
**Objetivo:** Análisis integral de la arquitectura, tecnologías, inventario de archivos HTML vigentes y catálogo exhaustivo de inconsistencias, dependencias faltantes, errores técnicos y oportunidades de mejora sin alterar el código fuente.

---

## 1. Resumen Ejecutivo y Estado General

El proyecto **SG-SST Manager** es un prototipo funcional avanzado para la administración del Sistema de Gestión de la Seguridad y Salud en el Trabajo (SG-SST), estructurado bajo la normativa legal colombiana (Decreto 1072 de 2015, Resolución 0312 de 2019, Guía GTC-45 y Resolución 3461 de 2025 para comités de convivencia).

### Diagnóstico General:
* **Estado de Dependencias (`npm install`):** Se ejecutó `npm install` completando la sincronización de paquetes declarados en `package.json`. No obstante, el linter sigue bloqueado debido a una **dependencia no declarada** que el archivo de configuración requiere (`typescript-eslint`).
* **Compilación TypeScript:** Exitosa sin errores en modo estricto (`tsc --noEmit` finaliza con código 0). Todos los módulos usan importaciones explícitas con extensión `.js`, permitiendo ejecución nativa en navegadores modernos bajo módulos ECMAScript (ESM).
* **Herramientas de Calidad (ESLint):** **Falla crítica**. La configuración actual (`eslint.config.mjs`) no puede ejecutarse debido a una discrepancia entre la versión instalada de ESLint (v8.57.1) y la configuración plana (*flat config*) con el paquete faltante `typescript-eslint`.
* **Arquitectura de Navegación:** Modelo híbrido. Combina una aplicación de página única (**SPA Shell**) controlada por `index.html` y `src/app.ts` (que carga dinámicamente fragmentos HTML e inicializa scripts en `#module-container`), con **páginas independientes (Standalone)** abiertas en pestañas nuevas mediante `window.open(..., '_blank')` para vistas de detalle y matrices.
* **Integridad de Recursos y Rutas:** Se detectaron **rutas rotas (errores HTTP 404)** al abrir vistas independientes debido a la inyección redundante y descontextualizada de hojas de estilo CSS desde TypeScript.
* **Deuda Técnica y Archivos Huérfanos:** Tras la eliminación de los borradores preliminares de la raíz, persisten archivos vacíos (0 bytes) en `modules/M18-Gestion-Comites/` y componentes con lógica de interfaz ubicados erróneamente en carpetas destinadas exclusivamente a contratos de tipos (`src/interfaces/`).

---

## 2. Stack Tecnológico, Librerías y Dependencias

### 2.1 Tecnologías Principales
* **Lenguaje:** [TypeScript](https://www.typescriptlang.org/) versión `5.9.3`, configurado con estándar `ES2020` tanto en `target` como en `module`.
* **Motor de Estilos:** [CSS3](https://developer.mozilla.org/es/docs/Web/CSS) puro y nativo, implementando variables CSS (Custom Properties), CSS Grid, Flexbox y diseño *Mobile First*. No utiliza frameworks externos (Bootstrap, Tailwind, etc.).
* **Estructura:** [HTML5](https://developer.mozilla.org/es/docs/Web/HTML) semántico modular (27 archivos activos).
* **Paradigma de Ejecución:** Módulos ESM nativos en el navegador (`<script type="module">`). No utiliza empaquetadores (*bundlers* como Webpack, Vite o Rollup); el navegador resuelve directamente los archivos JavaScript transpilados en la carpeta `dist/`.
* **Persistencia:** Almacenamiento local mediante `localStorage` con envolturas tipadas (*Storage Helpers*) implementadas en `src/storage.ts`.

### 2.2 Árbol de Dependencias Verificado (`npm ls`)

```text
sg-sst-manager@1.0.0
+-- @eslint/js@9.39.5
+-- @types/node@22.20.1
+-- @typescript-eslint/eslint-plugin@7.18.0
+-- @typescript-eslint/parser@7.18.0
+-- eslint-config-prettier@9.1.2
+-- eslint-plugin-prettier@5.5.6
+-- eslint@8.57.1
+-- globals@15.15.0
+-- prettier@3.9.6
+-- typescript@5.9.3
`-- xlsx@0.18.5
```

#### Análisis de Dependencias y Paquetes Faltantes:
1. **`typescript-eslint` (Dependencia Faltante Crítica):**  
   El archivo `eslint.config.mjs` contiene la línea `import tseslint from "typescript-eslint";`. Al no estar declarado en `package.json` ni existir en `node_modules`, la ejecución de `npx eslint .` arroja inmediatamente `Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'typescript-eslint'`.
2. **`xlsx: ^0.18.5` (Dependencia Fantasma/Innecesaria):**  
   Aunque está instalada en `dependencies`, el código fuente **no la utiliza**. Inicialmente se intentó importar en los módulos de siniestralidad, pero al no contar con un empaquetador para resolver el módulo en el navegador, el equipo desarrolló un generador XML/HTML nativo en `src/exportar-excel.ts` con extensión `.xls`.
3. **`eslint: ^8.57.0` vs `@eslint/js: ^9.9.1` (Conflicto de Versiones):**  
   Existe una mezcla entre el motor de ESLint v8 y configuraciones oficiales de ESLint v9, lo que causa fallas en la resolución del formato plano si no se estandariza el entorno.

### 2.3 Configuración del Compilador (`tsconfig.json`)
* `target: "ES2020"` y `module: "ES2020"`: Emite sintaxis moderna de ECMAScript.
* `moduleResolution: "bundler"`: Permite resolver importaciones que incluyen extensiones `.js` mientras se redacta TypeScript.
* `strict: true`: Habilita verificaciones rigurosas de tipos (`noImplicitAny`, `strictNullChecks`, etc.).
* `outDir: "./dist"` y `rootDir: "./"`: Refleja fielmente la estructura de directorios (`src/` -> `dist/src/`, `modules/` -> `dist/modules/`).

---

## 3. Estructura y Arquitectura del Proyecto

```
Prototipado/
├── .gitignore
├── .prettierrc
├── README.md
├── package.json
├── package-lock.json
├── tsconfig.json
├── eslint.config.mjs
├── index.html                           # Shell principal SPA
├── login.html                           # Vista de inicio de sesión
├── register.html                        # Vista de registro de usuario
├── notificaciones.html                  # Fragmento de panel de notificaciones
├── modal-advertencia.html               # Fragmento modal de cambios sin guardar
├── assets/
│   ├── fonts/                           # Directorio vacío
│   └── images/
│       └── Logo Sg-sst Manager 2.jpg    # Logotipo institucional
├── css/
│   ├── auth.css                         # Estilos para login y registro
│   ├── global.css                       # Variables CSS, reset, layout SPA
│   └── components/
│       ├── buttons.css                  # Variantes de botones y estados
│       ├── forms.css                    # Grupos de formularios, inputs, validación
│       ├── modals.css                   # Modales genéricos y animaciones
│       ├── modal-seleccion-empresa.css  # Estilos del modal de selección
│       ├── notificaciones.css           # Estilos de campana, panel y toasts
│       └── tables.css                   # Tablas responsivas e interactivas
├── src/
│   ├── app.ts                           # Orquestador del Shell SPA
│   ├── auth.ts                          # Control de autenticación y roles
│   ├── session-manager.ts               # Sesión activa, timeout y empresa
│   ├── storage.ts                       # Repositorio centralizado de datos
│   ├── utils.ts                         # Utilidades DOM, fechas y cadenas
│   ├── validators.ts                    # Reglas de validación de formularios
│   ├── advertencia-cambios.ts           # Interceptor de navegación sin guardar
│   ├── exportar-excel.ts                # Generador de hojas de cálculo .xls
│   ├── notificaciones.ts                # Lógica del motor de alertas
│   ├── notificaciones-ui.ts             # Renderizado DOM de notificaciones
│   ├── login.ts                         # Controlador de login.html
│   ├── register.ts                      # Controlador de register.html
│   ├── comite-utils.ts                  # Lógica común para COPASST / Vigía
│   ├── convivencia-utils.ts             # Lógica y plazos de Convivencia Laboral
│   ├── indicadores-utils.ts             # Algoritmos de cálculo de indicadores
│   ├── matriz-utils.ts                  # Algoritmos GTC-45
│   ├── ausentismo-utils.ts              # Fórmulas de tasas de ausentismo
│   ├── siniestralidad-utils.ts          # Cálculos IFAT, ISAT, ILI y HHT
│   └── interfaces/                      # Contratos TypeScript (e intrusiones de UI)
│       ├── index.ts                     # Re-exportador central de tipos
│       ├── IUsuario.ts, IEmpresa.ts...  # Modelos de dominio
│       ├── modal-advertencia.ts         # [Anomalía] Lógica DOM de modal
│       └── modal-seleccion-empresa.ts   # [Anomalía] Lógica DOM de modal
├── modules/                             # Módulos funcionales del SG-SST
│   ├── M01-Gestion-Usuarios/
│   ├── M02-Gestion-Empresas/
│   ├── M03-Dashboard/
│   ├── M10-Gestion-Condiciones-Salud/
│   ├── M11-Gestion-Perfil-Afiliaciones/
│   ├── M12-Gestion-Peligros/
│   ├── M13-Gestion-Matriz-Peligros-Riesgos/
│   ├── M17-Plan-Trabajo-Capacitacion/
│   ├── M18-Gestion-Comites/
│   ├── M21-Gestion-Comite-Convivencia/
│   ├── M23-Gestion-Indicadores/
│   ├── M24-Gestion-Ausentismo/
│   └── M25-Gestion-Siniestralidad/
└── dist/                                # Código JavaScript generado por tsc
```

---

## 4. Análisis Detallado de Cada Archivo HTML (Inventario Vigente: 27 Archivos)

Los 27 archivos `.html` se clasifican en cuatro categorías funcionales dentro de la arquitectura:

### 4.1 Vistas Principales y Autenticación (Documentos Completos)
1. **`index.html`**
   * **Tipo:** Documento HTML5 completo.
   * **Función:** Shell principal de la SPA. Define el Header institucional (con logo, datos de empresa activa, usuario y campana de notificaciones), el Menú lateral de navegación con atributos `data-modulo`, y el contenedor dinámico `<main id="app-main"><section id="module-container">`.
   * **Scripts:** Carga `dist/src/app.js` como módulo principal.
   * **Estilos:** Carga `css/global.css`, `buttons.css`, `forms.css`, `tables.css`, `modals.css`, `modal-seleccion-empresa.css` y `notificaciones.css`.
2. **`login.html`**
   * **Tipo:** Documento HTML5 completo.
   * **Función:** Pantalla de autenticación. Permite ingresar con credenciales o seleccionar cuentas predefinidas para pruebas (Profesional SST o Empresa).
   * **Scripts:** Carga `dist/src/login.js`.
   * **Estilos:** Carga `css/global.css`, `buttons.css`, `forms.css` y `css/auth.css`.
3. **`register.html`**
   * **Tipo:** Documento HTML5 completo.
   * **Función:** Formulario de registro público de usuarios y asignación de rol. Valida contraseñas complejas, formato de correo y datos de contacto.
   * **Scripts:** Carga `dist/src/register.js`.
   * **Estilos:** Carga `css/global.css`, `buttons.css`, `forms.css` y `css/auth.css`.

### 4.2 Fragmentos Dinámicos Reutilizables (Inyectados en el DOM)
4. **`modal-advertencia.html`**
   * **Tipo:** Fragmento HTML (sin DOCTYPE ni encabezados).
   * **Función:** Estructura del modal de confirmación cuando existen cambios sin guardar en formularios.
   * **Inyección:** Descargado vía `fetch('modal-advertencia.html')` e inyectado al final del `<body>` por `src/interfaces/modal-advertencia.ts`.
5. **`notificaciones.html`**
   * **Tipo:** Fragmento HTML.
   * **Función:** Contiene el contenedor del botón de campana, el panel desplegable de notificaciones y el contenedor de alertas flotantes (*toasts*).
   * **Inyección:** Descargado vía `fetch('notificaciones.html')` e integrado por `src/notificaciones-ui.ts`.

### 4.3 Fragmentos de Módulos SPA (Cargados en `#module-container`)
Fragmentos inyectados dinámicamente mediante `cargarModulo()` en `src/app.ts`.

6. **`modules/M01-Gestion-Usuarios/gestion-usuarios.html`**
   * **Función:** CRUD de usuarios, asignación de licencias SST, activación/inactivación y vinculación a empresas.
   * **Controlador JS:** `dist/modules/M01-Gestion-Usuarios/gestion-usuarios.js`.
7. **`modules/M02-Gestion-Empresas/gestion-empresas.html`**
   * **Función:** Registro y administración de empresas clientes, selección de ARL, clase de riesgo (I-V), sector económico y sedes.
   * **Controlador JS:** `dist/modules/M02-Gestion-Empresas/gestion-empresas.js`.
8. **`modules/M03-Dashboard/dashboard.html`**
   * **Función:** Panel de control principal con tarjetas métricas, resumen de cumplimiento de planes, comités activos y accesos directos.
   * **Controlador JS:** `dist/modules/M03-Dashboard/dashboard.js`.
9. **`modules/M10-Gestion-Condiciones-Salud/condiciones-salud.html`**
   * **Función:** Registro de Evaluaciones Médicas Ocupacionales (EMO), control de restricciones laborales y seguimiento epidemiológico.
   * **Controlador JS:** `dist/modules/M10-Gestion-Condiciones-Salud/condiciones-salud.js`.
10. **`modules/M11-Gestion-Perfil-Afiliaciones/perfil-afiliaciones.html`**
    * **Función:** Encuesta sociodemográfica de trabajadores y verificación de soportes de afiliación a EPS, ARL, AFP y Caja de Compensación.
    * **Controlador JS:** `dist/modules/M11-Gestion-Perfil-Afiliaciones/perfil-afiliaciones.js`.
11. **`modules/M12-Gestion-Peligros/gestion-peligros.html`**
    * **Función:** Encuesta de auto-reporte de condiciones de trabajo y catálogo interactivo de peligros clasificados según GTC-45.
    * **Controlador JS:** `dist/modules/M12-Gestion-Peligros/gestion-peligros.js`.
12. **`modules/M13-Gestion-Matriz-Peligros-Riesgos/matriz-listado.html`**
    * **Función:** Listado de matrices de riesgo por empresa, estado de actualización, opciones de duplicar y enlace a la vista detallada.
    * **Controlador JS:** `dist/modules/M13-Gestion-Matriz-Peligros-Riesgos/matriz-listado.js`.
13. **`modules/M17-Plan-Trabajo-Capacitacion/plan-trabajo-capacitacion.html`**
    * **Función:** Contenedor con selector de pestañas para alternar entre el Plan Anual de Trabajo y el Plan de Capacitación.
    * **Controlador JS:** `dist/modules/M17-Plan-Trabajo-Capacitacion/plan-trabajo-capacitacion.js`.
14. **`modules/M17-Plan-Trabajo-Capacitacion/plan-trabajo.html`**
    * **Función:** Cronograma mensual valorado del Plan de Trabajo (PHVA), asignación de responsables y seguimiento presupuestal.
    * **Controlador JS:** `dist/modules/M17-Plan-Trabajo-Capacitacion/plan-trabajo.js`.
15. **`modules/M17-Plan-Trabajo-Capacitacion/plan-capacitacion.html`**
    * **Función:** Programación de capacitaciones en SST, control de coberturas, horas-hombre formadas y evaluación de eficacia.
    * **Controlador JS:** `dist/modules/M17-Plan-Trabajo-Capacitacion/plan-capacitacion.js`.
16. **`modules/M18-Gestion-Comites/comites-listado.html`**
    * **Función:** Vista de consulta y creación de COPASST o Vigías en SST según número de trabajadores.
    * **Controlador JS:** `dist/modules/M18-Gestion-Comites/comites-listado.js`.
17. **`modules/M21-Gestion-Comite-Convivencia/convivencia-listado.html`**
    * **Función:** Listado y monitoreo de Comités de Convivencia Laboral, estado de conformación y alertas de quejas activas.
    * **Controlador JS:** `dist/modules/M21-Gestion-Comite-Convivencia/convivencia-listado.js`.
18. **`modules/M23-Gestion-Indicadores/indicadores-dashboard.html`**
    * **Función:** Tablero de mando con indicadores mínimos del SG-SST (Estructura, Proceso, Resultado) exigidos por el Decreto 1072/2015.
    * **Controlador JS:** `dist/modules/M23-Gestion-Indicadores/indicadores-dashboard.js`.
19. **`modules/M24-Gestion-Ausentismo/ausentismo.html`**
    * **Función:** Registro de incapacidades médicas, licencias, permisos y cálculo automático de días cargados e índices de ausentismo.
    * **Controlador JS:** `dist/modules/M24-Gestion-Ausentismo/ausentismo.js`.
20. **`modules/M25-Gestion-Siniestralidad/gestion-siniestralidad.html`**
    * **Función:** Centro de mando de siniestralidad con accesos directos al registro de accidentes y al consolidado estadístico.
    * **Controlador JS:** `dist/modules/M25-Gestion-Siniestralidad/gestion-siniestralidad.js`.

### 4.4 Vistas Independientes / Standalone (Pestaña Completa `_blank`)
21. **`modules/M13-Gestion-Matriz-Peligros-Riesgos/matriz-detalle.html`**
    * **Función:** Editor exhaustivo de la Matriz GTC-45. Permite parametrizar zonas, actividades, controles existentes, evaluación matemática del riesgo e intervenciones.
    * **Controlador JS:** `../../dist/modules/M13-Gestion-Matriz-Peligros-Riesgos/matriz-detalle.js`.
22. **`modules/M18-Gestion-Comites/comite-detalle.html`**
    * **Función:** Gestión integral del ciclo de vida del COPASST/Vigía: conformación, actas periódicas, compromisos y cierre.
    * **Controlador JS:** `../../dist/modules/M18-Gestion-Comites/comite-detalle.js`.
23. **`modules/M21-Gestion-Comite-Convivencia/convivencia-detalle.html`**
    * **Función:** Plataforma de acoso laboral según Res. 3461/2025: recepción de quejas, citaciones confidenciales, mesas de diálogo y planes de mejora.
    * **Controlador JS:** `../../dist/modules/M21-Gestion-Comite-Convivencia/convivencia-detalle.js`.
24. **`modules/M23-Gestion-Indicadores/indicador-detalle.html`**
    * **Función:** Ficha técnica pormenorizada de cada indicador: fórmula matemática, meta, periodicidad, semaforización y gráfica de tendencia.
    * **Controlador JS:** `../../dist/modules/M23-Gestion-Indicadores/indicador-detalle.js`.
25. **`modules/M25-Gestion-Siniestralidad/registro-accidentes.html`**
    * **Función:** Formulario de caracterización detallada de incidentes y accidentes de trabajo (tipo de lesión, agente de daño, días perdidos, investigación).
    * **Controlador JS:** `../../dist/modules/M25-Gestion-Siniestralidad/registro-accidentes.js`.
26. **`modules/M25-Gestion-Siniestralidad/estadistica-accidentalidad.html`**
    * **Función:** Matriz anual de horas hombre trabajadas (HHT), cálculo automático de IFAT, ISAT e ILI, y exportación a formatos compatibles con Excel.
    * **Controlador JS:** `../../dist/modules/M25-Gestion-Siniestralidad/estadistica-accidentalidad.js`.

### 4.5 Archivos Huérfanos y Vacíos
27. **`modules/M18-Gestion-Comites/gestion-comites.html`**
    * **Estado:** Archivo de 0 bytes (completamente vacío). Deuda técnica resultante de la transición a `comites-listado.html`.

---

## 5. Catálogo Completo de Errores e Inconsistencias Detectadas

### Categoría 1: Dependencias Faltantes y Errores Críticos de Herramientas
1. **Dependencia Faltante en ESLint (`ERR_MODULE_NOT_FOUND`):**
   * **Descripción:** `eslint.config.mjs` realiza `import tseslint from "typescript-eslint"`, pero dicho paquete no está declarado en `package.json` ni se instala con `npm install`.
2. **Ausencia de Scripts Esenciales en `package.json`:**
   * **Descripción:** No existen scripts para `lint`, `format` ni `typecheck` (`tsc --noEmit`).
3. **Script `"start"` Incompatible con Windows:**
   * **Descripción:** `"start": "npm run watch & npx serve ."` utiliza el operador `&` de bifurcación Unix, produciendo bloqueo o fallo sintáctico en PowerShell/CMD.
4. **Dependencia Redundante (`xlsx`):**
   * **Descripción:** `"xlsx": "^0.18.5"` sigue instalada en `dependencies`, a pesar de que el código utiliza generación nativa en `src/exportar-excel.ts`.

### Categoría 2: Rutas Rotas e Inyección Duplicada de CSS (Error 404 en Navegador)
5. **Ruta Rota en `M21-Gestion-Comite-Convivencia/convivencia-detalle.ts`:**
   * **Descripción:** Inyección dinámica de `modules/M21-Gestion-Comite-Convivencia/convivencia-detalle.css` dentro de una página que ya corre dentro de esa subcarpeta, provocando un error HTTP 404 en la consola y duplicación de hojas de estilo.
6. **Ruta Rota en `M23-Gestion-Indicadores/indicador-detalle.ts`:**
   * **Descripción:** Inyección dinámica de `modules/M23-Gestion-Indicadores/indicador-detalle.css` que causa un error 404 idéntico.
7. **Ruta Rota en `M25-Gestion-Siniestralidad/registro-accidentes.ts`:**
   * **Descripción:** Inyección dinámica de `modules/M25-Gestion-Siniestralidad/registro-accidentes.css` que causa un error 404 idéntico.
8. **Ruta Rota en `M25-Gestion-Siniestralidad/estadistica-accidentalidad.ts`:**
   * **Descripción:** Inyección dinámica de `modules/M25-Gestion-Siniestralidad/estadistica-accidentalidad.css` que causa un error 404 idéntico.
9. **Ruta Relativa en `src/interfaces/modal-advertencia.ts`:**
   * **Descripción:** `fetch('modal-advertencia.html')` asume que la URL base es la raíz del servidor web, fallando con 404 si es invocada desde cualquier ruta modular profunda.

### Categoría 3: Archivos Huérfanos y Deuda Técnica
10. **Trío de Archivos Vacíos de 0 bytes en `M18-Gestion-Comites`:**
    * `modules/M18-Gestion-Comites/gestion-comites.css` (0 bytes).
    * `modules/M18-Gestion-Comites/gestion-comites.html` (0 bytes).
    * `modules/M18-Gestion-Comites/gestion-comites.ts` (0 bytes).
    * `dist/modules/M18-Gestion-Comites/gestion-comites.js` (compilado vacío de 0 bytes).
11. **Directorio Vacío Sin Uso:**
    * `assets/fonts/` vacío sin tipografías locales ni reglas `@font-face`.

### Categoría 4: Inconsistencias Arquitectónicas
12. **Ubicación Inadecuada de Lógica UI en `src/interfaces/`:**
    * `src/interfaces/modal-advertencia.ts` y `src/interfaces/modal-seleccion-empresa.ts` manipulan nodos del DOM y eventos, violando la separación de responsabilidades al encontrarse en la carpeta reservada para contratos TypeScript.
13. **Espacios en Blanco en Nombres de Recursos:**
    * `assets/images/Logo Sg-sst Manager 2.jpg` contiene espacios en el nombre, dificultando el manejo de rutas URL en despliegues estrictos.

### Categoría 5: Accesibilidad (A11y) y Calidad Semántica
14. **Botones de Acción Sin Etiquetado Accesible:**
    * En diversas tablas y modales generados dinámicamente, se detectan botones que solo contienen iconos o emojis sin atributos `aria-label` o `title`.
15. **Desconexión de Sesión en Vistas Standalone:**
    * Las páginas abiertas en pestañas nuevas mediante `window.open` no sincronizan el control de inactividad de sesión de `session-manager.ts`.

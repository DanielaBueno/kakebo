# 家計簿 Kakebo — Documentación del Proyecto

> Aplicación personal de presupuesto consciente inspirada en el método japonés Kakebo (家計簿), creada en 1904 por Hani Motoko. Su filosofía central es que el acto de **registrar manualmente** cada gasto genera una conciencia financiera que ningún automatismo puede sustituir.

---

## Tabla de contenido

1. [¿Qué es el proyecto?](#qué-es-el-proyecto)
2. [Funcionalidades](#funcionalidades)
3. [Herramientas y tecnologías](#herramientas-y-tecnologías)
4. [Arquitectura](#arquitectura)
5. [Los 4 pilares del Kakebo](#los-4-pilares-del-kakebo)
6. [Decisiones de diseño](#decisiones-de-diseño)
7. [Control de versiones](#control-de-versiones)
8. [Instalación en el celular](#instalación-en-el-celular)

---

## ¿Qué es el proyecto?

**Kakebo App** es una aplicación web de uso personal, mobile-first y 100% offline, para registrar ingresos, gastos, planificar presupuestos mensuales y reflexionar sobre los hábitos financieros. Está construida como un único archivo HTML autocontenido que funciona sin conexión a internet y guarda todos los datos localmente en el dispositivo del usuario.

El proyecto nació de la necesidad de tener una herramienta digital que respete la filosofía del kakebo tradicional: sin automatizaciones bancarias, sin gamificación vacía y sin dependencia de servidores externos. **Los datos son del usuario y viven en su dispositivo.**

---

## Funcionalidades

### Dashboard principal
- Visualización del balance mensual (ingresos − gastos) con indicador de color positivo/negativo.
- Tarjetas de resumen por cada uno de los 4 pilares de gasto con barra de progreso frente al presupuesto definido.
- Listado de los últimos movimientos del mes.
- Navegación entre meses pasados para consultar histórico.
- Barra de progreso hacia la meta de ahorro mensual.

### Registro de movimientos
- Formulario rápido para añadir gastos e ingresos con campo de importe, categoría, descripción y fecha.
- **Pausa consciente**: al registrar un gasto en la categoría "Deseos", la app interrumpe el flujo y pregunta `¿Lo necesitas realmente?` antes de confirmar. Esta fricción intencional es la esencia del método Kakebo.
- Moneda configurada en **pesos colombianos (COP)** con formato local (`$ 150.000`).

### Listado y filtros
- Vista de todos los movimientos del mes con filtros por tipo (ingresos/gastos) y por cada pilar de categoría.
- Opción de eliminar cualquier movimiento individual.

### Estadísticas
- Gráfico de dona con la distribución porcentual de gastos por pilar.
- Gráfico de tendencia de los últimos 6 meses comparando ingresos vs. gastos.
- Tabla de resumen mensual con progreso hacia la meta de ahorro.

### Planificación mensual
- Definición de ingreso esperado y meta de ahorro antes de que empiece el mes.
- Asignación de presupuesto individual para cada uno de los 4 pilares.
- Indicador visual de exceso o cumplimiento del presupuesto por pilar.

### Reflexión de cierre
- Las 4 preguntas clásicas del Kakebo al cerrar cada mes:
  1. ¿Cuánto dinero tenía disponible?
  2. ¿Cuánto dinero gasté realmente?
  3. ¿Cuánto dinero ahorré?
  4. ¿Qué podría mejorar el mes que viene?
- Las respuestas se guardan por mes y son consultables en cualquier momento.

---

## Herramientas y tecnologías

| Capa | Tecnología | Versión | Rol |
|---|---|---|---|
| Estructura | HTML5 | — | Esqueleto de la aplicación |
| Estilos | CSS3 (Custom Properties) | — | Diseño, temas, animaciones |
| Lógica | JavaScript (ES2020) | — | Toda la lógica de negocio |
| Persistencia | `localStorage` (Web API) | — | Almacenamiento offline en el dispositivo |
| Internacionalización | `Intl.NumberFormat` (Web API) | — | Formato de moneda COP |
| Tipografía | Georgia / System font stack | — | Sin dependencia de Google Fonts |
| Empaquetado | Archivo `.html` único | — | Sin bundler, sin dependencias externas |

### Decisión sobre el stack

La aplicación fue intencionalmente construida **sin frameworks ni librerías externas** (sin React, sin Vue, sin Tailwind, sin npm). Esto garantiza:

- **Cero dependencias**: el archivo funciona tal cual, hoy y en 10 años.
- **Tamaño mínimo**: todo el código cabe en un único archivo liviano.
- **Privacidad total**: ningún recurso se carga desde servidores de terceros.
- **Portabilidad máxima**: se copia, se comparte, se abre. Sin instalación.

---

## Arquitectura

```
kakebo.html
│
├── <style>          → Todos los estilos (CSS variables, layout, componentes)
│
├── <body>
│   ├── #p-home      → Página: Dashboard mensual
│   ├── #p-add       → Página: Formulario de nuevo movimiento
│   ├── #p-log       → Página: Listado y filtros
│   ├── #p-stats     → Página: Estadísticas y gráficas
│   ├── #p-plan      → Página: Planificación + Reflexión
│   ├── #pause-screen→ Overlay: Pausa consciente
│   └── <nav>        → Barra de navegación inferior
│
└── <script>
    ├── Datos        → load(), save(), localStorage
    ├── Estado       → curYear, curMonth, curTab, curSeg
    ├── Navegación   → goTab(), changeMonth(), setSeg()
    ├── Renderizado  → renderHome(), renderLog(), renderStats(), renderPlan()
    ├── Formulario   → setType(), setCat(), submitTx(), doSaveTx()
    └── Utilidades   → fmt(), fmtDate(), esc(), showToast()
```

### Flujo de datos

```
Usuario interactúa
       ↓
  Función JS actualiza array en memoria (transactions / plans / reflections)
       ↓
  save() → localStorage.setItem()   [persiste en el dispositivo]
       ↓
  renderPage() → innerHTML reescrito con nuevos datos
```

---

## Los 4 pilares del Kakebo

| Pilar | Emoji | Descripción | Color |
|---|---|---|---|
| **Necesidades** | 🏠 | Gastos esenciales: alimentación, vivienda, transporte, salud | Verde |
| **Deseos** | 🛍️ | Gastos opcionales: ropa, restaurantes, entretenimiento | Rojo |
| **Cultura** | 📚 | Educación, libros, cursos, museos, crecimiento personal | Azul |
| **Imprevistos** | ⚡ | Gastos inesperados no planificados | Marrón |

---

## Decisiones de diseño

**Sin conexión bancaria automática.** En el Kakebo tradicional, escribir cada gasto a mano es deliberado. La fricción de registrar manualmente genera conciencia. Conectar con el banco destruiría ese efecto.

**Sin gamificación.** No hay puntos, insignias ni rachas. El objetivo es la reflexión honesta, no la adicción a la app.

**Pausa consciente en Deseos.** Al intentar registrar un gasto en la categoría "Deseos", la app muestra una pantalla de pausa que pregunta si el gasto es realmente necesario. Esta interrupción deliberada es el corazón del método.

**Datos locales.** Todo vive en `localStorage` del navegador del dispositivo. No hay servidor, no hay cuenta, no hay términos de servicio. El usuario tiene control absoluto de su información.

**Un solo archivo.** Se eligió el modelo de archivo único `.html` para maximizar la portabilidad. Se puede enviar por WhatsApp, guardar en Drive, o abrir desde cualquier explorador de archivos sin configurar nada.

---

## Control de versiones

### `v1.0.0` — 2026-04-08 — Versión inicial (React/JSX)
**Tipo:** Release mayor  
**Plataforma:** Artefacto interactivo (Claude.ai)

Primera versión funcional de la aplicación construida como componente React con JSX. Incluye todas las vistas principales y lógica de negocio completa.

**Incluye:**
- Dashboard mensual con balance, categorías y movimientos recientes
- Formulario de registro de gastos e ingresos
- Listado de movimientos con filtros por categoría
- Página de estadísticas con gráfico de dona y tendencia de 6 meses
- Planificación mensual con presupuesto por pilar
- Reflexión de cierre con las 4 preguntas clásicas del Kakebo
- Pausa consciente al registrar gastos en "Deseos"
- Persistencia de datos via `window.storage` (API del artefacto)
- Moneda: EUR (€)
- Navegación inferior mobile-first
- Soporte de historial por mes

---

### `v1.1.0` — 2026-04-08 — Cambio de moneda
**Tipo:** Release menor  
**Plataforma:** Artefacto interactivo (Claude.ai)

**Cambios:**
- Moneda actualizada de EUR (€) a **COP — Peso colombiano ($)**
- Formato numérico cambiado a `es-CO` con `Intl.NumberFormat`
- Sin cambios funcionales

---

### `v2.0.0` — 2026-04-08 — Reescritura a HTML puro (offline)
**Tipo:** Release mayor  
**Plataforma:** Archivo `.html` descargable

Reescritura completa de la aplicación desde React/JSX a **HTML + CSS + JavaScript vanilla** en un único archivo autocontenido. Objetivo: funcionamiento 100% offline e instalable en cualquier dispositivo móvil sin dependencias.

**Cambios arquitectónicos:**
- Eliminación de React, JSX y cualquier framework
- Eliminación de dependencia de `window.storage` (API de artefacto)
- Persistencia migrada a `localStorage` nativo del navegador
- Tipografías migradas de Google Fonts a stack de sistema (`Georgia`, `-apple-system`)
- Gráfico de dona reescrito en SVG puro sin librerías
- Toda la lógica de renderizado reescrita en JS vanilla con manipulación de `innerHTML`
- Navegación SPA (Single Page Application) implementada manualmente
- Compatible con modo instalable (PWA-like) via "Agregar a pantalla de inicio"

**Funcionalidades añadidas:**
- Filtros de movimientos por tipo y por pilar en la vista de log
- Indicadores de exceso/cumplimiento de presupuesto en la página de planificación
- Banner de resumen financiero en la pantalla de reflexión
- Soporte completo de moneda COP desde el inicio

**Compatibilidad:**
- Android: Chrome, Firefox, Samsung Internet
- iOS: Safari
- Desktop: cualquier navegador moderno
- **Sin internet requerido tras la descarga inicial**

---

## Instalación en el celular

### Android
1. Descargar el archivo `kakebo.html`
2. Abrirlo con **Chrome** desde el explorador de archivos
3. Tocar el menú `⋮` → **"Agregar a pantalla de inicio"**
4. La app queda instalada como acceso directo

### iOS (iPhone / iPad)
1. Descargar el archivo `kakebo.html`
2. Abrirlo con **Safari**
3. Tocar el botón de compartir `□↑` → **"Agregar a pantalla de inicio"**
4. La app queda instalada como acceso directo

> **Nota:** Los datos se guardan en el almacenamiento local del navegador (`localStorage`). Si se borra la caché del navegador, se perderán los datos. Se recomienda hacer capturas de pantalla o exportar los datos manualmente si se necesita respaldo.

---

*Documentación generada el 8 de abril de 2026.*

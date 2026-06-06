# DevCode Academy - Landing Page

Landing Page profesional para una academia de programación, construida con Vue 3 + Vite. Diseño oscuro moderno, responsive, con animaciones suaves y 9 secciones completas.

## Tecnologías Utilizadas

- **Vue 3** — Framework progresivo para construir interfaces de usuario
- **Vite** — Bundler ultrarrápido para desarrollo moderno
- **JavaScript (Composition API)** — Lógica del lado del cliente
- **CSS Moderno** — Variables CSS, Flexbox, Grid, Animaciones
- **Sin dependencias externas** — No usa Bootstrap, Tailwind ni librerías UI

## Estructura de Carpetas

```
devcode-landing/
├── index.html              # Entry point HTML, carga main.js
├── vite.config.js          # Configuración de Vite (alias @, plugin Vue)
├── package.json            # Dependencias y scripts
├── public/
│   └── favicon.svg         # Icono de la página
└── src/
    ├── main.js             # Crea la app Vue y la monta en #app
    ├── App.vue             # Componente raíz: importa y ordena secciones
    ├── assets/
    │   └── hero.png        # Imagen del Hero section
    ├── components/
    │   ├── Navbar.vue      # Navegación sticky con menú responsive
    │   ├── Hero.vue        # Sección principal con CTA
    │   ├── Technologies.vue# Tarjetas de tecnologías (8 lenguajes)
    │   ├── Courses.vue     # Grid de cursos disponibles (6 cursos)
    │   ├── Benefits.vue    # Beneficios de la academia (6 items)
    │   ├── Projects.vue    # Proyectos que se construyen (5 proyectos)
    │   ├── Testimonials.vue# Testimonios de estudiantes (6 tarjetas)
    │   ├── Contact.vue     # Formulario de contacto con validación
    │   └── Footer.vue      # Footer con navegación y redes sociales
    └── styles/
        ├── variables.css   # Sistema de diseño: colores, tipografía, espaciado
        └── global.css      # Reset, estilos base, utilidades y animaciones
```

## Instalación

```bash
npm install
```

## Ejecución en desarrollo

```bash
npm run dev
```

Abre http://localhost:5173 en tu navegador.

## Build para producción

```bash
npm run build
```

Genera los archivos optimizados en la carpeta `dist/`.

## Cómo funciona Vue

Vue es un **framework progresivo** para construir interfaces de usuario. Se basa en tres conceptos fundamentales:

### Componentes
Cada parte de la interfaz es un **componente**. Un componente es un archivo `.vue` que contiene:
- **`<template>`** — HTML del componente
- **`<script setup>`** — Lógica JavaScript (datos, funciones, eventos)
- **`<style scoped>`** — Estilos CSS que solo afectan a este componente

### Reactividad
Cuando declaras una variable con `ref()`, Vue la "observa". Si su valor cambia, Vue automáticamente actualiza el DOM sin que tú hagas nada.

```javascript
import { ref } from 'vue'
const contador = ref(0)
// En el template: {{ contador }}
// Si haces contador.value = 5, el DOM se actualiza solo
```

### Directivas
Vue extiende HTML con directivas especiales:
- `v-for` — Itera sobre arrays para generar HTML dinámico
- `v-if` / `v-show` — Renderizado condicional
- `v-model` — Vincula un input a una variable (two-way binding)
- `v-bind` (`:`) — Vincula atributos HTML a datos de JavaScript
- `v-on` (`@`) — Escucha eventos del DOM
- `v-html` — Renderiza HTML raw (con precaución)

## Qué es Vite

Vite es un bundler moderno que reemplaza a Webpack. Sus ventajas:

1. **Desarrollo instantáneo** — Usa ES Modules nativos, no empaqueta en desarrollo
2. **HMR ultrarrápido** — Hot Module Replacement, los cambios se ven al instante
3. **Build optimizado** — Para producción usa Rollup, que genera archivos muy pequeños
4. **Cero configuración** — Funciona out-of-the-box con Vue, React, etc.

## Qué es un Componente

Un componente es una pieza **reutilizable** y **aislada** de interfaz. Piensa en bloques LEGO:

- Cada componente tiene su propio HTML, JavaScript y CSS
- Los componentes se importan y se anidan unos dentro de otros
- Esto hace que el código sea **organizado**, **mantenible** y **reutilizable**

## Qué es App.vue

`App.vue` es el **componente raíz** de toda la aplicación. Es el primer componente que se renderiza. Aquí es donde se importan y ordenan todos los demás componentes. Todo lo que pongas en `App.vue` será visible en la página.

## Qué es main.js

`main.js` es el **punto de entrada** de JavaScript. Es lo que se ejecuta primero cuando carga la página. Su función:

1. Importar `createApp` desde Vue
2. Importar los estilos globales
3. Importar el componente raíz `App.vue`
4. Crear la aplicación con `createApp(App)`
5. Montarla en el elemento `#app` del HTML

## Flujo de Renderizado

1. El navegador carga `index.html`
2. `index.html` tiene `<script type="module" src="/src/main.js">`
3. El navegador descarga y ejecuta `main.js`
4. `main.js` crea la app Vue y la monta en `<div id="app">`
5. Vue procesa `App.vue` y renderiza su template
6. Cada componente de App.vue se procesa recursivamente
7. El resultado final es HTML real en el DOM

## Comunicación entre Componentes

En este proyecto, los componentes no se pasan datos entre sí porque cada sección es independiente. Sin embargo, si lo necesitaras, las formas principales son:

- **Props** — Padre → Hijo (datos de entrada)
- **Emits** — Hijo → Padre (eventos)
- **Provide/Inject** — Para datos que muchos componentes necesitan
- **Pinia/Vuex** — Estado global (para apps grandes)

## Diseño Responsivo

Se utiliza la metodología **Mobile First**: los estilos base son para móvil y se añaden media queries para pantallas más grandes.

Breakpoints:
- 600px — Móvil grande / Tablet pequeña
- 768px — Tablet
- 968px — Escritorio

El Navbar cambia a menú hamburguesa, los grids pasan de 1 a 2 o 3 columnas, y el Hero oculta la imagen en móvil.

## Conceptos CSS utilizados

- **CSS Variables (Custom Properties)** — Sistema de diseño centralizado en `variables.css`
- **CSS Grid** — Layout de tarjetas (`grid-template-columns: repeat(3, 1fr)`)
- **Flexbox** — Alineación de elementos dentro de tarjetas y contenedores
- **Gradientes** — Fondos con `linear-gradient` para efecto moderno
- **Animaciones @keyframes** — `fadeInUp`, `fadeIn`, `float` para transiciones suaves
- **Backdrop-filter** — Efecto glassmorphism en el navbar al scrollear
- **Transiciones** — `transition` en hover para efectos suaves
- **Clip de texto con gradiente** — `background-clip: text` para títulos con gradiente
- **Box-shadow** — Sombras y glows para profundidad

## Buenas Prácticas

1. **Componentes atómicos** — Cada sección es un componente independiente
2. **Scoped CSS** — Los estilos no se filtran a otros componentes
3. **Sin librerías externas** — Código más liviano y control total
4. **Semántica HTML** — Uso de `<section>`, `<article>`, `<nav>`, `<main>`
5. **Accesibilidad** — Atributos `aria-label`, `lang="es"`
6. **SEO** — Meta tags descriptivos en `index.html`
7. **Performance** — Sin dependencias pesadas, build de ~90KB JS
8. **Lifecycle hooks** — `onMounted` / `onUnmounted` para limpiar event listeners
9. **Validación de formulario** — Feedback visual en tiempo real
10. **Anclas suaves** — `scroll-behavior: smooth` y `scroll-padding-top`

## Mejoras Futuras

- [ ] **Vue Router** — Para agregar páginas (blog, detalle de curso, login)
- [ ] **Pinia** — Estado global para manejo de usuarios/carrito
- [ ] **Modo oscuro/claro** — Toggle de tema con CSS variables
- [ ] **Internacionalización** — i18n para soporte multi-idioma
- [ ] **Backend real** — API con Node.js para el formulario de contacto
- [ ] **Animaciones al scroll** — Usar Intersection Observer para animar al hacer scroll
- [ ] **Paginación** — En testimonios o cursos si hay muchos
- [ ] **Búsqueda** — Filtro de cursos por tecnología o nivel
- [ ] **Test unitarios** — Vitest + Vue Test Utils

## Errores Comunes

1. **Olvidar registrar el componente** — Debes importarlo y usarlo en el template
2. **No cerrar etiquetas** — En Vue, todas las etiquetas deben cerrarse (self-closing para componentes)
3. **Confundir `v-if` con `v-show`** — `v-if` destruye/crea el elemento, `v-show` solo oculta con CSS
4. **No limpiar event listeners** — Usar `onUnmounted` para evitar memory leaks
5. **CSS no scoped** — Si olvidas `scoped`, los estilos afectan a toda la app
6. **Usar jQuery con Vue** — No lo hagas. Vue maneja el DOM por ti

## Preguntas Frecuentes

### ¿Por qué no usé Bootstrap o Tailwind?
Porque el objetivo es **aprender CSS**. Usar un framework CSS escondería conceptos fundamentales como Grid, Flexbox y variables CSS.

### ¿Qué es la Composition API?
Es la forma moderna de escribir lógica en Vue 3. Usa `setup()` o `<script setup>` para organizar el código por funcionalidad en lugar de por opciones (data, methods, computed).

### ¿Para qué sirve `scoped` en los estilos?
Vue agrega un atributo único a cada elemento del componente (ej: `data-v-abc123`) y modifica los selectores CSS para que solo coincidan con ese atributo. Así los estilos no afectan a otros componentes.

### ¿Cómo se actualiza el DOM en Vue?
Cuando usas `ref()`, Vue crea un "proxy" reactivo. Cuando cambias `.value`, Vue detecta el cambio y actualiza solo las partes del DOM que dependen de ese valor. Esto se llama **reactividad**.

### ¿Qué diferencia hay entre `ref()` y `reactive()`?
- `ref()` — Para valores primitivos (string, number, boolean) o cuando necesitas reassignación
- `reactive()` — Para objetos complejos, pero no permite reassignación total

## Glosario para Principiantes

| Término | Significado |
|---------|------------|
| **Componente** | Pieza reutilizable de UI (archivo .vue) |
| **Template** | HTML del componente |
| **Script setup** | Lógica JavaScript del componente |
| **Scoped** | CSS que solo afecta al componente actual |
| **Reactividad** | Capacidad de Vue de actualizar el DOM automáticamente |
| **ref()** | Función que crea un valor reactivo |
| **v-for** | Directiva para iterar arrays |
| **v-model** | Vincula un input a una variable (two-way binding) |
| **Prop** | Dato que un padre pasa a un hijo |
| **Emit** | Evento que un hijo envía al padre |
| **Lifecycle hook** | Función que se ejecuta en momentos específicos (montado, actualizado, destruido) |
| **HMR** | Hot Module Replacement: los cambios se ven sin recargar la página |
| **Bundler** | Herramienta que empaqueta el código para producción |
| **ES Module** | Sistema de módulos nativo de JavaScript |
| **CSS Grid** | Sistema de layout 2D de CSS |
| **Flexbox** | Sistema de layout 1D de CSS |
| **CSS Variable** | Valor reutilizable definido con `--nombre: valor` |
| **Mobile First** | Metodología que diseña primero para móvil y luego mejora para desktop |
| **Breakpoint** | Punto donde el diseño cambia con media queries |

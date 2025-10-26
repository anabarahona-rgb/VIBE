

### ** Requerimientos del Proyecto: "Landing Page Interactiva y Adaptable"**

**Versión:** 1.0
**Fecha:** 13 de Octubre de 2025

#### **1. Introducción**

Este documento describe los requerimientos técnicos y funcionales para el desarrollo de su proyecto de evaluación parcial 1. El objetivo es valorar las competencias avanzadas en **HTML5** y **CSS3**. El proyecto consiste en la creación de una "landing page" (página de aterrizaje) funcional, visualmente atractiva y de alto rendimiento para un producto ficticio.

#### **2. Objetivo General del Proyecto**

Deberán desarrollar una página web estática de una sola página, demostrando dominio en la maquetación web moderna, la creación de experiencias de usuario interactivas y el cumplimiento de los estándares actuales de accesibilidad y diseño adaptable.

#### **3. Requerimientos Funcionales**

La aplicación web deberá cumplir con los siguientes requerimientos, organizados por área de competencia:

**3.1. Arquitectura de la Información y Semántica HTML**
* **REQ-001:** La estructura del documento deberá utilizar exclusivamente etiquetas semánticas de HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, etc.) para definir las distintas secciones del contenido.
* **REQ-002:** Se deberá respetar una jerarquía de encabezados lógica y correcta (de `<h1>` a `<h6>`).
* **REQ-003:** Todas las imágenes (`<img>`) deberán incluir el atributo `alt` con un texto alternativo descriptivo y adecuado.
* **REQ-004:** Si se incluyen formularios, deberán estar correctamente estructurados con las etiquetas `<form>`, `<label>` e `<input>`, asociando cada `label` a su `input` correspondiente.

**3.2. Maquetación y Layout (Flexbox & Grid)**
* **REQ-005:** Se deberá utilizar **CSS Flexbox** para la alineación de componentes unidimensionales, como menús de navegación, tarjetas de contenido o grupos de botones.
* **REQ-006:** Se deberá utilizar **CSS Grid** para definir la maquetación principal de la página (layout bidimensional), organizando las secciones principales en una cuadrícula robusta.

**3.3. Diseño Adaptable (Responsive Design)**
* **REQ-007:** La página web debe ser 100% adaptable y funcional en, como mínimo, tres tamaños de pantalla: móvil, tableta y escritorio.
* **REQ-008:** Se deberán implementar los cambios de diseño necesarios utilizando `@media queries`. El layout no debe presentar desbordamientos de contenido (scroll horizontal) en ningún punto de quiebre.
* **REQ-009:** El tamaño de la tipografía, los espaciados y los elementos interactivos deben ser legibles y fáciles de usar en todos los dispositivos.
* **REQ-010:** Las imágenes y otros contenidos multimedia deben escalar de forma fluida.

**3.4. Interactividad y Animaciones CSS**
* **REQ-011:** Se deberán aplicar **transiciones CSS** para suavizar los cambios de estado en elementos interactivos (e.g., efectos `:hover` en enlaces y botones).
* **REQ-012:** Se deberá implementar al menos una **animación CSS** mediante `@keyframes` para añadir un detalle de dinamismo a la página (e.g., aparición de elementos al hacer scroll, efectos sutiles en ilustraciones).

#### **4. Requerimientos No Funcionales**

* **RNF-001 (Accesibilidad):** La página deberá cumplir con los criterios de nivel AA de las Pautas de Accesibilidad para el Contenido Web (WCAG), incluyendo:
    * Contraste de color suficiente entre texto y fondo.
    * Navegación completa a través del teclado, con un indicador de foco visible.
* **RNF-002 (Rendimiento):** Las animaciones y transiciones no deben impactar negativamente el rendimiento. El código debe ser eficiente.
* **RNF-003 (Mantenibilidad):** El código CSS y HTML debe estar bien organizado, comentado donde sea necesario y ser fácil de leer.

#### **5. Materiales Proporcionados**

Se entregará una carpeta de activos (`/assets`) que contendrá:
* Documento de texto (`copy.txt`) con todo el contenido textual de la página.
* Guía de estilo (`style-guide.md`) con la paleta de colores de la marca.
* Carpeta de imágenes (`/img`) con todas las imágenes y logos necesarios en formato optimizado.

#### **6. Criterios de Entrega**

* **Formato:** Una carpeta comprimida (`.zip`) conteniendo todos los archivos del proyecto (`index.html`, `styles.css`, etc.).
* **Despliegue:** Un enlace a una versión funcional y pública del proyecto (se pueden utilizar servicios gratuitos como GitHub Pages, Netlify o Vercel).
* **Fecha Límite:** Lunes 27 octubre 2025 23:59 hrs.

#### **7. Criterios de Evaluación**

El proyecto será calificado de acuerdo con la siguiente rúbrica:

| Criterio | **Excelente (10)** | **Notable (8-9)** | **Suficiente (6-7)** | **Insuficiente (0-5)** |
| :--- | :--- | :--- | :--- | :--- |
| **Semántica HTML** | El HTML es impecable, semántico y refleja perfectamente la arquitectura de la información. | La mayoría de las etiquetas son semánticas y la estructura es lógica. | Usa algunas etiquetas semánticas, pero la estructura es confusa. | No usa etiquetas semánticas o las usa incorrectamente. |
| **Flexbox y Grid** | Domina ambas tecnologías, aplicándolas de forma óptima y eficiente para un layout robusto. | Utiliza Flexbox y Grid correctamente, pero el código podría ser más eficiente. | Utiliza uno de los dos, pero con errores o en contextos no ideales. | No utiliza Flexbox o Grid, o la implementación está rota. |
| **Diseño Adaptable** | El diseño es perfectamente fluido y funcional en todo el espectro de dispositivos. | La página se adapta bien, con pequeños detalles visuales por pulir. | La página es funcional en algunos dispositivos, pero tiene problemas en otros. | La página no es adaptable o se ve mal en la mayoría de los dispositivos. |
| **Animaciones CSS** | Las animaciones son sutiles, elegantes, de alto rendimiento y mejoran significativamente la UX. | Las animaciones son fluidas y mejoran la experiencia, aunque podrían ser más creativas. | Hay transiciones básicas, pero no hay animaciones complejas o están mal ejecutadas. | No hay animaciones o las que hay son bruscas y afectan al rendimiento. |
| **Accesibilidad** | La página cumple con altos estándares de accesibilidad (WCAG AA). | La página es mayormente accesible, con algunos problemas menores. | Cumple con algunos criterios básicos de accesibilidad, pero falla en otros importantes. | La página no es accesible (bajo contraste, no navegable con teclado, etc.). |
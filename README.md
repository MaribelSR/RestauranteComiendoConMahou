# 🍽️ Restaurante Comiendo con Mahou

https://maribelsr.github.io/RestauranteComiendoConMahou/

> **Diseño de Interfaces Web (DIW) - Unidad 02: Estructura HTML5 y Hojas de Estilo.**
> _Ciclo Formativo: Desarrollo de Aplicaciones Web (DAW)_

Este repositorio contiene el desarrollo de una landing page **responsive** para un restaurante ficticio. El proyecto se centra en la maquetación web pura (HTML5 y CSS3) sin el uso de frameworks para la estructura principal, demostrando el dominio de **Flexbox**, **CSS Grid** y **Media Queries**.

![Estado del Proyecto](https://img.shields.io/badge/Estado-Terminado-brightgreen)
![Validación](https://img.shields.io/badge/W3C-Validado-blue)

## 📋 Descripción del Proyecto

El objetivo principal es crear una interfaz web homogénea, semántica y adaptable. El diseño responde a dos puntos de ruptura principales (Breakpoint en `620px`), cambiando drásticamente la disposición de los elementos entre la versión de Escritorio y la versión Móvil.

### 🛠️ Tecnologías Utilizadas

- **HTML5 Semántico**: Uso de `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`.
- **CSS3**: Variables CSS (Custom Properties), Pseudoclases, Transiciones.
- **Layouts**: Combinación avanzada de `display: flex` y `display: grid`.
- **Sass**: Preprocesador CSS (Ejercicio 5).
- **Bootstrap**: Framework CSS (Ejercicio 4 - Página independiente).

---

## 🚀 Funcionalidades y Diseño

### 1. Versión de Escritorio (Desktop ≥ 620px)

El diseño aprovecha el ancho de pantalla para mostrar información detallada.

- **Cabecera (Header):**
  - Maquetación con **Grid** para alinear logo, navegación y login.
  - Menú de navegación distribuido con **Flexbox**.
- **Contenido (Main):**
  - **Sección Comidas:** 4 tarjetas de producto distribuidas con Flexbox ocupando el 100%. Uso de variables CSS para la gestión de colores en botones y efectos `hover`. Estilos alternos en tarjetas (pares/impares) mediante pseudoclases.
  - **Sección Contacto:** Maquetación compleja con **Grid** (Texto, Mapa e Información).
- **Pie de página (Footer):**
  - Distribución horizontal con Flexbox (Logo, Redes Sociales, Copyright).

### 2. Versión Móvil (Mobile < 620px)

El diseño se adapta para mejorar la usabilidad en pantallas táctiles y pequeñas.

- **Adaptaciones principales:**
  - Sustitución del menú de navegación por un **icono de hamburguesa**.
  - Ocultación de elementos no esenciales (Login, Mapa, Copyright, Logo del footer).
  - **Redistribución vertical:** Las tarjetas de comida y la información de contacto se apilan en columna.
  - **Filtrado visual:** Solo se muestran las tarjetas "pares" en la sección de comidas.
  - **Estilos específicos:** Los iconos de redes sociales cambian de cuadrados a redondos mediante CSS (`border-radius`).

---

## 📂 Estructura del Repositorio

El proyecto incluye ejercicios adicionales solicitados en la tarea:

- `index.html` & `css/style.css`: Proyecto principal (Restaurante).
- `bootstrap.html`: Ejercicio 4 (Diseño rápido utilizando el framework Bootstrap).
- `sass/`: Ejercicio 5 (Archivo `.scss` compilado para generar estilos eficientes).
- `img/`: Recursos gráficos (Logos, platos, mapas).

---

## 📸 Previsualización

|          Versión Escritorio           |               Versión Móvil                |
| :-----------------------------------: | :----------------------------------------: |
| ![Vista PC](/capturas/captura-pc.png) | ![Vista Movil](capturas/captura-movil.png) |

---

## ✅ Validación y Calidad

El código ha sido verificado mediante las herramientas oficiales de la W3C:

- [W3C Markup Validation Service](https://validator.w3.org/) (HTML5 correcto).
- [W3C CSS Validation Service](https://jigsaw.w3.org/css-validator/) (CSS3 correcto).

---

## ✒️ Autor

**MaribelSR**

- _Desarrollador Web en formación - DAW_
- [GitHub Profile](https://github.com/MaribelSR)

---

_Este proyecto forma parte de la Tarea 02 del módulo Diseño de Interfaces Web - Curso 2025/26._

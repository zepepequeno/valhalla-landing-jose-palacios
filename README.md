cat << 'EOF' > README.md
# Valhalla — Auditoría de Calidad y Seguridad de Software

Landing page de una sola página desarrollada con **HTML5 semántico** y **CSS vanilla propio** (Grid y Flexbox), sin frameworks CSS externos en el núcleo, sin JavaScript y sin herramientas de compilación (`npm`).

## Enlaces del proyecto

- **Sitio publicado (GitHub Pages):** https://zepepequeno.github.io/valhalla-landing-jose-palacios/
- **Repositorio en GitHub:** https://github.com/zepepequeno/valhalla-landing-jose-palacios

## Secciones incluidas

- **Encabezado y navegación:** Barra superior con navegación por anclas internas (`#home`, `#about`, `#services`, `#faq`, `#testimonials`, `#pricing`) y menú adaptable sin JavaScript.
- **Hero:** Propuesta de valor principal y formulario de suscripción.
- **Nosotros:** Enfoque de auditoría humana y automatizada junto con imagen ilustrativa.
- **Servicios / Cómo funciona:** Flujo de publicación, analítica y acompañamiento.
- **Preguntas frecuentes (FAQ) y boletín:** Acordeón nativo con `<details>` y `<summary>`, más formulario de suscripción.
- **Testimonios:** Tarjetas de clientes con selector de navegación por anclas.
- **Precios:** Comparativa de planes (Básico, Pro y Empresa) maquetada con CSS Grid y Flexbox.
- **Pie de página:** Derechos de autor y accesos directos a secciones principales.

## Decisiones técnicas clave

- **Cero JavaScript:** Toda la interactividad básica (menú, acordeón y navegación interna) se resuelve con HTML semántico y CSS puro.
- **CSS vanilla:** Estilos propios organizados en `css/styles.css` usando Flexbox, CSS Grid y media queries.
- **Arquitectura de una sola página:** Todos los enlaces internos apuntan a secciones dentro de `index.html`.

## Autor

José David Palacios Ramos
EOF

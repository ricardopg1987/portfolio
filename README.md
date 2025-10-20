# 🚀 Mi Portafolio Profesional

Portafolio web profesional desarrollado con HTML, CSS y JavaScript vanilla. Diseñado para mostrar experiencia, habilidades, publicaciones y proyectos de manera atractiva y profesional.

## ✨ Características

- ✅ **Diseño Responsivo**: Se adapta perfectamente a móviles, tablets y escritorio
- ✅ **Animaciones Suaves**: Efectos de scroll y transiciones elegantes
- ✅ **Navegación Intuitiva**: Menú sticky con navegación suave
- ✅ **Secciones Completas**: Hero, Sobre Mí, Experiencia, Educación, Publicaciones, Habilidades, Proyectos y Contacto
- ✅ **Optimizado para GitHub Pages**: Listo para publicar en minutos
- ✅ **SEO Friendly**: Estructura semántica HTML5
- ✅ **Performance**: Código ligero y optimizado

## 📁 Estructura del Proyecto

```
Portfolio/
├── index.html          # Página principal
├── styles.css          # Estilos CSS
├── script.js           # Funcionalidad JavaScript
├── images/             # Carpeta para imágenes
│   ├── profile.jpg
│   ├── about.jpg
│   └── project*.jpg
├── documents/          # Carpeta para documentos
│   └── CV.pdf
└── README.md          # Este archivo
```

## 🛠️ Personalización

### 1. Información Personal

Edita el archivo `index.html` y reemplaza:

- **Nombre**: Busca "Tu Nombre" y reemplázalo
- **Descripción**: Actualiza textos en Hero y About
- **Contacto**: Cambia email, teléfono y ubicación en la sección Contact
- **Redes Sociales**: Actualiza los enlaces de GitHub, LinkedIn, etc.

### 2. Experiencia y Educación

En `index.html`, modifica las secciones:
- `.timeline-item` para experiencia profesional
- `.education-card` para educación

### 3. Publicaciones

Actualiza la sección `.publications-grid` con tus publicaciones:
- Título del paper
- Autores
- Revista/Conferencia
- Enlaces a PDFs o repositorios

### 4. Habilidades

Modifica los porcentajes en `.skill-progress` y añade/elimina tecnologías en `.skill-badges`

### 5. Proyectos

Actualiza `.project-card` con:
- Imágenes de tus proyectos
- Descripción
- Tecnologías utilizadas
- Enlaces a demos y código

### 6. Imágenes

Coloca tus imágenes en la carpeta `images/`:
- `profile.jpg` - Foto de perfil (400x400px)
- `about.jpg` - Imagen "Sobre Mí" (600x800px)
- `project1.jpg`, `project2.jpg`, `project3.jpg` - Imágenes de proyectos (800x600px)

### 7. CV/Currículum

Coloca tu CV en formato PDF en `documents/CV.pdf`

## 🎨 Colores

El portafolio usa un esquema de colores moderno que puedes personalizar en `styles.css`:

```css
:root {
    --primary-color: #6366f1;      /* Color principal */
    --primary-dark: #4f46e5;       /* Color principal oscuro */
    --secondary-color: #10b981;    /* Color secundario */
    --dark-bg: #0f172a;            /* Fondo oscuro */
    --dark-card: #1e293b;          /* Tarjetas oscuras */
}
```

## 🚀 Publicar en GitHub Pages

### Opción 1: Desde la interfaz de GitHub

1. Sube todos los archivos a un repositorio de GitHub
2. Ve a Settings → Pages
3. En "Source", selecciona la rama `main` o `master`
4. Haz clic en "Save"
5. Tu sitio estará disponible en: `https://tu-usuario.github.io/nombre-repo/`

### Opción 2: Desde la terminal

```bash
# Inicializar repositorio
git init
git add .
git commit -m "Initial commit - Portfolio"

# Conectar con GitHub (crea primero el repositorio en github.com)
git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
git branch -M main
git push -u origin main

# Publicar en GitHub Pages
git checkout -b gh-pages
git push origin gh-pages
```

## 📧 Formulario de Contacto

El formulario actual muestra una alerta. Para que funcione realmente, puedes usar:

### Opción 1: Formspree (Recomendado)

1. Ve a [Formspree.io](https://formspree.io/)
2. Crea una cuenta gratuita
3. Obtén tu form ID
4. En `script.js`, descomenta y actualiza el código de Formspree con tu ID

### Opción 2: EmailJS

1. Regístrate en [EmailJS](https://www.emailjs.com/)
2. Configura tu servicio de email
3. Integra el código en `script.js`

### Opción 3: Netlify Forms

Si despliegas en Netlify en lugar de GitHub Pages, puedes usar Netlify Forms agregando `netlify` al formulario.

## 🎯 Optimizaciones Adicionales

### Mejorar SEO

1. Actualiza el `<title>` y `<meta name="description">` en `index.html`
2. Añade Open Graph tags para redes sociales:

```html
<meta property="og:title" content="Tu Nombre - Portfolio">
<meta property="og:description" content="Tu descripción">
<meta property="og:image" content="url-de-tu-imagen">
```

### Optimizar Imágenes

- Usa formatos modernos como WebP
- Comprime las imágenes (TinyPNG, Squoosh)
- Considera lazy loading para imágenes

### Analytics (Opcional)

Añade Google Analytics para ver visitantes:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=TU-ID"></script>
```

## 🐛 Solución de Problemas

### Las imágenes no se ven

- Verifica que las rutas sean correctas
- Asegúrate de que los archivos estén en la carpeta `images/`
- Usa rutas relativas: `images/nombre.jpg`

### El formulario no funciona

- Configura un servicio de backend (Formspree, EmailJS)
- O usa un servicio como Netlify Forms

### Errores en GitHub Pages

- Asegúrate de que el archivo se llame `index.html`
- Verifica que esté en la raíz del repositorio o en `/docs`
- Espera unos minutos después de hacer push

## 📱 Compatibilidad

- ✅ Chrome/Edge (últimas versiones)
- ✅ Firefox (últimas versiones)
- ✅ Safari (últimas versiones)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT. Siéntete libre de usarlo y modificarlo.

## 🤝 Contribuciones

Si encuentras algún error o tienes sugerencias de mejora, no dudes en:
- Abrir un issue
- Hacer un pull request
- Contactarme directamente

## 📞 Soporte

Si necesitas ayuda con la personalización o tienes preguntas:
- 📧 Email: tu-email@example.com
- 💼 LinkedIn: [Tu Perfil](https://linkedin.com/in/tu-perfil)
- 🐙 GitHub: [Tu Usuario](https://github.com/tu-usuario)

---

⭐ Si este portafolio te fue útil, ¡considera darle una estrella en GitHub!

**Hecho con ❤️ y ☕**

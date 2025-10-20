# Guía Rápida de Personalización

## 🔧 Pasos para Personalizar tu Portafolio

### 1. Información Básica (index.html)

#### En la sección Hero (líneas 30-75):
```html
<h1 class="hero-title">
    <span class="wave">👋</span> Hola, soy
    <span class="highlight">Ricardo</span>  <!-- Cambia tu nombre aquí -->
</h1>
<p class="hero-subtitle">Científico de Datos | Investigador | Desarrollador</p>
<p class="hero-description">
    Tu descripción profesional aquí
</p>
```

#### Enlaces de redes sociales (líneas 76-87):
```html
<a href="https://github.com/tu-usuario" target="_blank">
<a href="https://linkedin.com/in/tu-perfil" target="_blank">
<a href="mailto:tu-email@example.com">
```

### 2. Sección Sobre Mí (líneas 100-145)

Actualiza el texto descriptivo y las estadísticas:
```html
<h3>Científico de Datos e Investigador Apasionado</h3>
<p>Tu biografía profesional...</p>

<div class="stat">
    <h4>5+</h4>  <!-- Años de experiencia -->
    <p>Años de Experiencia</p>
</div>
```

### 3. Experiencia Profesional (líneas 155-230)

Para cada trabajo, edita:
```html
<div class="timeline-date">2020 - Presente</div>
<h3>Científico de Datos Senior</h3>
<h4>Empresa XYZ</h4>
<p>Descripción del puesto...</p>
<ul class="timeline-list">
    <li>Logro 1</li>
    <li>Logro 2</li>
</ul>
```

### 4. Educación (líneas 240-280)

Actualiza títulos y fechas:
```html
<h3>Doctorado en Ciencias de la Computación</h3>
<h4>Universidad XYZ</h4>
<p class="education-date">2018 - 2022</p>
```

### 5. Publicaciones (líneas 290-380)

Para cada publicación:
```html
<h3>Título de tu Publicación</h3>
<p class="publication-authors">
    <strong>Tu Nombre</strong>, Coautor 1, Coautor 2
</p>
<p class="publication-venue">
    Nombre de la Revista, Vol. X, No. Y, 2023
</p>
<div class="publication-tags">
    <span class="tag">Machine Learning</span>
    <span class="tag">Python</span>
</div>
<a href="URL-DEL-PAPER" class="pub-link" target="_blank">
    <i class="fas fa-external-link-alt"></i> Ver Artículo
</a>
```

### 6. Habilidades (líneas 390-480)

Ajusta los porcentajes de cada habilidad:
```html
<div class="skill-progress" style="width: 95%"></div>
```

Añade o elimina tecnologías en badges:
```html
<span class="badge">Git / GitHub</span>
<span class="badge">Docker</span>
<!-- Añade más según necesites -->
```

### 7. Proyectos (líneas 490-570)

Actualiza información de proyectos:
```html
<h3>Sistema de Predicción ML</h3>
<p>Descripción del proyecto...</p>
<div class="project-tags">
    <span>Python</span>
    <span>TensorFlow</span>
</div>
```

### 8. Contacto (líneas 580-650)

Cambia tu información de contacto:
```html
<p>tu-email@example.com</p>
<p>+52 123 456 7890</p>
<p>Ciudad, País</p>
<p>linkedin.com/in/tu-perfil</p>
```

### 9. Footer (líneas 660-680)

```html
<p>&copy; 2025 Tu Nombre. Todos los derechos reservados.</p>
```

## 🎨 Cambiar Colores (styles.css)

En las líneas 1-15 de `styles.css`, cambia:

```css
:root {
    --primary-color: #6366f1;      /* Azul índigo */
    --primary-dark: #4f46e5;
    --secondary-color: #10b981;    /* Verde */
    
    /* Puedes usar estos colores alternativos: */
    /* Morado: #8b5cf6 */
    /* Naranja: #f97316 */
    /* Rosa: #ec4899 */
    /* Cian: #06b6d4 */
}
```

## 📸 Añadir Imágenes

1. Coloca tus imágenes en la carpeta `images/`
2. Nombres requeridos:
   - `profile.jpg` - Tu foto de perfil
   - `about.jpg` - Imagen para "Sobre Mí"
   - `project1.jpg`, `project2.jpg`, `project3.jpg` - Proyectos

## 🚀 Publicar en GitHub Pages

```bash
# 1. Crear repositorio en GitHub (ejemplo: mi-portfolio)

# 2. En la terminal, dentro de la carpeta Portfolio:
git init
git add .
git commit -m "Mi portafolio profesional"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/mi-portfolio.git
git push -u origin main

# 3. En GitHub:
# - Ve a Settings > Pages
# - En Source selecciona "main" y carpeta "/ (root)"
# - Guarda y espera unos minutos
# - Tu sitio estará en: https://TU-USUARIO.github.io/mi-portfolio/
```

## ✅ Checklist de Personalización

- [ ] Cambiar nombre en Hero
- [ ] Actualizar descripción profesional
- [ ] Modificar enlaces de redes sociales
- [ ] Editar sección "Sobre Mí"
- [ ] Añadir experiencia laboral
- [ ] Actualizar educación
- [ ] Agregar publicaciones científicas
- [ ] Ajustar porcentajes de habilidades
- [ ] Añadir proyectos propios
- [ ] Actualizar información de contacto
- [ ] Añadir imágenes personales
- [ ] Subir CV en formato PDF
- [ ] Cambiar colores (opcional)
- [ ] Probar responsive en móvil
- [ ] Publicar en GitHub Pages

## 💡 Consejos

1. **Imágenes**: Usa [Unsplash](https://unsplash.com) para imágenes gratis de alta calidad
2. **Optimización**: Comprime las imágenes con [TinyPNG](https://tinypng.com)
3. **Iconos**: Usa [Font Awesome](https://fontawesome.com) para más iconos
4. **Colores**: Genera paletas en [Coolors.co](https://coolors.co)
5. **Fuentes**: Explora más en [Google Fonts](https://fonts.google.com)

---

¿Necesitas ayuda? Revisa el README.md principal para más detalles.

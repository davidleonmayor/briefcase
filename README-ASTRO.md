# Parallax Scrolling Website - Astro

Migración del proyecto Parallax Scrolling Website a Astro.

## 🚀 Inicio rápido

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev

# Construir para producción
npm run build

# Preview de la build de producción
npm run preview
```

## 📁 Estructura del proyecto

```
/
├── public/
│   └── assets/
│       └── img/          # Imágenes estáticas
├── src/
│   ├── components/       # Componentes Astro
│   │   ├── Header.astro
│   │   ├── Home.astro
│   │   └── Section.astro
│   ├── layouts/          # Layouts base
│   │   └── Layout.astro
│   ├── pages/            # Páginas/rutas
│   │   └── index.astro
│   └── styles/           # Estilos CSS
│       └── styles.css
├── astro.config.mjs      # Configuración de Astro
├── package.json
└── tsconfig.json
```

## 🛠️ Tecnologías

- **Astro** - Framework web
- **Rellax.js** - Efectos parallax
- **GSAP** - Animaciones
- **ScrollReveal** - Animaciones al hacer scroll
- **Boxicons** - Iconos

## 📝 Notas de migración

- Los estilos CSS se mantienen en `src/styles/styles.css`
- Las imágenes se encuentran en `public/assets/img/`
- Los scripts se ejecutan directamente en la página usando `type="module"`
- El proyecto usa diseño mobile-first y es completamente responsive


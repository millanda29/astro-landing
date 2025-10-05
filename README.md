# Astro Starter Kit: Basics

```sh
pnpm create astro@latest -- --template basics
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
# 🚀 AstroLanding

Una Landing Page moderna construida con Astro, optimizada para velocidad, SEO y experiencia de usuario. El objetivo es ofrecer un template ligero y escalable para proyectos personales, startups o productos digitales.

![AstroLanding Preview](https://via.placeholder.com/800x400/3b82f6/ffffff?text=AstroLanding+Preview)

## ✨ Características

- ⚡ **Performance first**: Astro genera HTML estático ultra rápido
- 🎨 **Diseño moderno** con TailwindCSS
- 🌙 **Dark Mode** con toggle integrado
- 📱 **Responsive** y accesible en todos los dispositivos
- 🔗 **Secciones completas** de landing page:
  - Hero con CTA
  - Features/Beneficios
  - Testimonios
  - Precios/Planes
  - FAQ
  - Footer con links y redes sociales

## 🛠️ Stack Tecnológico

- **[Astro](https://astro.build)** – framework web estático híbrido
- **[TailwindCSS](https://tailwindcss.com)** – estilos rápidos y responsivos
- **[React](https://react.dev)** – componentes interactivos
- **[TypeScript](https://www.typescriptlang.org)** – tipado y escalabilidad
- **[Lucide React](https://lucide.dev)** – librería de íconos moderna

## 🚀 Inicio Rápido

### Prerrequisitos

- Node.js 18+ 
- pnpm (recomendado) o npm

### Instalación

1. **Clona el repositorio**
   ```bash
   git clone https://github.com/tu-usuario/astro-landing.git
   cd astro-landing
   ```

2. **Instala las dependencias**
   ```bash
   pnpm install
   # o
   npm install
   ```

3. **Inicia el servidor de desarrollo**
   ```bash
   pnpm dev
   # o
   npm run dev
   ```

4. **Abre tu navegador** en [http://localhost:4321](http://localhost:4321)

### Comandos Disponibles

| Comando | Descripción |
|---------|-------------|
| `pnpm dev` | Inicia el servidor de desarrollo |
| `pnpm build` | Construye el sitio para producción |
| `pnpm preview` | Vista previa de la build local |
| `pnpm astro ...` | Ejecuta comandos CLI de Astro |

## 📁 Estructura del Proyecto

```text
/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── DarkModeToggle.tsx    # Toggle para dark mode
│   │   ├── Header.astro          # Navegación principal
│   │   ├── Hero.astro            # Sección hero
│   │   ├── Features.astro        # Características
│   │   ├── Testimonials.astro    # Testimonios
│   │   ├── Pricing.astro         # Planes y precios
│   │   ├── FAQ.astro             # Preguntas frecuentes
│   │   └── Footer.astro          # Pie de página
│   ├── layouts/
│   │   └── Layout.astro          # Layout principal
│   └── pages/
│       └── index.astro           # Página principal
├── astro.config.mjs              # Configuración de Astro
├── tailwind.config.js            # Configuración de Tailwind
└── tsconfig.json                 # Configuración de TypeScript
```

## 🎨 Personalización

### Colores y Tema

Modifica los colores principales en `tailwind.config.js`:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        50: '#eff6ff',
        500: '#3b82f6',  // Color principal
        600: '#2563eb',
        700: '#1d4ed8',
      },
    },
  },
},
```

### Contenido

1. **Textos**: Edita el contenido en cada componente `.astro`
2. **Imágenes**: Reemplaza las imágenes de placeholder en los testimonios
3. **Enlaces**: Actualiza los enlaces en el Header y Footer
4. **SEO**: Modifica meta tags en `Layout.astro`

### Componentes

Todos los componentes están en `src/components/` y son fácilmente personalizables:

- **Header.astro**: Navegación y logo
- **Hero.astro**: Sección principal con CTA
- **Features.astro**: Grid de características
- **Testimonials.astro**: Testimonios de usuarios
- **Pricing.astro**: Planes y precios
- **FAQ.astro**: Preguntas frecuentes con acordeón
- **Footer.astro**: Enlaces y información de contacto

## 🌙 Dark Mode

El dark mode está implementado con:
- Detección automática de preferencias del sistema
- Persistencia en localStorage
- Toggle manual en el header
- Transiciones suaves entre temas

## 📱 Responsive Design

El sitio está optimizado para:
- 📱 Móviles (320px+)
- 📱 Tablets (768px+)
- 💻 Desktop (1024px+)
- 🖥️ Large screens (1280px+)

## 🚀 Deploy

### Vercel (Recomendado)

1. Conecta tu repositorio en [Vercel](https://vercel.com)
2. La configuración se detecta automáticamente
3. ¡Deploy automático en cada push!

### Netlify

1. Conecta tu repositorio en [Netlify](https://netlify.com)
2. Build command: `pnpm build`
3. Publish directory: `dist`

### Otras Plataformas

AstroLanding es compatible con:
- GitHub Pages
- Cloudflare Pages
- AWS S3
- Cualquier hosting estático

## 📊 Performance

AstroLanding está optimizado para obtener puntuaciones perfectas:

- ⚡ **PageSpeed Insights**: 95-100/100
- 🔍 **Core Web Vitals**: Excelente
- 📦 **Bundle Size**: Mínimo JavaScript
- 🎯 **SEO Score**: 100/100

## 🤝 Contribuir

Las contribuciones son bienvenidas:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/amazing-feature`)
3. Commit tus cambios (`git commit -m 'Add some amazing feature'`)
4. Push a la rama (`git push origin feature/amazing-feature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para más información.

## 💬 Soporte

- 📖 [Documentación de Astro](https://docs.astro.build)
- 💬 [Discord de Astro](https://astro.build/chat)
- 🐛 [Issues en GitHub](https://github.com/tu-usuario/astro-landing/issues)

## 🙏 Agradecimientos

- [Astro Team](https://astro.build) por el increíble framework
- [Tailwind CSS](https://tailwindcss.com) por el sistema de diseño
- [Lucide](https://lucide.dev) por los hermosos íconos
- [Unsplash](https://unsplash.com) por las imágenes de ejemplo

---

**¿Te gusta AstroLanding?** ⭐ ¡Dale una estrella en GitHub!
```

To learn more about the folder structure of an Astro project, refer to [our guide on project structure](https://docs.astro.build/en/basics/project-structure/).

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `pnpm install`             | Installs dependencies                            |
| `pnpm dev`             | Starts local dev server at `localhost:4321`      |
| `pnpm build`           | Build your production site to `./dist/`          |
| `pnpm preview`         | Preview your build locally, before deploying     |
| `pnpm astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `pnpm astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).

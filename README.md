# Jernberg Solutions

A modern, professional website built with Nuxt 3, TypeScript, and Tailwind CSS for technology consulting services.

## Features

- ⚡️ **Nuxt 3** - The Intuitive Vue Framework
- 🎨 **Tailwind CSS** - Utility-first CSS framework with custom design system
- 📸 **Nuxt Image** - Optimized image handling and lazy loading
- 🔷 **TypeScript** - Full type safety and better developer experience
- 🎯 **Professional Design** - Clean blue/gray color palette perfect for tech consulting

## Tech Stack

- **Framework**: Nuxt 3
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Image Optimization**: @nuxt/image
- **Package Manager**: npm

## Project Structure

```
jernberg-solutions/
├── assets/          # Styles, images, and static assets
│   ├── css/        # Global CSS and Tailwind styles
│   └── images/     # Image assets
├── components/      # Reusable Vue components
├── layouts/         # Page layouts
├── pages/           # Application routes (auto-routing)
├── public/          # Static files served at root
├── nuxt.config.ts   # Nuxt configuration
├── tailwind.config.js # Tailwind configuration
└── tsconfig.json    # TypeScript configuration
```

## Color Palette

The project uses a professional color scheme optimized for technology consulting:

- **Primary (Blue)**: Main brand color for CTAs and important elements
- **Secondary (Gray)**: Text, backgrounds, and neutral elements
- **Accent (Sky Blue)**: Highlights and interactive elements

## Getting Started

### Prerequisites

- Node.js 18.x or higher
- npm 10.x or higher

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:3000`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run generate` - Generate static site
- `npm run preview` - Preview production build

## Typography

The project uses **Inter** font family for a modern, professional look:
- Clean and readable at all sizes
- Excellent for both headings and body text
- Optimized for digital interfaces

## Development

### Adding New Pages

Create a new `.vue` file in the `pages/` directory. Nuxt will automatically create a route based on the file name.

Example:
```bash
pages/about.vue → /about
pages/services/index.vue → /services
pages/services/consulting.vue → /services/consulting
```

### Creating Components

Add reusable components in the `components/` directory. They will be auto-imported in your pages and layouts.

### Styling

This project uses Tailwind CSS. Use utility classes for styling:

```vue
<div class="bg-primary-600 text-white p-6 rounded-lg shadow-soft">
  Content here
</div>
```

## Building for Production

```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## License

Private - All rights reserved

## Contact

For questions or support, please contact Jernberg Solutions.

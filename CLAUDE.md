# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

- **Start development server**: `npm run dev` (uses Turbopack for faster builds)
- **Build for production**: `npm run build`
- **Start production server**: `npm start`
- **Run linting**: `npm run lint` (auto-fixes issues)

## Project Architecture

This is a Next.js 15 application using the app directory structure with HeroUI v2 as the component library.

### Key Technologies
- **Framework**: Next.js 15 with App Router
- **UI Library**: HeroUI v2 (modern React component library)
- **Styling**: Tailwind CSS v4 with HeroUI theme
- **TypeScript**: Strict mode enabled
- **Theme Management**: next-themes for dark/light mode

### Directory Structure
- `app/` - Next.js app router pages and layouts
- `components/` - Reusable React components
- `config/` - Site configuration and fonts
- `styles/` - Global CSS styles
- `types/` - TypeScript type definitions

### Core Architecture Patterns

**Providers Setup**: The app uses a nested provider pattern in `app/providers.tsx`:
- HeroUIProvider for component theming and navigation
- NextThemesProvider for dark/light theme switching
- Router integration for HeroUI navigation components

**Site Configuration**: Centralized in `config/site.ts` containing:
- Navigation items and menu structure
- External links (GitHub, Twitter, Discord)
- Site metadata (name, description)

**Component Organization**: 
- HeroUI components are imported from specific packages (e.g., `@heroui/button`)
- Custom components follow HeroUI patterns and use Tailwind variants
- Icons are centralized in `components/icons.tsx`

**Styling Approach**:
- Tailwind CSS with HeroUI theme integration
- CSS custom properties for fonts (defined in `config/fonts.ts`)
- Dark mode using class-based strategy
- Component styling uses `clsx` for conditional classes

### ESLint Configuration

The project uses a comprehensive ESLint setup with:
- TypeScript integration
- React and React Hooks rules
- Import ordering and unused imports detection
- Prettier integration for code formatting
- Custom rules for padding between statements and JSX prop sorting

When making changes, ensure code follows the established patterns:
- Use HeroUI components instead of building custom ones
- Follow the import ordering rules (type imports first, then external, internal, etc.)
- Maintain the provider structure when adding new global functionality
- Use the centralized site config for navigation and links
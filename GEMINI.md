# Gemini CLI Project Context: Portfolio Website

This document defines the architectural patterns, technology stack, and development standards for this Astro-based portfolio project.

## Tech Stack
- **Framework:** [Astro](https://astro.build/) (v6+)
- **Language:** [TypeScript](https://www.typescriptlang.org/) (Strict mode)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) (Vite Plugin)
- **Package Manager:** npm

## Architectural Patterns
- **Island Architecture:** Leverage Astro's partial hydration for interactive components only. Prefer static HTML (`.astro` components) for content.
- **Component Organization:**
  - `src/components/`: Reusable UI elements.
  - `src/layouts/`: Page wrappers and shared structures.
  - `src/pages/`: File-based routing.
  - `src/styles/`: Global CSS and Tailwind directives.
- **Styling:** Use utility-first Tailwind classes. Configured via `@tailwindcss/vite` and `src/styles/global.css`. Prefer standard Tailwind spacing values (e.g., `mb-4`, `p-8`) over arbitrary pixel values (e.g., `mb-[16px]`) whenever possible.

## Development Standards
- **Naming:** 
  - Components: PascalCase (e.g., `Navbar.astro`)
  - Utilities/Hooks: camelCase (e.g., `useTheme.ts`)
- **Type Safety:** Define interfaces for all component props.
- **Performance:** Optimize images using Astro's `<Image />` component.
- **Commit Style:** Follow [Conventional Commits](https://www.conventionalcommits.org/).
- **Comments:** Do NOT add comments to the code (e.g., explanations, TODOs, placeholders) unless explicitly requested by the user.
- **Function Definition:** Always define functions separately at the top level of the script or component. Avoid nesting functions inside other functions (e.g., closures) to improve readability and maintainability.

## Workflow
1. **Research:** Analyze existing components before adding new ones.
2. **Implementation:** Prioritize accessibility (ARIA labels, semantic HTML).
3. **Validation:** Run `npm run check` and `npm run build` to ensure type safety and production readiness.

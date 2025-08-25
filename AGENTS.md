# Agent Guidelines for EcoSim

## Build/Test Commands
- `npm run dev` - Start development server
- `npm run build` - Build project (runs TypeScript compilation + Vite build)
- `npm run preview` - Preview production build
- `tsc` - Run TypeScript type checking only
- No test framework configured yet

## Code Style & Conventions
- **Language**: TypeScript with ESNext target
- **Module System**: ESNext modules with `.ts` file extensions
- **Imports**: Use ES6 imports, prefer explicit file extensions for TypeScript files
- **Formatting**: Follow TypeScript strict mode guidelines
- **Types**: Strict TypeScript configuration enabled - all types required
- **Naming**: Use camelCase for variables/functions, PascalCase for classes/types
- **Error Handling**: Leverage strict TypeScript settings for compile-time safety
- **Dependencies**: Matter.js for physics, PIXI.js for graphics, TailwindCSS for styling
- **Build Tool**: Vite with TailwindCSS plugin integration

## Key TypeScript Settings
- Strict mode enabled with noUnusedLocals/noUnusedParameters
- Bundler module resolution with allowImportingTsExtensions
- DOM and ESNext lib support for browser/modern JS features
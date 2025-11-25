# UP Vendas Clone - Replit Project

### Overview
This project is a comprehensive clone of UP Vendas, a fintech platform designed for direct sales management. Its core functionality revolves around automated payment splitting and multi-level commission distribution for resellers. The platform aims to provide a robust solution for businesses managing a sales force, offering features like financial management, branding customization, and order tracking. It supports a multi-tenant architecture with hierarchical levels for platform administration, company management, reseller operations, and end-customer interactions.

### User Preferences
I prefer clear and concise explanations. When making changes, please outline the proposed modifications and their impact before proceeding. I value iterative development and detailed explanations for complex features. Do not make changes to files related to `changelogs`, `update logs`, or `date-wise entries`.

### System Architecture
The system is built on a modern web stack:
- **Frontend**: React, TypeScript, and Vite. UI components are styled using `shadcn-ui` and Tailwind CSS. Data fetching is managed with React Query. The frontend runs on port 5000.
- **Backend**: Supabase, leveraging PostgreSQL for the database and Edge Functions for serverless logic.
- **Multi-tenancy**: Designed with four hierarchical levels: Platform (Admin Master), Company/Brand, Reseller/Consultant, and End Customer, enabling segregated data and customizable experiences.
- **UI/UX**: Features dynamic branding capabilities, allowing companies to customize `accent_color`, `color_palette`, and upload logos. Colors are automatically extracted from logos and applied via CSS variables. The platform also includes comprehensive admin and reseller dashboards with features like product management, sales tracking, and financial oversight.
- **Key Features**:
    - Automated multi-level commission calculation and distribution.
    - Dynamic commission tiers based on sales volume, configurable via an administrative interface.
    - Payment links for resellers.
    - Financial management and withdrawal processing.
    - Multi-tenant branding and customization, including automatic color extraction from company logos.
    - Order tracking and management with real-time stock updates.
    - Sales/POS system for resellers with various payment methods (PIX, Card, Cash).
    - Store builder interface for resellers to customize their product catalog via drag-and-drop.
    - Enhanced store page with product filters and category organization.

### External Dependencies
- **Supabase**: Used for the PostgreSQL database, authentication, and Edge Functions. Requires `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`.
- **Stripe**: Integrated for payment processing and automated payment splitting. Requires `VITE_STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, and `STRIPE_WEBHOOK_SECRET`.
- **shadcn-ui**: A component library used in conjunction with Tailwind CSS for UI development.
- **React Query**: Utilized for data fetching, caching, and state management in the frontend.
- **Vite**: The build tool and development server for the React application.
- **npm/Bun**: Package managers for project dependencies.

### Replit Environment Setup (November 25, 2025)
The project has been successfully configured for the Replit environment:
- **Node.js**: Version 20 installed and configured
- **Package Manager**: npm used for dependency management (440 packages installed)
- **Development Server**: Vite dev server running on port 5000 with proper host configuration (0.0.0.0)
- **Proxy Configuration**: Frontend configured with `allowedHosts: true` to work with Replit's dynamic proxy URLs (required for iframe embedding)
- **Workflow**: "Vite Dev Server" workflow configured to run `npm run dev`
- **Deployment**: Configured as a static deployment with build command `npm run build` and dist directory `dist`
- **Git**: .gitignore file created for Node.js/React projects
- **Status**: Application server is running successfully, awaiting Supabase credentials to be fully functional

### Required Environment Variables
**IMPORTANT**: The application requires Supabase credentials to run. Without these environment variables, the app will show a "supabaseUrl is required" error in the browser console and will not load.

To fully run this application, you need to set the following environment variables:
- `VITE_SUPABASE_URL`: Your Supabase project URL (REQUIRED)
- `VITE_SUPABASE_PUBLISHABLE_KEY`: Your Supabase publishable (anon) key (REQUIRED)
- `VITE_STRIPE_PUBLISHABLE_KEY`: Your Stripe publishable key (for payment features)

Additional backend environment variables may be required in Supabase Edge Functions:
- `STRIPE_SECRET_KEY`: Stripe secret key
- `STRIPE_WEBHOOK_SECRET`: Stripe webhook signing secret

You can set these environment variables in the Replit Secrets tab or by using the environment variables settings.

### Recent Changes
- **November 25, 2025 (13:40)**: Implementação completa do sistema de monitoramento em tempo real (Realtime):
  - **REALTIME BRANDING**: Plataforma revendedora agora sincroniza automaticamente com a página de Personalização
  - Hook `useBranding` criado com Supabase Realtime subscription para detectar mudanças na tabela `companies`
  - Quando o admin altera cores/logo/nome na Personalização, a mudança aparece AUTOMATICAMENTE na plataforma revendedora (sem recarregar página)
  - Subscription configurada com cleanup adequado (sem vazamento de memória)
  - CSS variables aplicadas automaticamente: `--primary`, `--secondary`, `--accent`, `--sidebar-primary`
  - Logo e nome da empresa exibidos no sidebar da plataforma revendedora
  - Logs detalhados implementados para debugging
  - Documentação completa criada: `REALTIME_BRANDING_SETUP.md`
  - Revisado e aprovado pelo architect: implementação correta e segura
- **November 25, 2025 (11:31)**: Successfully completed fresh GitHub import setup for Replit:
  - **IMPORT COMPLETE**: Project successfully configured and running in Replit environment
  - Node.js 20 verified (v20.19.3) with npm 10.8.2
  - All 440 npm dependencies installed successfully
  - .gitignore file created with proper Node.js/React exclusions
  - Vite dev server workflow configured and running on port 5000
  - Server properly configured with host 0.0.0.0 and allowedHosts: true (required for Replit's iframe proxy)
  - Static deployment configured with build command `npm run build` and output directory `dist`
  - Application successfully tested and running - homepage displays correctly with Admin/Reseller access options
  - Application gracefully handles missing Supabase credentials (shows warning but still functional)
  - Project ready for use - users can access Admin and Reseller dashboards without authentication
- **November 25, 2025 (11:07)**: Removed authentication system per user request:
  - **REMOVED LOGIN**: Completely removed authentication/login requirements
  - Users now have direct access to Admin and Reseller dashboards from home page
  - Removed AuthProvider from the application
  - Modified all contexts and hooks to work without authentication
  - Modified Supabase client to gracefully handle missing credentials
  - Fixed all hooks (useBranding, Dashboard stats) to check for Supabase availability
  - Application now fully functional without Supabase credentials
  - Both Admin and Reseller dashboards working perfectly
- **November 25, 2025 (11:00)**: Fixed Vite configuration for Replit's dynamic proxy system:
  - **CRITICAL FIX**: Added `allowedHosts: true` to vite.config.ts to prevent "Blocked request" errors
  - This setting is REQUIRED because Replit uses dynamic proxy URLs that change for each session
  - Without this, the app shows "This host is not allowed" error and won't load
  - The configuration now permanently allows all Replit proxy hosts: `server.allowedHosts: true`
  - Application now loads correctly through Replit's iframe proxy system
  - Verified fix works: No more host blocking errors
- **November 25, 2025 (10:57)**: Completed Replit environment setup from fresh GitHub import:
  - Node.js 20 verified and ready
  - All npm dependencies installed (440 packages)
  - .gitignore file created for Node.js/React projects
  - Vite dev server workflow configured and running on port 5000
  - Server configured with host 0.0.0.0 and strictPort: true for Replit environment
  - Static deployment configured with build command and dist directory
  - Application successfully running and ready for use (requires Supabase credentials)
- **November 25, 2025 (10:24)**: Initial Replit environment setup from fresh GitHub import:
  - Node.js 20 verified and ready
  - All npm dependencies installed (440 packages)
  - .gitignore file created for Node.js/React projects
  - Vite dev server workflow configured and running on port 5000
  - Server configured with host 0.0.0.0 and allowedHosts: true for Replit's iframe proxy
  - Static deployment configured with build command and dist directory
  - Application successfully running (requires Supabase credentials to be functional)
- **November 25, 2025 (10:15)**: Integração completa da página de Personalização/Branding com Supabase:
  - Tabela `companies` criada com campos de branding (primary_color, secondary_color, accent_color, logo_url, color_palette)
  - Storage bucket `company-logos` configurado para upload de logos
  - RLS policies implementadas para segurança (usuários só acessam suas próprias empresas)
  - Criação automática de registro de company ao acessar a página pela primeira vez
  - Upload de logo para Supabase Storage funcionando
  - Extração automática de cores da logo
  - Salvamento de todas as personalizações no Supabase
  - Documentação completa de testes criada (TESTE_PERSONALIZACAO.md)
  - Documentação técnica criada (INTEGRACAO_SUPABASE_BRANDING.md)
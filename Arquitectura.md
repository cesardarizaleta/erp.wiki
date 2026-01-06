# Arquitectura del Sistema

Esta página describe la arquitectura técnica del ERP, siguiendo principios de modularidad y escalabilidad.

## Arquitectura General

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Database      │
│   (React)       │◄──►│   (Supabase)    │◄──►│   (PostgreSQL)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Features      │    │   Services      │    │   Tables        │
│   (Módulos)     │    │   (API)         │    │   (Esquemas)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Arquitectura por Features

El proyecto sigue una **arquitectura por features** (modular), donde cada funcionalidad es independiente:

```
src/features/[feature]/
├── pages/          # Componentes de página principales
├── services/       # Lógica de negocio y llamadas API
├── components/     # Componentes específicos del módulo
├── hooks/          # Hooks personalizados del módulo
├── types/          # Tipos TypeScript específicos
├── utils/          # Utilidades y helpers
└── index.ts        # Archivo de exports
```

### Beneficios
- **Mantenibilidad**: Código relacionado agrupado
- **Escalabilidad**: Fácil agregar nuevas features
- **Reutilización**: Componentes compartibles
- **Testing**: Tests aislados por módulo

## Tecnologías Principales

### Frontend
- **React 18**: Framework principal con hooks y concurrent features
- **TypeScript**: Tipado estático para mayor robustez
- **Vite**: Build tool rápido con HMR
- **Tailwind CSS**: Framework CSS utility-first
- **shadcn/ui + Radix UI**: Componentes UI accesibles y consistentes

### State Management
- **Zustand**: Store global ligero y simple
- **TanStack Query**: Gestión de estado server con caching automático
- **React Hook Form + Zod**: Formularios con validación

### Backend & Database
- **Supabase**: Backend-as-a-Service con PostgreSQL
- **Row Level Security (RLS)**: Seguridad a nivel de fila
- **Real-time subscriptions**: Actualizaciones en tiempo real

### Quality & Testing
- **ESLint + Prettier**: Calidad de código
- **Husky + lint-staged**: Git hooks para calidad
- **Vitest**: Testing unitario rápido
- **Playwright**: Testing E2E
- **Storybook**: Desarrollo de componentes aislado

## Flujo de Datos

```
Usuario → Componente → Hook → Servicio → Supabase → Database
    ↑           ↑         ↑         ↑         ↑         ↑
    └── Actualización ←──┼─── Cache ───┼─── API ───┼─── Query
```

### 1. Usuario Interactúa
- Eventos en componentes UI

### 2. Hooks Personalizados
- Lógica de estado y efectos
- Integración con stores globales

### 3. Servicios
- Llamadas API a Supabase
- Manejo de errores consistente
- Transformación de datos

### 4. Supabase
- Queries SQL optimizadas
- Autenticación y autorización
- Real-time subscriptions

## Seguridad

### Autenticación
- JWT tokens con Supabase Auth
- Refresh automático de tokens
- Protección de rutas con guards

### Autorización
- Roles y permisos por usuario
- RLS en base de datos
- Validación en frontend y backend

### Validación
- Zod schemas para validación de datos
- Sanitización de inputs
- Manejo de errores consistente

## Performance

### Optimizaciones
- **Code Splitting**: Carga lazy de features
- **Caching**: TanStack Query para API calls
- **Virtualización**: Para listas grandes
- **PWA**: Service workers para offline

### Métricas
- Bundle size monitoring
- Core Web Vitals
- Lighthouse scores

## Escalabilidad

### Horizontal
- Supabase escala automáticamente
- CDN para assets estáticos
- Load balancing potencial

### Vertical
- Arquitectura modular facilita crecimiento
- Micro-frontends potenciales
- API extensible

## Despliegue

### Producción
- **Vercel/Netlify**: Para frontend
- **Supabase**: Backend managed
- **CI/CD**: GitHub Actions

### Entornos
- **Development**: Local con hot reload
- **Staging**: Deploy automático de PRs
- **Production**: Deploy manual con tests

## Monitoreo y Logs

- **Error Boundaries**: Captura de errores en UI
- **Logging**: Winston para server-side
- **Analytics**: Integración con herramientas externas
- **Health Checks**: Endpoints de monitoreo
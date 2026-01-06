# Instalación y Configuración

Esta guía te ayudará a instalar y configurar el ERP en tu entorno local.

## Prerrequisitos

- **Node.js**: Versión 18 o superior
- **npm** o **bun**: Gestor de paquetes
- **Git**: Para clonar el repositorio
- **Cuenta de Supabase**: Para la base de datos y autenticación

## Instalación

### 1. Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/erp.git
cd erp
```

### 2. Instalar Dependencias

Usando npm:
```bash
npm install
```

O usando bun (recomendado):
```bash
bun install
```

> **Nota**: Si encuentras conflictos de peer dependencies, usa:
> ```bash
> npm install --legacy-peer-deps
> ```

### 3. Configurar Variables de Entorno

Copia el archivo de ejemplo:
```bash
cp .env.example .env
```

Edita `.env` con tus configuraciones:

```env
# Supabase
VITE_SUPABASE_URL=tu_supabase_url
VITE_SUPABASE_ANON_KEY=tu_supabase_anon_key

# Otras configuraciones
VITE_APP_NAME=Mi ERP
VITE_APP_VERSION=1.0.0
```

### 4. Configurar Supabase

1. Crea un proyecto en [Supabase](https://supabase.com)
2. Ejecuta las migraciones de base de datos (ubicadas en `supabase/migrations/`)
3. Configura las políticas de Row Level Security (RLS)
4. Obtén las claves API del dashboard de Supabase

### 5. Ejecutar el Proyecto

```bash
# Desarrollo
npm run dev
# o
bun run dev

# Construir para producción
npm run build
```

## Configuración Avanzada

### Base de Datos

El sistema utiliza PostgreSQL a través de Supabase. Las tablas principales incluyen:

- `profiles`: Perfiles de usuarios
- `clientes`: Información de clientes
- `productos`: Catálogo de productos
- `ventas`: Registros de ventas
- `gastos`: Registros de gastos

### Autenticación

- Implementada con Supabase Auth
- Soporta email/password y proveedores OAuth
- Roles: admin, usuario

### PWA (Progressive Web App)

El proyecto incluye configuración PWA con Vite PWA Plugin para instalación como app nativa.

## Verificación de Instalación

Ejecuta los tests para verificar que todo funciona:

```bash
npm run test
npm run test:e2e
```

## Solución de Problemas

### Error de Peer Dependencies
```bash
npm install --legacy-peer-deps
```

### Problemas con Supabase
- Verifica que las variables de entorno sean correctas
- Asegúrate de que las migraciones se hayan ejecutado
- Revisa los logs de Supabase en el dashboard

### Puertos Ocupados
Por defecto, el servidor corre en `http://localhost:5173`. Si el puerto está ocupado:
```bash
npm run dev -- --port 3000
```

## Próximos Pasos

Una vez instalado, ve a [Primeros Pasos](Primeros-Pasos) para aprender a usar el sistema.
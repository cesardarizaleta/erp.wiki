# Autenticación

El módulo de autenticación maneja el login, registro y gestión de usuarios del sistema.

## Funcionalidades

### Login
- Autenticación con email y contraseña
- Recuperación de contraseña
- Persistencia de sesión

### Registro
- Creación de cuentas nuevas
- Validación de email
- Asignación de roles por defecto

### Gestión de Perfil
- Actualización de información personal
- Cambio de contraseña
- Configuración de preferencias

## Roles y Permisos

### Tipos de Usuario
- **Admin**: Acceso completo a todas las funciones
- **Usuario**: Acceso limitado según permisos

### Permisos por Módulo
- Lectura/Escritura en clientes
- Gestión de ventas
- Acceso a reportes
- Configuración del sistema

## Implementación Técnica

### Servicios
```typescript
// src/features/auth/services/authService.ts
export const authService = {
  async signIn(email: string, password: string) {
    // Lógica de login con Supabase
  },
  async signUp(userData: UserData) {
    // Registro de usuario
  },
  async signOut() {
    // Logout
  }
};
```

### Hooks
```typescript
// src/features/auth/hooks/useAuth.ts
export function useAuth() {
  const { data: user, isLoading } = useQuery({
    queryKey: ['auth-user'],
    queryFn: authService.getCurrentUser,
  });

  return { user, isLoading, signIn, signOut };
}
```

### Componentes
- `LoginForm`: Formulario de inicio de sesión
- `RegisterForm`: Formulario de registro
- `AuthGuard`: Protector de rutas
- `ProfileSettings`: Configuración de perfil

## Flujo de Autenticación

```mermaid
graph TD
    A[Usuario no autenticado] --> B[Login/Register]
    B --> C{¿Credenciales válidas?}
    C -->|Sí| D[Crear sesión JWT]
    C -->|No| B
    D --> E[Acceso al sistema]
    E --> F[AuthGuard verifica token]
    F -->|Válido| G[Acceso permitido]
    F -->|Expirado| H[Refresh token]
    H --> G
    F -->|Inválido| A
```

## Seguridad

### Medidas Implementadas
- Hashing de contraseñas con bcrypt
- JWT tokens con expiración
- Refresh tokens para sesiones largas
- Protección CSRF
- Rate limiting en login

### Mejores Prácticas
- No almacenar contraseñas en localStorage
- Usar HTTPS en producción
- Validación de inputs en cliente y servidor
- Logs de actividad sospechosa

## Configuración

### Variables de Entorno
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_anon_key
```

### Políticas de Supabase
```sql
-- Habilitar RLS
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- Política para usuarios ver su propio perfil
CREATE POLICY "Users can view own profile" ON profiles
  FOR SELECT USING (auth.uid() = id);
```

## Testing

### Tests Unitarios
```typescript
describe('authService', () => {
  it('should sign in user successfully', async () => {
    // Test implementation
  });
});
```

### Tests E2E
- Login exitoso
- Login fallido
- Recuperación de contraseña
- Acceso a rutas protegidas

## Solución de Problemas

### Problemas Comunes
- **Token expirado**: Se refresca automáticamente
- **Sesión perdida**: Requiere re-login
- **Permisos insuficientes**: Contactar al admin

### Debug
- Revisar logs de Supabase
- Verificar configuración de RLS
- Comprobar variables de entorno
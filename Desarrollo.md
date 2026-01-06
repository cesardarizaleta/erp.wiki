# Guía de Desarrollo

Esta guía está dirigida a desarrolladores que quieren contribuir al proyecto ERP.

## Entorno de Desarrollo

### Prerrequisitos
- Node.js 18+
- npm o bun
- Git
- VS Code (recomendado)
- Cuenta GitHub

### Configuración Inicial
```bash
# Clonar repositorio
git clone https://github.com/tu-usuario/erp.git
cd erp

# Instalar dependencias
bun install

# Configurar pre-commit hooks
npm run prepare

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus claves de Supabase
```

### Extensiones VS Code Recomendadas
- TypeScript and JavaScript Language Features
- ESLint
- Prettier
- GitLens
- Auto Rename Tag
- Bracket Pair Colorizer

## Estructura del Proyecto

```
src/
├── features/          # Módulos por feature
│   ├── auth/         # Autenticación
│   ├── clientes/     # Gestión de clientes
│   ├── ventas/       # Módulo de ventas
│   └── ...
├── components/        # Componentes compartidos
├── hooks/            # Hooks personalizados
├── lib/              # Utilidades
├── services/         # Servicios API
├── stores/           # Estado global (Zustand)
├── types/            # Tipos TypeScript
└── ...
```

## Arquitectura por Features

Cada feature es un módulo independiente con:
- **pages/**: Componentes de página
- **services/**: Lógica de API
- **components/**: UI específica
- **hooks/**: Lógica reutilizable
- **types/**: Definiciones TypeScript
- **utils/**: Helpers específicos

### Crear Nueva Feature
```bash
# Usar el script incluido
npm run generate

# O manualmente crear estructura
mkdir -p src/features/nueva-feature/{pages,services,components,hooks,types,utils}
```

## Desarrollo de Componentes

### Patrón Recomendado
```typescript
// src/features/clientes/components/ClienteForm.tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Button } from '@/components/ui/button';
import { Form, FormControl, FormField, FormItem, FormLabel, FormMessage } from '@/components/ui/form';

const clienteSchema = z.object({
  nombre: z.string().min(1, 'Nombre requerido'),
  email: z.string().email('Email inválido'),
});

type ClienteFormData = z.infer<typeof clienteSchema>;

interface ClienteFormProps {
  onSubmit: (data: ClienteFormData) => void;
  isLoading?: boolean;
}

export function ClienteForm({ onSubmit, isLoading }: ClienteFormProps) {
  const form = useForm<ClienteFormData>({
    resolver: zodResolver(clienteSchema),
    defaultValues: {
      nombre: '',
      email: '',
    },
  });

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
        <FormField
          control={form.control}
          name="nombre"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Nombre</FormLabel>
              <FormControl>
                <Input {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit" disabled={isLoading}>
          {isLoading ? 'Guardando...' : 'Guardar'}
        </Button>
      </form>
    </Form>
  );
}
```

## Gestión de Estado

### Zustand Stores
```typescript
// src/stores/clienteStore.ts
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

interface ClienteState {
  clientes: Cliente[];
  isLoading: boolean;
  error: string | null;
  fetchClientes: () => Promise<void>;
  addCliente: (cliente: Cliente) => void;
}

export const useClienteStore = create<ClienteState>()(
  devtools(
    (set, get) => ({
      clientes: [],
      isLoading: false,
      error: null,

      fetchClientes: async () => {
        set({ isLoading: true, error: null });
        try {
          const response = await clienteService.getAll();
          set({ clientes: response.data || [] });
        } catch (error) {
          set({ error: error.message });
        } finally {
          set({ isLoading: false });
        }
      },

      addCliente: (cliente) => {
        set((state) => ({
          clientes: [...state.clientes, cliente],
        }));
      },
    }),
    { name: 'cliente-store' }
  )
);
```

### React Query para Server State
```typescript
// src/features/clientes/hooks/useClientes.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { clienteService } from '../services/clienteService';
import { useToast } from '@/hooks/use-toast';

export function useClientes() {
  const { toast } = useToast();
  const queryClient = useQueryClient();

  const { data, isLoading, error } = useQuery({
    queryKey: ['clientes'],
    queryFn: clienteService.getAll,
  });

  const createMutation = useMutation({
    mutationFn: clienteService.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['clientes'] });
      toast({
        title: "Éxito",
        description: "Cliente creado correctamente"
      });
    },
    onError: (error) => {
      toast({
        title: "Error",
        description: error.message,
        variant: "destructive"
      });
    }
  });

  return {
    clientes: data?.data,
    isLoading,
    error,
    create: createMutation.mutate,
    isCreating: createMutation.isPending,
  };
}
```

## API y Servicios

### Patrón de Servicio
```typescript
// src/features/clientes/services/clienteService.ts
import { supabaseWrapper } from '@/services/supabaseWrapper';
import { ErrorFactory } from '@/lib/errors';
import type { Cliente } from '../types/cliente';

export const clienteService = {
  async getAll(): Promise<{ data: Cliente[] | null; error: string | null }> {
    try {
      const { data, error } = await supabaseWrapper
        .from('clientes')
        .select('*')
        .order('created_at', { ascending: false });

      if (error) throw ErrorFactory.network(error.message);

      return { data, error: null };
    } catch (error) {
      return { data: null, error: error.message };
    }
  },

  async create(cliente: Omit<Cliente, 'id' | 'createdAt'>): Promise<{ data: Cliente | null; error: string | null }> {
    try {
      const { data, error } = await supabaseWrapper
        .from('clientes')
        .insert(cliente)
        .select()
        .single();

      if (error) throw ErrorFactory.network(error.message);

      return { data, error: null };
    } catch (error) {
      return { data: null, error: error.message };
    }
  },
};
```

## Testing

### Tests Unitarios (Vitest)
```typescript
// src/features/clientes/components/ClienteForm.test.tsx
import { render, screen } from '@testing-library/react';
import { ClienteForm } from './ClienteForm';

describe('ClienteForm', () => {
  it('renders form fields', () => {
    render(<ClienteForm onSubmit={jest.fn()} />);

    expect(screen.getByLabelText(/nombre/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/email/i)).toBeInTheDocument();
  });

  it('validates required fields', async () => {
    const mockSubmit = jest.fn();
    render(<ClienteForm onSubmit={mockSubmit} />);

    const submitButton = screen.getByRole('button', { name: /guardar/i });
    fireEvent.click(submitButton);

    await waitFor(() => {
      expect(screen.getByText(/nombre requerido/i)).toBeInTheDocument();
    });
  });
});
```

### Tests E2E (Playwright)
```typescript
// tests/e2e/clientes.spec.ts
import { test, expect } from '@playwright/test';

test('crear cliente', async ({ page }) => {
  await page.goto('/clientes');

  await page.click('text=Nuevo Cliente');
  await page.fill('[placeholder="Nombre"]', 'Cliente Test');
  await page.fill('[placeholder="Email"]', 'test@example.com');
  await page.click('text=Guardar');

  await expect(page.locator('text=Cliente creado')).toBeVisible();
});
```

## Calidad de Código

### ESLint + Prettier
```bash
# Verificar calidad
npm run code-quality

# Auto-fix
npm run code-quality:fix
```

### Commits
Usa mensajes descriptivos:
```
feat: agregar búsqueda de clientes
fix: corregir cálculo de IVA en ventas
docs: actualizar README con nueva feature
```

### Pull Requests
- Describe claramente los cambios
- Incluye tests para nuevas funcionalidades
- Actualiza documentación si es necesario
- Pasa todos los checks de CI

## Debugging

### Herramientas
- React DevTools para componentes
- Redux DevTools para Zustand
- Network tab para API calls
- Console logs con niveles apropiados

### Logging
```typescript
import { logger } from '@/lib/logger';

logger.info('Cliente creado', { clienteId: id });
logger.error('Error al crear cliente', { error: error.message });
```

## Despliegue

### Desarrollo Local
```bash
npm run dev
```

### Build de Producción
```bash
npm run build
npm run preview
```

### Variables de Entorno
```env
# Desarrollo
VITE_SUPABASE_URL=http://localhost:54321
VITE_SUPABASE_ANON_KEY=your-dev-key

# Producción
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-prod-key
```

## Contribución

### Flujo de Trabajo
1. Fork el repositorio
2. Crea una branch: `git checkout -b feature/nueva-funcionalidad`
3. Commit cambios: `git commit -m 'feat: descripción'`
4. Push: `git push origin feature/nueva-funcionalidad`
5. Abre Pull Request

### Guías
- [Código de Conducta](https://github.com/tu-usuario/erp/blob/main/.github/CODE_OF_CONDUCT.md)
- [Guía de Contribución](https://github.com/tu-usuario/erp/blob/main/.github/CONTRIBUTING.md)
- [Plantilla de PR](https://github.com/tu-usuario/erp/blob/main/.github/PULL_REQUEST_TEMPLATE.md)

## Recursos Adicionales

- [Documentación de React](https://react.dev)
- [Supabase Docs](https://supabase.com/docs)
- [Zustand Docs](https://zustand-demo.pmnd.rs)
- [React Query Docs](https://tanstack.com/query)
- [shadcn/ui Docs](https://ui.shadcn.com)
# Guía de Testing

El ERP cuenta con una suite completa de tests para asegurar calidad y estabilidad.

## Tipos de Tests

### Unit Tests
Tests de componentes individuales, funciones y lógica de negocio.

### Integration Tests
Tests de interacción entre componentes y servicios.

### E2E Tests
Tests de flujos completos desde la perspectiva del usuario.

### Performance Tests
Tests de carga y rendimiento del sistema.

## Herramientas

- **Vitest**: Framework de testing unitario
- **React Testing Library**: Testing de componentes React
- **Playwright**: Testing E2E
- **MSW**: Mock de APIs para tests

## Configuración

### Vitest Config
```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react-swc';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    globals: true,
    coverage: {
      reporter: ['text', 'json', 'html'],
      exclude: ['node_modules/', 'src/test/'],
    },
  },
});
```

### Setup de Tests
```typescript
// src/test/setup.ts
import '@testing-library/jest-dom';
import { expect, afterEach } from 'vitest';
import { cleanup } from '@testing-library/react';
import * as matchers from '@testing-library/jest-dom/matchers';

// Extender expect con matchers de jest-dom
expect.extend(matchers);

// Limpiar después de cada test
afterEach(() => {
  cleanup();
});
```

## Tests Unitarios

### Componentes
```typescript
// src/features/clientes/components/ClienteForm.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { ClienteForm } from './ClienteForm';

describe('ClienteForm', () => {
  const mockOnSubmit = vi.fn();

  beforeEach(() => {
    mockOnSubmit.mockClear();
  });

  it('renders form fields correctly', () => {
    render(<ClienteForm onSubmit={mockOnSubmit} />);

    expect(screen.getByLabelText(/nombre/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/email/i)).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /guardar/i })).toBeInTheDocument();
  });

  it('validates required fields', async () => {
    render(<ClienteForm onSubmit={mockOnSubmit} />);

    const submitButton = screen.getByRole('button', { name: /guardar/i });
    fireEvent.click(submitButton);

    await waitFor(() => {
      expect(screen.getByText(/nombre requerido/i)).toBeInTheDocument();
    });

    expect(mockOnSubmit).not.toHaveBeenCalled();
  });

  it('submits form with valid data', async () => {
    render(<ClienteForm onSubmit={mockOnSubmit} />);

    fireEvent.change(screen.getByLabelText(/nombre/i), {
      target: { value: 'Cliente Test' },
    });
    fireEvent.change(screen.getByLabelText(/email/i), {
      target: { value: 'test@example.com' },
    });

    const submitButton = screen.getByRole('button', { name: /guardar/i });
    fireEvent.click(submitButton);

    await waitFor(() => {
      expect(mockOnSubmit).toHaveBeenCalledWith({
        nombre: 'Cliente Test',
        email: 'test@example.com',
      });
    });
  });

  it('shows loading state', () => {
    render(<ClienteForm onSubmit={mockOnSubmit} isLoading={true} />);

    expect(screen.getByRole('button', { name: /guardando/i })).toBeDisabled();
  });
});
```

### Hooks
```typescript
// src/features/clientes/hooks/useClientes.test.ts
import { renderHook, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { useClientes } from './useClientes';

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false },
    },
  });

  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
};

describe('useClientes', () => {
  it('fetches clientes successfully', async () => {
    const { result } = renderHook(() => useClientes(), {
      wrapper: createWrapper(),
    });

    await waitFor(() => {
      expect(result.current.isLoading).toBe(false);
    });

    expect(result.current.clientes).toBeDefined();
    expect(result.current.error).toBeNull();
  });
});
```

### Servicios
```typescript
// src/features/clientes/services/clienteService.test.ts
import { describe, it, expect, vi } from 'vitest';
import { clienteService } from './clienteService';

// Mock de Supabase
vi.mock('@/services/supabaseWrapper', () => ({
  supabaseWrapper: {
    from: vi.fn(() => ({
      select: vi.fn(() => ({
        order: vi.fn(() => ({
          data: [
            { id: '1', nombre: 'Cliente 1' },
            { id: '2', nombre: 'Cliente 2' },
          ],
          error: null,
        })),
      })),
    })),
  },
}));

describe('clienteService', () => {
  describe('getAll', () => {
    it('returns clientes data', async () => {
      const result = await clienteService.getAll();

      expect(result.data).toHaveLength(2);
      expect(result.error).toBeNull();
    });
  });
});
```

## Tests E2E

### Configuración de Playwright
```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
  ],
});
```

### Tests E2E
```typescript
// tests/e2e/auth.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Autenticación', () => {
  test('login exitoso', async ({ page }) => {
    await page.goto('/login');

    await page.fill('[placeholder="Email"]', 'admin@example.com');
    await page.fill('[placeholder="Contraseña"]', 'password123');
    await page.click('text=Iniciar Sesión');

    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('text=Dashboard')).toBeVisible();
  });

  test('login fallido', async ({ page }) => {
    await page.goto('/login');

    await page.fill('[placeholder="Email"]', 'admin@example.com');
    await page.fill('[placeholder="Contraseña"]', 'wrongpassword');
    await page.click('text=Iniciar Sesión');

    await expect(page.locator('text=Credenciales inválidas')).toBeVisible();
  });
});
```

```typescript
// tests/e2e/clientes.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Gestión de Clientes', () => {
  test.beforeEach(async ({ page }) => {
    // Login antes de cada test
    await page.goto('/login');
    await page.fill('[placeholder="Email"]', 'admin@example.com');
    await page.fill('[placeholder="Contraseña"]', 'password123');
    await page.click('text=Iniciar Sesión');
    await expect(page).toHaveURL('/dashboard');
  });

  test('crear cliente', async ({ page }) => {
    await page.goto('/clientes');

    await page.click('text=Nuevo Cliente');
    await page.fill('[placeholder="Nombre"]', 'Cliente E2E Test');
    await page.fill('[placeholder="Email"]', 'e2e@test.com');
    await page.click('text=Guardar');

    await expect(page.locator('text=Cliente creado correctamente')).toBeVisible();
    await expect(page.locator('text=Cliente E2E Test')).toBeVisible();
  });

  test('buscar cliente', async ({ page }) => {
    await page.goto('/clientes');

    await page.fill('[placeholder="Buscar clientes..."]', 'Cliente E2E Test');
    await page.press('Enter');

    await expect(page.locator('text=Cliente E2E Test')).toBeVisible();
  });
});
```

## Testing de API

### Con MSW (Mock Service Worker)
```typescript
// src/test/mocks/handlers.ts
import { rest } from 'msw';

export const handlers = [
  rest.get('/api/clientes', (req, res, ctx) => {
    return res(
      ctx.json({
        data: [
          { id: '1', nombre: 'Cliente Mock', email: 'mock@test.com' },
        ],
        pagination: { page: 1, total: 1 },
      })
    );
  }),

  rest.post('/api/clientes', (req, res, ctx) => {
    return res(
      ctx.status(201),
      ctx.json({
        id: '2',
        nombre: req.body.nombre,
        email: req.body.email,
      })
    );
  }),
];
```

```typescript
// src/test/mocks/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

## Cobertura de Código

### Configuración
```json
// package.json
{
  "scripts": {
    "test:coverage": "vitest run --coverage"
  }
}
```

### Reporte de Cobertura
```bash
npm run test:coverage
```

Objetivos de cobertura:
- **Statements**: > 80%
- **Branches**: > 75%
- **Functions**: > 85%
- **Lines**: > 80%

## CI/CD Testing

### GitHub Actions
```yaml
# .github/workflows/test.yml
name: Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run type-check
      - run: npm run lint
      - run: npm run test:run
      - run: npm run test:e2e
```

## Mejores Prácticas

### Estructura de Tests
- Un archivo de test por componente/hook/servicio
- Tests descriptivos con nombres claros
- Arrange-Act-Assert pattern
- Tests independientes entre sí

### Mocks y Stubs
- Mock de APIs externas
- Stub de funciones complejas
- Fixtures para datos de prueba

### Testing de Errores
- Tests de casos de error
- Validación de mensajes de error
- Manejo de excepciones

### Performance
- Tests rápidos (< 100ms por test)
- Paralelización cuando sea posible
- Evitar tests flaky

## Debugging de Tests

### Herramientas
- `--reporter=verbose` para output detallado
- `debugger` statements en tests
- `console.log` para debugging
- Playwright UI mode: `npm run test:e2e:ui`

### Tests Flaky
- Evitar timeouts arbitrarios
- Usar `waitFor` apropiadamente
- Mock de timestamps y datos aleatorios
- Aislar estado entre tests

## Métricas y Reportes

### Dashboard de Calidad
- Cobertura de código
- Número de tests
- Tiempo de ejecución
- Tasa de éxito

### Alertas
- Cobertura por debajo del umbral
- Tests fallando en CI
- Rendimiento degradado

## Contribución

### Tests en PRs
- Todos los PRs deben incluir tests
- Tests deben pasar en CI
- Mantener cobertura existente
- Code review incluye revisión de tests

### Guías de Testing
- [Testing Library Docs](https://testing-library.com)
- [Vitest Docs](https://vitest.dev)
- [Playwright Docs](https://playwright.dev)
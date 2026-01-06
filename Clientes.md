# Gestión de Clientes

El módulo de clientes permite administrar toda la información relacionada con los clientes de la empresa.

## Funcionalidades Principales

### Registro de Clientes
- Creación de perfiles de cliente
- Información básica: nombre, contacto, dirección
- Datos fiscales: RUT, razón social
- Clasificación: tipo de cliente, segmento

### Gestión de Contactos
- Múltiples contactos por cliente
- Información de contacto: email, teléfono, cargo
- Historial de interacciones

### Seguimiento y Analytics
- Historial de compras
- Valor total de compras
- Frecuencia de compra
- Estado de actividad

## Campos del Modelo Cliente

```typescript
interface Cliente {
  id: string;
  nombre: string;
  apellido?: string;
  email: string;
  telefono?: string;
  rut?: string;
  razonSocial?: string;
  direccion?: string;
  ciudad?: string;
  tipoCliente: 'persona' | 'empresa';
  segmento: 'premium' | 'regular' | 'ocasional';
  estado: 'activo' | 'inactivo';
  fechaCreacion: Date;
  ultimaCompra?: Date;
  totalCompras: number;
  notas?: string;
}
```

## Interfaz de Usuario

### Página Principal de Clientes
- Lista paginada de clientes
- Filtros por: nombre, estado, segmento, fecha
- Búsqueda en tiempo real
- Acciones rápidas: editar, ver detalle, desactivar

### Formulario de Cliente
- Campos validados con Zod
- Autocompletado inteligente
- Validación de RUT chileno
- Subida de avatar/logo

### Vista de Detalle
- Información completa del cliente
- Historial de ventas relacionadas
- Contactos asociados
- Notas y comentarios

## API Endpoints

### Servicios Disponibles
```typescript
// src/features/clientes/services/clienteService.ts
export const clienteService = {
  // Obtener todos los clientes
  async getAll(params?: ClienteFilters): Promise<Cliente[]>,

  // Obtener cliente por ID
  async getById(id: string): Promise<Cliente>,

  // Crear nuevo cliente
  async create(data: CreateClienteData): Promise<Cliente>,

  // Actualizar cliente
  async update(id: string, data: UpdateClienteData): Promise<Cliente>,

  // Desactivar cliente
  async deactivate(id: string): Promise<void>,

  // Buscar clientes
  async search(query: string): Promise<Cliente[]>,
};
```

## Hooks Personalizados

### useClientes
```typescript
export function useClientes(filters?: ClienteFilters) {
  const { data, isLoading, error } = useQuery({
    queryKey: ['clientes', filters],
    queryFn: () => clienteService.getAll(filters),
  });

  const createMutation = useMutation({
    mutationFn: clienteService.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['clientes'] });
      toast({ title: "Cliente creado", description: "El cliente ha sido registrado exitosamente." });
    },
  });

  return {
    clientes: data,
    isLoading,
    error,
    create: createMutation.mutate,
    isCreating: createMutation.isPending,
  };
}
```

## Validación y Reglas de Negocio

### Validaciones
- Email único en el sistema
- RUT válido (para Chile)
- Teléfono con formato correcto
- Campos requeridos según tipo de cliente

### Reglas de Negocio
- No se puede eliminar cliente con ventas activas
- Desactivación lógica (soft delete)
- Historial de cambios auditado

## Integraciones

### Con Ventas
- Selección de cliente en nueva venta
- Actualización automática de estadísticas
- Alertas de clientes inactivos

### Con Cobranza
- Vinculación con deudas pendientes
- Historial de pagos por cliente

## Reportes y Analytics

### Métricas Disponibles
- Total de clientes activos
- Clientes por segmento
- Top clientes por volumen de compra
- Tasa de retención de clientes

### Exportación
- Exportar lista a Excel/CSV
- Filtros aplicados en exportación
- Formatos personalizables

## Testing

### Cobertura de Tests
- Creación de cliente válido
- Validaciones de campos
- Búsqueda y filtros
- Integración con ventas

### Tests E2E
- Flujo completo de creación de cliente
- Edición de información
- Navegación entre vistas

## Optimizaciones

### Performance
- Paginación en API
- Caching con React Query
- Lazy loading de detalles
- Virtualización para listas grandes

### UX
- Autocompletado en búsquedas
- Shortcuts de teclado
- Loading states consistentes
- Mensajes de error claros
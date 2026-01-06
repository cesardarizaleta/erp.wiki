# Gestión de Ventas

El módulo de ventas maneja todo el proceso de ventas, desde la creación de cotizaciones hasta la facturación final.

## Funcionalidades Principales

### Creación de Ventas
- Selección de cliente
- Agregado de productos del inventario
- Cálculo automático de totales
- Aplicación de descuentos y promociones

### Estados de Venta
- **Borrador**: Venta en proceso
- **Confirmada**: Venta aprobada
- **Facturada**: Factura generada
- **Pagada**: Pago recibido
- **Cancelada**: Venta anulada

### Facturación
- Generación automática de facturas
- Numeración secuencial
- Formatos PDF personalizables
- Envío por email

## Modelo de Datos

```typescript
interface Venta {
  id: string;
  numeroFactura: string;
  clienteId: string;
  cliente?: Cliente;
  items: VentaItem[];
  subtotal: number;
  descuento: number;
  impuesto: number;
  total: number;
  estado: 'borrador' | 'confirmada' | 'facturada' | 'pagada' | 'cancelada';
  fechaCreacion: Date;
  fechaConfirmacion?: Date;
  fechaPago?: Date;
  notas?: string;
  vendedorId: string;
}

interface VentaItem {
  id: string;
  productoId: string;
  producto?: Producto;
  cantidad: number;
  precioUnitario: number;
  descuento: number;
  total: number;
}
```

## Flujo de Trabajo

```mermaid
graph TD
    A[Nueva Venta] --> B[Seleccionar Cliente]
    B --> C[Agregar Productos]
    C --> D[Calcular Totales]
    D --> E[Confirmar Venta]
    E --> F{¿Requiere Factura?}
    F -->|Sí| G[Generar Factura]
    F -->|No| H[Marcar como Pagada]
    G --> I[Enviar Factura]
    I --> H
    H --> J[Actualizar Inventario]
    J --> K[Fin]
```

## Interfaz de Usuario

### Página de Ventas
- Lista de ventas con filtros
- Estados visuales por colores
- Acciones: ver, editar, cancelar
- Estadísticas rápidas

### Formulario de Nueva Venta
- Búsqueda de cliente
- Selector de productos con stock
- Cálculo en tiempo real
- Vista previa de factura

### Vista de Detalle
- Información completa de la venta
- Items con detalles
- Historial de estados
- Acciones disponibles

## Integraciones

### Con Inventario
- Validación de stock disponible
- Actualización automática al confirmar venta
- Alertas de stock bajo

### Con Clientes
- Historial de compras por cliente
- Información de contacto para facturación
- Preferencias de pago

### Con Cobranza
- Vinculación automática de deudas
- Recordatorios de pago
- Reportes de morosidad

## Cálculos y Lógica

### Subtotal
```typescript
const subtotal = items.reduce((sum, item) =>
  sum + (item.cantidad * item.precioUnitario), 0
);
```

### Descuentos
- Porcentaje global
- Descuento por item
- Promociones automáticas

### Impuestos
- IVA configurable (19% por defecto en Chile)
- Exenciones por tipo de producto
- Cálculo automático

## API y Servicios

### Endpoints Principales
```typescript
export const ventaService = {
  async getAll(params?: VentaFilters): Promise<Venta[]>,
  async getById(id: string): Promise<Venta>,
  async create(data: CreateVentaData): Promise<Venta>,
  async update(id: string, data: UpdateVentaData): Promise<Venta>,
  async confirm(id: string): Promise<Venta>,
  async cancel(id: string, reason: string): Promise<Venta>,
  async generateFactura(id: string): Promise<Factura>,
};
```

## Validaciones

### Reglas de Negocio
- Stock suficiente para todos los items
- Cliente activo
- Montos positivos
- Fechas válidas

### Validaciones Técnicas
- IDs existentes
- Cantidades positivas
- Precios válidos
- Estados permitidos

## Reportes

### Tipos de Reporte
- Ventas por período
- Ventas por cliente
- Ventas por producto
- Rendimiento de vendedores

### Exportación
- PDF de facturas
- Excel de reportes
- CSV de datos crudos

## Testing

### Escenarios de Test
- Venta completa exitosa
- Validaciones de stock
- Cálculos correctos
- Estados de transición

### Cobertura
- Unit tests para cálculos
- Integration tests con inventario
- E2E para flujo completo

## Optimizaciones

### Performance
- Paginación de listas grandes
- Caching de productos frecuentes
- Lazy loading de detalles

### UX
- Autocompletado de productos
- Cálculos en tiempo real
- Confirmaciones de acciones
- Mensajes de éxito/error
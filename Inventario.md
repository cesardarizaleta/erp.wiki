# Gestión de Inventario

El módulo de inventario controla el stock de productos, proveedores y movimientos de mercancía.

## Funcionalidades Principales

### Catálogo de Productos
- Registro de productos con detalles completos
- Categorización jerárquica
- Información de proveedores
- Control de precios y costos

### Control de Stock
- Cantidades disponibles por producto
- Alertas de stock mínimo
- Movimientos de entrada/salida
- Ajustes manuales de inventario

### Gestión de Proveedores
- Directorio de proveedores
- Información de contacto
- Historial de compras
- Evaluación de rendimiento

## Modelo de Datos

```typescript
interface Producto {
  id: string;
  nombre: string;
  descripcion?: string;
  sku: string;
  categoriaId: string;
  precioVenta: number;
  precioCosto: number;
  stockActual: number;
  stockMinimo: number;
  proveedorId?: string;
  activo: boolean;
  fechaCreacion: Date;
}

interface MovimientoInventario {
  id: string;
  productoId: string;
  tipo: 'entrada' | 'salida' | 'ajuste';
  cantidad: number;
  motivo: string;
  referencia?: string; // ID de venta, compra, etc.
  fecha: Date;
  usuarioId: string;
}

interface Proveedor {
  id: string;
  nombre: string;
  contacto: string;
  email?: string;
  telefono?: string;
  direccion?: string;
  activo: boolean;
}
```

## Estados del Inventario

### Estados de Producto
- **Activo**: Disponible para venta
- **Inactivo**: No disponible temporalmente
- **Agotado**: Stock = 0
- **Stock Bajo**: Stock ≤ stock mínimo

### Tipos de Movimiento
- **Entrada**: Compras a proveedores
- **Salida**: Ventas realizadas
- **Ajuste**: Correcciones manuales
- **Transferencia**: Movimientos entre ubicaciones

## Interfaz de Usuario

### Página de Productos
- Lista con filtros y búsqueda
- Estados visuales por colores
- Acciones: editar, ajustar stock, desactivar

### Formulario de Producto
- Campos validados
- Subida de imágenes
- Selección de categoría y proveedor
- Configuración de stock mínimo

### Vista de Movimientos
- Historial completo por producto
- Filtros por tipo y fecha
- Exportación a Excel

## Integraciones

### Con Ventas
- Validación de stock antes de venta
- Actualización automática al confirmar
- Alertas de productos sin stock

### Con Compras
- Recepción de mercancía
- Actualización de costos promedio
- Vinculación con proveedores

## Cálculos y Lógica

### Valor de Inventario
```typescript
const valorInventario = productos.reduce((total, producto) =>
  total + (producto.stockActual * producto.precioCosto), 0
);
```

### Punto de Reorden
```typescript
const necesitaReorden = producto.stockActual <= producto.stockMinimo;
```

### Costo Promedio Ponderado
```typescript
const nuevoCosto = ((stockActual * costoActual) + (cantidadNueva * costoNuevo)) /
                   (stockActual + cantidadNueva);
```

## API Endpoints

### Servicios de Inventario
```typescript
export const inventarioService = {
  // Productos
  async getProductos(params?: ProductoFilters): Promise<Producto[]>,
  async createProducto(data: CreateProductoData): Promise<Producto>,
  async updateProducto(id: string, data: UpdateProductoData): Promise<Producto>,

  // Movimientos
  async getMovimientos(productoId?: string): Promise<MovimientoInventario[]>,
  async createMovimiento(data: CreateMovimientoData): Promise<MovimientoInventario>,

  // Proveedores
  async getProveedores(): Promise<Proveedor[]>,
  async createProveedor(data: CreateProveedorData): Promise<Proveedor>,
};
```

## Validaciones

### Reglas de Negocio
- SKU único por producto
- Stock no puede ser negativo
- Precio de venta > precio de costo
- Stock mínimo ≥ 0

### Validaciones Técnicas
- IDs de referencias existentes
- Cantidades positivas para movimientos
- Fechas válidas

## Reportes

### Tipos de Reporte
- Valor total de inventario
- Productos más vendidos
- Rotación de inventario
- Proveedores por volumen

### KPIs
- Cobertura de stock (días)
- Tasa de agotamiento
- Precisión de inventario
- Costo de almacenamiento

## Alertas y Notificaciones

### Tipos de Alerta
- **Stock Bajo**: Productos por debajo del mínimo
- **Agotado**: Productos sin stock
- **Sobre Stock**: Exceso de inventario
- **Caducidad**: Productos próximos a vencer

### Configuración
- Umbrales personalizables
- Destinatarios por email
- Frecuencia de notificaciones

## Testing

### Cobertura de Tests
- CRUD de productos
- Cálculos de stock
- Validaciones de movimientos
- Integración con ventas

### Escenarios Críticos
- Concurrencia en actualizaciones
- Rollback en errores
- Consistencia de datos

## Optimizaciones

### Performance
- Indexación de búsquedas
- Paginación de listas grandes
- Caching de productos frecuentes
- Batch updates para movimientos masivos

### Escalabilidad
- Particionamiento por categorías
- Archivado de movimientos antiguos
- Cálculos en background
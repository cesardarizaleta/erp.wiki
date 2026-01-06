# Gestión de Gastos

El módulo de gastos permite registrar, categorizar y analizar todos los gastos operativos de la empresa.

## Funcionalidades Principales

### Registro de Gastos
- Categorización jerárquica de gastos
- Registro manual o automático
- Adjunto de comprobantes
- Aprobación de gastos (opcional)

### Categorización
- Gastos fijos vs variables
- Por departamento/area
- Recurrentes vs únicos
- Deducibles vs no deducibles

### Análisis y Reportes
- Tendencias de gastos por período
- Comparativos mes a mes
- Presupuesto vs real
- KPIs de control de costos

## Modelo de Datos

```typescript
interface Gasto {
  id: string;
  descripcion: string;
  monto: number;
  categoriaId: string;
  subcategoriaId?: string;
  fecha: Date;
  tipo: 'fijo' | 'variable' | 'recurrente';
  estado: 'pendiente' | 'aprobado' | 'rechazado' | 'pagado';
  proveedor?: string;
  numeroFactura?: string;
  comprobanteUrl?: string;
  notas?: string;
  usuarioId: string;
  departamentoId?: string;
}

interface CategoriaGasto {
  id: string;
  nombre: string;
  descripcion?: string;
  tipo: 'operativo' | 'administrativo' | 'ventas' | 'financiero';
  padreId?: string; // Para subcategorías
  presupuestoMensual?: number;
  activo: boolean;
}

interface Presupuesto {
  id: string;
  categoriaId: string;
  ano: number;
  mes: number;
  montoPresupuestado: number;
  montoEjecutado: number;
  alertaUmbral: number; // Porcentaje para alertas
}
```

## Tipos de Gastos

### Por Naturaleza
- **Fijos**: Sueldos, arriendos, servicios básicos
- **Variables**: Compras, marketing, mantenimiento
- **Recurrentes**: Suscripciones, seguros
- **Excepcionales**: Inversiones, multas

### Por Categoría
- Operativos: Suministros, transporte
- Administrativos: Papelería, software
- Ventas: Publicidad, comisiones
- Financieros: Intereses, comisiones bancarias

## Interfaz de Usuario

### Página de Gastos
- Lista con filtros avanzados
- Vista calendario/mes
- Gráficos de tendencias
- Acciones: editar, aprobar, rechazar

### Formulario de Gasto
- Campos inteligentes con autocompletado
- Subida de comprobantes
- Cálculo automático de IVA
- Validación de presupuestos

### Dashboard de Gastos
- Gastos del mes actual
- Comparativo con meses anteriores
- Alertas de presupuesto excedido
- Top categorías de gasto

## Flujo de Aprobación

```mermaid
graph TD
    A[Registrar Gasto] --> B{Es Mayor a Límite?}
    B -->|No| C[Aprobar Automáticamente]
    B -->|Sí| D[Enviar a Aprobación]
    D --> E{Revisor}
    E -->|Aprobado| C
    E -->|Rechazado| F[Rechazar Gasto]
    C --> G[Marcar como Pagado]
    G --> H[Actualizar Presupuesto]
```

## Cálculos y Lógica

### IVA Automático
```typescript
const iva = monto * 0.19; // Para Chile
const total = monto + iva;
```

### Control de Presupuesto
```typescript
const porcentajeEjecutado = (montoEjecutado / montoPresupuestado) * 100;
const alerta = porcentajeEjecutado > alertaUmbral;
```

### Gastos Recurrentes
```typescript
// Programación automática
const proximosGastos = categoriasRecurrentes.map(categoria => ({
  ...categoria,
  fechaProxima: calcularProximaFecha(categoria.frecuencia)
}));
```

## API Endpoints

### Servicios de Gastos
```typescript
export const gastoService = {
  async getGastos(params?: GastoFilters): Promise<Gasto[]>,
  async createGasto(data: CreateGastoData): Promise<Gasto>,
  async updateGasto(id: string, data: UpdateGastoData): Promise<Gasto>,
  async aprobarGasto(id: string): Promise<Gasto>,
  async getPresupuesto(categoriaId: string, ano: number, mes: number): Promise<Presupuesto>,
  async getAnalisisTendencias(periodo: string): Promise<TendenciaGasto[]>,
};
```

## Validaciones

### Reglas de Negocio
- Monto positivo
- Fecha no futura (excepto programados)
- Categoría existente y activa
- Presupuesto no excedido (con alertas)
- Comprobante obligatorio para montos altos

### Validaciones Técnicas
- IDs de referencias válidas
- Formatos de fecha correctos
- URLs de comprobantes válidas
- Estados de transición permitidos

## Reportes y Analytics

### Tipos de Reporte
- Gastos por categoría
- Tendencias mensuales/anuales
- Presupuesto vs real
- Gastos por departamento

### KPIs
- Porcentaje de presupuesto utilizado
- Costo por unidad vendida
- Eficiencia operativa
- ROI de inversiones

## Integraciones

### Con Contabilidad
- Exportación de asientos
- Cálculo automático de IVA
- Conciliación de pagos

### Con Presupuestos
- Alertas automáticas
- Bloqueo de gastos excedidos
- Reportes de variaciones

### Con Compras
- Vinculación con órdenes de compra
- Recepción de facturas
- Control de proveedores

## Automatización

### Gastos Recurrentes
- Programación automática
- Recordatorios de vencimiento
- Generación automática de registros

### Alertas
- Presupuesto próximo a agotarse
- Gastos excepcionalmente altos
- Variaciones significativas
- Vencimientos de pagos

## Testing

### Cobertura de Tests
- CRUD de gastos
- Cálculos de IVA y totales
- Validaciones de presupuesto
- Flujo de aprobación

### Escenarios Críticos
- Concurrencia en aprobaciones
- Rollback de transacciones
- Consistencia de presupuestos

## Optimizaciones

### Performance
- Indexación por fechas y categorías
- Caching de presupuestos
- Paginación de listas grandes
- Cálculos agregados en DB

### Escalabilidad
- Particionamiento por año
- Archivado automático
- Procesamiento batch de reportes
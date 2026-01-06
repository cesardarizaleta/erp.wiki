# Gestión de Cobranza

El módulo de cobranza maneja el seguimiento de pagos, deudas y el flujo de caja de la empresa.

## Funcionalidades Principales

### Seguimiento de Deudas
- Registro automático desde ventas
- Estados de pago por factura
- Vencimientos y recordatorios
- Historial de pagos parciales

### Gestión de Pagos
- Registro de pagos recibidos
- Métodos de pago múltiples
- Conciliación bancaria
- Notas y referencias

### Reportes Financieros
- Estado de cuenta por cliente
- Flujo de caja proyectado
- Análisis de morosidad
- Reportes de recaudación

## Modelo de Datos

```typescript
interface Deuda {
  id: string;
  clienteId: string;
  ventaId: string;
  montoTotal: number;
  montoPagado: number;
  montoPendiente: number;
  fechaVencimiento: Date;
  estado: 'pendiente' | 'parcial' | 'pagada' | 'vencida' | 'cancelada';
  fechaCreacion: Date;
}

interface Pago {
  id: string;
  deudaId: string;
  monto: number;
  metodoPago: 'efectivo' | 'transferencia' | 'cheque' | 'tarjeta';
  fechaPago: Date;
  referencia?: string;
  notas?: string;
  usuarioId: string;
}

interface Recordatorio {
  id: string;
  deudaId: string;
  tipo: 'email' | 'sms' | 'llamada';
  fechaEnvio: Date;
  estado: 'pendiente' | 'enviado' | 'fallido';
  mensaje: string;
}
```

## Estados de Cobranza

### Estados de Deuda
- **Pendiente**: No se ha recibido pago
- **Parcial**: Pago incompleto
- **Pagada**: Pago completo
- **Vencida**: Fecha de vencimiento pasada
- **Cancelada**: Deuda anulada

### Métodos de Pago
- Efectivo
- Transferencia bancaria
- Cheque
- Tarjeta de crédito/débito
- Mercado Pago u otros

## Flujo de Trabajo

```mermaid
graph TD
    A[Venta Confirmada] --> B[Crear Deuda]
    B --> C[Asignar Vencimiento]
    C --> D{Es Vencida?}
    D -->|No| E[Esperar Pago]
    D -->|Sí| F[Marcar Vencida]
    F --> G[Enviar Recordatorio]
    E --> H[Pago Recibido]
    H --> I[Registrar Pago]
    I --> J{Completo?}
    J -->|Sí| K[Marcar Pagada]
    J -->|No| L[Actualizar Parcial]
    L --> E
    K --> M[Actualizar Flujo Caja]
```

## Interfaz de Usuario

### Página de Cobranza
- Lista de deudas con filtros
- Estados visuales por colores
- Acciones: registrar pago, enviar recordatorio
- Estadísticas de recaudación

### Formulario de Pago
- Selección de deuda
- Monto y método de pago
- Validación de montos
- Confirmación con detalles

### Vista de Cliente
- Estado de cuenta completo
- Historial de pagos
- Próximos vencimientos

## Automatización

### Recordatorios Automáticos
- Configuración de días previos al vencimiento
- Plantillas de mensaje personalizables
- Envío automático por email/SMS

### Alertas
- Deudas vencidas
- Pagos próximos a vencer
- Clientes morosos
- Cambios en estado de cobranza

## Cálculos Financieros

### Monto Pendiente
```typescript
const pendiente = deuda.montoTotal - deuda.montoPagado;
```

### Días de Mora
```typescript
const diasMora = diferenciaEnDias(fechaActual, deuda.fechaVencimiento);
```

### Tasa de Recaudación
```typescript
const tasaRecaudacion = (pagosRecibidos / totalFacturado) * 100;
```

## API y Servicios

### Servicios de Cobranza
```typescript
export const cobranzaService = {
  async getDeudas(params?: DeudaFilters): Promise<Deuda[]>,
  async getDeudaById(id: string): Promise<Deuda>,
  async registrarPago(data: RegistrarPagoData): Promise<Pago>,
  async enviarRecordatorio(deudaId: string, tipo: string): Promise<void>,
  async getEstadoCuenta(clienteId: string): Promise<EstadoCuenta>,
};
```

## Integraciones

### Con Ventas
- Creación automática de deudas
- Actualización de estados
- Vinculación de pagos

### Con Clientes
- Historial de pagos por cliente
- Información de contacto para recordatorios
- Puntaje de crédito interno

### Con Contabilidad
- Exportación de asientos contables
- Conciliación bancaria
- Reportes financieros

## Reportes

### Tipos de Reporte
- Deudas por vencer
- Deudas vencidas
- Recaudación mensual
- Análisis de morosidad

### KPIs
- DSO (Días de Salida de Caja)
- Tasa de morosidad
- Eficiencia de cobranza
- Cash flow proyectado

## Validaciones

### Reglas de Negocio
- Monto de pago ≤ monto pendiente
- Fecha de pago ≤ fecha actual
- Referencias únicas por método
- Estados de transición válidos

### Validaciones Técnicas
- IDs existentes
- Montos positivos
- Fechas válidas
- Métodos de pago permitidos

## Testing

### Cobertura de Tests
- Registro de pagos
- Cálculos de montos
- Estados de deudas
- Integración con ventas

### Escenarios Críticos
- Pagos concurrentes
- Rollback en errores
- Consistencia de saldos

## Optimizaciones

### Performance
- Indexación por fechas
- Caching de estados de cuenta
- Procesamiento batch de recordatorios
- Lazy loading de historiales largos

### Escalabilidad
- Particionamiento por cliente
- Archivado de deudas pagadas
- Cálculos en background
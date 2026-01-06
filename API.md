# Documentación de API

El ERP expone una API REST completa para integración con sistemas externos.

## Autenticación

Todas las requests requieren autenticación mediante JWT token.

### Obtener Token
```http
POST /auth/login
Content-Type: application/json

{
  "email": "usuario@example.com",
  "password": "password123"
}
```

**Respuesta:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "123",
    "email": "usuario@example.com",
    "role": "admin"
  }
}
```

### Usar Token
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

## Endpoints

### Clientes

#### GET /api/clientes
Obtener lista de clientes.

**Parámetros de Query:**
- `page`: Número de página (default: 1)
- `limit`: Registros por página (default: 10)
- `search`: Búsqueda por nombre/email
- `estado`: activo/inactivo

**Respuesta:**
```json
{
  "data": [
    {
      "id": "123",
      "nombre": "Cliente Ejemplo",
      "email": "cliente@example.com",
      "telefono": "+56912345678",
      "estado": "activo",
      "createdAt": "2024-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "pages": 10
  }
}
```

#### POST /api/clientes
Crear nuevo cliente.

**Body:**
```json
{
  "nombre": "Nuevo Cliente",
  "email": "nuevo@example.com",
  "telefono": "+56987654321",
  "tipoCliente": "persona"
}
```

#### GET /api/clientes/{id}
Obtener cliente específico.

#### PUT /api/clientes/{id}
Actualizar cliente.

#### DELETE /api/clientes/{id}
Desactivar cliente (soft delete).

### Ventas

#### GET /api/ventas
Obtener ventas.

**Parámetros:**
- `clienteId`: Filtrar por cliente
- `estado`: borrador/confirmada/facturada/pagada/cancelada
- `fechaDesde`: Fecha inicial
- `fechaHasta`: Fecha final

#### POST /api/ventas
Crear venta.

**Body:**
```json
{
  "clienteId": "123",
  "items": [
    {
      "productoId": "456",
      "cantidad": 2,
      "precioUnitario": 10000
    }
  ],
  "descuento": 0,
  "notas": "Venta urgente"
}
```

#### POST /api/ventas/{id}/confirmar
Confirmar venta.

#### POST /api/ventas/{id}/facturar
Generar factura.

### Inventario

#### GET /api/productos
Obtener productos.

**Parámetros:**
- `categoriaId`: Filtrar por categoría
- `stockBajo`: true para productos con stock bajo

#### POST /api/productos
Crear producto.

**Body:**
```json
{
  "nombre": "Producto Nuevo",
  "sku": "PROD-001",
  "precioVenta": 15000,
  "precioCosto": 10000,
  "stockActual": 50,
  "stockMinimo": 10,
  "categoriaId": "789"
}
```

#### POST /api/inventario/movimientos
Registrar movimiento de inventario.

**Body:**
```json
{
  "productoId": "456",
  "tipo": "entrada",
  "cantidad": 20,
  "motivo": "Compra a proveedor",
  "referencia": "COMP-001"
}
```

### Cobranza

#### GET /api/cobranza/deudas
Obtener deudas.

**Parámetros:**
- `clienteId`: Filtrar por cliente
- `estado`: pendiente/parcial/pagada/vencida
- `diasVencimiento`: -30, 0, 30 (vencidas, hoy, próximos 30 días)

#### POST /api/cobranza/pagos
Registrar pago.

**Body:**
```json
{
  "deudaId": "123",
  "monto": 50000,
  "metodoPago": "transferencia",
  "referencia": "TRANS-001",
  "fechaPago": "2024-01-15"
}
```

### Gastos

#### GET /api/gastos
Obtener gastos.

**Parámetros:**
- `categoriaId`: Filtrar por categoría
- `fechaDesde`: Fecha inicial
- `fechaHasta`: Fecha final

#### POST /api/gastos
Crear gasto.

**Body:**
```json
{
  "descripcion": "Compra de insumos",
  "monto": 25000,
  "categoriaId": "123",
  "fecha": "2024-01-15",
  "comprobanteUrl": "https://storage.example.com/comprobante.pdf"
}
```

### Reportes

#### GET /api/reportes/ventas
Reporte de ventas.

**Parámetros:**
- `fechaDesde`: Fecha inicial
- `fechaHasta`: Fecha final
- `agruparPor`: dia/semana/mes
- `formato`: json/excel/pdf

#### GET /api/reportes/inventario
Estado de inventario.

#### GET /api/reportes/cobranza
Estado de cobranza.

#### GET /api/reportes/gastos
Análisis de gastos.

## Webhooks

El sistema soporta webhooks para eventos importantes.

### Configuración
```http
POST /api/webhooks
Content-Type: application/json

{
  "url": "https://tu-api.com/webhook",
  "eventos": ["venta.confirmada", "pago.recibido"],
  "secreto": "tu-secreto-webhook"
}
```

### Eventos Disponibles
- `cliente.creado`
- `cliente.actualizado`
- `venta.creada`
- `venta.confirmada`
- `venta.facturada`
- `pago.recibido`
- `gasto.creado`
- `stock.bajo`

### Payload de Ejemplo
```json
{
  "evento": "venta.confirmada",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "ventaId": "123",
    "clienteId": "456",
    "total": 75000
  }
}
```

## Rate Limiting

- **Autenticado**: 1000 requests/minuto
- **No autenticado**: 100 requests/minuto
- Headers de respuesta incluyen límites actuales

## Errores

### Códigos de Estado
- `200`: OK
- `201`: Created
- `400`: Bad Request
- `401`: Unauthorized
- `403`: Forbidden
- `404`: Not Found
- `422`: Unprocessable Entity
- `429`: Too Many Requests
- `500`: Internal Server Error

### Formato de Error
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Los datos proporcionados son inválidos",
    "details": {
      "email": "Formato de email inválido",
      "monto": "Debe ser mayor a 0"
    }
  }
}
```

## SDKs y Librerías

### JavaScript/TypeScript
```javascript
import { ERPClient } from '@tu-empresa/erp-sdk';

const client = new ERPClient({
  apiKey: 'tu-api-key',
  baseUrl: 'https://tu-erp.com/api'
});

// Ejemplo de uso
const clientes = await client.clientes.list({ page: 1 });
const nuevaVenta = await client.ventas.create({
  clienteId: '123',
  items: [...]
});
```

### Python
```python
from erp_client import ERPClient

client = ERPClient(api_key='tu-api-key', base_url='https://tu-erp.com/api')

# Listar clientes
clientes = client.clientes.list(page=1)

# Crear venta
venta = client.ventas.create({
    'cliente_id': '123',
    'items': [...]
})
```

## Versionado

La API usa versionado en URL: `/api/v1/...`

Cambios breaking serán comunicados con antelación y tendrán nueva versión mayor.

## Soporte

Para soporte técnico de la API:
- Email: api@empresa.com
- Documentación: https://api.tu-erp.com
- Status page: https://status.tu-erp.com
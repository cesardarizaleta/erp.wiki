# Sistema de Logs y Auditoría

El módulo de logs proporciona seguimiento completo de todas las actividades del sistema para auditoría, debugging y análisis.

## Tipos de Logs

### Logs de Sistema
- Errores del aplicación
- Warnings y alertas
- Información de debug
- Eventos del sistema

### Logs de Usuario
- Acciones realizadas por usuarios
- Cambios en datos
- Intentos de login/logout
- Sesiones activas

### Logs de Negocio
- Cambios en ventas, clientes, inventario
- Operaciones financieras
- Alertas de negocio
- Eventos automáticos

## Modelo de Datos

```typescript
interface LogEntry {
  id: string;
  timestamp: Date;
  level: 'error' | 'warn' | 'info' | 'debug';
  category: 'system' | 'user' | 'business' | 'security';
  message: string;
  details?: any;
  userId?: string;
  sessionId?: string;
  ipAddress?: string;
  userAgent?: string;
  module?: string;
  action?: string;
  entityId?: string;
  entityType?: string;
  oldValue?: any;
  newValue?: any;
}

interface AuditTrail {
  id: string;
  entityType: string;
  entityId: string;
  action: 'create' | 'update' | 'delete';
  userId: string;
  timestamp: Date;
  changes: Change[];
  ipAddress: string;
}

interface Change {
  field: string;
  oldValue: any;
  newValue: any;
}
```

## Niveles de Logging

### Error
- Excepciones no manejadas
- Fallos críticos del sistema
- Errores de base de datos

### Warning
- Problemas potenciales
- Valores fuera de rango
- Operaciones fallidas recuperables

### Info
- Eventos importantes del negocio
- Acciones de usuario
- Cambios de estado

### Debug
- Información detallada para desarrollo
- Variables y estados internos
- Flujo de ejecución

## Interfaz de Usuario

### Página de Logs
- Lista de logs con filtros
- Búsqueda por texto, fecha, usuario
- Paginación y ordenamiento
- Exportación a CSV/JSON

### Vista de Detalle
- Información completa del log
- Contexto del evento
- Stack trace para errores
- Datos relacionados

### Dashboard de Logs
- Estadísticas por nivel
- Tendencias de errores
- Alertas activas
- Logs recientes

## Sistema de Auditoría

### Audit Trail Automático
```typescript
// Hook para auditoría
export function useAudit() {
  const audit = useCallback((action: AuditAction, entity: any) => {
    logService.createAuditEntry({
      action,
      entityType: entity.constructor.name,
      entityId: entity.id,
      changes: calculateChanges(entity),
      userId: currentUser.id,
      timestamp: new Date(),
    });
  }, [currentUser]);

  return { audit };
}
```

### Campos Auditados
- Todas las entidades críticas
- Cambios en configuraciones
- Operaciones financieras
- Acceso a datos sensibles

## API de Logs

### Servicios
```typescript
export const logService = {
  async getLogs(params?: LogFilters): Promise<LogEntry[]>,
  async getLogById(id: string): Promise<LogEntry>,
  async createLog(entry: CreateLogEntry): Promise<LogEntry>,
  async getAuditTrail(entityType: string, entityId: string): Promise<AuditTrail[]>,
  async exportLogs(params: ExportParams): Promise<Blob>,
  async getStatistics(): Promise<LogStatistics>,
};
```

## Configuración

### Niveles por Entorno
```typescript
const logLevels = {
  development: 'debug',
  staging: 'info',
  production: 'warn',
};
```

### Retención
- Logs de error: 2 años
- Logs de info: 6 meses
- Logs de debug: 1 mes
- Audit trails: 7 años (requerimiento legal)

### Almacenamiento
- Base de datos para logs críticos
- Archivos para logs volumétricos
- Elasticsearch para búsqueda avanzada
- S3 para archivado

## Alertas y Monitoreo

### Alertas Automáticas
- Umbral de errores por hora
- Keywords específicos en logs
- Eventos de seguridad
- Fallos de sistema

### Integraciones
- Slack para alertas críticas
- Email para reportes diarios
- PagerDuty para incidentes
- Datadog/New Relic para monitoreo

## Búsqueda y Filtrado

### Filtros Disponibles
- Por nivel, categoría, módulo
- Por usuario, fecha, IP
- Por entidad y acción
- Búsqueda de texto libre

### Consultas Avanzadas
```sql
-- Errores de hoy por usuario
SELECT * FROM logs
WHERE level = 'error'
  AND DATE(timestamp) = CURRENT_DATE
  AND user_id IS NOT NULL
ORDER BY timestamp DESC;
```

## Seguridad

### Protección de Logs
- Encriptación de datos sensibles
- Acceso restringido a logs
- No modificación de logs existentes
- Integridad verificada con hashes

### Compliance
- GDPR para datos personales
- SOX para auditoría financiera
- ISO 27001 para seguridad
- Retención legal de registros

## Performance

### Optimizaciones
- Indexación por timestamp, level, user
- Particionamiento por fecha
- Compresión de logs antiguos
- Caching de estadísticas

### Escalabilidad
- Log shipping a sistemas centralizados
- Procesamiento asíncrono
- Rate limiting para evitar sobrecarga
- Archivado automático

## Testing

### Tests de Logging
- Creación correcta de logs
- Niveles apropiados
- Datos completos en audit trail
- Exportación funcional

### Tests de Seguridad
- Acceso no autorizado bloqueado
- Integridad de logs mantenida
- Encriptación de datos sensibles

## Análisis y Reportes

### Reportes Automáticos
- Reporte diario de errores
- Análisis semanal de tendencias
- Alertas mensuales de seguridad
- Auditoría trimestral

### Dashboards
- Kibana/ELK stack
- Grafana para métricas
- Custom dashboards en el ERP
- Integración con BI tools

## Troubleshooting

### Problemas Comunes
- Logs no aparecen: Verificar configuración
- Performance degradada: Revisar retención
- Espacio insuficiente: Configurar archivado
- Búsqueda lenta: Optimizar índices

### Debug Tools
- Logger levels dinámicos
- Tracing distribuido
- Profiling de queries
- Health checks de logging
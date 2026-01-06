# Dashboard

El dashboard es la página principal del sistema, proporcionando una visión general del estado del negocio en tiempo real.

## Métricas Principales

### KPIs Financieros
- **Ingresos del Mes**: Total de ventas confirmadas
- **Gastos del Mes**: Total de gastos operativos
- **Utilidad Neta**: Ingresos - Gastos
- **Margen de Ganancia**: Porcentaje de utilidad

### KPIs Operativos
- **Ventas del Día**: Número de ventas realizadas
- **Clientes Activos**: Total de clientes con actividad reciente
- **Productos en Stock**: Items disponibles vs. total
- **Cobranza Pendiente**: Monto de deudas por cobrar

## Widgets del Dashboard

### Gráficos de Tendencia
- **Ventas Mensuales**: Línea temporal de ingresos
- **Gastos por Categoría**: Gráfico de torta
- **Top Productos**: Barras de productos más vendidos
- **Flujo de Caja**: Área chart de ingresos vs gastos

### Listas Rápidas
- **Últimas Ventas**: 5 ventas más recientes
- **Productos con Stock Bajo**: Alertas de inventario
- **Clientes Recientes**: Nuevos clientes registrados
- **Pagos Pendientes**: Próximos vencimientos

### Accesos Directos
- Nueva Venta
- Nuevo Cliente
- Ver Reportes
- Configuración

## Implementación Técnica

### Componentes Principales
```typescript
// src/features/dashboard/pages/Dashboard.tsx
export function DashboardPage() {
  const { metrics, isLoading } = useDashboardMetrics();

  return (
    <div className="space-y-6">
      <MetricsGrid metrics={metrics} />
      <ChartsSection />
      <QuickActions />
      <RecentActivity />
    </div>
  );
}
```

### Hook de Métricas
```typescript
export function useDashboardMetrics() {
  const { data: metrics } = useQuery({
    queryKey: ['dashboard-metrics'],
    queryFn: dashboardService.getMetrics,
    refetchInterval: 30000, // Actualización cada 30s
  });

  return { metrics, isLoading };
}
```

## Servicios de Datos

### Dashboard Service
```typescript
export const dashboardService = {
  async getMetrics(): Promise<DashboardMetrics> {
    const [ventas, gastos, clientes, inventario] = await Promise.all([
      ventaService.getMetrics(),
      gastoService.getMetrics(),
      clienteService.getMetrics(),
      inventarioService.getMetrics(),
    ]);

    return {
      ingresos: ventas.total,
      gastos: gastos.total,
      utilidad: ventas.total - gastos.total,
      clientesActivos: clientes.activos,
      productosStock: inventario.disponible,
      // ... otras métricas
    };
  },
};
```

## Real-time Updates

### Suscripciones de Supabase
```typescript
useEffect(() => {
  const subscription = supabase
    .channel('dashboard-updates')
    .on('postgres_changes', {
      event: '*',
      schema: 'public',
      table: 'ventas'
    }, () => {
      queryClient.invalidateQueries({ queryKey: ['dashboard-metrics'] });
    })
    .subscribe();

  return () => subscription.unsubscribe();
}, []);
```

## Personalización

### Widgets Configurables
- Mostrar/ocultar widgets específicos
- Reordenar widgets por drag & drop
- Configurar períodos de tiempo
- Alertas personalizadas

### Temas y Apariencia
- Modo oscuro/claro
- Colores de la empresa
- Layout responsive

## Performance

### Optimizaciones
- **Lazy Loading**: Widgets cargan on-demand
- **Caching**: Métricas cacheadas por 5 minutos
- **Debouncing**: Actualizaciones no excesivas
- **Virtualización**: Para listas grandes

### Loading States
- Skeleton loaders para métricas
- Progressive loading de gráficos
- Error boundaries por widget

## Testing

### Tests Unitarios
- Cálculos de métricas correctos
- Estados de loading apropiados
- Manejo de errores

### Tests de Integración
- Actualizaciones real-time
- Integración con servicios
- Caching funcional

## Métricas de Uso

### Analytics Internos
- Widgets más usados
- Tiempo de carga del dashboard
- Errores por widget
- Frecuencia de actualización

### Integración con Herramientas Externas
- Google Analytics
- Mixpanel
- Hotjar para heatmaps
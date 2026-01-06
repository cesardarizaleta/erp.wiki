# Preguntas Frecuentes (FAQ)

Respuestas a las preguntas más comunes sobre el ERP.

## Instalación y Configuración

### ¿Cómo instalo el ERP?
Sigue la [guía de instalación](Instalacion). Necesitas Node.js, npm/bun y una cuenta de Supabase.

### ¿Qué hago si obtengo errores de "legacy-peer-deps"?
Ejecuta `npm install --legacy-peer-deps`. Esto permite instalar dependencias con conflictos de versiones.

### ¿Cómo configuro Supabase?
1. Crea un proyecto en supabase.com
2. Obtén URL y API keys
3. Ejecuta las migraciones SQL
4. Configura Row Level Security

### ¿Puedo usar PostgreSQL en lugar de Supabase?
Sí, pero necesitarías modificar la configuración. Supabase proporciona autenticación y real-time out-of-the-box.

## Uso General

### ¿Cómo creo mi primera venta?
Ve a [Primeros Pasos](Primeros-Pasos) para una guía completa.

### ¿El sistema funciona offline?
El frontend es una PWA y puede funcionar parcialmente offline, pero requiere conexión para sincronizar datos.

### ¿Cómo exporto datos?
Cada módulo tiene opciones de exportación a Excel/CSV. Ve a Configuración > Exportar para opciones avanzadas.

### ¿Puedo personalizar los campos?
Sí, en Configuración > Campos Personalizados puedes agregar campos adicionales a clientes, productos, etc.

## Autenticación y Usuarios

### ¿Cómo agrego nuevos usuarios?
En Configuración > Usuarios > Invitar Usuario. El sistema envía email de invitación automáticamente.

### ¿Qué roles existen?
- Admin: Acceso completo
- Gerente: Reportes y configuraciones
- Vendedor: Ventas y clientes
- Almacén: Inventario
- Contador: Finanzas

### ¿Cómo cambio mi contraseña?
En tu perfil > Cambiar Contraseña, o solicita reset desde login.

### ¿El sistema tiene MFA?
Actualmente no, pero está planificado para futuras versiones.

## Clientes

### ¿Cómo importo clientes existentes?
Usa la función de importación masiva en Clientes > Importar. Soporta CSV con campos estándar.

### ¿Puedo tener múltiples contactos por cliente?
Sí, cada cliente puede tener varios contactos con roles específicos (facturación, técnico, etc.).

### ¿Cómo valido RUT chilenos?
El sistema valida automáticamente RUT al crear/editar clientes chilenos.

### ¿Puedo categorizar clientes?
Sí, por segmento (premium, regular, ocasional) y tipo (persona/empresa).

## Ventas

### ¿Cómo aplico descuentos?
En el formulario de venta, puedes aplicar descuento global o por item específico.

### ¿El sistema genera facturas automáticamente?
Sí, al confirmar una venta puedes generar factura PDF automáticamente.

### ¿Puedo anular ventas?
Sí, pero solo ventas no facturadas. Ventas facturadas requieren nota de crédito.

### ¿Cómo manejo ventas a crédito?
El sistema crea automáticamente una deuda en Cobranza al confirmar la venta.

## Inventario

### ¿Cómo ajusto stock manualmente?
En Inventario > Productos > Ajustar Stock. Registra el motivo del ajuste.

### ¿El sistema alerta stock bajo?
Sí, configura alertas en Configuración > Alertas > Stock Bajo.

### ¿Puedo tener múltiples ubicaciones?
Actualmente no, pero está en roadmap. Por ahora usa categorías para simular ubicaciones.

### ¿Cómo calculo costo promedio?
El sistema actualiza automáticamente el costo promedio con cada entrada de mercancía.

## Cobranza

### ¿Cómo registro pagos parciales?
En Cobranza > Registrar Pago. Puedes dividir pagos en múltiples transacciones.

### ¿El sistema envía recordatorios?
Sí, configura recordatorios automáticos por email/SMS en Configuración > Notificaciones.

### ¿Cómo veo el estado de cuenta de un cliente?
En Cobranza > Estado de Cuenta > Seleccionar Cliente.

### ¿Puedo integrar con bancos?
Sí, a través de APIs bancarias. Contacta para configuración personalizada.

## Gastos

### ¿Cómo apruebo gastos grandes?
Configura límites en Configuración > Límites. Gastos sobre el límite van a aprobación.

### ¿Puedo programar gastos recurrentes?
Sí, marca el gasto como "recurrente" y configura frecuencia (mensual, trimestral, etc.).

### ¿Cómo controlo presupuesto?
Asigna presupuestos por categoría en Gastos > Presupuestos. El sistema alerta cuando se acerca al límite.

### ¿El IVA se calcula automáticamente?
Sí, para Chile calcula IVA 19% automáticamente. Configurable para otros países.

## Reportes

### ¿Qué reportes están disponibles?
- Ventas por período/cliente/producto
- Estado de inventario
- Flujo de caja
- Análisis de gastos
- Cobranza pendiente

### ¿Puedo crear reportes personalizados?
Sí, usando el generador de reportes avanzado. Contacta para capacitación.

### ¿Los reportes se pueden programar?
Sí, configura envíos automáticos por email en Reportes > Programados.

### ¿Formato de exportación?
PDF, Excel, CSV. Próximamente Power BI integration.

## Técnico

### ¿Cuál es la tecnología del sistema?
React 18 + TypeScript + Vite + Supabase + PostgreSQL. Ver [Arquitectura](Arquitectura).

### ¿Es responsive?
Sí, funciona en desktop, tablet y móvil.

### ¿Tiene API?
Sí, REST API completa. Ver [API](API) para documentación.

### ¿Cómo hago backup?
Backups automáticos diarios. Manual en Configuración > Backup.

## Problemas Comunes

### ¿Qué hago si el sistema está lento?
- Verifica tu conexión a internet
- Limpia cache del navegador
- Contacta soporte si persiste

### ¿Por qué no puedo acceder?
- Verifica credenciales
- Revisa si tu cuenta está activa
- Intenta reset de contraseña

### ¿Cómo recupero datos eliminados?
Contacta inmediatamente a soporte. Podemos restaurar desde backup si es reciente.

### ¿El sistema tiene límites?
- Usuarios: Ilimitados en plan básico
- Registros: Limitado por plan de Supabase
- Almacenamiento: Según plan

## Soporte

### ¿Cómo obtengo ayuda?
- Documentación completa en esta wiki
- Issues en GitHub para bugs
- Email a soporte@empresa.com
- Chat en vivo (próximamente)

### ¿Tienen SLA?
Sí, respuesta en 24h para soporte técnico.

### ¿Ofrecen capacitación?
Sí, sesiones virtuales y presenciales disponibles.

### ¿Actualizaciones?
Versiones menores automáticas. Mayores con anuncio previo.

## Costos y Licencias

### ¿Cuánto cuesta?
- Plan Básico: Gratuito para hasta 100 ventas/mes
- Plan Pro: $29/mes (ilimitado)
- Plan Enterprise: Contactar

### ¿Puedo usar código abierto?
Sí, bajo MIT License. Ver LICENSE en el repositorio.

### ¿Datos seguros?
Encriptación end-to-end, backups diarios, cumplimiento GDPR.

### ¿Soporte multi-empresa?
Próximamente. Actualmente un tenant por instalación.

---

¿No encuentras tu pregunta? [Contacta soporte](mailto:soporte@empresa.com) o [abre un issue](https://github.com/tu-usuario/erp/issues).
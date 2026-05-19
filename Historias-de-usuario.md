
---

# Página 4 — `Historias-de-Usuario`

```md
# Historias de Usuario

El proyecto cuenta con 12 historias de usuario principales, distribuidas de forma equitativa entre los 4 integrantes del equipo. Cada integrante asumió 3 funcionalidades, cumpliendo con el alcance requerido de `3 × N`.

## Resumen general

| Responsable | HU | Funcionalidad | Estado |
|---|---|---|---|
| Alejandro Franco | HU 1.1 | Gestión de flota e inventario | ✅ Implementada |
| Alejandro Franco | HU 1.2 | Registro y programación de mantenimientos | ✅ Implementada |
| Alejandro Franco | HU 1.3 | Configuración de tarifas dinámicas | ✅ Implementada |
| Esteban Hernández | HU 2.1 | Gestión de reservas | ✅ Implementada |
| Esteban Hernández | HU 2.2 | Calendario de ocupación | ✅ Implementada |
| Esteban Hernández | HU 2.3 | Check-in y check-out operativo | ✅ Implementada |
| Juan Felipe Sáenz | HU 3.1 | Gestión de clientes y documentos | ✅ Implementada |
| Juan Felipe Sáenz | HU 3.2 | Historial y puntaje de clientes | ✅ Implementada |
| Juan Felipe Sáenz | HU 3.3 | Notificaciones automáticas | ✅ Implementada |
| Miguel Ángel Velandia | HU 4.1 | Dashboard analítico | ✅ Implementada |
| Miguel Ángel Velandia | HU 4.2 | Gestión multi-tenant | ✅ Implementada |
| Miguel Ángel Velandia | HU 4.3 | Reportes y exportación | ✅ Implementada |

---

## Alejandro Franco - Gestión de Flota e Inventario

### HU 1.1 - Gestión de flota

**Como administrador**, quiero gestionar el inventario de mi flota para mantener actualizada la disponibilidad y características de mis vehículos.

| Criterio | Evidencia |
|---|---|
| Crear vehículos | Formulario de creación e integración con API |
| Editar vehículos | Actualización de datos técnicos y estado |
| Eliminar vehículos | Control de eliminación desde la interfaz |
| Consultar detalles | Visualización organizada de información del vehículo |
| Estado | ✅ Implementada |

### HU 1.2 - Mantenimiento de vehículos

**Como administrador**, quiero registrar y programar mantenimientos para evitar incidentes y controlar la disponibilidad de unidades.

| Criterio | Evidencia |
|---|---|
| Registro de mantenimiento | Vista operativa de taller |
| Control de estado | Actualización de disponibilidad del vehículo |
| Costos de reparación | Registro de información operativa |
| Bloqueo operativo | Relación con disponibilidad de flota |
| Estado | ✅ Implementada |

### HU 1.3 - Tarifas dinámicas

**Como administrador**, quiero configurar reglas de precios dinámicos para maximizar ingresos según fechas, demanda y tipo de vehículo.

| Criterio | Evidencia |
|---|---|
| Definición de rangos | Interfaz de tarifas |
| Incrementos porcentuales | Cálculo automático |
| Precio final | Visualización del valor calculado |
| Integración API | Endpoints de tarifas |
| Estado | ✅ Implementada |

---

## Esteban Hernández - Motor de Reservas y Operación

### HU 2.1 - Gestión de reservas

**Como administrador**, quiero crear y gestionar reservas para asignar correctamente vehículos a clientes.

| Criterio | Evidencia |
|---|---|
| Validación de disponibilidad | Control de reservas por fechas |
| Cálculo de total | Total, depósito y extras |
| Cliente asociado | Relación entre reserva y cliente |
| Vehículo asociado | Relación entre reserva y vehículo |
| Estado | ✅ Implementada |

### HU 2.2 - Calendario de ocupación

**Como operativo**, quiero visualizar la ocupación de la flota en un calendario interactivo para coordinar entregas y devoluciones.

| Criterio | Evidencia |
|---|---|
| Visualización por fechas | Calendario operativo |
| Estados de ocupación | Reservas asociadas a vehículos |
| Acceso a reservas | Navegación desde calendario |
| Consulta integrada | Uso de reservas y vehículos |
| Estado | ✅ Implementada |

### HU 2.3 - Check-in y check-out

**Como operativo**, quiero registrar el estado físico del vehículo al inicio y fin del alquiler para controlar daños, kilometraje y condiciones de entrega.

| Criterio | Evidencia |
|---|---|
| Checklist operativo | Vista de check-in/check-out |
| Registro de kilometraje | Campos numéricos de operación |
| Estado del vehículo | Seguimiento antes y después del alquiler |
| Reporte operativo | Consolidación de información |
| Estado | ✅ Implementada |

---

## Juan Felipe Sáenz - Clientes y Comunicaciones

### HU 3.1 - Gestión de clientes

**Como administrador**, quiero administrar la base de datos de clientes para agilizar procesos de reserva y cumplir requisitos legales.

| Criterio | Evidencia |
|---|---|
| Registro de clientes | Formulario de creación |
| Edición de datos | Actualización de información |
| Búsqueda | Consulta por nombre o documento |
| Integración API | Endpoints de clientes |
| Estado | ✅ Implementada |

### HU 3.2 - Historial y puntaje de cliente

**Como administrador**, quiero visualizar el historial y puntaje de clientes para identificar usuarios frecuentes, VIP o de alto riesgo.

| Criterio | Evidencia |
|---|---|
| Historial de reservas | Asociación cliente-reserva |
| Métricas del cliente | Información consolidada |
| Riesgo operativo | Alertas e historial |
| Valor del cliente | Indicadores de uso |
| Estado | ✅ Implementada |

### HU 3.3 - Notificaciones automáticas

**Como sistema**, quiero enviar alertas y comunicaciones automáticas para mejorar la experiencia del cliente y reducir retrasos.

| Criterio | Evidencia |
|---|---|
| Plantillas | Configuración de mensajes |
| Alertas | Gestión de notificaciones |
| Registro | Historial de comunicaciones |
| Operación | Soporte a confirmaciones y recordatorios |
| Estado | ✅ Implementada |

---

## Miguel Ángel Velandia - Analítica y SaaS

### HU 4.1 - Dashboard analítico

**Como dueño de agencia**, quiero visualizar métricas clave para tomar decisiones estratégicas.

| Criterio | Evidencia |
|---|---|
| Ingresos | Métricas financieras |
| Ocupación | Indicadores de flota |
| Estados de vehículos | Visualización consolidada |
| Comparativas | Análisis operativo |
| Estado | ✅ Implementada |

### HU 4.2 - Multi-tenancy SaaS

**Como superadministrador**, quiero gestionar agencias suscritas para controlar el acceso al software según su plan.

| Criterio | Evidencia |
|---|---|
| Gestión de tenants | Vista superadmin |
| Estados de cuenta | Activación y suspensión |
| Planes | Control de límites |
| Enfoque SaaS | Separación conceptual por agencia |
| Estado | ✅ Implementada |

### HU 4.3 - Reportes y exportación

**Como administrador**, quiero generar reportes detallados de ingresos y facturación para procesos contables y auditorías.

| Criterio | Evidencia |
|---|---|
| Filtros por fecha | Rango personalizado |
| Filtros por pago | Método de pago |
| Reportes | Vista de análisis |
| Exportación | Soporte para descarga |
| Estado | ✅ Implementada |
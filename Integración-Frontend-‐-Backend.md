# Integración Frontend - Backend

La integración entre frontend y backend se realizó mediante una capa centralizada de consumo de API. Esta capa permite que las vistas principales del dashboard se comuniquen con los endpoints desarrollados en NestJS.

El frontend utiliza la variable de entorno `NEXT_PUBLIC_API_URL` para definir la URL base del backend. Las peticiones protegidas incorporan el token JWT obtenido durante el proceso de autenticación.

## Flujo general de integración

```txt
Vista del usuario
  ↓
Componente React / Hook
  ↓
Capa de API frontend
  ↓
Endpoint NestJS
  ↓
Servicio backend
  ↓
Base de datos PostgreSQL
  ↓
Respuesta al frontend
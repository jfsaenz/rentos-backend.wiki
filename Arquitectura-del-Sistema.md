# Arquitectura del Sistema

RentOS fue desarrollado bajo una arquitectura full-stack separada entre frontend y backend, permitiendo una mayor mantenibilidad, escalabilidad y claridad técnica.

## Arquitectura general

```txt
Usuario
  ↓
Frontend Next.js / React / TypeScript
  ↓
Capa centralizada de API
  ↓
Backend NestJS
  ↓
Servicios y lógica de negocio
  ↓
TypeORM
  ↓
PostgreSQL
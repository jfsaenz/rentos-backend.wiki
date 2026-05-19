# Persistencia y Base de Datos

RentOS implementa persistencia mediante PostgreSQL y TypeORM. La base de datos permite almacenar de forma estructurada la información principal del sistema, incluyendo usuarios, vehículos, clientes, reservas, tarifas, tenants, reportes, mantenimientos y notificaciones.

## Tecnología utilizada

| Elemento | Tecnología |
|---|---|
| Motor de base de datos | PostgreSQL |
| ORM | TypeORM |
| Backend | NestJS |
| Configuración | Variables de entorno |
| Despliegue | Docker Compose |

## Entidades principales

| Entidad | Propósito |
|---|---|
| Usuario | Representa usuarios autenticados del sistema |
| Vehículo | Almacena información de la flota |
| Cliente | Registra información de clientes |
| Reserva | Relaciona cliente, vehículo, fechas y valores |
| Tarifa | Define reglas de precios |
| Tenant | Representa agencias dentro del modelo SaaS |
| Mantenimiento | Registra procesos de taller |
| Notificación | Guarda comunicaciones y alertas |
| Reporte | Consolida información financiera y operativa |

## Relación funcional entre entidades

```txt
Cliente ─── Reserva ─── Vehículo
                  │
                  ├── Tarifa
                  ├── Reporte
                  └── Notificación

Tenant ─── Usuarios
Tenant ─── Vehículos
Tenant ─── Reservas
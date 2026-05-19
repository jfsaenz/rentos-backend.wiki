---

# Página 2 — `Visión-General-y-Alcance`

```md
# Visión General y Alcance

RentOS nace como una solución SaaS para digitalizar y optimizar la operación de agencias de alquiler de vehículos. La plataforma centraliza procesos que normalmente se manejan de forma manual o fragmentada, como la administración de flota, gestión de clientes, reservas, disponibilidad, tarifas, reportes, mantenimientos y seguimiento operativo.

El sistema fue diseñado para responder a necesidades reales de una agencia de renta:

- Controlar el estado y disponibilidad de la flota.
- Evitar sobreventas o reservas duplicadas.
- Automatizar cálculos de reservas, depósitos y precios.
- Centralizar la información de clientes.
- Visualizar métricas clave del negocio.
- Generar reportes para análisis financiero y operativo.
- Incorporar un asistente de inteligencia artificial como apoyo a la gestión.
- Soportar un enfoque multi-agencia mediante arquitectura SaaS.

## Alcance funcional

El alcance del proyecto se definió con base en la cantidad de integrantes del equipo. Al estar conformado por 4 integrantes, se desarrollaron 12 funcionalidades principales, equivalentes a `3 × N`.

| Integrante | Área funcional | Funcionalidades |
|---|---|---|
| Alejandro Franco | Gestión de flota e inventario | Vehículos, mantenimiento, tarifas dinámicas |
| Esteban Hernández | Motor de reservas y operación | Reservas, calendario, check-in/check-out |
| Juan Felipe Sáenz | Clientes y comunicaciones | Clientes, historial, notificaciones |
| Miguel Ángel Velandia | Analítica y SaaS | Dashboard, multi-tenancy, reportes |

## Alcance técnico

El proyecto incluye:

| Requisito técnico | Implementación |
|---|---|
| Backend en NestJS | API modular con controladores, servicios, módulos y DTOs |
| Persistencia | PostgreSQL con TypeORM |
| API documentada | Swagger disponible en `/api/docs` |
| Seguridad | JWT, guards, validaciones y DTOs |
| Pruebas unitarias | Jest y Testing Library |
| Coverage mínimo | Superior al 65% requerido |
| Postman | Colección documentada para endpoints principales |
| Docker | Dockerfile y Docker Compose |
| Frontend | Next.js, React y TypeScript |
| IA | Asistente integrado al backend |
| Release final | `V2.0-Final` |

## Propuesta de valor

RentOS no solo permite registrar información, sino que conecta los datos de operación con decisiones de negocio. La plataforma permite visualizar disponibilidad, rentabilidad, comportamiento de clientes, ocupación de flota y resultados financieros en un entorno centralizado.

Esto convierte a RentOS en una solución escalable, con enfoque SaaS, preparada para crecer hacia un modelo multi-agencia y con capacidades inteligentes mediante IA.
# Pruebas Unitarias y Coverage

RentOS cuenta con pruebas unitarias orientadas a validar la lógica de negocio, los servicios principales y los comportamientos más importantes del sistema.

El objetivo de las pruebas fue garantizar que los módulos desarrollados funcionen correctamente, evitar regresiones y demostrar la calidad técnica exigida en el Ciclo 2.

## Backend

Las pruebas del backend fueron implementadas con Jest, evaluando principalmente servicios y lógica de negocio.

### Comando de ejecución

```bash
npm run test:cov
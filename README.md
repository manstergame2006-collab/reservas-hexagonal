# Reservas Hexagonal

Implementación del primer flujo de reservas (crear y listar) utilizando Arquitectura Hexagonal (Puertos y Adaptadores) en TypeScript, con adaptador de persistencia en memoria.

## Estructura del proyecto
- `src/domain`: Entidades y reglas puras de negocio.
- `src/application`: Casos de uso, errores de aplicación y puertos (`in` / `out`).
- `src/adapters`: Adaptadores de entrada (`in/http`) y salida (`out/persistence`, `out/id`).
- `src/bootstrap`: Inyección de dependencias y ensamblaje.
- `tests`: Pruebas automatizadas usando el adaptador en memoria.

## Ejecución
1. Instalar dependencias: `npm install`
2. Ejecutar pruebas: `npm test`
3. Iniciar servidor: `npm run dev`

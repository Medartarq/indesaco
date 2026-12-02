# ADR 0001: Stack inicial de la aplicación

- **Estado:** aceptada
- **Fecha:** 2026-12-02

## Contexto

La aplicación debe poder desplegarse en Hostinger Cloud Startup y utilizar Node.js, Express, React y MariaDB.

## Decisión

Se empleará React compilado con Vite para el cliente y un único proceso Express para servir el resultado de producción y las futuras rutas de API. MariaDB se incorporará cuando exista una necesidad de persistencia.

## Consecuencias

- El despliegue requiere un único servicio Node.js.
- `npm run build` genera `dist/`, que Express sirve en producción.
- Se evita exponer datos de conexión o crear una base de datos sin uso inicial.

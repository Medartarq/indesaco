# Arquitectura

## Stack

| Capa | Tecnología | Responsabilidad |
| --- | --- | --- |
| Interfaz | React + Vite | Página y componentes del cliente |
| Servidor | Node.js + Express | Servir la aplicación compilada y exponer la API |
| Datos | MariaDB | Persistencia futura |

## Estructura

```text
src/       Aplicación React
server/    Servidor Express
docs/      Documentación, reglas y decisiones
dist/      Resultado de compilación (generado, no versionado)
```

## Ejecución

```bash
npm install
npm run dev
```

Para producción:

```bash
npm run build
npm start
```

El proveedor debe ejecutar la compilación con `npm run build` y arrancar el servicio con `npm start`. El puerto se toma de la variable de entorno `PORT`, con `3000` como valor local predeterminado.

## Base de datos

MariaDB está incluida como dependencia, pero no se establece ninguna conexión durante esta etapa porque el sitio en construcción no persiste datos. Cuando sea necesaria, las credenciales deberán configurarse mediante variables de entorno y nunca guardarse en el repositorio.


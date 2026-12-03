# MyService

Marketplace en español para descubrir profesionales locales en Guadalajara y Zapopan. Esta primera entrega prioriza la experiencia visual: conserva la navegación lateral, el buscador, las categorías, las tarjetas de servicios y el panel de actividad de la referencia.

El logo transparente y el banner local de Guadalajara se sirven desde `public/images/`.

## Empezar

Requiere Node.js 22.12 o posterior.

```powershell
npm install
npm run dev
```

Abre `http://localhost:3000`. Comandos adicionales:

```powershell
npm run lint
npm run build
```

## Primera entrega

- Inicio, exploración con filtros en el navegador, categorías, detalle de servicios, perfiles de ejemplo y páginas de cuenta informativas.
- Los favoritos funcionan durante la visita actual; se borran al recargar la página.
- Las búsquedas y filtros usan únicamente el conjunto local de demostración. No consultan un backend.
- Los perfiles, nombres, calificaciones, reseñas, precios e imágenes son ilustrativos; no son negocios, verificaciones ni reseñas reales.
- Registro, autenticación, solicitudes, mensajería, verificación y administración aún no están conectados. La interfaz indica dónde falta infraestructura y no afirma que las solicitudes se hayan enviado.

## PostgreSQL con Neon y Prisma

Se eligió Neon para PostgreSQL administrado, compatible con despliegues serverless en Vercel. Prisma 7 usa `@prisma/adapter-neon`; la aplicación usa una URL agrupada para consultas y una URL directa para cambios de esquema.

1. Crea un proyecto PostgreSQL en Neon y copia las URLs **pooled** y **direct**.
2. Copia `.env.example` a `.env.local` y asigna:
   - `DATABASE_URL`: URL pooled, cuyo host incluye `-pooler`.
   - `DATABASE_URL_UNPOOLED`: URL directa, para Prisma CLI y migraciones.
3. Genera el cliente y aplica la migración en tu base de desarrollo:

```powershell
npm run db:generate
npm run db:migrate -- --name init
npm run db:seed
```

`db:seed` agrega categorías y cuatro perfiles/servicios ficticios, marcados `isDemo`; no crea contraseñas, reseñas ni identidades verificadas. No ejecutes datos de demostración en una base de producción.

Para un despliegue existente, aplica únicamente migraciones versionadas con:

```powershell
npm run db:deploy
```

Los documentos de verificación están modelados como claves opacas de objetos, nunca URLs públicas ni contenido de documentos. El sistema todavía no dispone de almacenamiento privado, cifrado, URLs firmadas ni política automática de borrado; por ello, no se aceptan documentos de identidad.

## Vercel

1. Publica el proyecto en GitHub y en Vercel selecciona **Add New → Project** para importar ese repositorio.
2. Configura `DATABASE_URL` y `DATABASE_URL_UNPOOLED` en las variables de entorno de Vercel para Preview y Production. No las expongas con el prefijo `NEXT_PUBLIC_`.
3. Conserva los comandos de construcción de Next.js detectados automáticamente. Antes de habilitar una versión que dependa de la base de datos, genera/aplica las migraciones a la base correspondiente con `db:deploy`.

No se ha creado una base externa, conectado una cuenta de Vercel ni publicado un despliegue desde este entorno.

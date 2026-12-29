# Kickoff

<!-- project-family:start -->
> **Project family:** [Web & Creative Apps](https://github.com/alvarovillalbaa#web-and-creative-apps) · **Area:** Sports
<!-- project-family:end -->

Una aplicación en español para encontrar partidos con plazas libres, reservar una pista y organizar quién juega. Los centros deportivos registran sus pistas y publican horarios; cada reserva crea un partido al que pueden unirse usuarios con cuenta o invitados.

React y Vite sirven la interfaz. Supabase proporciona autenticación y Postgres; las políticas RLS y las funciones de base de datos controlan propietarios, reservas, aforo e invitaciones. El catálogo comienza vacío: los centros, pistas, horarios y partidos se añaden con datos reales desde la aplicación.

El código está publicado en [GitHub](https://github.com/alvarovillalbaa/kickoff) y la interfaz en [kickoff-football-seven.vercel.app](https://kickoff-football-seven.vercel.app). La consolidación aprobada el 26 de octubre de 2026 configura Kickoff para compartir el proyecto Supabase de Still (`wosqlzijmyiemueoittw`), con tablas y permisos propios. La cuenta y contraseña sirven en ambas aplicaciones y se mantiene la confirmación de correo. El estado de instalación, publicación, comprobaciones y retirada del backend anterior se registra en [el recibo de consolidación](docs/results/2026/10-26/shared-backend.md); modificar el código no demuestra que el cambio esté desplegado. El OTP telefónico sigue desactivado y la entrega de correo público necesita verificación independiente.

## Arranque local

Requiere Node.js compatible con Vite 7, por ejemplo Node.js 22.12 o superior, y un proyecto Supabase preparado según [la guía de operaciones](docs/operations.md).

```sh
npm ci
cp .env.example .env.local
```

Configura un proyecto Supabase de desarrollo separado y completa **ambas** variables de conexión en `.env.local` antes de trabajar con datos. Si quedan vacías, el código utiliza el proyecto de producción definido en [src/config.public.ts](src/config.public.ts).

| Variable | Valor |
| --- | --- |
| `VITE_SUPABASE_URL` | URL del proyecto Supabase de desarrollo. |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Clave publicable del mismo proyecto de desarrollo. |
| `VITE_PHONE_AUTH_ENABLED` | `false` por defecto; `true` solo después de configurar y verificar el proveedor SMS. |

Las variables `VITE_` forman parte del código entregado al navegador. Usa exclusivamente la clave publicable; las claves secretas, `service_role` y credenciales SMTP/SMS pertenecen a la configuración privada de los proveedores.

```sh
npm run dev
```

Para generar y previsualizar la aplicación estática:

```sh
npm run build
npm run preview
```

`dist/` es la salida de publicación. Cambiar las variables de Vite o la configuración pública requiere una nueva compilación. La URL y clave publicable incluidas en el código no conceden acceso privilegiado: las políticas RLS y las RPC protegen los datos y las escrituras.

## Preparar datos reales

1. Prepara el esquema y la conexión según [la guía de operaciones](docs/operations.md#instalación-y-propiedad-del-backend). La instalación compartida de producción requiere su migración revisada; no vuelvas a ejecutar el esquema inicial sobre una instalación existente.
2. Crea y confirma tu cuenta de correo.
3. Registra tu centro y sus pistas, con precio, formato y capacidad.
4. Publica franjas de disponibilidad para cada pista.
5. Reserva una franja y organiza un partido público o por invitación.
6. Comparte la invitación desde la cuenta organizadora. Los invitados pueden apuntarse sin crear una cuenta.

Antes de solicitar una plaza de invitado, el navegador crea y guarda un pase; los reintentos reutilizan el mismo identificador y token para evitar duplicar la plaza. Ese pase permite volver al partido y gestionar la plaza. Después de verificar una cuenta de correo o teléfono, el invitado puede asociarla a su cuenta. El OTP telefónico es opcional y necesita un servicio SMS real; no hay códigos de acceso simulados.

## Publicación y operación

La guía [docs/operations.md](docs/operations.md) describe instalación del esquema, correo de confirmación, SMS, despliegue en Vercel y comprobaciones antes de abrir reservas. También contiene el registro de publicación: una compilación local no acredita que la base de datos esté instalada ni que el correo, SMS o despliegue funcionen.

[Referencias](REFERENCES.md) · [Fuentes](SOURCES.md) · [Verificación pendiente](GAPS.md)

# 09. Avance

Bitácora con fecha y tema. Todo lo nuevo se anota aquí. Esta es la **única lista de
pendientes** del proyecto.

## Estado por día del plan

| Día | Tema | Estado |
|---|---|---|
| 1 | Monorepo, Postgres local, schema, migraciones con RLS, roles | ✅ 2026-10-24 |
| 2 | Contexto de cuenta por petición, subdominio, test de aislamiento | ✅ 2026-10-24 |
| 3 | Login, sesiones, selector de cuenta | ✅ 2026-10-24 |
| 4 | Invitaciones, personas, planes, soporte en beta, sistema visual del CRM | ✅ 2026-10-24 |
| 5 | Proyectos y servicio genérico de elementos | ✅ 2026-10-24 |
| 6 | Editor Tiptap | ✅ 2026-10-24 |
| 7 | Tareas | ✅ 2026-10-24 |
| 8 | Comentarios, menciones, suscripciones | ✅ 2026-10-24 |
| 9 | Mensajes y actividad | ✅ 2026-10-24 |
| 10 | Archivos | ✅ 2026-10-24 |
| 11 | Bandeja de notificaciones | ✅ 2026-10-24 |
| 12 | Recordatorios dentro de la app | ✅ 2026-10-24 |
| 13 | Vista del cliente | ✅ 2026-10-24 |
| 14 | Papelera, búsqueda, celular, exportación | ✅ 2026-10-24 |
| 15 | Servidor y salida a producción | ✅ 2026-10-24 |

Detalle de cada día en [07-PLAN-MVP.md](07-PLAN-MVP.md).

## Bitácora

### 2026-10-24 · Planificación

Conversación de diseño con el usuario. En orden:

1. Qué tener en cuenta para un Basecamp propio: funcionalidad (MVP y segunda fase) y lo técnico
   (modelo de datos, permisos, tiempo real, jobs, correo, archivos, editor, búsqueda, papelera,
   seguridad).
2. Objetivo aclarado: **para vender, empezando por uso interno**. Se definieron las decisiones
   de SaaS que se toman desde el día 1 y las que esperan a la fase 3. Se estimaron tiempos con
   el ritmo del CRM como referencia.
3. Evaluación de alternativas open source y licencias: no hacer fork, usar librerías MIT.
4. Chat: se analizaron tres caminos (sin chat, chat simple, puente con WhatsApp).
5. WhatsApp: se diseñó la integración con la Cloud API.
6. **Decisión del usuario: MVP sin WhatsApp y sin chat.**
7. Diseño escrito: plan del MVP, schema Prisma y políticas RLS. Las políticas se probaron sobre
   el schema en PGlite (Postgres 16 en WebAssembly).
8. Subido a https://github.com/LucumaAgency/project-managment (commit `0b23739`). El usuario
   confirmó que el repo quede público.

### 2026-10-24 · Día 1 (commit `3fb3488`)

Hecho:

- Monorepo `packages/shared|api|web` con la estructura del CRM. Fastify 5, Prisma 6.19.3,
  React 18 + Vite 5.
- `packages/shared`: roles (`roles.ts`) y catálogo de planes con límites (`planes.ts`).
- `packages/api`: `env.ts` (carga `.env` por ruta explícita, rechaza secretos de desarrollo en
  producción), `db.ts` (clientes `prisma` con `pm_app` y `prismaAdmin` con `pm_admin`),
  manejador de errores y `GET /api/v1/salud`.
- `packages/web`: página mínima que consulta la salud de la API (proxy de Vite a la API).
- `scripts/db-local.mjs`: Postgres 16.14 embebido en `localhost:5433`, crea roles y base.
- Migraciones:
  1. `init`: todas las tablas del schema.
  2. `rls_busqueda`: permisos de `pm_app`, funciones de contexto, políticas por cuenta, columna
     de búsqueda.
  3. `busqueda_por_trigger`: la búsqueda pasa a trigger (D-13).
- Documentación de desarrollo (hoy [08-DESARROLLO.md](08-DESARROLLO.md)).

Probado:

- `prisma migrate diff` entre la base y el schema: sin diferencias.
- Con Prisma y el rol `pm_app`: sin cuenta fijada no ve ninguna fila; cada cuenta ve solo sus
  proyectos; la búsqueda solo devuelve resultados de la cuenta activa; crear un proyecto en otra
  cuenta lo rechaza Postgres (error 42501).
- Web → API → base: `/api/v1/salud` responde `{"ok":true,"postgres":"16.14","rol":"pm_app"}`
  directo y vía proxy de Vite.
- `npm run typecheck` sin errores en los tres paquetes.

Problemas encontrados y cómo se resolvieron:

| Problema | Causa | Solución |
|---|---|---|
| Postgres no arrancaba (`invalid locale settings`) | La máquina no tiene idioma del sistema configurado | `LC_ALL=C` + `initdb --locale=C --encoding=UTF8` en `db-local.mjs` |
| La segunda migración fallaba en la base temporal de Prisma | `REVOKE` sobre `_prisma_migrations`, que ahí no existe | `REVOKE` condicional con `to_regclass` |
| Prisma veía diferencias en `recordings.search` | Lee la columna `GENERATED` como valor por defecto | Columna común + trigger, en migración nueva (D-13) |
| `prisma migrate reset` bloqueado | Prisma no deja que una IA reinicie la base sin permiso del usuario | No se saltó el bloqueo: migración nueva en vez de reset |
| Un `migrate dev` quedó esperando | Pedía confirmación interactiva | Detenido; las comprobaciones se hacen con `migrate status` y `migrate diff` |

Notas:

- El comentario de la migración `rls_busqueda` menciona `docs/DESARROLLO.md`. Esa guía hoy es
  [08-DESARROLLO.md](08-DESARROLLO.md). No se corrige: modificar una migración aplicada cambia
  su checksum y Prisma la marcaría como alterada.
- Las migraciones de diseño de RLS se probaron dos veces: en PGlite (planificación) y en
  Postgres 16 real con Prisma (día 1).

### 2026-10-24 · Documentación

Se creó esta carpeta `documentacion/` con el plan completo y el avance. `docs/PLAN-MVP.md` y
`docs/DESARROLLO.md` pasaron a ser `07-PLAN-MVP.md` y `08-DESARROLLO.md`.

### 2026-10-24 · Carpeta local renombrada

A pedido del usuario, la carpeta local pasó de `~/lucuma-proyectos` a `~/project-management`
(mismo nombre que el repo). La documentación vive en `~/project-management/documentacion/`.
Se renombró en vez de copiar para no tener dos versiones que se desactualicen.

### 2026-10-24 · Día 2

Hecho:

- `lib/contexto.ts`: `conCuenta(ctx, fn)` y `conUsuario(userId, fn)`.
- `lib/host.ts`: cuenta desde el subdominio (raíz, reservados, ajenos).
- `lib/sesion.ts`: sesiones con token aleatorio en cookie `pm_sesion` y hash SHA-256 en la base.
- `lib/cuenta.ts` + migración `resolver_cuenta`: `cuenta_por_slug()` y `cuentas_de_usuario()`.
- `plugins/contexto.ts`: hook por petición + `exigirUsuario` / `exigirCuenta`.
- Rutas `GET /api/v1/yo` y `GET /api/v1/mis-cuentas`.
- `shared/cuentas.ts`: slugs reservados y formato válido.
- Tests con Vitest y Postgres propio por corrida; CI en GitHub Actions.
- `scripts/pg-embebido.mjs`: lógica común de Postgres local y de tests.

Probado:

- 43 tests en verde (16 de aislamiento, 15 de HTTP, 12 de host).
- Sabotaje a propósito: con el RLS de `blobs` apagado, 4 tests fallan. Se quitó.
- `npm run typecheck` sin errores, incluidos los tests.

### 2026-10-24 · Día 3

Hecho:

- API de acceso (`routes/auth.ts`): enlace mágico, canje, contraseña, sesión, salir y cambio
  de contraseña. Detalle en [03-ARQUITECTURA.md](03-ARQUITECTURA.md#acceso-login).
- `lib/correo.ts` (nodemailer 7; buzón en tests, consola en desarrollo, SMTP en producción),
  `lib/password.ts` (copiado del CRM), `lib/freno.ts`, `lib/auditoria.ts`, cookie en `lib/sesion.ts`.
- La API solo acepta JSON.
- Script `cuenta:crear` (adelantado del día 4).
- Web: React Router y cinco pantallas (Entrar, Canjear, Cuentas, Portada, Mi cuenta), estilos
  provisionales con modo oscuro, subdominios locales con `lvh.me`.

Probado:

- 57 tests en verde (14 nuevos de acceso). CI del día 2 en verde en GitHub (38 s).
- Flujo completo contra la base de desarrollo por el proxy de la web: crear cuenta → pedir
  enlace → canjear → `/yo` como dueño → el mismo enlace no sirve dos veces → salir invalida la sesión.
- Recorrido en navegador real (Chromium sin ventana) en escritorio (1280 px) y celular (390 px):
  entrar con contraseña errada y correcta, portada, Mi cuenta, cuenta inexistente y salir. Sin
  errores de JavaScript. Capturas en [capturas/](capturas/).
- Corregido tras mirar las capturas: el enlace "Mi cuenta" salía subrayado y los demás no.

Notas:

- La cuenta local de desarrollo es `lucuma` con `dev@lucumaagency.com` (solo existe en la base
  de esta máquina). Si se pierde la contraseña: `npm run cuenta:crear` no sirve (la cuenta ya
  existe); entrar por enlace (sale en la consola de la API) y definirla en Mi cuenta.
- El Chrome del sistema no funciona con Playwright 1.48 (ya no acepta `--headless=old`); se usa
  el Chromium que Playwright tiene descargado en `~/.cache/ms-playwright`.

### 2026-10-24 · Respuestas del usuario a C-1 … C-7

| # | Respuesta | Qué cambió |
|---|---|---|
| C-1 | Está bien (carpeta renombrada) | Nada |
| C-2 | "Deberíamos poder hacerlo mientras estamos en beta" | Soporte entra a cualquier cuenta como admin, con registro (D-31) |
| C-3 | Preguntó qué significa | Explicado en el chat; queda abierta con una recomendación (ver abajo) |
| C-4 | "Branding como el del CRM" | Mismo sistema visual del CRM (D-33) |
| C-5 | "Que se cree la cuenta desde el comando de node" | Contraseña primero; `cuenta:crear` genera e imprime la contraseña del dueño (D-32) |
| C-6 | Sí | Se queda: una persona sin cuentas entra y ve un aviso |
| C-7 | "No vamos a tener correos por ahora; las invitaciones se comparten manualmente" | Sin correo en el MVP; invitaciones por enlace para copiar (D-32). Día 12 en espera |

### 2026-10-24 · Día 4

Hecho:

- **Invitaciones por enlace** (`routes/invitaciones.ts`): crear (devuelve el enlace), renovar,
  anular, ver y aceptar. Persona nueva crea nombre y contraseña; persona existente acepta con
  su sesión. Cliente a un proyecto: al aceptar queda como miembro de ese proyecto. Reglas en D-34.
- **Personas** (`routes/personas.ts`): lista con invitaciones pendientes y uso del plan;
  cambiar rol, desactivar y reactivar (D-36).
- **Planes:** `planPermite()` en `shared/planes.ts` (el `can()` del plan) y `lib/plan.ts` para
  contar el uso. Límite de usuarios aplicado al invitar, aceptar, pasar a equipo y reactivar (D-35).
- **Soporte en beta** (D-31): entra a cualquier cuenta como admin, lista de cuentas en el
  selector, franja en la web, registro `soporte.acceso`. `SOPORTE_BETA=0` lo apaga.
- **Sin correo** (D-32): login con contraseña; el enlace al correo solo aparece si hay SMTP.
- Migración `invitaciones_soporte`: funciones `invitacion_por_token()` y `cuentas_para_soporte()`.
- Consola: `cuenta:crear` genera la contraseña del dueño nuevo; nuevo `npm run usuario -- clave|soporte`.
- Orden interno: `lib/acceso.ts` (abrir sesión), `lib/enlaces.ts` (URLs compartibles),
  `lib/validar.ts`; `MIN_LARGO_PASSWORD` y reglas de invitación en `shared`.
- **Web con el sistema visual del CRM** (D-33): menú lateral (cajón en celular), barra superior,
  tarjetas de acceso, pantallas Personas e Invitación, modal con el enlace para copiar, copiar
  mensaje y abrir en WhatsApp. Favicon "LA", Montserrat.

Probado:

- 88 tests en verde (31 nuevos: 23 de invitaciones, personas, plan y soporte; 6 de planes; 2
  de aislamiento de las funciones nuevas). Tipos sin errores. `prisma migrate diff`: sin diferencias.
- Recorrido en navegador real, escritorio (1280 px) y celular (390 px): entrar con contraseña →
  selector con la sección de soporte → Inicio → Personas → invitar a un cliente → copiar el
  enlace → en otro navegador sin sesión abrir el enlace, crear la contraseña y entrar como
  cliente (su menú solo muestra Inicio) → el mismo enlace ya no sirve → entrar a otra cuenta
  como soporte con la franja. Sin errores de JavaScript (solo los 401 esperados antes de entrar).
- Medido: ninguna pantalla tiene scroll horizontal a 390, 820 ni 1280 px.

Problemas encontrados y cómo se resolvieron:

| Problema | Causa | Solución |
|---|---|---|
| Se podía pasar el límite de usuarios cambiando a alguien de cliente a equipo | Al cambiar de rol no se contaban las invitaciones pendientes | Se cuentan, igual que al invitar (lo detectó un test) |
| La etiqueta "PROYECTOS" se salía del menú lateral | Es más larga que "CRM" | Menú de 256 px y wordmark de 16 px en el lateral |
| La columna "Último acceso" desalineaba la tabla en escritorio | La clase `solo-escritorio` ponía `display: block` a una celda | `display: table-cell` para celdas; en celular se oculta |
| La pantalla de entrar decía que el administrador puede dar otra contraseña | No es así: solo soporte, por consola | Texto corregido |

Notas:

- En la base local quedaron la cuenta `demo-cliente` (dueña `demo@agencia.test`) y dos clientes
  de prueba en `lucuma`; `dev@lucumaagency.com` es soporte. Solo existen en esta máquina.
- Capturas en [capturas/](capturas/) (`dia4-*`).

### 2026-10-24 · Respuestas del usuario a C-3 y C-8 … C-11

| # | Respuesta | Qué cambió |
|---|---|---|
| C-3 | Sí, que se renueve con el uso | Hecho: la sesión vence tras 30 días sin entrar (D-37). 3 tests nuevos, 91 en total |
| C-8 | "Claro que sea dentro de la app" | El día 12 pasa a recordatorios en la bandeja (D-38) |
| C-9 | Lo de hoy está bien | Soporte sigue con permisos de admin (D-39) |
| C-10 | Hoy | Enlace de invitación: 7 días, un uso (D-39) |
| C-11 | Hoy | Contraseña olvidada: la restablece soporte por consola (D-39) |

### 2026-10-24 · Día 5

Hecho:

- **Permisos** (`services/permisos.ts`): `puede()` puro y `exigir()` con 404 para lo que no se ve (D-40).
- **Proyectos** (`routes/proyectos.ts`, `services/proyectos.ts`): listar por estado, crear,
  detalle con personas, secciones y permisos, editar, archivar/reactivar, papelera/restaurar,
  sumar y quitar personas; límite de proyectos del plan (D-41).
- **Elementos genéricos** (`routes/elementos.ts`, `services/elementos.ts`): crear, listar,
  ver, editar, papelera, restaurar y papelera del proyecto, para todos los tipos; reglas de
  padres; visibilidad en cadena para clientes (D-42).
- **Actividad** (`services/eventos.ts`): cada cambio de proyecto o elemento escribe su evento
  en la misma transacción.
- **Web:** Proyectos (pestañas Activos, Archivados y Papelera, tarjetas, nuevo proyecto) y la
  página del proyecto (acciones, personas con sumar/quitar e invitar cliente al proyecto, y las
  secciones Tareas, Mensajes y Archivos, todavía vacías).

Probado:

- 109 tests en verde (18 nuevos en `proyectos.test.ts`). Tipos sin errores.
- Sabotaje: con el filtro de visibilidad para clientes quitado a propósito, fallan 3 tests.
- Recorrido en navegador real, escritorio y celular: crear proyecto → personas → invitar a un
  cliente al proyecto → en otro navegador el cliente acepta y ve **solo** ese proyecto, sin menú
  de acciones → archivar (aviso de solo lectura) → reactivar. Sumar y quitar una persona:
  2 → 3 → 2. Sin errores de JavaScript ni scroll horizontal.

Problemas encontrados y cómo se resolvieron:

| Problema | Causa | Solución |
|---|---|---|
| Crear dentro de algo interno respondía 403 a un cliente (revelaba que existe) | `exigir()` no miraba si el padre se ve | Mira el padre: ahora 404 (lo detectó un test) |
| Capturas que se colgaban | Esperaban las fuentes de Google, que a veces tardan | Reintentos en el script de capturas (no afecta a la app) |

Notas:

- En la base local quedaron varios proyectos "Web Proba …" y clientes de prueba del recorrido.
- Capturas en [capturas/](capturas/) (`dia5-*`).

### 2026-10-24 · Respuestas a C-12 … C-14 y preparación para Plesk

| # | Respuesta | Qué cambió |
|---|---|---|
| C-12 | "El admin" | Archivar y papelera de proyectos: solo owner y admin, ya no quien lo creó |
| C-13 | "El equipo" | Listas y tareas las edita cualquiera del equipo del proyecto; mensajes y comentarios siguen siendo de su autor |
| C-14 | Sí | El cliente ve nombres y rol, sin correos |

El usuario pidió empezar a subirlo a Plesk con el Git de Plesk. Hecho (D-43):

- CI publica la rama `produccion` con lo compilado cuando los tests pasan en `main`.
- La API sirve el SPA (rutas internas al recargar) y escribe el log en `logs/app.txt` en producción.
- `prisma` en `dependencies`; scripts `cuenta:crear:prod` y `usuario:prod` en la raíz.
- Guía [10-DESPLIEGUE-PLESK.md](10-DESPLIEGUE-PLESK.md).
- Simulacro del despliegue en carpeta limpia y base vacía: todo funcionó (detalle en la guía §7).
- Encontrado en el simulacro y corregido: errores 503 de la app salían como 500 genérico.
  Test nuevo en `errores.test.ts`. 113 tests en verde.
- **Nada tocado en producción todavía**: falta confirmar Postgres en el servidor (C-15) y el
  dominio (C-16), y la orden de aplicar.

### 2026-10-24 · Respuestas a C-15 y C-16: Plesk sin root

El usuario confirmó: hay PostgreSQL en el servidor, **no hay root**, y el dominio será
`proyectos.pruebalucuma.site`.

- Sin root no se puede dar BYPASSRLS. Se cambió el modelo (D-44): migración `rls_por_dueno`
  (sin FORCE); `pm_admin` ve todo por ser dueño; `pm_app` sigue sujeto a RLS.
- En local y en los tests `pm_admin` ya no tiene BYPASSRLS: los tests corren como en Plesk.
- 2 tests nuevos (dueño de las tablas, `pm_app` no miembro de `pm_admin`, `pm_admin` sin
  BYPASSRLS). 115 en verde.
- Sabotaje: con `pm_app` miembro de `pm_admin`, pasa de ver 0 proyectos a ver 8. El test nuevo
  y el verificador lo detectan.
- Comando `base:verificar:prod` (Run script en Plesk): revisa la base sin cambiar nada.
- Guía [10-DESPLIEGUE-PLESK.md](10-DESPLIEGUE-PLESK.md) con los pasos del panel (sin SSH).
- Nada tocado en producción.

### 2026-10-24 · Base creada en Plesk: prefijo y PostgreSQL 12

El usuario creó en Plesk la base `carlosm_lucuma_pm` con el usuario `carlosm_pm_admin`
(PostgreSQL 12.22, sitio `proyectos.pruebalucuma.site`). Ajustes (D-45):

- Plesk antepone `carlosm_` a los nombres: las migraciones ahora deducen el usuario de la app.
- Tests siempre con usuarios prefijados; opción para correrlos contra otra base.
- Suite completa en PostgreSQL 12.22 simulando Plesk: 116 tests en verde; verificador en orden.
- La contraseña del usuario de la base se pegó en el chat y tiene `@` (rompe la conexión):
  se recomendó cambiarla por una larga solo con letras y números.
- El disco de esta máquina de desarrollo se llenó (99 %) durante la prueba; se borraron solo
  las copias temporales propias. Quedan ~500 MB libres.

### 2026-10-24 · Primer despliegue en Plesk

El usuario configuró Plesk siguiendo la guía: base `carlosm_lucuma_pm` con `carlosm_pm_admin` y
`carlosm_pm_app`, Git en la rama `produccion`, `.env`, `prisma:deploy`, `base:verificar:prod`
(Todo en orden) y `cuenta:crear:prod`. Problemas y arreglos:

| Problema | Causa | Solución |
|---|---|---|
| Git trajo el código sin `public/` ni `dist/` | Estaba en la rama `main` | Rama `produccion` |
| `Falta la variable de entorno DATABASE_URL` | Faltaba el `.env` | Creado en la raíz. El error ahora dice dónde buscó el `.env` y si lo encontró |
| *Error starting web application*, `ERR_REQUIRE_ESM` | Passenger usa `require()` y Node 21.7.3 no carga módulos ES así | `arranque.cjs` como archivo de inicio (carga la API con `import()`). La suscripción no ofrece Node 22: se queda en 21.7.3 |
| 500 al entrar: `option domain is invalid: .""` | Node 21.7 lee `BASE_DOMAIN=""` como el texto `""` | `BASE_DOMAIN=` sin comillas; además la app quita comillas de las variables y no arranca con un dominio inválido |

### 2026-10-24 · Beta en línea

`https://proyectos.pruebalucuma.site` funcionando: el usuario entró con la cuenta `lucuma`.
Servidor: Plesk, Node 21.7.3 (no hay otra), PostgreSQL 12.22, Git en la rama `produccion`,
archivo de inicio `arranque.cjs`.

Para tener en cuenta en cada despliegue: Git → Desplegar; si cambió `package.json`, NPM
install; si hay migraciones nuevas, Run script `prisma:deploy`; y reiniciar.

### 2026-10-24 · Día 6

Decisiones del usuario antes de empezar (D-46): las contraseñas de la base no se cambian por
ahora, Node se queda en 21.7.3 y los archivos se guardarán en el propio servidor.

Hecho:

- `lib/documento.ts`: JSON del editor → HTML seguro, texto plano y menciones, con lista cerrada
  de formatos y límites (D-47).
- `services/menciones.ts` y la ruta `/proyectos/:id/mencionables`: menciones válidas (D-48).
- Elementos: aceptan `body` (editor) o `bodyText`; devuelven `bodyHtml`, `body` y `mencionados`.
  Editar el texto o la visibilidad recalcula las menciones.
- Web: `componentes/Editor.tsx` (Tiptap 2.27 con negrita, cursiva, tachado, título, listas,
  cita, enlace y @mención con teclado) y `Contenido`. Página de prueba `/_editor` solo en desarrollo.

Probado:

- 136 tests en verde (20 nuevos: 12 del procesador, 8 por HTTP).
- En navegador real (escritorio y celular): escribir, mencionar con @ eligiendo con Enter,
  negrita, lista, enlace automático, `<script>` escrito a propósito; Ctrl+Enter guarda. El
  servidor devolvió el HTML con formato, la mención y el `<script>` como texto. Sin errores.
- El build de producción no incluye la página de prueba (Tiptap entra con las tareas, día 7).

Para desplegar: Git → Desplegar y reiniciar. Sin migraciones ni dependencias nuevas de la API.

### 2026-10-24 · Día 7

Hecho:

- `services/tareas.ts` y `routes/tareas.ts`: listas con tareas, crear, detalle, editar (título,
  notas con el editor, fecha, responsables, visibilidad), completar y reabrir (D-49).
- Movimiento genérico de elementos (`/elementos/:id/mover`), con renumeración cuando el hueco
  entre dos posiciones se agota.
- Permisos nuevos en `puede()`: `elemento.mover`, `tarea.completar`, `tarea.asignar`.
- Web: página **Tareas** del proyecto (listas con progreso, agregar con Enter, casilla para
  completar, completadas plegadas, arrastrar para ordenar o pasar de lista) y panel de detalle
  (título, notas con el editor y @menciones, fecha, responsables, visible para el cliente,
  lista, subir/bajar, completar, papelera). La sección Tareas del proyecto lleva ahí.

Probado:

- 150 tests en verde (14 nuevos en `tareas.test.ts`).
- En navegador real, escritorio y celular: crear dos listas (una visible, una interna),
  agregar tareas con Enter, ponerle a una fecha, responsable, notas con negrita y "visible para
  el cliente", completar otra, reordenar (arrastrando en escritorio, con las flechas en
  celular). Luego un cliente invitado al proyecto ve **solo** la lista visible y **solo** la
  tarea visible, sin poder completarla (no es suya). Sin errores ni scroll horizontal.

Problemas encontrados y cómo se resolvieron:

| Problema | Causa | Solución |
|---|---|---|
| Las casillas salían estiradas a todo el ancho | Faltaba la regla del CRM que da tamaño fijo a casillas y radios | Agregada en `estilos.css` |
| Las tareas completadas no quedaban alineadas | No llevan el asa de arrastre | Sangría igual al asa |

Para desplegar: Git → Desplegar y reiniciar. Sin migraciones (las tablas de tareas existían).

### 2026-10-24 · Día 8

Hecho:

- `services/comentarios.ts` + `routes/comentarios.ts`: listar con permisos, comentar, seguir y
  dejar de seguir (D-50).
- `services/suscripciones.ts`: siguen solos quien crea, quien comenta, los mencionados y los
  asignados (enganchado en crear y editar elementos y en asignar tareas).
- El listado de tareas trae cuántos comentarios tiene cada tarea.
- Web: `componentes/Comentarios.tsx` (lista, editar el propio, borrar, nuevo con el editor y
  @menciones, Ctrl+Enter, seguir) dentro del detalle de la tarea; contador en la fila.
- Detalle de tarea: quien no puede cambiar la fecha la ve como texto, no como campo bloqueado.

Probado:

- 159 tests en verde (9 nuevos en `comentarios.test.ts`).
- En navegador real, escritorio y celular: el equipo comenta una tarea visible mencionando a la
  cliente (eligiéndola con @), edita su comentario, deja de seguir y vuelve a seguir; la cliente
  entra, ve el comentario y responde, sin poder editar el ajeno; la fila muestra 2 comentarios.
  Sin errores.

Para desplegar: Git → Desplegar y reiniciar. Sin migraciones.

### 2026-10-24 · Día 9

Hecho:

- `services/mensajes.ts` (listado con extracto, comentarios, última actividad) y
  `services/actividad.ts` (eventos con frase, enlace y paginación); `routes/mensajes.ts` (D-51).
- `visiblesParaCliente()`: lo que un cliente ve hoy, para muchos elementos en una consulta.
- Web: páginas Mensajes (listado y nuevo), Mensaje (detalle, editar, mostrar al cliente o hacer
  interno, papelera, comentarios) y Actividad (agrupada por día, "Ver más"); la página del
  proyecto muestra la actividad reciente y la sección Mensajes lleva al listado.
  `?tarea=<id>` abre una tarea desde un enlace.
- Lista de @ y responsables: una carga por minuto, filtrada en el navegador y ordenada por
  parecido; sin la propia persona en mensajes y comentarios.

Probado:

- 166 tests en verde (7 nuevos en `mensajes.test.ts`).
- En navegador real, escritorio y celular: publicar un mensaje interno y uno visible con
  @mención a la cliente, comentar, crear y completar una tarea, ver la actividad reciente y la
  página de actividad, abrir la tarea desde su enlace. La cliente ve solo el mensaje visible, y
  en la actividad solo ese mensaje y su comentario. Sin errores.

Problemas encontrados y cómo se resolvieron:

| Problema | Causa | Solución |
|---|---|---|
| Al marcar "visible" y escribir @ enseguida, el cliente no aparecía | La lista se volvía a pedir al cambiar la visibilidad | Una carga por minuto y filtro en el navegador (`componentes/mencionables.ts`) |
| "@Luc" elegía a "Equipo Lucuma" antes que a "Lucía" | Se filtraba por "contiene" en orden alfabético | Orden por parecido (empieza con, palabra que empieza con, contiene) |

Para desplegar: Git → Desplegar y reiniciar. Sin migraciones.

### 2026-10-24 · Día 10

Hecho:

- `lib/almacen.ts` (disco, escritura atómica, tope de tamaño que descarta el resto) y
  `lib/tipos-archivo.ts` (tipo por firma, nombre limpio).
- `services/archivos.ts` + `routes/archivos.ts`: subir, nueva versión, listar carpetas y
  archivos con migas y espacio usado, detalle con versiones, entregar el archivo (D-52).
- Permisos: el cliente puede subir (nace visible); carpetas y archivos los edita el equipo.
- Web: página Archivos (carpetas, subir con botón o arrastrando, avance por archivo, "lo que suba
  ahora, visible para el cliente", miniaturas de imágenes) y página Archivo (vista previa de
  imagen o PDF, descargar, nueva versión con nota, renombrar, visibilidad, papelera, versiones,
  comentarios). La actividad enlaza archivos y carpetas.

Probado:

- 178 tests en verde (12 nuevos en `archivos.test.ts`).
- En navegador real, escritorio y celular: crear una carpeta interna y una visible, subir PNG,
  PDF y XLSX, ver la miniatura y la vista previa, subir una versión nueva con nota (queda v2 y
  v1 bajable), el PDF se entrega como PDF. La cliente ve solo la carpeta visible y sus archivos,
  con miniatura. Sin errores ni scroll horizontal.

Problemas encontrados y cómo se resolvieron:

| Problema | Causa | Solución |
|---|---|---|
| Subir algo más grande que el máximo dejaba la petición colgada | Se cortaba la entrada a la mitad y la respuesta 413 no llegaba | Se descarta el resto y se responde 413; si el tamaño viene declarado, se rechaza antes de leer |

Para desplegar: Git → Desplegar y reiniciar. **Sin migraciones** (las tablas de archivos
existían desde el día 1) y sin dependencias nuevas de la API. Ver la sección de archivos en
[10-DESPLIEGUE-PLESK.md](10-DESPLIEGUE-PLESK.md).

### 2026-10-24 · Día 11

Hecho:

- `services/avisos.ts`: avisos en la misma transacción que el cambio (D-53), enganchados en
  crear y editar elementos (menciones, comentarios, mensajes nuevos), asignar, completar y
  subir versiones. `registrarEvento` ahora devuelve el id del evento.
- `services/bandeja.ts` + `routes/bandeja.ts`: listar, contador, marcar uno, todo o al abrir.
- La presentación de eventos (frase, enlace) se comparte entre actividad y bandeja.
- Web: "Bandeja" en el menú con el número de no leídos y en el título de la pestaña, página
  Bandeja (todos / no leídos, marcar todo, "Ver más"), y al abrir una tarea, un mensaje o un
  archivo sus avisos quedan leídos.

Probado:

- 189 tests en verde (11 nuevos en `bandeja.test.ts`).
- En navegador real, escritorio y celular: el equipo asigna una tarea a la cliente y la
  menciona en un mensaje; la cliente ve "2" en el menú y "(2)" en la pestaña, su bandeja dice
  "Te mencionaron" y "Te asignaron"; al abrir la mención baja a 1; comenta la tarea y al equipo
  le llega "Comentario nuevo". Sin errores.
- En el script de prueba (no en la app) hubo que cerrar las ventanas entre pasadas: el modo
  desarrollo carga cientos de archivos y el navegador se quedaba sin recursos.

Para desplegar: Git → Desplegar y reiniciar. **Sin migraciones** (la tabla de avisos existía).

### 2026-10-24 · Día 12

El usuario aprobó calcular los recordatorios por las dos vías: al usar la app y con un latido
externo (D-54).

Hecho:

- `services/recordatorios.ts`: "vence mañana" y "venció", una sola vez por tarea, persona, día
  y tipo (`Notification.dedupeKey`, migración `aviso_unico`).
- Disparo al usar la app (desde el contador de la bandeja, como mucho cada 30 min por cuenta).
- `routes/cron.ts`: latido `/api/v1/cron/latido` con `CRON_TOKEN`; comando `recordatorios:prod`.
- La bandeja muestra avisos sin evento (los recordatorios), con la tarea y la fecha.

Probado:

- 197 tests en verde (8 nuevos en `recordatorios.test.ts`).
- En navegador real, escritorio y celular: tarea que vence mañana asignada a mí, cálculo del
  latido, la bandeja dice "Vence mañana · La tarea «…» vence el domingo, 25 oct." y al tocarlo
  abre la tarea. Sin errores.

**Para desplegar (esta vez SÍ hay migración):** Git → Desplegar → Run script `prisma:generate`
→ `prisma:deploy` → `base:verificar:prod` → Reiniciar. (Faltaba `prisma:generate` en la primera
versión de este paso; lo notó el usuario. Sin él, el cliente de Prisma del servidor no conoce el
campo nuevo y los recordatorios fallan.) Después, el latido en cron-job.org
([10-DESPLIEGUE-PLESK.md](10-DESPLIEGUE-PLESK.md) §5c).

### 2026-10-24 · Día 13

Casi todo lo de la vista del cliente ya existía (se fue construyendo cada día con su regla de
visibilidad en cadena). Este día fue una auditoría (D-55):

Hecho:

- `test/cliente.test.ts`: auditoría de fugas (21 rutas, 16 accesos directos, 8 escrituras).
  **Pasó a la primera: no había fugas.** Con el filtro de mensajes quitado a propósito, falla.
- Huecos cerrados: listas y carpetas se pueden mostrar u ocultar después de creadas (menú de la
  lista; aviso con botón dentro de la carpeta); el detalle de un archivo avisa si está marcado
  visible pero su carpeta es interna; el espacio usado de la cuenta ya no se le muestra al cliente.
- Para el equipo: la página del proyecto dice qué ve el cliente ("2 listas · 1 mensaje · 1
  carpeta. Todo lo demás es interno.", o que todavía no hay clientes); `visibleParaCliente` en
  los detalles.

Probado:

- 203 tests en verde (6 nuevos en `cliente.test.ts`).
- En navegador real (web compilada), escritorio y celular: el equipo arma un proyecto con
  contenido visible e interno; una cliente invitada recorre proyecto, tareas, detalle de tarea,
  mensajes, archivos, actividad y bandeja **sin que aparezca nada interno en ninguna pantalla**;
  el equipo hace visible una lista desde su menú, el resumen cambia y la cliente pasa a verla.

Para desplegar: Git → Desplegar y reiniciar. Sin migraciones.

### 2026-10-24 · Día 14

Hecho:

- **Papelera que se vacía sola** (D-56): a los 30 días se borra de verdad, con lo de adentro y
  los archivos del disco. Corre con el latido (la respuesta ahora trae `purga`) y al usar la
  app; a mano, `purgar:prod`. Pantalla nueva por proyecto: menú ··· → **Ver lo borrado**, con
  la fecha en que se borra cada cosa y **Restaurar**.
- **Búsqueda** (D-57): en el menú lateral, la lupa de arriba en celular, o la tecla `/`. Sin
  tildes ni mayúsculas, encuentra palabras a medio escribir, resalta lo encontrado y un
  comentario abre la tarea o el mensaje comentado. El cliente solo encuentra lo que ve.
- **Exportar la cuenta** (D-58): Mi cuenta → Descargar ZIP (solo el dueño).
- **Repaso en celular** (390 px) de las 16 pantallas: ninguna se sale de ancho, sin errores. Solo
  se quitó la ayuda "Ctrl + Enter para enviar" en celular.

Probado:

- 224 tests en verde (21 nuevos: purga, búsqueda, exportación; la búsqueda se sumó al test de
  fugas del cliente).
- En navegador real (web compilada), escritorio y celular: búsqueda escribiendo con resaltado y
  clic al resultado; restaurar desde la papelera y verlo de vuelta en Mensajes; descarga del ZIP
  desde Mi cuenta (181 entradas con la cuenta local).

Para desplegar (**con migración y con dependencia nueva**): Git → Desplegar → **NPM install** →
`prisma:deploy` → `base:verificar:prod` → Reiniciar. (`prisma:generate` no hace falta esta vez:
la migración solo cambia funciones de la base, no el schema; correrlo igual no hace daño.)

### 2026-10-24 · Día 15

Hecho:

- **Errores a Sentry** (D-59), sin el SDK: API (500 con ruta, errores de tareas de fondo,
  promesas sin manejar) y web (errores y una pantalla "Recargar" si una página se rompe). Se
  activa con `SENTRY_DSN` / `SENTRY_DSN_WEB`; `sentry:probar:prod` lo comprueba.
- **Respaldo diario** (D-60): `pg_dump` con el latido, 14 días, lista de archivos; `respaldo:prod`
  para hacerlo, listarlo o restaurarlo; `base:verificar:prod` dice si el servidor tiene `pg_dump`.
  Copia fuera del servidor: gestor de copias de Plesk (§5e de 10-DESPLIEGUE).
- **Carga de proyectos** (D-61): `cargar:prod -- archivo.json [--probar]`. Borrador con 10
  proyectos de Lucuma (30 tareas, con lo pendiente de cada cliente) en `privados/carga-lucuma.json`
  de la máquina de desarrollo, para revisar antes de subirlo.

Probado:

- 239 tests (238 en verde, 1 que solo aplica sin pg_dump; respaldo real con pg_dump 16: respaldar, restaurar en otra base y comparar;
  Sentry contra un servidor falso, sin fugas de query ni correos; carga con validaciones).
- Recorrido completo en navegador (escritorio y celular) sin errores; la carga en la base local
  se ve bien en Proyectos y Tareas, y correrla dos veces no duplica.

Encontrado y arreglado en el camino:

- **El CI no fallaba con tests rojos** (D-62): `npm test` salía siempre con 0. Arreglado y
  comprobado (un test que falla ahora da código 1). Las corridas anteriores no tenían fallos.
- En el CI solo hay `pg_dump` 17: restaurar con él en una base 16 falla. Se usa la herramienta
  más cercana a la versión de la base, y `base:verificar:prod` avisa si no coincide.

Para desplegar: Git → Desplegar → Reiniciar (sin migración ni dependencias nuevas). Después,
los pasos de §5e (respaldo), §5f (carga) y §5g (Sentry) de 10-DESPLIEGUE-PLESK.md.

### 2026-10-24 · API para el bot de Telegram

Pedido por el usuario: que el bot de Lucuma consulte, cree y complete tareas, como usuario aparte.

Hecho (D-63):

- Usuario bot + claves de API (`bot:prod -- crear|clave|lista|revocar`). La clave solo sirve en
  `/api/v1/bot/*`.
- Rutas: `yo`, `proyectos`, `personas`, `tareas` (hoy / mañana / semana / vencidas, por proyecto
  y por responsable), crear tarea (lista por nombre o la primera; se crea si no existe),
  completar y reabrir. Nombres "de chat": "fenix google", "carlos".
- En Personas, el bot se ve como "Bot (integración por API)"; no cuenta para el plan.
- Documentación con ejemplos: [11-API-BOT.md](11-API-BOT.md).

Probado: 252 tests en verde (14 nuevos: clave inválida, revocada, de alguien que no es bot, que
no sirve fuera de /bot, sin la clave guardada; filtros; ambigüedad 409; crear con aviso al
responsable; completar/reabrir como el bot; otra cuenta no ve ni toca nada).

Para desplegar (**con migración**): Git → Desplegar → `prisma:generate` → `prisma:deploy` →
`base:verificar:prod` → Reiniciar. Después §5h de 10-DESPLIEGUE (crear el bot y su clave).

Después se agregó crear proyectos por API (`POST /api/v1/bot/proyectos`, sin duplicar por
nombre; commit `5b6760c`). 253 tests en verde, 1 omitido; CI en verde.

### 2026-10-24 · En producción y en uso con el asistente de Telegram

- **Desplegado** con migración (`claves_api`). Bot "Bot Lucuma" creado y su clave guardada solo
  en el asistente (`~/carlos/.proyectos.env`, permisos 600). La clave se pegó una vez en el
  chat: se puede revocar y crear otra cuando se quiera (`bot:prod -- revocar` / `clave`).
- **Latido** en cron-job.org verificado (200 OK): corre recordatorios, purga y respaldo diario.
  `base:verificar:prod` en el servidor: "OK pg_dump 12 (/usr/bin/pg_dump)"; el primer respaldo
  sale con el latido.
- **Convivencia con `tareas.md` resuelta (opción A, elegida por el usuario):** el trabajo de
  clientes y de la agencia vive en la app; en `tareas.md` del asistente quedan solo reuniones y
  llamadas con hora (la app no guarda horas) y lo personal. El usuario es "Equipo Lucuma"
  (dev@lucumaagency.com) en la app y es el responsable por defecto de lo que anota el bot.
- **Datos reales creados por el bot:** proyectos CRM / Bastión, RTC, Vaporis, D3K, Lucuma,
  Gerencial y Comercial (ya existían Lucia EK, Proba y Vemas) y 19 tareas pasadas desde
  `tareas.md` (copia previa en `~/carlos/docs/tareas-antes-de-la-app-2026-10-24.md`).
- El resumen de las 8:00 del asistente incluye las tareas de la app (vencidas, hoy y próximos
  7 días) y cuántas quedan sin fecha.
- El borrador de carga con 10 proyectos (`privados/carga-lucuma.json`) **no se usará**
  (decidido por el usuario): los proyectos se crearon desde el bot.

### 2026-10-24 · Plantillas y flujos (conversación abierta)

El usuario pidió armar flujos tipo Basecamp (ej. onboarding de un cliente) con plantillas.
Propuesta por niveles y preguntas abiertas en [12-PLANTILLAS-Y-FLUJOS.md](12-PLANTILLAS-Y-FLUJOS.md).
No se construye nada hasta que el usuario responda y confirme el alcance.

### 2026-10-25 · Plantillas: diseño confirmado

El usuario respondió: el onboarding son los datos del cliente, el depósito, el contrato y la
propuesta; luego lo de cada servicio. Sin roles; el cliente participa; accesos con campo
protegido; contrato lo sube cualquiera; primera plantilla de servicio: Desarrollo web. Queda
como D-64 con un plan de 5 etapas (unos 6 días) en 12-PLANTILLAS-Y-FLUJOS.md.

### 2026-10-25 · Plantillas, etapa 1

Hecho (D-64, detalle en [12-PLANTILLAS-Y-FLUJOS.md](12-PLANTILLAS-Y-FLUJOS.md)):

- **Plantillas de lista**: menú Plantillas; tareas con para quién (Equipo / Cliente /
  Cualquiera), día relativo y notas; crear, editar, ordenar y borrar (dueño y admin).
- **Desde plantilla** en las Tareas de un proyecto: fecha de inicio, nombre de la lista,
  responsable del equipo y clientes; vista previa con fechas reales.
- **Guardar como plantilla** desde una lista que ya existe.
- **Bot**: listar y agregar plantillas por nombre; el asistente de Telegram ya tiene
  `proyectos.py plantillas` y `aplicar-plantilla`.
- Las plantillas entran en la exportación de la cuenta.
- Arreglo de paso: el bot ya no aparece entre las personas que se pueden asignar o mencionar.

Probado: 266 tests en verde (13 nuevos de plantillas; la auditoría de fugas al cliente suma una
plantilla con una tarea interna y las rutas nuevas). Recorrido en navegador, escritorio y
celular, sin errores: crear la plantilla Onboarding, agregarla a un proyecto, guardar una lista
como plantilla. Asistente probado contra la app local.

Para desplegar (**con migración**): §5i de 10-DESPLIEGUE.

### 2026-10-25 · Plantillas, etapa 2: tareas que piden algo y ficha del cliente

Hecho (D-65, detalle en [12-PLANTILLAS-Y-FLUJOS.md](12-PLANTILLAS-Y-FLUJOS.md)):

- Una tarea (o una tarea de plantilla) puede **pedir** texto, párrafo, archivos o enlaces,
  obligatorios u opcionales. El equipo lo define; el cliente responde en la tarea.
- Con todo lo obligatorio, la tarea **se completa sola**. Cada respuesta queda en la actividad
  y avisa a quienes siguen la tarea. En la lista se ve «Pide 2/3».
- **Ficha del cliente** en el proyecto: todo lo respondido, con avance. Va en la exportación.
- Los archivos de las respuestas cuelgan de la tarea y se ven con sus permisos.

Probado: 279 tests en verde (13 nuevos; la auditoría de fugas suma una tarea interna que pide
algo, con su respuesta y su archivo). Recorrido en navegador, equipo en escritorio y cliente en
celular, sin errores: agregar campos a la plantilla, aplicarla a un proyecto con cliente,
responder como cliente (se completa sola), subir la constancia, ver la ficha y la actividad.

Para desplegar (**con migración**): §5i de 10-DESPLIEGUE (si la etapa 1 no se desplegó todavía,
el mismo paso aplica las dos).

### 2026-10-25 · Plantillas, etapa 3: accesos protegidos

Hecho (D-66, detalle en [12-PLANTILLAS-Y-FLUJOS.md](12-PLANTILLAS-Y-FLUJOS.md)):

- Tipo de campo **Acceso (protegido)**: proveedor a la vista; enlace, usuario, contraseña y
  notas cifrados (AES-256-GCM, `ACCESOS_CLAVE`).
- Solo el equipo lo abre con **Ver acceso**; queda registrado y la tarea dice quién lo vio.
- No sale en detalle, lista, ficha, actividad, avisos ni exportación. El cliente que lo cargó
  puede reemplazarlo, no verlo.
- `base:verificar:prod` revisa la clave y sugiere una si falta.

Probado: 289 tests en verde (10 nuevos: la clave no aparece en ninguna respuesta, ni en la base
en claro, ni en eventos ni en el ZIP; ver con registro; cliente 403; otra cuenta 404; otra
clave del servidor → error claro; sin clave → 503). La auditoría de fugas suma un acceso en una
tarea que el cliente sí ve. Recorrido en navegador sin errores: el cliente carga el acceso desde
el celular, el equipo lo ve y aparece «Lo vieron».

Para desplegar: §5i de 10-DESPLIEGUE (sin migración nueva) **más el paso de `ACCESOS_CLAVE`**.

### 2026-10-25 · Plantillas: etapas 1 a 3 en producción

El usuario desplegó (con las migraciones) y configuró `ACCESOS_CLAVE`: `base:verificar:prod`
dice «OK ACCESOS_CLAVE configurada».

### 2026-10-25 · Plantillas, etapa 4: «se activa cuando»

Hecho (D-67, detalle en [12-PLANTILLAS-Y-FLUJOS.md](12-PLANTILLAS-Y-FLUJOS.md)):

- Una tarea puede **esperar a otra**; mientras espera no tiene responsables ni fecha.
- Al completarse la anterior **se activa sola**: se asigna a los previstos, avisa y vence N
  días después. En cadena, paso a paso.
- En las plantillas, cada tarea puede esperar a una anterior («Día» cuenta desde que se activa).
  «Guardar como plantilla» conserva las esperas dentro de la lista.
- «Activar ahora» para el equipo (por ejemplo si la anterior se borró). Sin vueltas.
- Al cliente no se le muestra el nombre de una tarea interna a la que espera algo suyo.

Probado: 298 tests en verde (9 nuevos). Recorrido en navegador sin errores: la plantilla con
orden, la vista previa, la lista con «Espera: …», el cliente sube la constancia y «Verificar el
depósito» se activa para el equipo con su fecha; la actividad lo cuenta.

Para desplegar (**con migración**): Git → Desplegar → `prisma:generate` → `prisma:deploy` →
`base:verificar:prod` → Reiniciar.

### 2026-10-25 · Plantillas, etapa 5: preparación

- `POST /api/v1/bot/plantillas`: crea una plantilla o la reemplaza si ya hay una con ese
  nombre; `proyectos.py cargar-plantilla archivo.json` en el asistente.
- Borradores de **Onboarding de cliente** y **Desarrollo web** en `privados/plantillas/`
  (fuera del repo), cargados y revisados en la base local. Esperan el visto bueno del usuario
  para cargarse en producción.

Probado: 299 tests en verde (1 nuevo).

### 2026-10-25 · Plantillas, etapa 5: cargadas en producción

El usuario desplegó la etapa 4 y aprobó los borradores tal cual (los días se quedan como
están). Cargadas con el bot: **Onboarding de cliente** (7 tareas, 4 del cliente) y **Desarrollo
web** (7 tareas, 6 del cliente). Se editan en la web, en Plantillas.

### 2026-10-25 · Vista previa en las secciones del proyecto

Pedido por el usuario: las tarjetas de Tareas, Mensajes y Archivos del proyecto decían solo
un texto («Abrir tareas», «Anuncios y temas…»). Ahora muestran una vista previa, como Basecamp:

- **Tareas**: las dos primeras listas con su avance (5/8) y sus tres primeras pendientes, con
  fecha; abajo, cuántas pendientes hay en total.
- **Mensajes**: los tres últimos, con autor, fecha y el comienzo del texto.
- **Archivos**: los cuatro últimos, con miniatura si es imagen (si no, la extensión).
- **Ficha del cliente**: cuántos datos van respondidos, con una barra.
- Vacía, la tarjeta sigue con su texto de ayuda.

Cada quien ve en la vista previa lo mismo que en la sección (el cliente, solo lo visible con
toda su cadena; un archivo en una carpeta borrada no aparece). `services/vista-previa.ts`,
campo `vistaPrevia` en `GET /proyectos/:id`. Probado: 301 tests en verde (2 nuevos; la
auditoría de fugas ya recorre esa ruta). Revisado en navegador, escritorio y celular.

Para desplegar: Git → Desplegar → Reiniciar (sin migración).

### 2026-10-25 · Tablero tipo Trello, revisión del cliente y pasos

Pedido por el usuario (para contenido y shoots de clientes). Hecho (D-68, detalle en
[13-TABLERO-Y-TIMELINE.md](13-TABLERO-Y-TIMELINE.md)):

- Cualquier lista se ve **como tablero**: columnas Sin empezar / En proceso / En revisión /
  Hecho, editables por tablero. Las tarjetas son las mismas tareas.
- El equipo **arrastra** las tarjetas; Hecho completa la tarea. En la actividad queda cada paso.
- El cliente ve el tablero y, en revisión, **aprueba** o **pide cambios** (vuelve a la columna
  anterior con su comentario).
- **Pasos** dentro de cada tarea o tarjeta.

Probado: 312 tests en verde (11 nuevos). Recorrido en navegador sin errores: ver como tablero,
arrastrar, pasos, mover a revisión; el cliente aprueba uno y pide cambios en otro desde el
celular; la actividad lo cuenta.

Para desplegar (**con migración**): Git → Desplegar → `prisma:generate` → `prisma:deploy` →
`base:verificar:prod` → Reiniciar.

### 2026-10-25 · Timeline

Hecho (detalle en [13-TABLERO-Y-TIMELINE.md](13-TABLERO-Y-TIMELINE.md)): menú **Timeline**, de
toda la agencia o de un proyecto, en **línea** (barras desde–hasta y puntos de un día, con
colores por estado) o **agenda** (día por día, por defecto en el celular). Fecha de inicio nueva
en las tareas. Cada quien ve lo que ve en Tareas.

Probado: 317 tests en verde (5 nuevos; la auditoría de fugas suma el timeline del cliente).
Recorrido en navegador sin errores, escritorio y celular.

Para desplegar: va junto con el tablero (la migración `tablero` es la única).

### 2026-10-25 · Decisiones del usuario, hora y lugar, plan de la fase 3

- El usuario desplegó el tablero y el timeline, y probó las plantillas reales. Decidió (D-70):
  no revocar las claves todavía, no hacer el correo todavía, no hacer el trámite con Meta.
- **Hora y lugar** en las tareas (D-69): hora, hora de fin y lugar con enlace al mapa; en lista,
  tarjeta, detalle, timeline (ordenado por hora) y bot. 318 tests en verde (1 nuevo).
  Para desplegar (**con migración** `hora_y_lugar`).
- **Fase 3** (venderlo a otras agencias) planificada paso a paso en
  [14-FASE-3-VENDER.md](14-FASE-3-VENDER.md).

### 2026-10-25 · Servidor en Vultr y espacio para archivos (preparado, sin ejecutar)

- Guía [15-SERVIDOR-VULTR.md](15-SERVIDOR-VULTR.md): Vultr São Paulo $10 + copias (~$13 al mes),
  sin panel, Cloudflare con certificado comodín, latido con un timer del propio servidor, y la
  mudanza desde Plesk paso a paso.
- Scripts en `deploy/vultr/`: `instalar.sh`, `actualizar.sh`, `nginx.conf`, `permisos-app.sql`.
  Revisados en sintaxis, sin probar en un servidor real (falta el dominio).
- [16-ESPACIO-DE-ARCHIVOS.md](16-ESPACIO-DE-ARCHIVOS.md): cómo limitan Basecamp, Slack, Notion,
  Trello, ClickUp y monday; propuesta de topes por plan, video crudo como enlace, y pasar a
  Cloudflare R2 cuando el disco no alcance (D-71).

### 2026-10-25 · Proyectos ordenados por actividad (D-72)

Pedido del usuario: las tarjetas de proyecto de la portada se ordenan por la **última actividad**
(el evento más reciente del proyecto), no por `updatedAt`, que solo cambiaba al editar nombre o
descripción. `GET /proyectos` devuelve `ultimaActividad` (último evento o, sin eventos, la creación)
y ordena por ahí; la tarjeta dice «Última actividad el …». Para el equipo es un `groupBy` sobre
`events` (índice `projectId, createdAt`); para un cliente, el primer evento que le mostraría su feed
(`actividadDelProyecto` con límite 1), así el orden no delata actividad interna. Sin migración.
Test nuevo en `proyectos.test.ts`; suite completa 319 en verde. Falta desplegar.

### 2026-10-26 · Reportes mensuales: carpeta, PDF a la carpeta y repetición cada mes (D-73)

Pedido del usuario: el reporte mensual de cada cliente sale de una plantilla que se agrega sola el
día 1, crea su carpeta en Archivos y deja el PDF ahí, a la vista del cliente.
- **Plantillas:** `listTitle`, `folderPath` y `folderVisibleToClients` (migración
  `20261027090000_reportes_recurrentes`); marcadores de mes en `lib/marcadores.ts`. La carpeta se
  busca por ruta y se crean los niveles que falten; si ya existe se reutiliza.
- **Campos de archivo «también en la carpeta»** (`aCarpeta`; al agregar la plantilla la tarea
  recibe `carpetaId`): al subir, además del adjunto de la tarea se crea el archivo en la carpeta
  con el mismo blob (no ocupa doble). Quitarlo de la respuesta no lo borra de la carpeta.
- **Repetición:** tabla `template_recurrences` con RLS; `services/repeticiones.ts`. El latido
  (y el disparo «al usar la app») agrega las que tocan, toma la fila con `updateMany` para no
  duplicar, y si se atrasó varios meses la agrega una vez y sigue desde hoy. Si falla, anota el
  error y pasa al mes siguiente. Aviso directo al responsable (`dedupeKey repite:…`).
- **Web:** campos nuevos en el editor de plantillas, «Repetir cada mes» al agregar, tarjeta «Se
  agregan solas cada mes» en Tareas con «Dejar de repetir». **Bot:** `lista`, `carpeta`,
  `carpetaVisible`, `pide[].aCarpeta` al cargar y `repetirDia` al aplicar (exige responsable);
  `proyectos.py aplicar-plantilla --repetir-dia`.
- Plantillas reales en `privados/plantillas/reporte-{google-ads,seo,redes}.json`, para cargar
  tras el despliegue. Test nuevo `repeticiones.test.ts` (14); suite completa 333 en verde.
  Revisado en el navegador (capturas en local). Falta desplegar (con `prisma:deploy`).
- Ajuste del usuario el mismo día: las plantillas reales no crean carpeta; el informe va como
  enlace (Drive) en una tarea visible para el cliente. Los archivos quedan en la carpeta `reportes/` de cada cliente.

### 2026-10-26 · Versión noche (D-74)

Como en el CRM: menú de usuario → «Versión noche» (cambio rápido) y Mi cuenta → Apariencia
(Claro, Noche, Según el sistema), guardado por navegador y aplicado antes de pintar para que no
parpadee. Los ~25 colores fijos de `estilos.css` pasaron a variables y la paleta oscura es la del
CRM. Revisado en el navegador en noche: entrar, cuentas, portada, proyecto, tareas, detalle de
tarea, mensajes, archivos, timeline, bandeja, plantillas, actividad, Mi cuenta, menú y celular.
Solo web, sin migración. Desplegar: el de siempre (no hace falta `prisma:deploy`).

### 2026-10-31 · Primera agencia externa en beta y marca por cuenta (D-75)

Una agencia amiga entra a la beta en la misma instancia con su propia cuenta (plan `interno`, sin
topes), creada con `cuenta:crear:prod`. Sus datos de contacto NO van al repo (es público): están
en `privados/`. El menú muestra el nombre de la cuenta en lugar de «Lucuma Agency» (D-75).
Avisarle: sin correo (contraseña olvidada = `usuario:prod -- clave <correo>`), soporte de Lucuma
puede entrar a su cuenta con registro durante la beta, puede exportar todo en ZIP, videos pesados
como enlace. Este despliegue lleva también D-72, hora y lugar, D-73 y D-74 (con `prisma:deploy`).

### 2026-10-31 · Guía de primeros pasos (D-76)

Asistente de bienvenida, un paso por pantalla, como el del CRM, con pasos distintos para quien
administra, el equipo y los clientes; cada uno se marca solo con los datos. Tarjeta de avance en
Proyectos y opción en el menú de usuario. Test nuevo `primeros-pasos.test.ts`; suite completa 338
en verde. Revisado en el navegador (escritorio, menú y 390 px). Solo código, sin migración:
desplegar = Git → Desplegar → Reiniciar.

### 2026-11-02 · Contador de tareas pendientes por proyecto (D-77)

Cada tarjeta de Proyectos muestra cuántas tareas le quedan sin completar (el cliente, solo las
suyas visibles). Test nuevo en `proyectos.test.ts`; suite completa 339 en verde. Solo código, sin
migración: desplegar = Git → Desplegar → Reiniciar.

### 2026-11-05 · Enlaces en Archivos (D-78)

Botón **Agregar enlace** en Archivos (al lado de Subir): dirección + nombre (se sugiere solo) y
visibilidad. Tarjeta con icono de enlace y el dominio; el detalle tiene Abrir, Cambiar dirección,
Renombrar, visibilidad, Papelera y comentarios. También en Papelera, Buscar y Actividad
("agregó el enlace…"), y como `.url` en el ZIP. Ruta de bot `POST /bot/enlaces` y comando
`proyectos.py enlace`. Tests nuevos en `archivos.test.ts` y `bot.test.ts`, y los enlaces sumados a la
auditoría de fugas del cliente (D-55); suite completa 346 en verde. **Con migración**: desplegar =
Git → Desplegar → NPM install → `run prisma:deploy` → `run base:verificar:prod` → Reiniciar.

### 2026-11-05 · Carpetas con su contenido en la tarjeta de Archivos (D-79)

La tarjeta Archivos del proyecto muestra cada carpeta con sus primeros elementos, como Tareas
muestra cada lista con sus tareas, más lo suelto de la raíz. Test nuevo en `vista-previa.test.ts`
(equipo y cliente); suite completa 347 en verde. Revisado en el navegador (escritorio y 390 px).
Solo código, sin migración: desplegar = Git → Desplegar → Reiniciar.

### 2026-11-08 · El bot edita título y notas (D-80)

- `PATCH /api/v1/bot/tareas/:id` (`services/bot.ts` → `editarTareaBot`, reutiliza `editarTarea`); 3 tests nuevos en `test/bot.test.ts` (351 en total, todos en verde).
- `~/carlos/bin/proyectos.py editar <id> [--titulo] [--notas | --notas-archivo]`.
- Primer uso: agregar los contactos a la lista Outreach de Ecosistema Heavy Machinery.
- Falta desplegar (sin migración): Desplegar → Reiniciar.

### 2026-11-09 · Asistente para crear proyectos (D-81)

**Nuevo proyecto** abre un asistente de 5 pasos (Datos, Equipo, Cliente, Plantilla, Revisar) en vez
del formulario corto. Solo web (`componentes/NuevoProyecto.tsx`), sin ruta nueva ni migración: al
final llama a las rutas que ya había. Recorrido completo probado en el navegador con la web
compilada (escritorio y 390 px), sin errores de consola. Desplegar = Git → Desplegar → Reiniciar.

### 2026-11-09 · Documentos en Markdown en Archivos (D-82)

Botón **Nuevo documento** en Archivos: se escribe en Markdown con vista previa en vivo (lado a lado
en escritorio, pestañas en el celular), se lee formateado, se baja como `.md` y se puede importar un
`.md` existente. Tipo nuevo `doc` (migración `documentos`), rutas `POST /proyectos/:id/documentos` y
`PUT /documentos/:id` (409 si otro guardó antes), ruta de bot `POST /bot/documentos` (reemplaza si ya
existe con ese nombre), `.md` en el ZIP. Markdown con `markdown-it` (MIT) en `shared/markdown.ts`,
misma regla en servidor y vista previa. Tests nuevos en `archivos.test.ts`, `bot.test.ts` y la
auditoría del cliente (D-55); suite completa 357 en verde. Recorrido en el navegador (escritorio y
390 px) sin errores. **Con migración**: desplegar = Git → Desplegar → NPM install → `run prisma:deploy`
→ Reiniciar (hay dependencia nueva: `markdown-it`).

### 2026-11-28 · Ordenar listas de tareas (D-83)

Menú de cada lista con **Poner primera**, **Subir lista** y **Bajar lista** (solo web, `paginas/Tareas.tsx`), sobre la ruta genérica de mover. Test nuevo en `tareas.test.ts` (15 en verde). **Sin migración**: desplegar = Git → Desplegar → Reiniciar.

## Para confirmar

Decisiones que tomé con un criterio por defecto para no frenar el avance. Se pueden cambiar;
si no hay comentario, quedan así. Las respondidas están en la bitácora.

| # | Tema | Lo que hice | Alternativa |
|---|---|---|---|
| C-18 | Quién edita plantillas | Dueño y admin; el resto del equipo las ve y las usa | Que cualquiera del equipo las edite |
| C-19 | Avisos al agregar una plantilla | El cliente recibe un aviso por cada tarea suya (como si se asignaran a mano) | Un solo aviso "te sumaron N tareas" |
| C-17 | Rubros (verticales, como el CRM) | Por ahora no: el producto es para agencias y todo el texto está pensado para ellas | Agregar `vertical` por cuenta cuando haya un segundo rubro concreto que lo pida |

## Pendientes

### MVP (en orden)

- [ ] Activar las copias de Plesk fuera del servidor (§5e; el latido y `pg_dump` ya están verificados).
- [ ] Confirmar el primer respaldo (`respaldo:prod -- lista`) después del primer latido del día.
- [ ] Sentry (§5g), opcional.
- [ ] Probar una restauración real en el servidor (a una base aparte) antes de necesitarla.
- [ ] Pantalla en la web para las claves de API (hoy solo por consola, `bot:prod`).
- [ ] Revocar la clave del bot que se pegó en el chat y crear otra (cuando el usuario quiera).
- [ ] Más adelante: cambiar las contraseñas de la base (quedaron en el chat; el usuario decidió no hacerlo todavía, D-46).

### Decisiones abiertas

- [ ] Nombre y marca del producto (hoy: "Lucuma Agency · Proyectos", D-33).
- [ ] Dominio de la app (para subdominios por cuenta).
- [ ] Precios y planes reales (hoy son de ejemplo en `planes.ts`).
- [ ] Cuándo se activa el correo (remitente y dominio para Brevo).
- [ ] Servidor: uno solo para Proyectos o compartido con el CRM durante la beta ([15 §1](15-SERVIDOR-VULTR.md)).
- [ ] Topes de archivos por plan mientras se esté en disco ([16 §3.2](16-ESPACIO-DE-ARCHIVOS.md)).

### Antes de la fase 2

- [ ] Desplegar D-72, hora y lugar, D-73, D-74 y D-75 (con `prisma:deploy`).
- [ ] Crear la cuenta de la agencia beta en producción y pasarle la contraseña a la dueña.

- [ ] Fase 3 (vender a otras agencias): empezar por el paso 1 de [14-FASE-3-VENDER.md](14-FASE-3-VENDER.md) cuando el usuario lo decida. (WhatsApp/Meta: descartado por ahora, D-70.)

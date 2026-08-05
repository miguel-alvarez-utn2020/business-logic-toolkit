# Detection Catalog — Ionic / Angular (app móvil híbrida)

Defines how Phase 1 (Discovery) detects and counts each section para una app móvil
**Ionic + Angular** (Cordova y/o Capacitor). Selected by the Phase 1 router cuando hay
`angular.json` **y** (`ionic.config.json` o `@ionic/angular` en `package.json`), y NO
hay `nest-cli.json`.

Diferencia clave con el catálogo Angular web: es una app **móvil híbrida**, así que las
capacidades nativas (plugins de **Capacitor** y **Cordova**: cámara, biometría, filesystem,
push, HTTP nativo, SQLite) son integraciones **de primera clase**, no un detalle. Además las
pantallas son **Ionic pages** (`*.page.ts`), no feature modules.

## Rules for using this catalog
- Glob counts are hard denominators, EXCEPT where a note marks a Grep pattern as authoritative.
- Activate an optional section only if its pattern matches at least once.
- Names of instances come from filenames OR from the interface/class name when detected by content.
- Extend by ADDING rows. Never let the skill invent sections outside this list.

## Detection methods
- **Glob** (hard count): matches files by name — denominador determinístico para Fase 3.
- **Grep** (signal): busca en el *contenido*; activa una sección, su conteo es aproximado.

## Entity detection note (frontend/móvil)
No hay `@Entity`. Las entidades de dominio viven como **interfaces, types o model classes**
(normalmente bajo `models/` o `interfaces/`). Por lo tanto:
- El Glob sobre `**/*.interface.ts`, `**/*.model.ts`, `**/models/**/*.ts`, `**/interfaces/**/*.ts`
  y `**/*.dto.ts` es el **denominador candidato**.
- NO toda interface es entidad de dominio: formas de transporte/UI (`*-response.interface.ts`,
  wrappers `*.dto.ts`, props de `@Input`) son candidatos que la Fase 2 debe FILTRAR. Reportá el
  conteo crudo en el manifiesto y en Fase 2 quedate con las entidades reales, listando qué
  candidatos se descartaron y por qué.

## Business-rule sources note (Ionic/Angular)
Las reglas de negocio viven principalmente en:
- **services** (`*.service.ts`) — orquestación, gating condicional, estado derivado. En esta
  arquitectura el **estado** suele vivir en servicios singleton con RxJS (`BehaviorSubject`/
  `Subject`), no en NGXS/NGRX.
- **guards** (`*.guard.ts`) — autorización de rutas (auth, nivel de identidad).
- **pages** (`*.page.ts`) — las Ionic pages tienen clase con lógica; validaciones y gating de UI
  suelen vivir acá (a menudo con `Validators`/`FormGroup` inline, ya que puede NO haber
  `*.validator.ts` dedicados).
- **form validators** — `ValidatorFn`/`Validators` con condiciones de dominio (si existen).
Las `pages` SÍ se cuentan como denominador acá (a diferencia de los componentes en el catálogo
web), porque son las pantallas del flujo. Solo las restricciones de dominio reales son reglas,
nunca plumbing del framework ni escrituras de estado incondicionales.

## Core sections (always active)
| Section        | Method | Pattern                                                        |
|----------------|--------|----------------------------------------------------------------|
| overview       | —      | sintetizada por el modelo, nunca contada                       |
| entities       | Glob   | `**/*.interface.ts`, `**/*.model.ts`, `**/models/**/*.ts`, `**/interfaces/**/*.ts`, `**/*.dto.ts`  (candidatos — ver nota de entidades) |
| business-rules | Glob   | `**/*.service.ts`, `**/*.guard.ts`, `**/*.validator.ts`        |
| business-rules | Grep   | guards nombrados como service: `implements CanActivate`, `CanLoad`, `CanActivateChild`  (captura guards con sufijo `.service.ts`, ej. `auth-guard.service.ts`, que el Glob `*.guard.ts` pierde) |
| user-flows     | Glob   | `**/*.page.ts`  (Ionic pages = pantallas del flujo)            |
| user-flows     | Glob   | `**/*-routing.module.ts`, `**/*.router.module.ts`  (ruteo; puede rendir muy poco si el ruteo vive en los `*.module.ts` por page) |
| user-flows     | Grep   | `RouterModule.forChild`, `RouterModule.forRoot`  — **denominador de ruteo real** cuando el Glob de routing-module rinde casi nada (lo normal en apps con módulos por-page lazy-loaded) |

## Optional sections (activate only if its pattern matches ≥1)
| Section         | Method | Pattern                                                       |
|-----------------|--------|---------------------------------------------------------------|
| roles           | Grep   | `canActivate`, `data: { roles`, guards de auth/nivel de identidad, `permission`/`role`/`nivel` en guards/services |
| integrations    | Grep   | **Capacitor** (`@capacitor/*` en package.json: camera, filesystem, network, push-notifications, device, browser, app), **Cordova** (`@awesome-cordova-plugins/*`, `cordova-plugin-*`: fingerprint-aio/biometría, advanced-http/HTTP nativo, file, screen-orientation), `HttpClient`, URLs de API en `environment.*`, Firebase/push, `@ionic/storage`, SQLite (`*sqlite*`, `localforage`) |
| state           | Grep   | `BehaviorSubject`/`Subject` en `**/*.service.ts` (estado RxJS en servicios singleton); activar si hay servicios que exponen estado observable |
| realtime        | Grep   | `EventSource`, `new WebSocket`, `*-sse.service.ts` |
| domain-events   | Grep   | `**/*.event.ts` (denominador). NO actives por `EventEmitter` de componentes (`@Output` = plumbing UI, suele haber muchos): solo cuenta `EventEmitter` de eventos de dominio en `**/*.service.ts`, o `*.event.ts ≥ 1` |
| state-machines  | Glob   | `**/*.machine.ts`, `xstate` en package.json |

## Notas de arquitectura Ionic/Angular (para Fase 2)
- **Estructura típica:** `src/app/{pages,components,services,guards,models,interfaces,helpers,shared}`.
  Las `pages/` son las pantallas; los `services/` concentran lógica + estado (RxJS).
- **Persistencia:** `@ionic/storage` + SQLite (`capacitor-data-storage-sqlite`, `cordova-sqlite-storage`,
  `localforage`) para datos offline; distinto de un frontend web.
- **HTTP:** puede convivir `HttpClient` (Angular) con **HTTP nativo** (`@awesome-cordova-plugins/http`
  / `cordova-plugin-advanced-http`) para evitar CORS en dispositivo. Documentar ambos si aparecen.
- **Módulos (no standalone):** Angular ≤14 suele ser module-based (`*.module.ts` + `*-routing.module.ts`);
  las rutas se declaran en los routing modules, no en `*.routes.ts`. El ruteo por-page lazy-loaded
  vive en los `*.module.ts` de cada page (con `RouterModule.forChild`), por eso el Grep de
  `RouterModule.for*` es mejor denominador de ruteo que el Glob de `*-routing.module.ts`.
- **Pasos de flujo como components:** una page puede descomponer su flujo en components hijos
  (ej. un wizard de verificación de identidad: dni-explanation → face-recognition → confirm-data → congrats).
  Esos components NO se cuentan como pantallas, pero en Fase 2 inclúilos como **sub-pasos del flujo**
  de su page (si no, parte del user-flow queda fuera; en apps con muchos más components que pages, revisá esto).

## Sections that rarely apply
`scheduled-jobs` y `queues` casi nunca aplican (no hay cron ni colas en el dispositivo). Activar
SOLO ante evidencia real (p. ej. polling periódico o tareas en background modeladas explícitamente).
Ante la duda, no las actives.

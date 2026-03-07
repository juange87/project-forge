# Arquitectura del Sistema

> Visión general de la arquitectura. Generado por el wizard, actualizado al evolucionar el sistema.

## Diagrama de componentes

> El wizard generará un diagrama adaptado a las plataformas activas del proyecto.
> Ejemplo con todas las plataformas:

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Android    │  │     Web     │  │     iOS     │  │  Web Admin  │
│   (Compose)  │  │ ({framework})│ │  (SwiftUI)  │  │ (backoffice)│
└──────┬───────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                 │                 │                │
       └────────┬────────┴────────┬────────┘                │
                │                 │                         │
                ▼                 ▼                         ▼
          ┌──────────┐     ┌──────────┐              ┌──────────┐
          │ REST API │     │WebSocket │              │Admin API │
          │ /api/v1  │     │ (si WS)  │              │/admin/v1 │
          └────┬─────┘     └────┬─────┘              └────┬─────┘
               │                │                         │
               └────────┬───────┴─────────┬───────────────┘
                    │               │
                    ▼               ▼
              ┌───────────┐   ┌──────────┐
              │  REST API  │   │WebSocket │
              │  /api/v1   │   │  (si WS) │
              └─────┬──────┘   └────┬─────┘
                    │               │
                    ▼               ▼
              ┌───────────────────────────┐
              │         Backend           │
              │       ({stack})           │
              ├───────────┬───────────────┤
              │ Controllers│  WS Handlers │
              ├───────────┤               │
              │ Services  (business logic)│
              ├───────────┴───────────────┤
              │ Repositories (data access)│
              └───────────┬───────────────┘
                          │
                ┌─────────┼──────────┐
                ▼         ▼          ▼
          ┌──────────┐ ┌──────┐ ┌────────┐
          │    DB    │ │Cache │ │Storage │
          │ ({bd})   │ │(Redis)│ │ (S3)  │
          └──────────┘ └──────┘ └────────┘
```

> El wizard adaptará este diagrama eliminando componentes no activos.
> Ej: un proyecto solo Android podría tener solo el bloque Android + Backend,
> o solo Android standalone sin backend.

## Patrones de arquitectura

> Solo incluir las plataformas activas. El wizard eliminará las que no apliquen.

### Backend (si activo)
- **Patrón**: {Layered / Hexagonal / Clean Architecture}
- **Capas**: Controller → Service → Repository → DataSource
- **Principio**: Dependencias apuntan hacia adentro (domain no conoce infra)

### Android (si activo)
- **Patrón**: {MVVM / MVI} (decidido en init)
- **Capas**: UI (Compose) → ViewModel → UseCase → Repository → DataSource
- **Módulos**: app, core/*, features/*

### iOS (si activo)
- **Patrón**: MVVM
- **Capas**: View (SwiftUI) → ViewModel → Repository → DataSource
- **Estructura**: App, Core/*, Features/*

### Web (si activo)
- **Patrón**: {según framework — Components + Hooks/Composables/Stores}

### Web Admin / Backoffice (si activo)
- **Patrón**: {según framework — puede ser React Admin, custom dashboard, etc.}
- **Separación**: Proyecto independiente en `platforms/web-admin/`, NO comparte código con `platforms/web/`
- **API**: Consume rutas admin del backend (`/admin/v1/...`)
- **Auth**: Login separado, requiere rol admin
- **Layout**: Sidebar navigation + header + content area (típico de backoffice)

## Comunicación entre componentes

> Adaptar a las plataformas activas.

| De | A | Protocolo | Formato |
|----|---|-----------|---------|
| Clientes | Backend | HTTPS (REST) | JSON |
| Clientes | Backend | WSS (WebSocket) | JSON (si aplica) |
| Backend | DB | {protocolo BD} | SQL/queries |
| Backend | Cache | Redis protocol | Key-value |
| Backend | Storage | HTTPS (S3 API) | Binario |

## Autenticación (si aplica)

- **Método**: {JWT / OAuth2 / Firebase Auth / etc.}
- **Flujo**: {descripción del flujo de auth}
- **Almacenamiento del token** (solo plataformas activas):
  - Web: {httpOnly cookie / localStorage}
  - Android: {EncryptedSharedPreferences / DataStore}
  - iOS: {Keychain}

## Entornos

| Entorno | Uso | URL |
|---------|-----|-----|
| Local | Desarrollo | http://localhost:{port} |
| Dev | Testing interno | {url} |
| Staging | Pre-producción | {url} |
| Production | Usuarios reales | {url} |

## Decisiones de arquitectura

Las decisiones importantes se documentan como ADRs en `docs/adr/`.
Ver `docs/adr/001-initial-stack.md` para la decisión del stack tecnológico.

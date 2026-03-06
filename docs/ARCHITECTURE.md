# Arquitectura del Sistema

> Visión general de la arquitectura. Generado por el wizard, actualizado al evolucionar el sistema.

## Diagrama de componentes

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Android    │     │     Web     │     │     iOS     │
│   (Compose)  │     │ ({framework})│    │  (SwiftUI)  │
└──────┬───────┘     └──────┬──────┘     └──────┬──────┘
       │                    │                    │
       └────────────┬───────┴───────┬────────────┘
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

> El wizard actualizará este diagrama con los componentes reales del proyecto.

## Patrones de arquitectura

### Backend
- **Patrón**: {Layered / Hexagonal / Clean Architecture}
- **Capas**: Controller → Service → Repository → DataSource
- **Principio**: Dependencias apuntan hacia adentro (domain no conoce infra)

### Android
- **Patrón**: MVVM con capas (Clean-ish Architecture)
- **Capas**: UI (Compose) → ViewModel → UseCase → Repository → DataSource
- **Módulos**: app, core/*, features/*

### iOS
- **Patrón**: MVVM
- **Capas**: View (SwiftUI) → ViewModel → Repository → DataSource
- **Estructura**: App, Core/*, Features/*

### Web
- **Patrón**: {según framework — Components + Hooks/Composables/Stores}

## Comunicación entre componentes

| De | A | Protocolo | Formato |
|----|---|-----------|---------|
| Clientes | Backend | HTTPS (REST) | JSON |
| Clientes | Backend | WSS (WebSocket) | JSON (si aplica) |
| Backend | DB | {protocolo BD} | SQL/queries |
| Backend | Cache | Redis protocol | Key-value |
| Backend | Storage | HTTPS (S3 API) | Binario |

## Autenticación

- **Método**: {JWT / OAuth2 / etc.}
- **Flujo**: {descripción del flujo de auth}
- **Almacenamiento del token**:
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

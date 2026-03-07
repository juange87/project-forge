# Tech Stack

> Decisiones tecnológicas del proyecto. El agente lee esto para saber qué tecnologías usar.
> Generado por el wizard de inicialización.

## Plataformas activas
{Lista de plataformas seleccionadas durante la inicialización}

## Resumen

> Solo incluir las plataformas activas del proyecto.

| Componente | Tecnología | Justificación |
|------------|-----------|---------------|
| Backend | {stack} | {razón} |
| Web | {framework} | {razón} |
| Web Admin | {framework} | {razón} |
| Android | {Kotlin + Compose, DI, networking} | {razón} |
| iOS | {SwiftUI, iOS min, networking} | {razón} |
| Base de datos | {BD} | {razón} |
| Caché | {Redis/otro/N/A} | {razón} |
| Auth | {estrategia} | {razón} |
| CI/CD | {herramienta} | {razón} |
| Hosting | {plataforma} | {razón} |
| Storage | {S3/R2/otro} | {razón} |

> Elimina las filas de plataformas que no estén activas en el proyecto.

## Backend: {stack}

### Versión
{versión del runtime/framework}

### Dependencias principales
| Librería | Uso |
|----------|-----|
| {librería} | {para qué se usa} |

### Estructura del proyecto
```
{estructura de carpetas específica del stack}
```

## Web: {framework}

### Versión
{versión}

### Dependencias principales
| Librería | Uso |
|----------|-----|
| {librería} | {para qué se usa} |

## Web Admin / Backoffice: {framework} (si activo)

### Versión
{versión}

### Relación con Web pública
{Mismo framework / Framework diferente / No hay web pública}

### Dependencias principales
| Librería | Uso |
|----------|-----|
| {librería} | {para qué se usa} |

### Características del backoffice
- **Dashboard**: {sí/no}
- **Gestión de entidades**: {lista de lo que se administra}
- **Framework admin**: {React Admin, custom, etc.}

## Android: Kotlin + Jetpack Compose (si activo)

### Versiones
- Kotlin: {versión}
- Compose BOM: {versión}
- minSdk: {versión}
- targetSdk: {versión}

### Decisiones de arquitectura
- Arquitectura: {MVVM / MVI}
- DI: {Hilt / Koin}
- Networking: {Retrofit / Ktor Client}
- DB local: {Room / SQLDelight / N/A}
- Imágenes: {Coil / Glide}

### Dependencias principales
| Librería | Uso |
|----------|-----|
| {librería} | {para qué se usa} |

## iOS: SwiftUI (si activo)

### Versiones
- Swift: {versión}
- iOS mínimo: {versión}
- Xcode: {versión}

### Decisiones de arquitectura
- Networking: {URLSession / Alamofire}
- DI: {Manual / Swinject / Factory}
- DB local: {SwiftData / Core Data / Realm / N/A}
- Imágenes: {AsyncImage / Kingfisher / Nuke}

### Dependencias principales (SPM)
| Librería | Uso |
|----------|-----|
| {librería} | {para qué se usa} |

## Base de datos: {BD}

### Versión
{versión}

### Esquema inicial
Ver `docs/DATA_MODEL.md`

## Infraestructura

### Docker
- Docker Compose para desarrollo local
- Dockerfiles en `infrastructure/docker/`

### CI/CD
- Pipeline en `infrastructure/ci/`
- Triggers: push a main, PRs

### Hosting
- {detalles de hosting}
- {URLs de entornos: dev, staging, prod}

## Variables de entorno

Ver `.env.example` para la lista completa de variables necesarias.

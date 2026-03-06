# API Contract

> Definición de todos los endpoints de la API. Fuente de verdad para clientes y backend.
> Actualizar SIEMPRE que se añada o modifique un endpoint.

## Base URL

```
Desarrollo: http://localhost:{PORT}/api/v1
Producción: {URL}/api/v1
```

## Autenticación

Endpoints protegidos requieren header:
```
Authorization: Bearer {access_token}
```

## Formato de respuestas

### Éxito
```json
{
  "data": { ... },
  "meta": { "page": 1, "limit": 20, "total": 100 }
}
```

### Error
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Descripción legible",
    "details": [ ... ]
  }
}
```

## Códigos HTTP

| Código | Uso |
|--------|-----|
| 200 | OK — recurso obtenido o actualizado |
| 201 | Created — recurso creado |
| 204 | No Content — eliminación exitosa |
| 400 | Bad Request — input inválido |
| 401 | Unauthorized — sin autenticación |
| 403 | Forbidden — sin permisos |
| 404 | Not Found — recurso no existe |
| 409 | Conflict — conflicto (ej: email duplicado) |
| 422 | Unprocessable Entity — validación fallida |
| 429 | Too Many Requests — rate limit |
| 500 | Internal Server Error |

---

## Endpoints

> Los endpoints se generan al implementar features. Usa esta estructura para documentar cada uno.

### Health

#### `GET /health`
- **Auth**: No
- **Descripción**: Estado del servicio
- **Response 200**:
```json
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00Z"
}
```

---

### Auth

> Generado cuando la feature de autenticación se implementa.

#### `POST /api/v1/auth/register`
- **Auth**: No
- **Body**:
```json
{
  "email": "string (required, valid email)",
  "password": "string (required, min 8 chars)",
  "name": "string (required)"
}
```
- **Response 201**: `{ "data": { "user": {...}, "tokens": { "access": "...", "refresh": "..." } } }`
- **Errores**: 400 (input inválido), 409 (email ya existe)

#### `POST /api/v1/auth/login`
- **Auth**: No
- **Body**: `{ "email": "string", "password": "string" }`
- **Response 200**: `{ "data": { "user": {...}, "tokens": { "access": "...", "refresh": "..." } } }`
- **Errores**: 400 (input inválido), 401 (credenciales incorrectas)

#### `POST /api/v1/auth/refresh`
- **Auth**: No
- **Body**: `{ "refreshToken": "string" }`
- **Response 200**: `{ "data": { "tokens": { "access": "...", "refresh": "..." } } }`
- **Errores**: 401 (token inválido o expirado)

#### `POST /api/v1/auth/logout`
- **Auth**: Sí
- **Response 204**

---

> Añadir más secciones aquí conforme se implementen features.
> Formato: ### {Nombre del recurso}, luego un #### por endpoint.

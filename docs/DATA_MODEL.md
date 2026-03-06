# Modelo de Datos

> Entidades del dominio y sus relaciones. Fuente de verdad para el esquema de BD.
> Actualizar SIEMPRE que se modifique el modelo.

## Diagrama ER

```mermaid
erDiagram
    USER {
        uuid id PK
        string email UK
        string name
        string password_hash
        string role
        datetime created_at
        datetime updated_at
    }

    %% Añadir más entidades aquí conforme se desarrolla el proyecto
```

> El wizard y las features irán expandiendo este diagrama.

## Entidades

### User

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK, auto-generated | Identificador único |
| email | String | Unique, Not null | Email del usuario |
| name | String | Not null | Nombre del usuario |
| password_hash | String | Not null | Hash de la contraseña |
| role | String | Not null, default: "user" | Rol del usuario |
| created_at | DateTime | Not null, auto | Fecha de creación |
| updated_at | DateTime | Not null, auto | Última actualización |

---

> Añadir más entidades aquí siguiendo el mismo formato.
> Para cada entidad nueva:
> 1. Añadir al diagrama ER (incluyendo relaciones)
> 2. Añadir tabla con campos, tipos y restricciones
> 3. Documentar relaciones con otras entidades

## Relaciones

| Entidad A | Relación | Entidad B | Descripción |
|-----------|----------|-----------|-------------|
| | | | |

> Completar conforme se añadan entidades.

## Migraciones

Las migraciones se gestionan con {herramienta de migración del stack elegido}.
Ubicación: `platforms/backend/{ruta de migraciones}`

Reglas:
- Cada cambio de esquema es una migración nueva (nunca editar migraciones existentes)
- Las migraciones deben ser reversibles cuando sea posible
- Nombrar con timestamp + descripción: `20240101120000_create_users_table`

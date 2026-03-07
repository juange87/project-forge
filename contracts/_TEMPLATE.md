# Contrato: {NOMBRE DE LA TAREA}

> Un contrato define el "definition of done" para una tarea.
> El agente NO puede dar por terminada la tarea hasta cumplir TODOS los criterios.

## Objetivo
{Descripción clara y concisa de qué se construye}

## Spec relacionada
{Ruta a la spec en docs/specs/ — o "N/A" si es una tarea simple}

## Diseño relacionado
{Ruta a docs/designs/{feature}.md — o "N/A" si no tiene componente visual}

## Plataformas afectadas
- [ ] Backend
- [ ] Web
- [ ] Web Admin / Backoffice
- [ ] Android
- [ ] iOS

---

## Contexto necesario

### Leer antes de empezar
{Lista de archivos que el agente DEBE leer para esta tarea}
- `docs/PROJECT_BRIEF.md`
- `docs/TECH_STACK.md`
- {otros archivos relevantes}

### NO leer (evitar context bloat)
{Archivos que el agente NO necesita para esta tarea}
- {archivos de plataformas no afectadas}
- {specs de features no relacionadas}

---

## Criterios de aceptación

### Backend
- [ ] {Test o verificación específica}
- [ ] {Test o verificación específica}

### Web
- [ ] {Test o verificación específica}
- [ ] {Test o verificación específica}

### Web Admin
- [ ] {Test o verificación específica}
- [ ] {Verificación de permisos admin}

### Android
- [ ] {Test o verificación específica}
- [ ] {Screenshot verificación: qué se debe ver en pantalla}

### iOS
- [ ] {Test o verificación específica}
- [ ] {Screenshot verificación: qué se debe ver en pantalla}

> Elimina las secciones de plataformas que no apliquen.

---

## Criterios de diseño (si hay componente visual)
- [ ] UI coincide con el diseño aprobado en `docs/designs/`
- [ ] Componentes del design system usados correctamente
- [ ] Estados visuales implementados (loading, empty, error, success)
- [ ] Accesibilidad: contraste, tamaños de tap, labels

> Elimina esta sección si la tarea no tiene componente visual.

---

## Checklist de integración
- [ ] Todos los tests nuevos pasan
- [ ] Tests existentes no se han roto
- [ ] `docs/API_CONTRACT.md` actualizado (si cambió la API)
- [ ] `docs/DATA_MODEL.md` actualizado (si cambió el modelo)
- [ ] `docs/DESIGN_SYSTEM.md` actualizado (si hay componentes nuevos)
- [ ] Sin errores de lint en plataformas afectadas
- [ ] Compilación exitosa en plataformas afectadas
- [ ] Self-review completado (`.claude/rules/code-review.md`)

---

## Fuera de alcance (NO hacer)
{Lista explícita de cosas que NO son parte de esta tarea}
- {cosa 1}
- {cosa 2}

> Si durante la implementación descubres algo fuera de alcance que necesita arreglarse,
> créalo como un contrato nuevo en `contracts/active/` pero NO lo implementes ahora.

---

## Notas
{Contexto adicional, decisiones tomadas, consideraciones}

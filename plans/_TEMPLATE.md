# Plan: {NOMBRE DE LA FEATURE/TAREA}

> Plan de implementación. Se crea después de la spec y antes de los contratos.
> Define el orden de implementación y las dependencias entre tareas.

## Objetivo
{Qué se va a construir — resumen de 1-2 frases}

## Spec
{Ruta a docs/specs/{feature}.md}

## Análisis de impacto

### Archivos a crear
- {ruta/archivo — descripción}

### Archivos a modificar
- {ruta/archivo — qué cambia}

### Dependencias
- {¿Qué debe existir antes de empezar?}
- {¿De qué features/módulos depende?}

## Orden de implementación

### Fase 1: {nombre}
{Descripción de qué se hace en esta fase}
- Contrato: `contracts/active/{nombre}.md`
- Plataforma(s): {backend, web, android, ios}
- Estimación: {S/M/L}

### Fase 2: {nombre}
{Descripción}
- Contrato: `contracts/active/{nombre}.md`
- Depende de: Fase 1
- Plataforma(s): {plataformas}
- Estimación: {S/M/L}

> Añadir tantas fases como sean necesarias.
> Cada fase genera uno o más contratos.

## Riesgos
- {Riesgo identificado — cómo se mitiga}

## Decisiones tomadas
- {Decisión — justificación}
- {Ver ADR-XXX si se documentó formalmente}

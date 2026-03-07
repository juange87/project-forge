# Diseños

Esta carpeta contiene la documentación de diseño de cada feature/pantalla.

## Estructura

Un archivo por feature o pantalla:
```
docs/designs/
├── _README.md          (este archivo)
├── auth-login.md       (diseño de la pantalla de login)
├── user-profile.md     (diseño del perfil de usuario)
└── ...
```

## Qué incluir en cada archivo

- Referencia al diseño original (link a Figma, screenshot, o wireframe ASCII)
- Lista de componentes usados
- Estados de la UI (loading, empty, error, success)
- Datos que consume (¿de qué endpoint?)
- Notas de adaptación multi-plataforma (si aplica)
- Interacciones y animaciones

## Cómo se genera

- **Con diseño externo**: El agente analiza el diseño y documenta el handoff aquí
- **Sin diseño**: El agente propone un wireframe, el usuario aprueba, y se documenta aquí

## Para el agente

Antes de implementar una pantalla, busca si existe un diseño en esta carpeta.
Si existe, impleméntalo fielmente. Si no, sigue `.claude/skills/design.md` Modo B.

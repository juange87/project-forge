# Design System

> Tokens y convenciones visuales del proyecto. Fuente de verdad para la UI.
> Generado/ampliado progresivamente. El agente consulta esto antes de crear UI.

## Enfoque de diseño
{Rellenado por wizard: con diseños externos (Figma), propuesta del agente, o mixto}

## Colores

### Paleta principal
| Token | Valor | Uso |
|-------|-------|-----|
| primary | {color} | Acciones principales, CTA |
| on-primary | {color} | Texto sobre primary |
| secondary | {color} | Acciones secundarias |
| background | {color} | Fondo general |
| surface | {color} | Cards, modales, elementos elevados |
| error | {color} | Estados de error |
| on-error | {color} | Texto sobre error |

### Paleta semántica
| Token | Valor | Uso |
|-------|-------|-----|
| success | {color} | Confirmaciones, estados positivos |
| warning | {color} | Alertas, estados de precaución |
| info | {color} | Información neutral |

## Tipografía

| Token | Familia | Peso | Tamaño | Uso |
|-------|---------|------|--------|-----|
| heading-1 | {font} | Bold | {size} | Títulos principales |
| heading-2 | {font} | Semibold | {size} | Subtítulos |
| body | {font} | Regular | {size} | Texto general |
| body-small | {font} | Regular | {size} | Texto secundario |
| caption | {font} | Regular | {size} | Labels, metadata |
| button | {font} | Medium | {size} | Texto de botones |

## Espaciado

| Token | Valor | Uso |
|-------|-------|-----|
| xs | {4dp} | Espaciado mínimo entre elementos relacionados |
| sm | {8dp} | Espaciado interno de componentes |
| md | {16dp} | Espaciado estándar entre componentes |
| lg | {24dp} | Espaciado entre secciones |
| xl | {32dp} | Margen de pantalla, separación mayor |

## Bordes y radios

| Token | Valor | Uso |
|-------|-------|-----|
| radius-sm | {4dp} | Inputs, chips |
| radius-md | {8dp} | Cards, botones |
| radius-lg | {16dp} | Modales, bottom sheets |
| radius-full | {999dp} | Avatares, pills |

## Elevación / Sombras

| Token | Plataforma | Uso |
|-------|-----------|-----|
| elevation-1 | {especificar} | Cards en reposo |
| elevation-2 | {especificar} | Cards hover / pressed |
| elevation-3 | {especificar} | Modales, bottom sheets |

## Componentes reutilizables

> Documentar aquí los componentes compartidos del proyecto conforme se creen.

| Componente | Descripción | Plataformas | Ubicación en código |
|-----------|-------------|-------------|---------------------|
| | | | |

## Iconografía
- **Android**: Material Icons / Material Symbols
- **iOS**: SF Symbols
- **Web**: {librería de iconos elegida}

## Accesibilidad

- Contraste mínimo: 4.5:1 para texto normal, 3:1 para texto grande (WCAG AA)
- Tamaño mínimo de área táctil: 48dp (Android) / 44pt (iOS)
- Todos los elementos interactivos deben tener labels accesibles
- Soporte de Dynamic Type / Font scaling

## Recursos de diseño
- Figma: {link al proyecto de Figma, si existe}
- Referencias visuales: {links a apps/webs de referencia}

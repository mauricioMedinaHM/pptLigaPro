# Liga Pro · Presentación

Presentación web del frontend de **Liga Pro**, un sistema de gestión de
torneos multi-deporte construido con Next.js 15 + React 19 + Tailwind v4.

Pensada para mostrar, por arriba, el flujo de los tres tipos de usuario
(Organizador, Capitán, Jugador) y los endpoints del backend que cada vista
del front consume.

## Cómo ver la presentación

Abre `index.html` directamente en el navegador, o levanta un server estático:

```bash
python3 -m http.server 8080
# luego abre http://localhost:8080
```

### Navegación

- `↑` / `↓` o `PageUp` / `PageDown` para cambiar de slide
- `Espacio` para avanzar
- También funciona con scroll del mouse

## Estructura

```
.
├── index.html       # 16 slides de la presentación
├── styles.css       # Paleta y tipografía de Liga Pro (design tokens)
└── images/          # Capturas del front (16 vistas)
```

## Paleta

Tomada del design system `Pro-Athletic Performance` del frontend:

| Token | Valor |
|---|---|
| `primary` | `#a04100` |
| `primary-container` | `#ff6b00` |
| `surface` | `#fff8f6` |
| `inverse-surface` | `#3d2d26` |
| `on-surface` | `#261812` |

Fuente: **Montserrat** (400 / 500 / 700 / 800).

## Slides

| # | Slide | Contenido |
|---|---|---|
| 01 | Portada | Tagline + stack |
| 02 | ¿Qué resuelve? | Propuesta de valor en 3 cards |
| 03 | Roles | Organizador · Capitán · Jugador |
| 04 | Flujo | Diagrama ASCII de navegación |
| 05 | Stack y capas | Frontend ↔ Backend |
| 06 | `/` | Página principal |
| 07 | `/registro` | Onboarding |
| 08 | `/soporte` | FAQs |
| 09 | `/admin/dashboard` | Dashboard organizador |
| 10 | `/admin/torneos` | Torneos |
| 11 | `/admin/partidos` | Partidos |
| 12 | `/admin/equipos` | Equipos |
| 13 | `/admin/sanciones` | Sanciones |
| 14 | `/admin/configuracion` | Configuración |
| 15 | `/capitan/dashboard` | Dashboard capitán |
| 16 | Capitán + Jugador | Vistas restantes (resumen) |

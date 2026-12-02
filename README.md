# Nesting para corte láser

Herramienta web que acomoda piezas en una plancha para corte láser, gastando el menor material posible. Corre entera en el navegador, sin servidor.

**En vivo:** https://japortafolio.com/demos/nesting-laser/

![Captura](captura.png)

## Qué hace

- Plancha configurable, por defecto 400×800 mm, con separación entre piezas y margen al borde.
- Importa **SVG** (unidades automáticas, mm, px o pt) y **DXF** (LWPOLYLINE, POLYLINE, LINE, ARC, CIRCLE). Reconoce los agujeros de cada pieza.
- Nesting automático con rotaciones cada 90°, 45° o 15°. Si no cabe todo, abre más planchas.
- Edición a mano: arrastrar, rotar (R), quitar (Supr), mover con las flechas. Marca en rojo las piezas que se cruzan o se salen de la plancha.
- Exporta **SVG en mm** y **DXF R12** (entidades LINE, capas CORTE y PLANCHA).

## Uso

Abre `index.html` en el navegador. No necesita instalación.

## Limitaciones

- No anida piezas chicas dentro de los agujeros de las grandes.
- Las curvas se exportan como polilíneas finas.

Autor: Vicente Cáceres Farías · [japortafolio.com](https://japortafolio.com)

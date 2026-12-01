# Explicador 3D · Control total del tráfico

Demo de preventa en 3D para explicar **redes y ciberseguridad** a un gerente de
infraestructura: un equipo de seguridad protagonista, enlaces con tráfico y cinco
etapas que cuentan cómo el tráfico elige la mejor ruta sin perder el control ni la
visibilidad.

- **Audiencia:** gerente de infraestructura / preventa.
- **Mensaje:** protección en ciberseguridad con control total; el tráfico elige la
  mejor ruta sin perder el control ni la visibilidad.
- **Montaje ilustrativo:** sin logos de fabricante, sin cifras de producto y sin
  narración. El nombre del escenario es **Referencia 1**.

![Etapa 1 · El tráfico entra](capturas/etapa-01.png)

## Ejecutar en local

Requisitos: **Node.js 18 o superior** (no hay dependencias que instalar).

```bash
node serve.mjs
# abre http://127.0.0.1:5173/
```

Opciones:

```bash
node serve.mjs --port 8080 --abrir   # otro puerto y abre el navegador
```

> El proyecto usa `fetch("./theme.json")`, así que necesita servirse por HTTP:
> abrir `index.html` con doble clic (`file://`) no carga el tema en todos los
> navegadores.

Parámetros de URL:

| Parámetro | Efecto |
|---|---|
| `?etapa=3` | abre directamente en la etapa 3 |
| `?grabar=1` | oculta pistas y pie; deja el recorrido en pausa para grabar |
| `?despiece=60` | fija la vista explosionada al 60 % |
| `?xray=1` | carga con la carcasa translúcida |

## Las cinco etapas

1. **El tráfico entra** — dos caminos, un solo punto de control; el flujo se
   identifica antes de decidir.
2. **Dentro del equipo** — despiece: puertos, reenvío, control y fuente.
3. **La mejor ruta** — la sesión se mueve al camino con mejor calidad sin cortarse.
4. **El control viaja** — la inspección y la política acompañan la sesión.
5. **Todo queda visible** — cada decisión deja registro y el analizador conserva
   la evidencia.

## Estructura

```
.
├─ index.html          interfaz de la escena
├─ styles.css          estilos de la interfaz
├─ theme.json          tema activo (lo que dibuja la escena)
├─ theme/              tema fuente editable del escenario
├─ src/                motor: escena, kit de equipos, flujos, etiquetas, interfaz
├─ vendor/             three.js vendorizado (funciona sin internet)
├─ capturas/           capturas de las cinco etapas y la tira de cuadros
└─ serve.mjs           servidor estático mínimo, sin dependencias
```

## Verificación hecha

- 36/36 comprobaciones automáticas en navegador real a 1440, 768 y 390 px.
- Sin errores de consola ni desbordamiento horizontal; canvas no vacío.
- 59,4 fps medidos, 122 draw calls y 17.528 triángulos.

Las capturas de `capturas/` son el resultado de esa ejecución.

## Límites

- Estudio ilustrativo: los equipos, zonas y flujos son un montaje para explicar,
  no la topología real de un cliente.
- No incluye logos de fabricante, cifras de producto ni audio.
- La narración se graba aparte.

## Créditos

Motor de escena construido con [Three.js](https://threejs.org/) (licencia MIT,
incluida en `vendor/LICENSE.three.txt`).

# geoterreno-cdc-light — redirección a PWA Geonotas Light

Este repo **no tiene la aplicación**. Solo redirige la dirección vieja a la nueva:

| | |
|---|---|
| Vieja (aquí) | `https://cvenegas-sernageomin.github.io/geoterreno-cdc-light/` |
| **Nueva** | **https://cvenegas-sernageomin.github.io/geonotas-light/** |

El repo se renombró a [`geonotas-light`](https://github.com/cvenegas-sernageomin/geonotas-light)
el 2026-09-07. GitHub redirige el repo y el `git remote`, pero **no redirige
GitHub Pages**: la dirección vieja quedaba en 404, y con ella los enlaces ya
repartidos.

Mismo contenido y mismos motivos que
[`geoterreno-cdc`](https://github.com/cvenegas-sernageomin/geoterreno-cdc) —
ver ese README para el detalle de por qué hace falta el `sw.js` de
autodestrucción y por qué **no se borran cachés por nombre**. Acá la app viva
usa `geonotas-light-NN`, y el modelo de voz offline vive aparte en
`transformers-cache` (~78 MB): tampoco se toca.

# Piel de Cloro

Juego de terror y deducción en un búnker. Sos el guardia del puesto Ruta-01: revisás a cada persona que llega y decidís si entra. Los infectados parecen humanos, y si dejás pasar a uno, alguien muere a la noche.

**[Jugar en el navegador](https://yosoymitxel.github.io/piel-de-cloro/)** · [itch.io](https://yosoymitxel.itch.io/piel-de-cloro)

![Interrogatorio en el puesto de control](https://raw.githubusercontent.com/yosoymitxel/yosoymitxel/main/capturas/piel-de-cloro.webp)

- **De día** tomás la temperatura, mirás las pupilas, medís el pulso y pasás la linterna UV. Cada prueba gasta energía del generador.
- **De noche** repartís suministros, cerrás entradas y podés purgar a alguien si creés que te equivocaste.
- **La paranoia** sube con cada error. Si llega a 100 %, perdiste.
- **El mapa** suma salas para explorar, investigar y recuperar cordura.

## Correrlo en tu máquina

No se compila:

```bash
git clone https://github.com/yosoymitxel/piel-de-cloro
cd piel-de-cloro
python3 run_game.py
```

Pruebas: `npm install`, `npm test` y `npm run test:e2e`.

Está hecho con JavaScript en módulos, jQuery y Tailwind. Los retratos se generan por código: se prueban en [avatar-lab.html](avatar-lab.html) y su fuente está en `js/avatar/` y `art/npcs.px.js`.

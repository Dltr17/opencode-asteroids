# Asteroids

Clon del clásico arcade **Asteroids** implementado en canvas HTML5 puro, sin dependencias ni bundler.

## Descripción

Nave espacial en un campo de asteroides con envolvimiento de bordes (el espacio es toroidal). Destruye asteroides para sumar puntos: los grandes se parten en medianos, los medianos en pequeños. Incluye power-ups especiales y tipos de asteroides únicos como la estrella fugaz.

## Tecnologías

- **HTML5 Canvas** — renderizado 2D
- **JavaScript (ES6+)** — lógica del juego en un solo archivo `game.js`
- Sin frameworks, sin bundler, sin dependencias

## Cómo correr

Abre `index.html` directamente en el navegador (doble clic), o usa un servidor local:

```bash
npx serve .
```

Luego visita `http://localhost:3000`.

## Controles

| Tecla     | Acción     |
| --------- | ---------- |
| `←` `→`   | Rotar nave |
| `↑`       | Propulsar  |
| `Espacio` | Disparar   |
| `1`–`5`   | Cambiar de skin / nave |

## Puntuación

| Asteroide | Puntos |
| --------- | ------ |
| Grande    | 20     |
| Mediano   | 50     |
| Pequeño   | 100    |

## Skins / naves

La nave se puede cambiar con las teclas `1`–`5`. Las opciones disponibles son:

| Tecla | Skin | Tamaño | Puntos |
| ----- | ---- | ------ | ------ |
| `1` | Clásica | 1× | 1× |
| `2` | Neón | 1× | 1× |
| `3` | Acero | 1× | 1× |
| `4` | Aurora | 1× | 1× |
| `5` | Morada | 2× | 2× |

La selección se guarda en `localStorage`. Las skins `1`–`4` solo cambian la apariencia; la nave **Morada** (tecla `5`) es morada, dos veces más grande que la original y duplica los puntos obtenidos al destruir asteroides.

## Planetas

Nombres de los planetas del sistema solar: Mercurio, Venus, Tierra, Marte, Júpiter, Saturno, Urano, Neptuno.

## Características

- 3 vidas con invencibilidad temporal al reaparecer (parpadeo)
- Asteroides se parten en fragmentos más pequeños al ser destruidos
- Partículas de explosión al destruir asteroides
- Power-up "Velocidad": al ser recogido, la nave se mueve al doble de velocidad durante 5 segundos (recoger otro reinicia el tiempo; al morir o pasar de nivel se cancela)
- Power-up "Escudo": al ser recogido, la nave queda protegida durante 5 segundos; mientras esté activo, las balas que lleguen a la nave se destruyen y una colisión con un asteroide no la mata (el asteroide se destruye con su efecto normal). Se recupera añadiendo 2 s por cada asteroide destruido (máximo 5 s)
- Power-up "Disparo triple": al ser recogido, la nave dispara 3 veces en línea recta durante 5 segundos (recoger otro reinicia el tiempo; al morir o pasar de nivel se cancela)
- Sistema de skins: cambiar de nave con las teclas `1`–`5`; la selección se persiste en `localStorage`. La nave "Morada" (`5`) mide el doble y otorga el doble de puntos
- Nombres de los planetas del sistema solar (Mercurio, Venus, Tierra, Marte, Júpiter, Saturno, Urano, Neptuno)

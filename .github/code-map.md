<!-- Generado automáticamente por .github/scripts/triage-issue.mjs; no editar a mano. -->
<!-- source: game.js -->
<!-- sha256: d354afde7105528a6084ae9cad39e2bafc322b0693ded56cc29ca18bcb94f6ce -->

Esquema de game.js (símbolos y líneas; el código fuente completo no se adjunta):
L3 canvas
L4 ctx
L5 W
L6 H
L9 keys
L10 justPressed
L20 function pressed(code)
L27 wrap
L28 dist
L29 rand
L30 randInt
L33 SKINS
L40 currentSkin
L41 SKIN_STORAGE_KEY
L44 PLANETS
L46 function getActiveSkin()
L50 function getShipScale()
L54 function getScoreMultiplier()
L58 function setSkin(i)
L64 function loadSkin()
L74 class Bullet: constructor(x, y, angle)@75, update(dt)@86, draw()@93
L102 RADII
L103 SPEEDS
L104 POINTS
L106 SHOOTING_STAR_CHANCE
L107 SHOOTING_STAR_POINTS
L108 SHOOTING_STAR_TTL
L109 SHOOTING_STAR_RADIUS
L110 SHOOTING_STAR_EXPLOSIONS
L112 class Asteroid: constructor(x, y, size = 3)@113, update(dt)@138, split()@144, draw()@152
L170 class ShootingStar extends Asteroid: constructor(x, y, angle)@171, update(dt)@183, split()@189, draw()@193
L227 class Ship: constructor()@228, radius()@230, reset()@234, update(dt)@249, tryShoot()@277, draw()@299
L345 class PowerUp: constructor(x, y, kind = 'velocidad')@346, update(dt)@355, draw()@363
L384 class Particle: constructor(x, y)@385, update(dt)@397, draw()@404
L416 ship
L417 score
L418 state
L419 deadTimer
L421 function spawnAsteroids(count)
L433 function spawnPowerUp(kind = 'velocidad')
L437 function hasActiveShootingStar(arr)
L441 function spawnShootingStar(x, y)
L454 function updatePowerUps(dt)
L471 function initGame()
L484 function nextLevel()
L494 function explode(x, y, count = 8)
L498 function killShip()
L512 function destroyAsteroid(a)
L540 function update(dt)
L635 function drawLifeIcon(x, y)
L653 function drawHUD()
L698 function drawOverlay(title, sub)
L708 function draw()
L725 lastTime
L727 function loop(ts)

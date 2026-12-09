<p align="center">
  <img src="docs/readme/banner.jpg" alt="Buckshot Roulette Web: versión fan jugable en el navegador" width="100%">
</p>

# Buckshot Roulette Web

**Suerte. Engaño. Supervivencia.** Una versión web fan de Buckshot Roulette: dispara, usa objetos y sobrevive a cuatro enemigos con habilidades propias. Sin instalación, sin backend y sin build.

**Demo:** [cesaroliva.github.io/Buckshot-Roulette](https://cesaroliva.github.io/Buckshot-Roulette/) · **Repositorio:** [github.com/CesarOliva/Buckshot-Roulette](https://github.com/CesarOliva/Buckshot-Roulette)

![Demo](https://img.shields.io/badge/demo-GitHub%20Pages-3b82f6)
![HTML5](https://img.shields.io/badge/HTML5-estructura-E34F26)
![CSS3](https://img.shields.io/badge/CSS3-estilos-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E)
![Sin build](https://img.shields.io/badge/build-ninguno-6b7280)
![Responsive](https://img.shields.io/badge/layout-responsive-0EA5E9)
![Fan project](https://img.shields.io/badge/fan%20project-no%20oficial-b91c1c)

> **Proyecto fan no oficial.** Esta es una reimplementación independiente inspirada en Buckshot Roulette, creada con fines educativos y de portafolio. No está afiliada a Mike Klubnika ni a Critical Reflex. Los nombres, sprites, sonidos y referencias del juego original pertenecen a sus respectivos titulares.

El juego enfrenta al usuario contra un enemigo elegido al azar. Cada lado empieza con **3 vidas** y un cartucho de **6 balas** que mezcla balas reales y falsas. En cada turno puedes dispararte a ti mismo para conservar el turno si la bala es falsa, o disparar al enemigo para intentar quitarle una vida. Los objetos añaden información, curación o daño extra; el primero que se queda sin vidas pierde.

## Capturas

<p align="center">
  <a href="docs/readme/01-inicio.jpg"><img src="docs/readme/01-inicio.jpg" alt="Pantalla inicial de Buckshot Roulette Web con el botón JUGAR" width="100%"></a><br>
  <em>Pantalla inicial: título, versión web y botón JUGAR. El audio se activa con la primera interacción.</em>
</p>

<p align="center">
  <a href="docs/readme/02-partida.jpg"><img src="docs/readme/02-partida.jpg" alt="Partida contra El Dealer con items, escopeta y barra de balas" width="100%"></a><br>
  <em>Partida contra El Dealer: escopeta, objetos de ambos lados, vidas y cartucho de seis balas.</em>
</p>

<p align="center">
  <a href="docs/readme/03-victoria.jpg"><img src="docs/readme/03-victoria.jpg" alt="Estado de victoria contra El Psicopata con el botón JUGAR DE NUEVO" width="42%"></a>
  &nbsp;&nbsp;
  <a href="docs/readme/04-movil.jpg"><img src="docs/readme/04-movil.jpg" alt="Vista móvil de Buckshot Roulette Web contra El Tramposo" width="24%"></a><br>
  <em>Victoria contra EL PSICOPATA: marcador final y reinicio · Vista móvil contra EL TRAMPOSO.</em>
</p>

Las capturas son de demostración: la partida es aleatoria y el estado se preparó para mostrar cada pantalla. Se tomaron en escritorio (1440 × 900), tableta (900 × 1200) y móvil (390 × 958).

## Qué incluye

- **Partida completa en el navegador:** inicio, disparos, objetos, recarga, victoria y reinicio.
- **Cuatro enemigos:** `EL DEALER`, `EL TRAMPOSO`, `EL RESURECTOR` y `EL PSICOPATA`, elegidos al azar.
- **Tres vidas por lado:** se muestran como rayos junto al nombre de cada jugador.
- **Cartucho de seis balas:** entre 1 y 4 balas reales; el resto son falsas. Se mezclan al recargar.
- **Turnos con riesgo:** disparar al rival con una bala falsa pasa el turno; dispararte con una bala falsa te permite volver a tirar.
- **Cuatro objetos:** `CIGARETTE`, `BEER`, `LENS` y `KNIFE`, con efectos distintos y consumo al usarlos.
- **IA con objetos:** el enemigo también recibe objetos y puede usarlos durante su turno.
- **Habilidades de enemigo:** bala misteriosa, resurrección y robo de objetos.
- **Audio:** música de fondo, disparos, recarga, objetos y efectos de victoria o derrota.
- **Diseño responsive:** una columna para móvil y una composición de mesa para escritorio.
- **Cero instalación:** HTML, CSS y JavaScript servidos como archivos estáticos.

## Cómo jugar

1. Abre la [demo](https://cesaroliva.github.io/Buckshot-Roulette/) y pulsa **JUGAR**.
2. Espera la recarga: durante unos segundos se muestra cuántas balas reales y falsas hay en el cartucho.
3. Haz clic sobre el enemigo para dispararle, o sobre **USUARIO** para dispararte.
4. Antes de disparar, usa un objeto haciendo clic sobre su icono.
5. Si el cartucho queda vacío, se recarga automáticamente.
6. Cuando un jugador llega a 0 vidas, aparece el ganador y el botón **JUGAR DE NUEVO**.

### Reglas de turno

| Acción | Resultado |
| --- | --- |
| Disparar al rival con bala real | El rival pierde 1 vida y cambia el turno. |
| Disparar al rival con bala falsa | No hay daño y cambia el turno. |
| Dispararte con bala real | Pierdes 1 vida y cambia el turno. |
| Dispararte con bala falsa | No hay daño y conservas el turno. |
| Disparar con `KNIFE` activo y bala real | El objetivo pierde 2 vidas. |
| Quedarse sin balas | Recarga automática con una nueva mezcla. |

El jugador siempre empieza. Un disparo real cambia de turno aunque sea contra uno mismo; la única forma de repetir es acertar una bala falsa contra uno mismo.

## Enemigos

| Enemigo | Comportamiento |
| --- | --- |
| `EL DEALER` | Enemigo base. Alterna entre dispararte y dispararse según sus vidas y las tuyas. |
| `EL TRAMPOSO` | Prefiere dispararte. Una vez por partida puede añadir una bala misteriosa al cartucho, real o falsa. |
| `EL RESURECTOR` | Juega de forma conservadora. La primera vez que llega a 0 vidas revive con 1. |
| `EL PSICOPATA` | Impredecible: suele dispararse a sí mismo y puede robarte un objeto antes de disparar. |

El enemigo se elige al azar al empezar y no se puede seleccionar manualmente. Sus decisiones usan probabilidades distintas según el tipo, sus vidas y las del jugador.

## Objetos

| Objeto | Efecto |
| --- | --- |
| `CIGARETTE` | Recupera 1 vida, hasta un máximo de 3. |
| `BEER` | Expulsa la siguiente bala del cartucho e indica si era real o falsa. |
| `LENS` | Revela si la siguiente bala es real o falsa. |
| `KNIFE` | Duplica el daño del siguiente disparo real; se consume con el siguiente disparo. |

Cada lado empieza con **2 a 4 objetos aleatorios sin repetir**. Los objetos se usan con un clic y se consumen al utilizarse, incluso si el efecto no puede aplicarse (por ejemplo, un cigarrillo con la vida al máximo). El enemigo usa un objeto al inicio de su turno con probabilidad del 50 % si tiene alguno.

## Cómo funciona

```text
JUGAR
  │
  ▼
startGame()
  ├── 3 vidas por lado
  ├── enemigo aleatorio
  ├── 2–4 objetos por lado
  └── generateChamber()
        ├── 1–4 balas reales
        ├── resto falsas
        └── mezcla Fisher-Yates
  │
  ▼
Turno del usuario
  ├── disparar al rival o a sí mismo
  ├── pop() saca la siguiente bala
  ├── daño, cambio de turno o turno extra
  └── recarga automática si el cartucho queda vacío
  │
  ▼
0 vidas → estado final + JUGAR DE NUEVO
```

1. `form.js` oculta la pantalla inicial, muestra el juego y llama a `startGame()`.
2. `game.js` mantiene el estado en variables globales: `activeTurn`, `player1Health`, `player2Health`, `chamber`, `player1Items`, `player2Items` y `enemyCharacter`.
3. `generateChamber()` crea un arreglo de seis posiciones con balas `live` y `blank`, lo muestra durante dos segundos y lo mezcla.
4. `shoot()` saca la última bala con `pop()`, reproduce el sonido, anima la escopeta, aplica daño y decide si cambia el turno o si el jugador vuelve a tirar.
5. `nextTurn()` alterna entre usuario y enemigo. El enemigo puede usar un objeto y después ejecuta `opponentTurn()`.
6. `showHealth()` detecta el final de la partida, cambia la música y ofrece el reinicio.

No hay backend ni persistencia: el estado vive en memoria y una recarga de la página reinicia todo. La lógica usa `setTimeout` para secuenciar animaciones, sonidos y cambios de turno.

## Stack

| Capa | Tecnología |
| --- | --- |
| Interfaz | HTML5 · CSS3 |
| Lógica | JavaScript ES6 con estado global y DOM |
| Audio | HTML5 Audio (`<audio>` y `new Audio()`) |
| Tipografía | Doto · IM Fell English SC (Google Fonts) |
| Assets | GIF, PNG, JPG, OGG y WAV |
| Build | Ninguno; archivos estáticos |
| Deploy | GitHub Pages desde la raíz de `main` |

La lógica del juego es propia y no usa un motor externo. No hay `package.json`, servidor Node, base de datos ni variables de entorno.

## Requisitos

- Un navegador moderno con JavaScript habilitado.
- **No se necesita Node.js para jugar.**
- Para servir el proyecto localmente se puede usar Python 3 o `npx serve`.
- Las tipografías se cargan desde Google Fonts; el resto de los assets es local.
- El audio requiere una primera interacción con la página por las políticas de reproducción automática del navegador.

## Desarrollo local

Sirve la carpeta con cualquier servidor estático. Por ejemplo:

```powershell
python -m http.server 8000
```

Abre `http://localhost:8000/` en el navegador. También puedes usar:

```powershell
npx serve .
```

También es posible abrir `index.html` directamente, pero se recomienda usar HTTP para que los assets y el audio se comporten igual que en la demo. No hay `npm install` ni paso de compilación.

## Despliegue

El sitio se publica con GitHub Pages desde la rama `main` y la raíz del repositorio. Al ser archivos estáticos, no requiere CI, build ni configuración adicional.

Demo publicada: [cesaroliva.github.io/Buckshot-Roulette](https://cesaroliva.github.io/Buckshot-Roulette/)

## Estructura

```text
buckshot roulette/
├── index.html              estructura de la pantalla inicial y del juego
├── style.css               estilos, composición y responsive
├── game.js                 reglas, turnos, enemigos, objetos y audio
├── form.js                 arranque desde el botón JUGAR
├── images/
│   ├── Dealer.gif           enemigo EL DEALER
│   ├── Tramposo.gif         enemigo EL TRAMPOSO
│   ├── Resurector.gif       enemigo EL RESURECTOR
│   ├── Psicopata.gif        enemigo EL PSICOPATA
│   ├── CIGARETTE.png        icono de objeto
│   ├── BEER.png             icono de objeto
│   ├── LENS.png             icono de objeto
│   ├── KNIFE.png            icono de objeto
│   ├── shotgun.png          escopeta
│   ├── blood.png            efecto de daño
│   ├── background.png       fondo
│   └── favicon.jpg
├── sounds/
│   ├── FormNoise.ogg        música de la pantalla inicial
│   ├── backgroundNoise.ogg  música de la partida
│   ├── liveBullet.wav       disparo real
│   ├── blanckBullet.wav     disparo falso
│   └── ...                  recarga, objetos, victoria y derrota
├── docs/readme/             banner y capturas del README
└── README.md
```

## Estado y limitaciones

| Área | Estado |
| --- | --- |
| Partida, turnos, recarga y reinicio | Implementado |
| Cuatro enemigos y sus habilidades | Implementado |
| Cuatro objetos y uso con clic | Implementado |
| Audio y efectos | Implementado; requiere interacción |
| Responsive | Implementado; punto de quiebre principal en 900 px |
| Persistencia | No hay; recargar la página reinicia la partida |
| Backend, cuentas o ranking | No incluidos |
| Pruebas automatizadas | No hay suite todavía |
| Build | No hay; el sitio se sirve como archivos estáticos |
| HUD en escritorio | El estado puede quedar detrás del sprite del enemigo; en móvil se muestra correctamente |
| Accesibilidad | Controles por ratón y táctil; sin atajos de teclado ni ARIA dedicada |
| Licencia | No hay archivo de licencia en el repositorio |

- El estado se guarda en variables globales; no hay módulos, guardado local ni historial de partidas.
- El enemigo y las balas son aleatorios: dos partidas pueden empezar con condiciones distintas.
- Los objetos se consumen aunque su efecto no sea aplicable.
- Los assets y referencias del juego original no se reclaman como propiedad de este proyecto.

## Créditos

- Inspirado en **Buckshot Roulette**, creado por **Mike Klubnika** y publicado por **Critical Reflex**.
- Este proyecto es una reimplementación fan independiente, sin afiliación oficial.
- Tipografías **Doto** e **IM Fell English SC** de Google Fonts.
- Sprites, sonidos y referencias visuales pertenecen a sus autores originales; se incluyen como parte de un proyecto fan sin pretensión de sustituir al juego original.
- Código de esta versión web: **Cesar Oliva**.

## Autor

- Portafolio: [bycesaroliva.com](https://bycesaroliva.com)
- GitHub: [@cesaroliva](https://github.com/cesaroliva)
- LinkedIn: [olivavc](https://www.linkedin.com/in/olivavc)

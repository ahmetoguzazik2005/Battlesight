<p align="center">
  <img src="media/banner.jpg" alt="Battlesight: Tank Builder" width="100%">
</p>

<p align="center">
  <b>A tank combat and tank design game set between 1939 and 1970.</b><br>
  Drive one tank, command the rest of your team, or design your own vehicle plate by plate.
</p>

<p align="center">
  <img alt="Unity 6" src="https://img.shields.io/badge/Unity-6-000000?logo=unity&logoColor=white">
  <img alt="C#" src="https://img.shields.io/badge/C%23-225%20scripts-512BD4?logo=csharp&logoColor=white">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS-555">
  <img alt="Status" src="https://img.shields.io/badge/status-in%20development-F5A623">
  <img alt="Studio" src="https://img.shields.io/badge/studio-AOA-1f2937">
</p>

https://github.com/user-attachments/assets/429aff1f-e44e-4df4-b1c0-499562b4efe9

<sub>Trailer made from in-game screenshots. Download in <a href="media/battlesight-trailer-1080p.mp4">1080p</a>.</sub>

---

## The game

![The garage](media/garage.jpg)

**Battlesight** is a single-player tank game in which where you hit matters more than what you
drive. Each tank is modelled on the real vehicle: its armour thickness and slope, its gun, size,
weight, speed and gun arcs. Battles are fought on 600 m maps, up to 15 tanks a side, and last
15 minutes. You win by taking the enemy base or destroying every enemy tank.

### 35 historical tanks

Tanks from the USSR, Germany, the United States, Britain, France and Austria, from the Second
World War to about 1970. Every model is built to the real vehicle's dimensions and shapes in
Blender, with national markings, tactical numbers and unit signs.

![Six of the tanks in the garage](media/tanks.jpg)

### Armour that behaves like armour

- Hull and turret colliders follow the real plates, so the effective thickness comes from the
  angle of the hit.
- Ricochets, overmatch, AP, APCR, APDS, HE and HEAT shells, and spaced armour: tracks, skirts,
  mantlets and stowage.
- Damaged engine, gun and turret ring, ammo-rack explosions, burning wrecks.
- Shells fly with gravity. The sight shows where a shot will land and the chance of hitting.
- Enemies stay hidden until someone on your team sees them. Firing gives your position away for
  a few seconds, bushes hide you, and you can hear tanks before you see them.

![A shell striking a T-34-85](media/armour-hit.jpg)

![Combat](media/combat.jpg)

### Battlefields

Procedural countryside, city, canyon and forest maps, plus hand-made maps (harbor docks, desert
oasis, frozen pass, hilltop town, valley crossing and others) with rivers, bridges and fords.
Every battle can be summer or winter, at any time of day, in clear weather, rain or snow.

![Four of the battlefields](media/maps.jpg)

### Tank Builder

Design your own tank and take it into battle:

- hull size and proportions, plate angles, turret size and position
- your own gun: calibre, barrel length and ammunition
- eleven armour plates, each rolled, cast, face-hardened or spaced
- engine, suspension, transmission, stabiliser, autoloader
- a tech year from 1939 to 1970 that decides which parts are available
- paint, camouflage, skirts, and flags of 249 countries or one you draw yourself, placed as
  markings on the hull and turret

Weight comes from the steel you put on, so armour costs speed. A live armour view shows the
effective thickness of every plate, and prices come from how the tank performs in a fight.

![Tank Builder](media/tank-builder.jpg)

![A custom tank in a winter battle](media/custom-tank.jpg)

### Command your team

Your team-mates are computer players that find hull-down firing positions, back into cover while
reloading, aim at weak spots, flank and focus fire. Open the orders map at any time to place
squads, set them to attack, defend or overwatch, and send them to an exact spot. Orders stay
until you change them.

![Orders map](media/orders-map.jpg)

### Modes

| Mode | |
|---|---|
| **Battle** | You and your AI team-mates, up to 15 against 15 |
| **Training** | An eight-step guided mission: driving, aiming, armour, cover |
| **Challenge** | 30 levels: build a team on a budget, or play a set scenario |
| **Simulation** | Two AI teams fight while you watch, with adjustable game speed |
| **Multiplayer** | Steam and LAN, in development |

Options cover attack and defence battles, realism mode (no hit points), pre-battle deployment
and planning, and three AI difficulty levels. The game is in English and Turkish, with key
rebinding, gamepad support and adjustable HUD scale.

---

## Technical notes

- [Armour and ballistics](docs/armour-and-ballistics.md): from the gun to a damage number
- [The AI](docs/ai.md): where the computer players stand, what they shoot and when
- [Simulation](docs/simulation.md): designs, driving, hills and collisions

## Built with

Unity 6 and C#: about 125,000 lines across 225 scripts. Tank models in Blender, networking with
FishNet. Maps, terrain, effects and the interface are generated in code.

The source code is private while the game is being prepared for release. If you would like to
see it, [get in touch](https://github.com/ahmetoguzazik2005).

## Credits

- Music: Scott Buckley (CC-BY 4.0), Emma_MA, Cethiel, Cleyton Kauffman and Eldritch Grim
  (CC0, via OpenGameArt). The trailer uses "Generic Trailer Music" by Emma_MA (CC0).
- Sound effects: recordings from the Sonniss GDC Game Audio Bundles (Bluezone, Airborne Sound
  and others).
- Engine loop: "Engine-loop heavy vehicle/tank" by Nayckron, based on work by qubodup
  ([OpenGameArt](https://opengameart.org/content/engine-loop-heavy-vehicletank)), CC-BY 3.0.
- Flags: [flag-icons](https://github.com/lipis/flag-icons) (MIT).

---

<p align="center"><sub>© 2026 AOA · Ahmet Oğuz Azık</sub></p>

# Ultra Asteroids — TODO

Working list, knocked out iteratively. `../asteroids.html` is the source of truth; `index.html`
here is the GitHub Pages mirror — copied and pushed after every change.

## Done this pass

- [x] **Nuclear bomb** — slain space monsters always drop a nuke (yellow trefoil; carry up to 3).
      **Q** detonates it where you stand: everything inside ~175 px vaporizes (rocks leave no
      chunks or drops; drones, larvae, eggs, saucers, bases and the monster die too), and
      everything inside ~430 px is hurled outward, spun and cracked — armored rocks shatter.
      Your ship and your squadron are immune: it's your bomb. White flash + double shockwave rings.
- [x] **Quit to main menu** — **P** pauses; **ESC** while paused quits the run to the title
      screen, banking score + best wave first. Pause overlay and control hints updated.
- [x] **Gravity retune (v2)** — ordinary gravity dialed back again (cap 55 px/s², roughly a
      fifth of thrust — escaping is always comfortable; rocks clump gently). Black holes
      supercharged (pull 9e6, cap 2000): inescapable inside ~180 px, everything spirals in.
- [x] **Mobile controls (touch)** — phones/tablets (coarse pointer, first touch as fallback)
      get on-screen controls: left-field virtual thumbstick (steer + thrust), FIRE / BEAM hold
      buttons, NUKE tap button with charge badge, pause button, and tap targets on the menu /
      pause / game-over screens. Keyboard and touch compose; viewport locked against
      scroll/zoom/pinch. (Polish left: HUD scaling on very narrow screens, mouse-click support
      for the on-screen buttons.)

## Next up

- [ ] **PeerJS multiplayer (co-op)** — in progress
  - [ ] PeerJS via CDN, loaded lazily; solo play must keep working with no network
  - [ ] Menu: HOST (shows short room code) / JOIN (type the code)
  - [ ] Host-authoritative world: rocks, enemies and black holes simulated on the host only
  - [ ] Guest streams ship state + shots; host streams world snapshot + the other ships
  - [ ] Per-player ship + wingman slot, shared score; disconnect handling (drop back to solo)

## Ideas backlog

- [ ] Gamepad support (Gamepad API)
- [ ] Boss variants (armored monster, rolling base)
- [ ] Daily seeded run with shareable seed
# Magic Arena

A two-player elemental arena game. Create a room and share its four-digit code
or invite link with another player.

## Run locally

This game uses a WebSocket server, so opening `index.html` through a static
file server or GitHub Pages will not start a multiplayer game.

1. Install Node.js.
2. From this directory, run `npm install`.
3. Run `npm start`.
4. Open `http://localhost:3000` in two browser tabs or on two devices that can
   reach the server.
5. Create a room in one tab and join it from the other with the room code or
   invite link.

Move with WASD or the arrow keys, aim with the mouse, and click to cast. Choose
Wind, Earth, Fire, or Water with the selector or keys 1–4.

## Element balance

| Element | Damage | Cooldown |
| --- | ---: | ---: |
| Wind | 8 | 250 ms |
| Water | 26 | 450 ms |
| Fire | 30 | 650 ms |
| Earth | 34 | 850 ms |

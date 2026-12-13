# Lorentz GP

A racing game where light is slow. The speed of light is turned down to about 60 m/s, so special relativity happens at car speeds: the track contracts ahead of you, and your own clock runs slower than the track's.

**Play it: https://approj.github.io/lorentz-gp/**

Works in a current desktop or phone browser. Drive with WASD or the arrow keys, or the on-screen buttons on a phone.

## Racing friends

1. Press **Host a game**. You get a 4-character code.
2. Press **Copy link** and send it, or tell friends the code. They press **Join**.
3. Press **Start race**. Keep your tab open and in front: your browser runs the game.

Everyone races on the host's settings: track, speed of light, relativity on or off, and Measured or Seen. These show on screen before the start. Each person gets a random car color, and no two are the same.

Up to 8 people can race. By default the winner is whoever aged least, which is not always whoever crosses the line first.

## How the online part works

There is no game server and nothing to sign up for. The whole game is one file, `index.html`.

- PeerJS's free public server introduces the players' browsers to each other, using the game code.
- The browsers then connect directly (WebRTC). This means the host and each friend can see each other's IP address.
- If a network blocks direct connections, that player goes through [itty.ws](https://ittysockets.com), a free public relay. It can see driver names and car positions.

Both services are free and run by other people, so online races depend on them being up. Solo racing needs neither.

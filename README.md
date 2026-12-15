# Lorentz GP

A racing game where light is slow. The speed of light is turned down to about 60 m/s, so special relativity happens at car speeds: the track contracts ahead of you, and your own clock runs slower than the track's.

**Play it: https://approj.github.io/lorentz-gp/**

Works in a current desktop or phone browser. Drive with WASD or the arrow keys, or the on-screen buttons on a phone.

## Minkowski Skyway

A 6.5 km road up in the sky, one lap. Ramps throw you over gaps, there is a 45 m drop, and the road crosses over itself. Drive off the edge and you start again from your last checkpoint.

Gravity is real up to a speed of light of 60 m/s. Above that it is turned up with your top speed, so the jumps keep the same shape however fast you go.

## Racing friends

1. Press **Host a game**. You get a 4-character code.
2. Press **Copy link** and send it, or tell friends the code. They press **Join**.
3. Press **Start race**. Keep your tab open and in front: your browser runs the game.

Everyone races on the host's settings: track, speed of light, relativity on or off, and Measured or Seen. These show on screen before the start. Each person gets a random car color, and no two are the same.

Two more choices for the host:

- **Change the speed of light during the race**: every 20 s it changes for everyone at once, to somewhere between 25 and 120 m/s. A warning comes 3 s before each change. Best times are not saved for these races.
- **Watch from above instead of racing**: the host gets a camera over the track instead of a car. Each driver is a small ball, flattened along its motion by its speed, with their name and their own clock τ. The tag also shows how fast that clock runs against the track clock: ×0.66 means 0.66 s for each track second. Use ← → to follow a driver, ↑ ↓ to zoom and 0 to see the whole track. On a phone, use the buttons at the top.

Up to 8 people can race (7 if the host watches), and 4 more can wait for a seat. By default the winner is whoever aged least, which is not always whoever crosses the line first.

## How the online part works

There is no game server and nothing to sign up for. The whole game is one file, `index.html`.

- PeerJS's free public server introduces the players' browsers to each other, using the game code.
- The browsers then connect directly (WebRTC). This means the host and each friend can see each other's IP address.
- If a network blocks direct connections, that player goes through [itty.ws](https://ittysockets.com), a free public relay. It can see driver names and car positions.

Both services are free and run by other people, so online races depend on them being up. Solo racing needs neither.

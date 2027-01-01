# GTA(li): GT for ALI
> learning game technics

**Bruder, mach klar**

![GTA 6 ALI](gtaali.jpeg)

[Deutsch](README.md) | [English](#english) | [Türkçe](README.tr.md)

> Boss Mehmet: “You owe me money, man!” Blue 5 series on the way.

Start: open `docs/index.html` in your browser (version 2). The block version is in `docs/version-1-block.html`. Version 2 does not need the internet for three.js because three.js is inside the file. Version 1 loads three.js from the internet.

| Key | Action |
|---|---|
| ↑ ↓ ← → / WASD | Drive |
| E | Get out, get in, steal |
| H | Horn |
| M | Sound on or off |
| Touch | Buttons |

## English

This is a showcase project for learning.

3D browser mini game: deliver döner in an old 3 series, with €38.21 in your pocket.

- Stop to pick up and to deliver.
- Get out, walk around, steal other cars (gets the police called).
- Stealing Mehmet’s blue 5 series costs €100.
- Loitering under Oma’s or Opa’s window gets the police called (€20 fine).
- Bumping people seals off the spot; the second time, the cops chase you.
- Go into debt and Mehmet’s brothers show up in a blue 5 series. Caught = game over.
- Mum calls: get bread. Now.
- Nazar gives respect, çay gives turbo. Respect 0 = game over.
- At the edge of town the street ends at the forest. You cannot drive beyond it.
- A police roadblock now stays longer. The police drive around it instead of through it.

In-game language: German-Turkish or English-Turkish.

### Versions

Version 1 was written completely by me with Claude AI. You can see it in the graphics. The city is made of blocks and the people are made of boxes. The rules were already finished.

Version 2 was optimized afterwards with an AI in Arena. The rules from version 1 stayed the same. Textures, shadows, light and shapes were changed. All cars are now built by one function. A forest of firs and round trees with a hedge in front of it stands around the city. The edge of the city is visible now.

### How the game is built

The whole game is in one HTML file. There is no installation and no build step. The city is a grid of four by four quarters. A list of the houses is used for collision. One central function moves the car and the walking figure and checks the delivery, the police, the brothers of Mehmet and the call from Mum. The sound is made in code. There are no sound files.

## License

The code is under the MIT License. See the file LICENSE for the full text.

Version 1 was written by me with Claude AI. Version 2 was optimized with an AI in Arena.

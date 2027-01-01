# GTA(li): GT for ALI
> learning game technics

**Bruder, mach klar**

![GTA 6 ALI](gtaali.jpeg)

[Deutsch](README.md) | [English](#english) | [Türkçe](README.tr.md)

> Boss Mehmet: “You owe me money, man!” Blue 5 series on the way.

Start: open `docs/index.html` in your browser (version 2). The block version is in `docs/version-1-block.html`. Version 2 does not need the internet for three.js because three.js is inside the file. Your car loads the model from `docs/models/player-sedan.glb`. The model loads through a server. On GitHub Pages this works without anything extra. Locally you can start a small server inside `docs`, for example with `python3 -m http.server 8000`, and then open `http://localhost:8000`. If the file is missing or cannot be loaded, the car built in code stays visible. Version 1 loads three.js from the internet.

| Key | Action |
|---|---|
| ↑ ↓ ← → / WASD | Drive |
| E | Get out, get in, steal, talk |
| Space | Strong brake |
| L | Lights on or off |
| V | Change camera |
| R | Car to next road |
| P | Pause |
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
- Roads lead out of town to the north, east, west and south through the forest. Forest stands again at the end of each road.
- A police roadblock now stays longer. The police drive around it instead of through it.
- On foot you can talk with the E key to pedestrians, the döner man and the baker.
- Space brakes hard. L toggles the light. V switches between the normal camera, the sport camera and the wide camera. R puts the car on the next road. P pauses the game.
- At Murat's workshop you drive over the driveway into the garage onto the marked service bay. A panel opens there: repair for €20, tune the engine for €60, repaint for €15. Harder crashes damage the car and lower the top speed. Tuning raises the top speed. Below 40 percent the hood smokes. Every car has its own condition. At 0 percent the engine will not start anymore.
- Fourteen cars drive as oncoming traffic through the city. They brake behind each other and in front of you, and you no longer drive through them. Parked cars and traffic cars look like your car, but they are not tuned. The police and Mehmet's brothers no longer appear as dots on the minimap, so you have to watch the road yourself.
- Some deliveries go to the village south of the city. The street there runs through the forest. Those rides pay triple. Very long rides in the city pay double.
- The shift no longer ends just from waiting. It ends when time runs out, respect hits zero, Mehmet's brothers catch you or you reach 500 euros.

In-game language: German-Turkish or English-Turkish.

### Versions

Version 1 was written completely by me with Claude AI. You can see it in the graphics. The city is made of blocks and the people are made of boxes. The rules were already finished.

Version 2 was optimized afterwards with an AI in Arena. The rules from version 1 stayed the same. Textures, shadows, light and shapes were changed. The police car and the blue 5 series are built by one function. Your car loads a model from a GLB file. After loading, parked cars and the oncoming traffic cars get the same body shell in their own color, but without tuning. It is tinted dark and gets the Turkish plate. If the model does not load, the built in car with deep dish wheels, a front lip and a small rear spoiler stays visible. The brothers of Mehmet drive a pimped blue 5 series. A forest of firs and round trees with a hedge in front of it stands around the city. The edge of the city is visible now. The street to the south runs straight through the forest into a small village with eight houses. A rectangular square lies at the end, with a fountain at its side. Roads also lead north, east and west through the forest to a second village module. The east village stands farther out than the others. This module was built once and then rotated and cloned. It has an entry road, a 90 degree curve, a village street, houses and a small square with a fountain. Deliveries continue there and pay triple. The city grows into a small open world.

### Screenshots

![Player car with GLB model](screenshots/player-car.png)
![Workshop panel](screenshots/workshop-panel.png)
![Village in the south](screenshots/village.png)
![Forest road](screenshots/forest-road.png)
![Forest road to the east village](screenshots/forest-east.png)
![Curve to the village in the east](screenshots/curve-village.png)
![Oncoming traffic](screenshots/traffic.png)

### How the game is built

The whole game is in one HTML file. There is no installation and no build step. The city is a grid of four by four quarters. A list of the houses is used for collision. One central function moves the car and the walking figure and checks the delivery, the police, the brothers of Mehmet and the call from Mum. The sound is made in code. There are no sound files.

## License

The code is under the MIT License. See the file LICENSE for the full text. The player car is a CC0 model from Mint. three.js is embedded and under the MIT License.

Version 1 was written by me with Claude AI. Version 2 was optimized with an AI in Arena.

# White Sauce Rush

You run a halal food truck on W 45th St in Hell's Kitchen. Take the order, build the tray, pour the white sauce by hand, and have the rent ready every fifth day.

**[Play it in your browser](https://whitesaucerush.com)**. It is free and there is nothing to install. A computer with a keyboard and mouse works best.

![Making a mix over rice: rice, salad, chicken, lamb, white sauce, hot sauce, served](images/order.gif)

The code is private for now. This page is about how the game works and how it is built.

## A day on the truck

On day one the truck is already stocked. You step in and get 45 seconds to prep before the line forms. From day two there is a catalog in the morning: buy bigger pans, hire a cashier, put chicken on the neon sign, or save for rent. From day four the free deliveries stop, and you buy your own food at Getco, the wholesale store.

After that it is all hands. Meat burns if you forget it. People who wait too long turn red, and three walkouts close you for the day. On Hard, they end the run. The white sauce is the one job no machine will ever do for you: hold to pour, and let go when the bar is in the green. Four perfect pours fill up a White Out, which is ten seconds of double tips where nobody gets mad.

Win the block on day 15. The run keeps getting harder until day 100.

![The title screen, with the truck and its line at dusk](images/title.jpg)

| Stocking up at Getco | Hiring |
|---|---|
| ![Shelves of chicken, lamb, rice, salad and sauce with prices](images/getco.jpg) | ![Twelve workers for hire, each with two skills and a price](images/catalog.jpg) |

## Controls

On the street, walk with W, A, S and D. Inside, A and D or the arrow keys move you along the counter. Drag the mouse to look around. Tap the food to use it, or use the number on its label. Hold 5 to pour white sauce. Space serves the tray, F starts a White Out, and E opens the door of the truck.

## What is under it

- Three.js and TypeScript, about 13,400 lines for the game itself. The screens are plain HTML and CSS, with no UI framework.
- There are no 3D model files. The truck, the food, the people and the street are all shaped in code.
- The street comes from OpenStreetMap: 153 buildings and 19 roads around W 45th St and 10th Ave.
- Up to four people can cook in one truck on the same Wi-Fi. That part runs on a computer at home and is not in the online version yet.
- 715 automatic checks before a version goes out, plus bots that play up to 100 days to see if the money still works.

[ARCHITECTURE.md](ARCHITECTURE.md) goes through the parts, the decisions, and three bugs that taught me something.

## What is next

- Friends playing together over the internet.
- More room inside the bigger trucks. Right now they only grow on the outside.
- Better controls on phones.

## Who made it

Islam Elsayed. My other work is on [my GitHub page](https://github.com/islamelsayed0).

## Credits

Map data © OpenStreetMap contributors, under the Open Database License. Built with [three.js](https://threejs.org). Fonts are Lilita One and Nunito. The customer voices were made with ElevenLabs.

© 2026 Islam Elsayed. All rights reserved. The pictures and text here are for reading, not for reuse.

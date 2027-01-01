# How White Sauce Rush is built

The game is one web page. There is no account, and playing alone needs no server. A run is saved in the player's own browser. Playing with friends uses a small relay on the host's computer.

```mermaid
flowchart TD
  I[Keyboard, mouse, touch] --> R[Rules<br/>orders, cooking, money, days]
  N[Tuning numbers<br/>two files] --> R
  R <--> S[Save<br/>in the browser]
  R --> W[World<br/>kitchen, street, people]
  R --> H[Screens<br/>HTML and CSS]
  R --> A[Sound<br/>voices and effects]
  W --> P[Picture<br/>shadows, bloom, color]
  R <--> C[Friends on the same Wi-Fi]
```

## The parts

**Rules.** What a customer wants, what is on the grill, what the tray looks like, what the day cost. Food goes one way: the rules tell the world "three glizzies left" and the world shows three. The line is the exception. The rules walk each customer up to the window themselves.

**Tuning.** Prices, timers, patience and difficulty sit in one file. What each upgrade and worker does sits in a second one. Balancing the game means changing numbers there and sending the bots out again.

**World.** Two scenes drawn into one picture. The street is one, baked from map data ahead of time, with its own sun, its own traffic and light that changes through the day. The kitchen you stand in is the other, with its own lamps. The serving window is where they meet.

**People.** Each customer is a single skinned mesh with body, clothes and face baked together, so a person costs one draw call plus two for the patience bar. Looks are dealt out like cards, so the same look never comes up twice in a row.

**Voices.** Orders are put together from short clips, the way a train station builds its announcements. One voice can say every order from a small set of lines. The clips are packed into one file per voice and are roughly 1.4 MB each. They only download when somebody will hear them, and a lost connection just means the game tries again.

**Friends.** The host's game is the only one that decides anything. Everyone else sends what they tried to do, and gets back what happened. Four people can grab the last of the chicken at once and only one gets it. Notes go up as small web requests and come back over one open stream (server sent events). Each bundle has a number, so a retry on bad Wi-Fi never counts twice.

## Decisions

| Choice | Why | What it costs |
|---|---|---|
| Shapes made in code, no model files | Small download, and one color change repaints the whole truck | Every new thing takes longer to make |
| HTML for menus and orders | Sharp text, works with a keyboard, easy to fit on a phone | Labels have to be lined up with the 3D view on every frame |
| Host decides everything | One truth, no arguments about who served whom | If the host leaves, the room closes |
| Saves stay in the browser | No accounts, no server bill | A run does not follow you to another device |
| 3D instead of 2D | The first version was 2D and did not feel like standing in a truck | It was a full rebuild |

## Trust

The host sends friends finished screens, so their game does not have to know about every menu. That is simple, and it means a page from another computer lands in yours. So it is treated like mail from a stranger. Anything that could run, load or link is removed, and only a short list of plain tags gets through. The relay accepts twelve kinds of messages and ignores the rest.

Saves are treated the same way. Text cut in half, negative money, gear that never existed: the game cleans it up and opens. Each save also carries a number, so an old tab left open cannot write over the newer one.

## Three bugs

### The freeze that only happened once

The first time a customer walked up or a grill started to smoke, the game stopped for a moment. The second time it was fine. Graphics cards prepare each material the first time it appears, and that was happening in the middle of a rush.

Now the loading screen shows the card everything once, in small batches at thumbnail size, and measures how long each batch takes so a slow computer gets smaller ones. There is a time limit, so nobody waits forever.

### Stuck at half speed

The game aims for 120 frames a second and drops to 60 when a computer falls behind. One day it felt heavy on a fast machine. A 25 second recording showed no hitches at all. It was drawing every fourth refresh on a 240 Hz screen, as steady as a clock.

Another program had been hogging the computer for a minute. The game dropped to 60, correctly, and then never tried again until the next day. Now it climbs back after 240 good frames, and waits twice as long each time that turns out to be too early, so it does not bounce up and down.

### Bigger words, missing button

There is a setting that makes the words bigger. On the smallest screens it also pushed the button that starts the day off the edge. All the layout checks passed because they all ran with the setting off. Running the same checks with the setting on found it in a minute.

## Testing

- 742 yes or no checks in 28 groups. Each group runs in a fresh page with its own save.
- 11 screen sizes, from a small phone to a tablet. On each one, every button is checked for being on screen and not under another button.
- Four bots with different speed and different odds of a mistake. In the last round the two middle ones were still open when their runs stopped at day 60, the fastest made it through day 100, and the slow one lost its truck on day 25.
- Four real copies of the game in one room, grabbing at the same time, dropping out and coming back.

Friends play it too, because no bot can say if it is fun.

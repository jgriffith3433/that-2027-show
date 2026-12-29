[![That 2027 Show: the whole cast in a wood-paneled basement](assets/art/readme.jpg)](https://jgriffith3433.github.io/that-2027-show/)

# That 2027 Show

**An animated sitcom in development.**

Seven people, one basement, and a year that is right there. Nothing much happens down here. That is sort of the point.

### ▶ [Watch it here](https://jgriffith3433.github.io/that-2027-show/)

## Episodes

| | Title | Length | Status |
|---|---|---|---|
| **S1 E1** | [Oh My God, 2027 Is Near](https://jgriffith3433.github.io/that-2027-show/#watch/s01e01) (Pilot) | 13 min | **Out now** |
| **S1 E2** | [The Secret](https://jgriffith3433.github.io/that-2027-show/#watch/s01e02) | 11 min | **Out now** |
| **S1 E3** | [Almost Near-O's](https://jgriffith3433.github.io/that-2027-show/#watch/s01e03) | 9 min | **Out now** |
| **S1 E4** | [That's a Lot of Secrets](https://jgriffith3433.github.io/that-2027-show/#watch/s01e04) | 12 min | **Out now** |
| **S1 E5** | [Those Are the Terms](https://jgriffith3433.github.io/that-2027-show/#watch/s01e05) | 12 min | **Out now** |
| **S1 E6** | [The Fine Print](https://jgriffith3433.github.io/that-2027-show/#watch/s01e06) | 10 min | **Out now** |
| **S1 E7** | [Normal People](https://jgriffith3433.github.io/that-2027-show/#watch/s01e07) (Season Finale) | 10 min | **Out now** |

**The pilot:** Doug looks at the calendar and the calendar looks back. So he digs up the coffee can where everyone wrote down one promise for the year, and it turns out his wife's says something else now.

**The Secret:** Leonard would like somebody to deal with the draft upstairs. So for the first time in the history of the show, the family leaves the basement, and comes right back down with something they've all agreed not to mention.

**Almost Near-O's:** Marcus loses his cereal to a television nobody plugged in. By the time he gets back downstairs, the floor is lava, the robot is singing, and Walt and Leonard have a secret of their own.

**That's a Lot of Secrets:** Leonard tries to explain New Year's, and it does not go well. Then Denise finds a photo inside him that nobody remembers taking. The family opens an investigation, and it turns out everybody has been telling the robot things at night. He would like to stop holding them.

**Those Are the Terms:** Marcus explains the terms: whatever Leonard does is Denise's fault. She takes it badly, Leonard launches a support sequence, and somebody ends up in the refrigerator. Also, there is a second basement. Nobody asked.

**The Fine Print:** Josie asks why everybody has to be in the basement, and then asks the wrong question. Leonard presses a button, Pierce Hawkes gets explained at length, somebody very lovely is waiting on the third floor down, and Walt goes out for the evening without leaving the room.

**Normal People:** Season finale. Three people in the basement still haven't had their minds blown, and the other four can't let that go. There is a chase up nine stairs, an indoor bonfire, some ketchup and an arm. Then Doug, Lorraine and Marcus get one mind between them, and it wants to go outside.

## Who's in the basement

| | |
|---|---|
| **Doug Pulaski** | Has a binder for the year and a smaller one for snacks |
| **Denise Pulaski** | Can fix anything, and built the robot |
| **Josie Pulaski** | Grew two and a half inches. Tells the story years later |
| **Lorraine Pulaski** | Doug's mother. Was nicer for most of March |
| **Marcus Bell** | Always eating. Might live here |
| **Walt Kowalski** | Waiting for Carol. Still in the suit |
| **Leonard** | Is a robot. Is having a wonderful time |

## Adding an episode

The site reads everything from [`episodes.json`](episodes.json).

1. Put the episode on YouTube. In the studio, press **YouTube**, then **Upload**.
2. Add a block to `episodes.json` with the title, synopsis, runtime in seconds, picture, and `"youtube"` set to the video's id (the part after `youtu.be/`).
3. Commit and push. The page updates in a few minutes.

`tools/add-episode.mjs` still turns a video into streaming files for hosting it here instead, but GitHub limits a published site to 1 GB.

To try the page on your own computer, run `npx serve` in this folder.

## Credits

See [CREDITS.md](CREDITS.md).

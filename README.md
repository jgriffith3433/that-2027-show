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

**The pilot:** Doug looks at the calendar and the calendar looks back. So he digs up the coffee can where everyone wrote down one promise for the year, and it turns out his wife's says something else now.

**The Secret:** Leonard would like somebody to deal with the draft upstairs. So for the first time in the history of the show, the family leaves the basement, and comes right back down with something they've all agreed not to mention.

**Almost Near-O's:** Marcus loses his cereal to a television nobody plugged in. By the time he gets back downstairs, the floor is lava, the robot is singing, and Walt and Leonard have a secret of their own.

**That's a Lot of Secrets:** Leonard tries to explain New Year's, and it does not go well. Then Denise finds a photo inside him that nobody remembers taking. The family opens an investigation, and it turns out everybody has been telling the robot things at night. He would like to stop holding them.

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

The site reads everything from [`episodes.json`](episodes.json). With [Node](https://nodejs.org) and [ffmpeg](https://ffmpeg.org) installed:

1. Turn the finished video into streaming files:
   ```
   node tools/add-episode.mjs "path/to/episode.mp4" s01e02
   ```
2. Add the block it prints to `episodes.json`, and fill in the title, synopsis and picture.
3. Commit and push. The page updates in a few minutes.

GitHub limits a published site to 1 GB, and an episode this long takes roughly a third of that. When it fills up, put new episodes in a second repo with its own GitHub page and use the full address in `video` and `thumbs.src`. The player accepts either.

To try the page on your own computer, run `npx serve` in this folder.

## Credits

See [CREDITS.md](CREDITS.md).

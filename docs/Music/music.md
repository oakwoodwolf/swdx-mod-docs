# Custom Music

Sonic World DX V1.2 introduced the Jukebox feature, allowing you to unlock tracks by finding them in stages, or by getting all emblems of an act.

Independent from the Jukebox is music equips. There is `Cyber DJ`, which shuffles between all Cyberspace tracks, and `Custom Music`, which randomly plays user-provided music.

This will tell you how to play your own music in the game. There aren't really music "mods", as they're just `.ogg` files, a common music format.

## Requirements

- **Latest** version of Sonic World DX (V2.0.0)
- 2000 rings
- Navigation and Observation skills.

## Instructions

### 1. Getting your music

Music files are fairly easy to get, and is not the focus of this tutorial. This tutorial will assume you have the files already and want them working in-game.

- Check the file format of your music.
    - If it ends with `.ogg`, you should be good to move on.
    - If it ends with `.mp3` or anything else, it will need to be [converted to OGG](https://www.zamzar.com/converters/audio/).
    - If it has no ending, ensure your operating system has [file extensions visible](https://www.howtogeek.com/205086/beginner-how-to-make-windows-show-file-extensions/).

- Make sure your file's name is clean. The game will use the filename for showing the song name in the pause menu, **NOT** the title metadata.

- Move the music files into the `Custom Music` folder in Sonic World DX's `Mods` directory.

### 2. Unlocking Custom Music

Custom music is locked behind an equip so you can toggle it on and off on the stage select screen.

- The equip costs **2,500 :material-circle-outline:**. If you don't have enough, you can gain rings from stages, unlocking costumes, endless marathon, or winning Chao Races.
    - Assuming you just started the game, the best way to get rings quick is to try unlocking as many costumes as you can, while finding Lightning shields in stages.
    - You should be able to get enough in about 10-15 minutes of gameplay.
- Once you have enough rings, you will have to go into The Island, where the shop is present.
- There are two shops on the island, the nearest being the first thing you see when you spawn.

![The Island](img/island.webp)

- Walk up to the shop, you should see a prompt when near Vanilla. Press that button to open the shop.

![Cream's mom has a name?](img/island1.webp)

- The Custom Music is in the Extras category.

![The extras category](img/island2.webp)

- Purchase the equip. Once purchased, it should appear with faded green text. You can enable it by toggling it the same way you bought it.

=== "Off"
    ![The equip disabled](img/off.webp)
=== "On"
    ![The equip disabled](img/on.webp)

- Don't worry, you don't need to do this every time. You only need to go to the island to buy equips. You can enable and disable them by pressing the "Equip Menu" button in the stage select screen.

![The equip menu](img/toggle.webp)

### Conclusion

That's it! Now all music files in the Custom Music folder are added to the Jukebox menu. You can toggle which ones to hear from there.

![What song is that?](img/what.webp)

## Loop Points

Many game tracks loop. Version 2 introduces custom loop points, to determine where tracks repeat after the file ends. This is determined in square brackets at the end of the name.
An easy way to do this is to open an audio editor, such as Audacity, select the exact point you want the track to start repeating, and note the sample number.

![Sample count](img/sample.webp)

Then add that count in between square brackets, such as `Chemical Plant Act 2 - Sonic Mania[680119].ogg`. Now when the track reaches the end, it will restart from the point you defined.
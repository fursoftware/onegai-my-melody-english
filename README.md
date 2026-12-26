# Onegai My Melody: English translation

A fan-made English translation of **Onegai My Melody: Yume no Kuni no Daibouken**
("Great Adventure in the Land of Dreams"), a Japan-only Nintendo DS game from 2005 starring Sanrio's My Melody and Kuromi.

| Title screen | World Map | Story | More story |
|:---:|:---:|:---:|:---:|
| ![Title screen and Start Menu](images/01-title.png) | ![The Land of Dreams World Map](images/02-world-map.png) | ![Kuromi daring My Melody to climb to the top](images/03-story.png) | ![Kuromi telling My Melody to hurry](images/04-story-kuromi.png) |
| **Climbing** | **Laundry** | **Balloons** | **Flower field** |
| ![My Melody climbing floating islands](images/05-climbing.png) | ![Catching laundry in the cave](images/06-laundry.png) | ![Popping balloons carried by a bear](images/07-balloons.png) | ![The flower minigame in the forest](images/08-flower-forest.png) |
| **Kuromi's castle** | **Minigames** | **Dress Up** | **Extras** |
| ![Chasing Kuromi through the castle](images/09-castle.png) | ![The Minigames menu and high score](images/10-minigames.png) | ![Miki's school uniform in Dress Up](images/11-dress-up.png) | ![The Extras menu](images/12-extras.png) |

## What is translated

- **Story:** every scene, from the opening to the ending, and the credits.
- **Gameplay:** stage goals, how to play, results and all 13 minigames.
- **Side content:** Dress Up, the Music Player and the Sound Player.
- **Graphics:** the title logo, menus, buttons, headings and the World Map label.

Name endings such as -kun and -chan are kept, along with Baku's "zona" and the bear's "kuma".

## How to play

You need your own copy of the Japanese game. **No ROM is included here, so please don't ask for one.**

| Original ROM | |
|---|---|
| Size | 16,777,216 bytes |
| CRC32 | `99EE8DC8` |
| SHA-1 | `013761eefa4057a17cd5d303dd3106fb5ddaef52` |

1. Download the `.bps` file from the [latest release](../../releases/latest).
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your original ROM and the patch, then apply it.
4. Play the new ROM in a DS emulator or on a real DS with a flashcart.

If you have Python 3, you can download this whole repository and use the included script instead:

    python3 apply_bps.py "Onegai My Melody (Japan).nds" patch/onegai-my-melody-english-v1.1.bps "Onegai My Melody (English).nds"

The patched ROM should be 16,777,216 bytes with CRC32 `A7D1E1D3`.

## Testing

An earlier build was played from start to credits on a real DS Lite with an R4 flashcart. That playthrough found a freeze when choosing Continue after the ending, which is fixed in this release. The fix was tested in DeSmuME and tried on real hardware with a DS Pico flashcart. The lettering on buttons, headings and the title subtitle was changed after that, and checked in DeSmuME.

## Known issues

- The voices, the small logo pattern in the menu wallpaper and part of the copyright line are still in Japanese.
- The staff names in the credits were only given in kana, so their spellings are best guesses.
- Savestates only work with the version they were made in. Normal in-game saves are fine.

Found a bug or some leftover Japanese? Please open an [issue](../../issues) and say where you were in the game. A screenshot helps a lot.

## Changes

- **v1.1:** Cleaner title subtitle: the letters are spaced apart so they no longer run together, and the outline is smoother.
- **v1.0:** First public release.

## Credits

- **fursoftware:** project
- **Claude (Anthropic):** translation, programming and testing
- **Comfortaa** and **Varela Round** (SIL Open Font License), used for lettering in the graphics
- **Open Sans** (Apache License 2.0), used for the text font
- **DeSmuME**, used for testing

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Sanrio or TDK Core.
My Melody, Kuromi and the original game belong to their respective owners.

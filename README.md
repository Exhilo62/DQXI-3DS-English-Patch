# Dragon Quest XI (3DS) – English Patch

An unofficial fan translation of **Dragon Quest XI: Echoes of an Elusive Age** for the Nintendo 3DS (Japanese
version, *Sugi Sarishi Toki o Motomete*). It translates the whole game – menus, battles, items, monsters, NPCs
and story – using the official PS4/Switch names where they are known.

> **No game data is included.** This repository and download contain only the *differences* from the original
> files. You need your own legally obtained copy of the Japanese game.

> **AI-assisted project.** The translation and the patching tools in this project were created with the help of
> AI (Anthropic's Claude), working with the project's author, who tested the result in emulators and on real
> hardware. As with any machine-assisted translation, some lines may be awkward or wrong – please report them
> in the [issues](../../issues).

## Showcase

[![Watch the showcase video](https://img.youtube.com/vi/JagQnseBXvo/maxresdefault.jpg)](https://youtu.be/JagQnseBXvo)

**Watch the showcase video:** https://youtu.be/JagQnseBXvo

## Community and support

Questions, bug reports, or just want to follow progress? Join the Discord:
**https://discord.gg/xq4H2Dz3ra**

Please report problems with a screenshot, the patch version, where you were in the game, and whether you play on a real 3DS
or an emulator (2D or 3D mode). Bugs can also be filed as [GitHub issues](../../issues).

## Download

Get **`DQXI_3DS_English_Patch_vX.Y.Z.zip`** from the [Releases](../../releases) page, extract it, and run
**`DQXIEnglishPatcher.exe`**.

### Android (phone / handheld, no PC)
Download **`DQXI_English_Patcher_Android_v0.1.51.apk`** from the [Releases](../../releases) page and open it on the device (allow "install unknown apps" when Android asks; it is not from the Play Store, so Play Protect may warn). Choose your decrypted Japanese `.3ds` or `.cia`, choose the output (`.3ds` for emulators such as Azahar, `.cia` for a 3DS) and press **Patch**; it runs in the background and shows a progress notification. About 6 minutes on a Retroid Pocket Duo Lite, arm64 devices only. The source is in [`android_patcher`](android_patcher). Prefer a terminal? `README_ANDROID.txt` in the Linux zip explains the Termux route.

## How to use

1. Make sure your game file is **decrypted** (one-time step, see below).
2. Open `DQXIEnglishPatcher.exe`.
3. **Top box:** choose your Japanese Dragon Quest XI `.cia` or `.3ds`.
4. **Bottom box:** choose where to save the patched game (the name is filled in for you).
   If you picked a `.3ds` you can output either a `.3ds` or an installable `.cia`.
5. Press **Patch**. When it says *Done*, copy the result to your 3DS / emulator.

| Output | Use |
|---|---|
| `.cia` | Install with FBI on a 3DS with custom firmware (Luma3DS). Same title ID as the Japanese game, saves carry over. |
| `.3ds` | Emulators (Azahar / Citra) and cartridge-dump workflows. |

### Linux / Steam Deck / macOS
Download the separate **Linux** zip (DQXI_3DS_English_Patch_Linux_v*.zip), extract it, then:
```bash
chmod +x patch.sh
./patch.sh                                  # opens the window (needs python3-tk)
./patch.sh game.cia output.cia             # or patch from the terminal
./patch.sh game.3ds                        # .3ds in, "(English).3ds" out
```
The output type follows the input: a decrypted `.3ds` gives a `.3ds`, a `.cia` gives a `.cia` (an installed `.cia` does not show up in
emulator frontends such as EmuDeck / ES-DE). `--cia` only turns a `.3ds` into an installable `.cia`; a `.cia` cannot become a `.3ds`.
The window needs `python3-tk`; without it, the command-line form above still works.
The window also shows the patch notes for each version.

> **Installing a new full `.cia` / `.3ds` on a 3DS? Delete any old update ("luma") folder from the SD card first**
> (`SD:/luma/titles/0004000000199200`). Files left there, especially a `code.ips`, override the new install, so parts
> stay untranslated (for example the battle Plan menu shows odd letters instead of "Party") even though the new
> game file is correct. Clean install = delete that folder, then install the new `.cia`.

### Updating an already patched game
> **Two ways to play on a real 3DS - use ONE, never both.** **A) Safest:** make a NEW full patched `.cia` / `.3ds` and install it (everything is translated). **B) Luma folder:** only on a fresh, *unmodified* Japanese install - delete the old `SD:/luma/titles/0004000000199200` and copy the new `luma` folder over it with **every** update (Luma3DS "Enable game patching" on). 
>
> ⚠️ **CAUTION: a Luma folder is NOT a complete translation.** It cannot change the game program itself, so the battle command menu (Fight / Plan / Swap / Flee, Attack / Spells / Defend / Ability / Items / Equip), the party / bench / bag labels, the status abbreviations (KO / Psn / Cur) and the HOME-menu banner stay Japanese - see [LUMA_FOLDER_LIMITS.txt](LUMA_FOLDER_LIMITS.txt). For the whole game in English use the full `.cia` / `.3ds`.
>
> Luma folders are offered for people who don't want to reinstall the game for every test version. If they become a known problem again, they will be **switched off until the project is nearly complete**. Changes to the game program (code) can only ever be in the full `.cia` / `.3ds`.
> A patched game plus a Luma folder, or several patched versions installed over each other, can crash in battle.

To update, patch your Japanese game again with the newest version and install the new full `.cia` / `.3ds`
(delete any old `SD:/luma/titles/0004000000199200` folder first, see above).

**Emulator (Azahar / Android):** after updating the patch, if a save freezes when you pick it or you get a white screen, clear Azahar's shader cache (long-press the game > clear shader cache, or delete the `shader` folder in the Azahar user folder) and start again. Two players hit this after an update; the patch itself is fine.

**Patch the game yourself:** always make your own patched `.cia` / `.3ds` with the official patcher from your own Japanese game. Do not install a `.cia` that came from a QR code or from another person: players who did this had crashes (for example when opening a shop) that went away once they made their own patch.

### Decrypting your file (once)
With **GodMode9** on your 3DS: select the file →
`CIA image options` / `NCSD image options` → **Decrypt file (SD output)**.
Dumps that already run in an emulator are usually decrypted already. The tool tells you if the file is still
encrypted.

## What is translated
- All UI, menus, battle commands, items, spells, monsters (official PS4/Switch names), NPC and story text
- Map labels, town banners, title logo, HOME-menu banner and title text
- Works in both **3D** and **2D** mode (2D text re-fitted to the narrower window)

**Shortened names:** some enemy names, Memories titles and menu labels are shortened to fit their boxes; see [NAME_INDEX.md](NAME_INDEX.md) for the full wording next to what the patch shows.

## Known issues
- The "combo available" picture is still Japanese (a full scan of the game text found no Japanese left in dialogue).
- Luma folders are back: use them only on a clean Japanese install and replace the whole folder with every version (see above); otherwise make a new full `.cia` / `.3ds`.
- Some very long lines may still be tight in 2D mode – please report them.
- Developed in the Azahar emulator. **Tested on:** a real New Nintendo 3DS (Luma3DS, patched `.cia`) and a
  Retroid Pocket Duo Lite running Citra MMJ (patched `.3ds`).

## Help us test (v0.1.51)
These changes pass our automatic text checks but not everything has been seen in the game. If you get there, please post a
screenshot (or just "OK") with your model or emulator and 2D/3D mode:
- [ ] **Link menu and restriction plates (new in 0.1.51):** in 2D mode the battle Link list ("Needs Pep" bar and description) has normal letter spacing and stays inside its boxes; the four Draconian Quest plates (No flee / Can't buy / No Armor / Shy) are English and fit.
- [ ] **Shops (new in 0.1.50):** buy and sell a few things (for example the general store in Hero's Hometown), choose who carries the item and press Down to "Bag"; no crash, and nothing cut off in the item lists. Also open the main menu and a battle menu and check that no word is cut off.
- [ ] **Translated pictures (new in 0.1.49):** the five opening credit cards, the tutorial / help pictures (English words fit and can be read; poker, slots, horse race and Tockle ones are the hardest to reach) and the JACKPOT!! banner on the slot machine and roulette are English and not cut off.
- [ ] **Map labels (new in 0.1.47):** the name Heliodorian Foothills is complete on the Manglegrove, Heliodor hill and Heliodor castle maps, and the long labels (Arborian Highlands, Ruins of Nhou Wat, Da and Son's House) stay inside their boxes (2D and 3D).
- [ ] **Magic list, Skills page and battle lists (new in 0.1.46):** the main-menu Magic list, the Stats > Skills page and the battle Skills / Spells lists stay inside their boxes (2D and 3D), and the bottom-screen label of a selected skill is readable.
- [ ] **Forge Record, Link tab and battle lists (new in 0.1.45):** Forge Record names are complete (no letter on the next row), the Link tab and the battle Skills / Spells lists stay inside their boxes, and the new names (Mortamammoth, End of Time, Friend of Time) show correctly.
- [ ] **Ladies First and Adventure Log (new in 0.1.44):** Sylvando's Ladies First shows a readable header (Lady 1st) over the next command menu, the altar statue text fits its box, and the new names (Tenda, Galapagod, Rom Baro, Rodrigo, Nera, ...) show correctly.
- [ ] **Adventure Log names (new in 0.1.43):** Patty / Erinn / Sellma (Quester's Rest), Pankraz (Whealbrook), Eliza (Hidden Valley), Zamoksva, the Torban of Truth quest, and the Gwaelin speaker plate in Tantegel fit and use the new names.
- [ ] **Echo Chamber and Adventure Log (new in 0.1.42):** the Tickington map says Echo Chamber and VIP, the altar menu (official altar names, Baramos's Castle II) fits its rows, and the kings' name plates in the adventures are on one line.
- [ ] **Island headers and Gauntlet (new in 0.1.41):** the south-west island header is no longer blank (Insula Incognita) and Dundrasil Cove Island is Insula Centralis, the hidden First Forest Whale Way stop says First Forest Station, and the Gauntlet's first-trial reward list (Emperor's New Axe) has no overlap.
- [ ] **Names and map headers (new in 0.1.40):** the world-map islands (Insula Algarum / Occidentalis / Incognita, the last one was blank), the Whale Way station headers (Manglegrove Station etc.), The Lost Land, Grotta della Fonte, Arborian Highlands, Zwaardsrust Ruins and Snaerfelt labels fit, "Disembark Insula Incognita?" has no stray "to", and the Gauntlet reward list and speaker plate (Lama) look right.
- [ ] **Names (new in 0.1.39):** the Luminary's Trial map header shows Citadel of Spite (and Dark Icefield / Volcano / Forest / Garden / Mountain) completely, Phnom Nonh shows Da and Son's House and the Ruins of Nhou Wat, and Krystalinda (Sniflheim) talks about the Serpent's Soul, Kaleidocloth, Black Tear and Crimsonite.
- [ ] **Trial names and wish menu (new in 0.1.38):** the Trial Isle map shows Path to the Trial Isle, the first trial is the Disciple's Trial (The Cruel Crypt, The Eerie Valley; Sage's Trial: The Fierce Forest, Hoarder's Keep), Drustan's wish list is readable after the trials, Temple of Tranquility is on two lines in 3D mode, and the trial battle counter says T1, T2 ...
- [ ] **Trial Isle and map names (new in 0.1.37):** the village of trials is Trial Isle (banner, map header, warp list), its temple is the Temple of Tranquility, the Havens Above map says Temple of Dawn, and the trial banners read Disciple's / Sage's / Luminary's Trial.
- [ ] **Weapon data (new in 0.1.37):** equip a few daggers / axes / wands / boomerangs / greatswords with different characters; who can use them and the stats should look normal.
- [ ] **Watchers and Havens Above (new in 0.1.36):** NPCs and quests there should say Watchers (not Celestrians), the elder is Eegoltap, the building is the Temple of Dawn, the arrival banner reads "Havens Above", and the name plate in the Tower of Lost Time says Timekeeper.
- [ ] **Renamed places and people (new in 0.1.36):** Weaver's Peak (the village), Damdara, Cannock / Midenhall (the DQ2 princes), Laguna di Gondolia, the Valor-Sauvage Channel, Richie (the casino man), Maxie (Rose's grave quest), Iago (Hotto treasure): text should fit its box everywhere.
- [ ] **Skill Panel bonus banner (new in 0.1.36):** choosing a panel that is a bonus shows a gold "WINNER!" and a "WIN FOR A BONUS!" line the right way up, with no Japanese letters next to it. If it is still upside down, tell us your device / emulator.
- [ ] **Mal. Robber Rabbit (new in 0.1.36):** in Act 3 (Hotto and Cryptic Crypt area) the Rabbit should appear on the field and the battle should not freeze; long enemy names show on two lines in the bottom-screen command strip.
- [ ] **Quest reward row (new in 0.1.36):** open Drustan's Secret Book in the quest list: "Hendrik's Selfless Attack up" fits its row.
- [ ] **Official names (new in 0.1.35):** the Hotto fire dragon should be **Tatsunaga** in NPC chat and recaps, the Fortress of Fear boss **Indignus** (monster list, battle), the world map cave **Cryptic Crypt**, and the Fortress floors "Fortress 1F" etc.
- [ ] **Cole and Smogs (new in 0.1.35):** Gemma's friend in Cobblestone should be called **Cole** (not Manolo), and a battle against Smog enemies should end with "Defeated the Smogs!" (not "Smokes").
- [ ] **Titles (new in 0.1.34):** the title under your name on the Stats screen must not run into EXP, and the descriptions in Records > Titles should fit their box.
- [ ] **Cryptic Crypt (new in 0.1.34):** the cave west of the Hotto Steppe should be named "Cryptic Crypt" on the map and in the guide text.
- [ ] **Menu background (new in 0.1.34, Azahar above 1x only):** the top-screen background of the continue screen / Records / Equip should not show thin vertical lines.
- [ ] **Forge and Tockle layouts (new in 0.1.34):** the forge item list should show long names like "Iron Broadsword" and "Platinum Sword" in full (smaller font) without wrapping onto the next row; in Camp Menu > Misc > View Tockle the profile labels (Hat:, How to get:, Your World) and the "Sort: Order Obtained" bar should read at normal spacing, and the Tockle menu should say "To VIP Album" without overlapping "Part Ways".
- [ ] **Names (new in 0.1.34):** the Hotto story item should say Ra's Mirror, the boss before Mordegon's fortress should be named Garinga in battle, the Hotto dragon should be called Tatsunaga in the dialogue too, and the Mount Huji volcano-interior map label should not overlap.
- [ ] **Quest cleared (new in 0.1.34):** when you finish a quest, the "Quest cleared" popup text should stay inside its box (no one-letter rows, nothing cut off at the bottom).
- [ ] **Cobblestone scarf (new in 0.1.34):** after you get Gemma's scarf out of the tree (the flashback to Cobblestone), her thank-you line should say "Gemma's scarf".
- [ ] **Casino banners (new in 0.1.33):** win the roulette jackpot ("JACKPOT"), get a prize in poker ("ITEM GET!"), and also the slot banners "COIN GET!", "FREE SPIN" and "METAL CHANGE": the letters should be whole, not split or overlapping.
- [ ] **Fun-Size Forge technique list (new in 0.1.33):** the names (Frenzy Hit, Twin Strike, Super Quad, Cool Down, Heat Drop, Diag. Strike, Up-Down Hit, God's Flame) and their descriptions on the top screen should no longer overlap.
- [ ] **Place names and Heliodor (new in 0.1.33):** "The Last Bastion", "The Strand", "Havens Above" in the Zoom list / dialogue; Hendrik's title "Hero of Heliodor" on the Stats screen; "Heliodor Shield" in an equipment list without the "+3" overlapping the next row.
- [ ] **Enemy names in group fights (new in 0.1.32):** a group should read "Sabercub A / B / C" (not "SabercubA") and the victory line "Great Sabercub group!" (not "Great Sabercubgroup!"). About 106 names had lost the space the game needs; also check Knight Aberrant, Cureslime, Foo Dog and Bambooligan groups.
- [ ] **Pick-up messages (new in 0.1.32):** mine an ore node, shake a berry tree or open a chest with two or three items: the item should be on its own line ("Exhilo acquires / Buzzberries and / Buzzberries!") and no word may split at the edge of the screen.
- [ ] **Skill Panel and Forge text (new in 0.1.32):** the Pep Chance description should read "Makes it easier / to get pepped up", and an item that cannot be reforged shows "No reforge" in the Fun-Size Forge list without wrapping onto the next row.
- [ ] **Save repair buttons (new in 0.1.32):** Windows / Linux patcher: "Repair old save..." (finds your Azahar / Lime3DS / Citra save); Android app: "Repair an old save" (choose the folder that holds Data0 ... Data3). Only for saves made with 0.1.17 - 0.1.20; tell us whether it worked and whether Veronica / Sylvando show correctly.
- [ ] **Sabercat (new in 0.1.32):** the cats are Great / Dark / Silver **Sabercat**, matching the Sabercubs; tell us if you still see "Sabrecat" anywhere.
- [ ] **Shortened menu labels (new in 0.1.29):** about 200 labels were shortened so they stop wrapping onto the row below: camp menu ("Merchant", "Pray"), church ("To 2D Mode"), Memories ("Forge recipes"), Tockle / Labyrinth menus, the boss list, the battle tactics ("No MP") and more. Does anything now read wrong, or is anything still cut off or overlapping? Please say 2D or 3D mode.
- [ ] **Alena and Serenica (new in 0.1.29):** the princess is now "Alena" (was Arena); the ancient sage is "Serenica" (was Serena in ~70 lines). Tell us if a line mixes them up.
- [ ] **Field of Discipline (Angri-La, new in 0.1.29):** the High Lama's name tag should read "High Lama" (not "Walk"); in the Gauntlet menus nothing should overlap: the reward window ("Party:", "In 45 moves", item names), the trial list ("Battle 1" over each trial name), the member window and the trial / battle lists. Also the Zoom list ("Field of Discipline", "Kingdom of Nautica") and the Octagonia labels on the Act 2 world map (should not say Gallopolis). Please say whether you were in 2D or 3D mode.
- [ ] **Battle:** the spell / ability lists (long official names such as Cock-a-doodle-doo, Boulderbringer), the enemy target list (names should sit inside the rows), a Pep Power and "is pepped up!" / "lost the power of pep!".
- [ ] **Menus:** the Skills menu (no overlapping names), shops and item lists (long official item names), the monster book, the Labyrinth / Go Exploring menus, and the quest guide on the bottom screen.
- [ ] **Window text:** title screen, shops, the Fun-Size Forge and the casino: nothing should be blank that used to show a label.
- [ ] **Cutscene soft locks:** the Act 2 scenes in Arboria (Serena's harp, after Veronica dies) and the Last Bastion scene after the Heliodor boss (King Carnelian: "...Hendrik. You have fought well...") should now advance; tell us if any cutscene still stops.
- [ ] **Empty message boxes:** cutscene messages should always show their text and name tag (about 300 were empty before 0.1.28, e.g. the horse scene after the Tyriant fight and Sandy's barking at the Last Bastion); tell us the scene if you still see an empty box.
- [ ] **NPC dialogue in the Medal Academy and Nautica's Undersea Palace:** each NPC's lines should now match their situation (about 460 lines were shifted by one message); tell us about any that still look wrong.
- [ ] **New official names:** Ickle / Tickle (Tockles), Ryu (Miko's son), Atsuo and Atsuko, Bathysfear, Obsidian (Hendrik's horse), Manglegrove (not "Napgana Jungle"), Irwin (the Luminary's father), Jormun (the holy beast in Sniflheim), Derk (item shop in Cobblestone).
- [ ] **Bosses and characters with their official names:** **Avarith** at Phnom Nonh (name tag, dialogue, NPCs: "she/her"), **Gloomnivore** under Dundrasil, **Tentacular** (the squid), **Sinderella and Whambelina** in the Octagonia masked tournament, **Golden Boy**, **Auroral Serpent**, **Sir Roseguardin**. The name should be the same in the battle and in the cutscene before it. Longer names: check the name tag and the text box are not cut off.
- [ ] **Luma folder (optional, real 3DS):** on a fresh, unmodified Japanese install, delete the old `luma/titles/0004000000199200` and copy the new folder over it. Does the game start and do battles work? Tell us your model and firmware.
- [ ] **Android app:** did the app patch your game and did it boot? Tell us your phone / handheld, Android version and how long it took (and whether Termux works if you tried it).
- [ ] **Draconian Quest** (Misc menu, title screen settings, church 'Cancel Draconian Quest'): the new name should fit its labels.
- [ ] **Names on the maps** (Hekswood, Kingsbarrow, Champs Sauvage, Emerald Coast, Royal Library): labels should be readable and not cut off.
- [ ] **Tockle data screen:** collect a Tockle; the bottom screen should show its name, rank, weapon and so on (it was empty in 0.1.22/0.1.23).
- [ ] **Memories list** (Medal Academy tree, page 2): do all titles fit on one row, and is the text still readable?
- [ ] **Area banners** (entering a town): the name should be the official one (Nautica, Gondolia ...).
- [ ] **Serena's "Saint's Song"** (Saint's Poem in older versions): the bar under the skill list should be in English.
- [ ] **Save repair:** if you used the save repair tool on an old save, tell us whether the names look right and whether battles with Veronica in the party (especially on an Old 3DS) still crash.

## Save repair (saves made with 0.1.17 - 0.1.20) - built into the patcher
Those versions saved Veronica and Sylvando with names one letter too long, which causes a stray symbol after the name, a garbled name
bar in the Pep / Link screens and (mostly on Old 3DS) probably crashes in battle. New games started with 0.1.21 or newer are fine.
**Since 0.1.32 there is no separate Save Repair download: old saves are repaired with the patcher itself, in this and every future version.**

- **Windows / Linux:** press **Repair old save...** in the patcher window (or `DQXIEnglishPatcher.exe --repair-save [folder]`). It finds your Azahar / Lime3DS / Citra save, or you choose the folder with `Data0`, `Data1` ... . Close the emulator first. The originals are copied to `Documents\DQXI_SaveRepair_backups`.
- **Android app:** press **Repair an old save** and choose the folder with your save files. Android does not let apps open another app's private data folder, so copy the save folder to Documents first. The originals are backed up in a `DQXI_SaveRepair_backups` folder inside the folder you chose.
- **Real 3DS:** export the save with Checkpoint / JKSM, repair the copy on a computer, restore it.
- Then play with a game patched with 0.1.21 or newer. Running the repair twice is harmless. The source is `save_repair/DQXI_SaveRepair.py` in this repository (the patchers use it).

## Reporting problems
Open an [issue](../../issues) with a **screenshot**, the **mode (2D/3D)**, and where it happened.

## Building from source
The tool is plain Python 3 (standard library only for patching; `tkinter` for the window).
```
python cia_patcher.py "Dragon Quest XI (Japan).cia"  "Dragon Quest XI - Echoes of an Elusive Age.cia"
python DQXIEnglishPatcher.py          # GUI
```
`dqxi_en.dqp` is the patch data (binary deltas against the original game files, no game data).
`cia_templates.bin` (needed only to convert a `.3ds` into a `.cia`) ships in the release download.

## Credits & licenses
- File-format tooling (PACK/PACA archive handling, BLZ decompression and BXON text records) is based on
  **dqxi-format-tools** by **Kenzie-1377** (MIT License).
  The copy of `dqxi_blz.py` in this repository comes from that project; see
  `LICENSE-dqxi-format-tools.txt`.
- Official English names follow the PS4/Switch localisation.
- Translation drafting and tool development were done with AI assistance (Anthropic's Claude); the project
  author directed, tested and corrected the work.
- *Dragon Quest* is a trademark of Square Enix. This is an unofficial, non-commercial fan project and is not
  affiliated with or endorsed by Square Enix or Nintendo.

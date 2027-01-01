# Tabletop Sim Access

Tabletop Sim Access is a mod that makes Tabletop Simulator playable with a screen reader and the keyboard alone. It speaks
through JAWS or NVDA. It is ready for four games: Red Dragon Inn,
Star Realms, Legendary Encounters (Alien) and Warhammer 40,000.

## Download

Download the newest version straight away: https://github.com/ArizonaDad/tabletop-sim-access-download/releases/latest/download/Tabletop-Sim-Access.zip

That link always gives the newest version. Older versions are on the Releases page of this repository.

## What you need

- Windows 10 or 11, 64-bit.
- Tabletop Simulator, bought and installed through Steam, with its update of December 2026 (version 20).
- JAWS or NVDA running. The mod speaks through whichever one you use, also when you start it after the game. Only when no screen
  reader is running does it use Windows' own voice. At a table, Escape opens the game's menu, where "Tabletop Sim Access status" says which one it speaks through.

The zip holds everything else: BepInEx 5 (the mod loader the mod runs in), the mod, and the screen reader libraries.

## Install

1. Close Tabletop Simulator if it is open.
2. Extract the zip. In File Explorer, select the zip file, press the Applications key (or Shift F10), choose Extract
   All, then press Enter to extract.
3. In the extracted folder, select **Install Tabletop Sim Access** and press Enter.
4. A window reads out each step. It finds Tabletop Simulator in your Steam libraries (if it can't, type the game's
   folder and press Enter). Press Enter to install.
5. If Windows asks for permission, press Alt Y.
6. Press any key to close the window when it says Tabletop Sim Access is installed.

Start Tabletop Simulator from Steam as usual. The mod speaks once the game has loaded, which can take a minute the
first time. F1 anywhere in the game says where you are and the keys there.

The mod updates itself: each time you open the game it looks for a newer version and, if there is one, says so, puts it in
and then lets the game open. Without internet the game just opens. To turn this off, open
`BepInEx\config\ttsaccess.plugin.cfg` in the game folder and change `AutoUpdate = true` to `AutoUpdate = false`. The mod
also looks whether Steam has an update of Tabletop Simulator waiting. If so, it says so, the game closes, Steam updates it, and the
game opens again by itself; `UpdateGame = false` in the same file turns that off. Version 0.5.0
and older cannot update themselves: extract the new zip and run Install Tabletop Sim Access once more. To remove the mod, run **Uninstall Tabletop Sim Access**: it
removes the mod, the older version of the game if the mod put it beside yours, and BepInEx too if you type Y.

## The games

The last item of the game's main menu is the Tabletop Sim Access menu. Its games list subscribes to a game's table for you, opens the
game's tutorial and reads your stats. At the table, Control Shift B is the game's menu and F1 says the keys.

### Warhammer 40,000

You play the 11th edition against a bot at three levels or against a friend. Everything is in lists: you choose a unit, where it goes and
how far, and hear where it will stand and who will see it before it moves. The mod moves the figures, measures, throws the table's
dice and knows the rules.

- **Armies:** in Control Shift B, Armies walks you through building an army of Space Marines or Necrons for 1,000 points, with tips. Or take a
  ready-made one, or copy an army list as text in another army program and choose "From a list you copied in another program".
- **The numbers of units** belong to the publisher and are not in the mod. When an army needs a unit the mod doesn't know, it asks for
  its numbers, one at a time; type them from your own book or app. They stay on your computer, and each unit is asked for once.
- **During a battle:** S says the score, U lists the units, O reads the missions. Escape sets a question aside so that you can look
  around, and Control Shift G brings it back.
- **Stop when you like:** the game saves by itself. Load the save, take your seat, and choose the battle in Control Shift B: it goes on from the turn you left.

## The older version of the game

Some players stay on Tabletop Simulator's older version (Steam calls it "legacy"), and the two versions can't join each other. The mod
works in both and changes between them for you:

- Enter on a room of the older version, in the server browser or under Control Shift J, changes to that version and joins.
- To open the older version without a room, to host there or play alone, choose "Go to the older version of the game" in the Tabletop Sim Access menu.
- The first time, Steam downloads 1.2 gigabytes, and the mod asks before it does. After that a change takes about 15 seconds.
- Back again: the first item of the Tabletop Sim Access menu there, or just start the game from Steam. Your stats and saved tables are the same in both.

## Playing Legendary Encounters together

1. Subscribe to the Legendary Encounters table: in the game's main menu, the last item is the Tabletop Sim Access menu. Its
   games list subscribes to Legendary Encounters for you. Or subscribe on its Workshop page:
   https://steamcommunity.com/sharedfiles/filedetails/?id=2035047404
2. One player hosts: Create, Multiplayer, then search the Games list for Legendary Encounters and load it. Control
   Shift F lists your Steam friends; Enter invites one.
3. The other player presses Control Shift J, which lists friends whose games can be joined, and presses Enter on one.
   Or they find the room with Join.
4. Control Shift S lists the seats; Enter takes one. Taking a seat starts the guided setup, a step at a time.
   Control Shift B is the game's menu.

The mod starts in **Streamlined mode**: Enter on a card in your hand offers Play card first, your turn's Hive phase runs by itself
when your turn starts, Control Shift E runs Cleanup and draws your 6 cards before passing the turn, and the fight and
recruit lists show every cost with the Attack or Recruit you have left. Simulator mode, in the Tabletop Sim Access menu, leaves
every step to you, as at a real table. The mod never moves another player's pieces.

## Licences

Tabletop Sim Access is shared by its author for you to play. The zip's Licences folder lists every library it bundles, with its
licence and where its source is: BepInEx and its parts, Tolk, the NVDA controller client and the .NET runtime.

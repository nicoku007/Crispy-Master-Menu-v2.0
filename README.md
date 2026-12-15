# Crispy-Master-Menu V2.0 for Crispy Doom, Heretic, Hexen and Strife.


![crispy v1.3 1.jpg](https://github.com/nicoku007/Crispy-Master-Menu-v1.2/blob/main/crispy%20v1.3%201.jpg?raw=true )
![crispy v1.3 2 new.jpg](https://github.com/nicoku007/Crispy-Master-Menu-v1.3/blob/main/crispy%20v1.3%202%20new.jpg?raw=true )


Description: Crispy-Master-Menu is derived from my other project called "Choco-Master-Menu". It features the same functions as Choco-Master-Menu: a menu for Master Levels, Maximum Doom, Iwads, custom wads, Multiplayer, recording demos, viewing the master server, local server, etc.
                       
Launcher features:

• Multi-Game Support: Launch and manage Doom, Heretic, Hexen, and Strife from a single unified interface.

• IWAD Management: Directly select your official IWADs without configuring the engine setup or duplicating folders. It automatically detects plutmidi.wad. 

•  Custom WADs and WAD Combining: Cleanly load secondary files (`.wad`, `.deh`, Heretic's `.hhe` patches, Hexen's `.hex` patches, and Strife's `.seh` patches), perfect for mixing maps with custom textures. To select more than one custom WAD, hold down the **CTRL** key. Additionally, the launcher automatically chooses the correct IWAD and starting map with a single click, keeping the classic vanilla level list intact. It also features a dedicated info box displaying the compatible game, total map count, exact map range (e.g., `MAP01 - MAP32`), and any missing or skipped map slots. If a megawad exceeds the standard map slots of its base game, the info box dynamically advises you to check "Start at title screen" to clear the dropdown and use "Extra parameters" with the `-warp` command to jump directly to higher levels.

• support for Sigil, Sigil 2, and No Rest for the Living.

• Direct Setup Access: Dedicated button to instantly launch crispy-doom.setup without needing to close the launcher.

• Quick Controls: Press F1 for full screen mode and Escape to return to windowed mode.

Special Modes (Doom / Doom 2)

• Master Levels Menu: Run any Master Levels for Doom 2 map directly without typing cumbersome parameters. Fully integrates Peter Lawrence's Master MIDI Pack.

• Campaign Mode: Automatically sequences levels by generating temporary scripts in Windows Temp to protect your original files, featuring a garbage collector that wipes them on exit. Includes a custom sky with dark Green clouds.

• Maximum Doom: Dedicated section with separate folders (maximum1 and maximum2) programmed to work exclusively with their respective IWADs.

Multiplayer, Parameters & Demos

• Advanced Multiplayer: Independent options per session (Cooperative, Deathmatch, Deathmatch 2.0, private server, IP, UDP port, server name, and auto-join).

• Built-in Server Browser: Search for local or internet servers using the -search and -localsearch parameters. Double-click any server to copy its address and paste it into the "Connect to address" option.

• Simplified Player Name: Reads your crispy-doom.cfg file to change your name from the menu. The code handles the necessary quotation marks (" ") automatically.

• Engine Parameters: Direct toggles for No monsters, Fast monsters, Respawn monsters, and Turbo, along with an Extra Parameters text box for any other command argument.

• Demo Recorder: Session-specific tools to record or play back your .lmp files with a dedicated file browser.

Visual Customization 

• Smart Retro Layout: The default color for Crispy-Master-Menu is Muted Military Green with bright Green borders, unlike Choco-Master-Menu, whose default color is Deep Charcoal Blue with Cyan borders.

• Native Color Tuning: Tab featuring independent 16-color MS-DOS CGA/EGA/VGA style selection ListBoxes for fonts, backgrounds, and launcher borders. Includes a brightness selector to protect your eyesight.


Installation Instructions

1. Extract the entire Crispy-Master-Menu folder from the ZIP archive and place it anywhere on your system. The master-wads folder (for Master Levels WADs), and the maximum1 and maximum2 folders (for Maximum Doom WADs) are already included inside the ZIP.

2. Run Crispy-Master-Menu.exe and use the Browse buttons to select your game executables.
   * The button to find "crispy-doom.exe" is inside the "Locate .EXE" section.
   * The button for Heretic, Hexen, and Strife is located inside the "SPECIAL GUESTS" section.
   * Note for Special Guests: Once you have located the three executables (crispy-heretic.exe,    
      Crispy-hexen.exe, and Crispy-strife.exe), simply change the title in the Game combobox, 
      and the launcher will automatically switch to the corresponding executable. 

3. Portability Note: The master-wads, maximum1, and maximum2 folders must remain in the same directory as Crispy-Master-Menu.exe for the Master Levels and Maximum Doom features to work properly. It is no longer necessary to place them next to crispy-doom.exe.

4. Place your Master Levels files inside the master-wads folder.

5. Place your Maximum Doom files inside their respective folders: maximum1 (for Doom 1) and maximum2 (for Doom 2).

6. Keep your official IWADs (DOOM.WAD, DOOM2.WAD, TNT.WAD, PLUTONIA.WAD, HERETIC.WAD, HEXEN.WAD, STRIFE1.WAD) in the same directory as their respective game executables to allow the launcher to detect them.

Credits

• Developer: Nicokugame007

• Master MIDI Pack: Peter Lawrence

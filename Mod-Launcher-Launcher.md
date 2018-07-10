The [mod launcher launcher](https://github.com/TheKoopaKingdom/lucas-simpsons-hit-and-run-mod-launcher-linux-launcher/blob/master/lucas-simpsons-hit-and-run-mod-launcher.sh) (Yes, you read that right.) is a [Bash](https://www.gnu.org/software/bash/) script that launches the mod launcher, *Lucas' Simpsons Hit & Run Mod Launcher*. After the script has been [initialized](#first-time-initialization), and any time the script is executed after that, the mod launcher will be started as expected. The first time you use the mod launcher since rebooting will take longer than usual to startup. This is something that happens on Windows too, and is a result of the mod launcher scanning the [mod directory](#mod-directory).

To be clear:
- The **mod launcher** is the Windows program used for launching Hit & Run mods.
- The **mod launcher launcher** is the Bash script detailed in this document used for launching the mod launcher. This is also referred to as "the script" in this document.

However, although this is how things work internally, as far as the end user is concerned, this script *is* the mod launcher. This is done for better integration with the Linux desktop, so that this is less of a Bash script launching Wine, and more of an ordinary application like any other native Linux app.

## Options
The mod launcher launcher takes the following arguments:

Flag | Description
---- | -----------
`-h` | Show a help message and exit.
`-i` | Reinitialize the data directory for the mod launcher, even if it already exists.
`-o` | If initializing, overwrite the Wine prefix with a new one.
`-s` | If initializing, overwrite existing symlinks in the original data directory without prompting.
`-r` | Set the mod launcher game executable path registry key, even if it looks to be already set.

Additionally, if one or more mods or hacks are passed to the script, they will be added to the mod launcher arguments and show up in the mod listing.

## Working Directory
During [initialization](#first-time-initialization), the script directs all user files to `~/.local/share/lucas-simpsons-hit-and-run-mod-launcher` in an effort to do things "the Linux way", because `~/.local/share/` is the conventional directory for application specific, user specific data. Another reason for this design choice is to keep everything related to the mod launcher for one user in one place.

### Crash Directory
The crash directory `~/.local/share/lucas-simpsons-hit-and-run-mod-launcher/crashes/` is where the mod launcher dumps crash info to when the game encounters an error. This is symlinked to from the original mod launcher crash directory, `~/Documents/My Games/Lucas' Simpsons Hit & Run Mod Launcher/Crashes/`.

### Log Directory
The log directory `~/.local/share/lucas-simpsons-hit-and-run-mod-launcher/logs/` is where the mod launcher launcher logs any Wine or Winetricks activity to. This is exclusive to the Linux launcher.

### Mod Directory
The mod directory `~/.local/share/lucas-simpsons-hit-and-run-mod-launcher/crashes/` is where the mod launcher looks for user-added mods. This is symlinked to from the original mod launcher user mods directory, `~/Documents/My Games/Lucas' Simpsons Hit & Run Mod Launcher/Mods/`.

### Save Directory
The save directory `~/.local/share/lucas-simpsons-hit-and-run-mod-launcher/saves/` is where the mod launcher looks for saved games. This is symlinked to from the original mod launcher saved game directory, `~/Documents/My Games/Lucas' Simpsons Hit & Run Mod Launcher/Saved Games/`.

### Screenshot Directory
The screenshot directory `~/.local/share/lucas-simpsons-hit-and-run-mod-launcher/screenshots/` is where the mod launcher saves ingame screenshots taken. This is symlinked to from the original mod launcher screenshot directory, `~/Documents/My Games/Lucas' Simpsons Hit & Run Mod Launcher/Screenshots/`.

### Wine Directory
The Wine directory `~/.local/share/wineprefixes/lucas-simpsons-hit-and-run-mod-launcher/` is where the mod launcher launcher keeps the [Wine prefix](https://wiki.winehq.org/FAQ#Wineprefixes) for the mod launcher. This is exclusive to the Linux launcher. The `~/.local/share/wineprefixes/` path is a convention started by [`winetricks`](https://github.com/Winetricks/winetricks).

## First Time Initialization
If the script's [working directory](#working-directory) does not exist, or the `-i` flag was passed, the script will enter first time initialization. This procedure follows these steps:
<ol>
<li>
The <a href="#working-directory">working directory</a> structure is built.
<ul>
<li>
Each of the 4 original mod launcher paths are checked to see if they are present or not. 

If there's no existing directory, a new mod launcher directory is made in the working directory, and a symbolic link pointing to it is placed at the original location. For example, if the original crash directory at <code>\~/Documents/My Games/Lucas' Simpsons Hit & Run Mod Launcher/Crashes/</code> does not exist, the mod launcher will create a new <a href="#crash-directory">crash directory</a> (Or, reuse the existing crash directory if initialization is forced.), and create a symlink pointing to the new crash directory as <code>\~/Documents/My Games/Lucas' Simpsons Hit & Run Mod Launcher/Crashes</code>.

If there is an existing directory at the original location, it will be moved the new location and symlinked back to the old path.

In the case where the script cannot resolve conflicts automatically, either because there's both an original and new directory, or if there's a symlink at the original directory, a Zenity dialog will prompt for a decision. For the former scenario, the Zenity prompt will be skipped if the <code>-s</code> flag was passed, and it will be assumed that the symlink present at original path is safe to remove.
</li>
<li>
The <a href="#log-directory">log</a> and <a href="#wine-directory">Wine</a> directories will be created, if not present.
</li>
</ul>
</li>
<li>
Wine is initialized. In the case of a forced initialization with <code>-i</code>, if <code>-o</code> was passed, the Wine prefix is removed and a clean one is made.
</li>
<li>
Winetricks is used to install the .NET 3.5 runtime, its Serivce Pack 1, and all dependencies.
</li>
</ol>
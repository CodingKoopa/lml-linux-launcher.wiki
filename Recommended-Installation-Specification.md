Although not mandatory, there are some recommended guidelines that a package for *Lucas' Simpsons Hit & Run Mod Launcher Linux Launcher* should follow.

To begin with, there are a few files from the [official mod launcher](https://donutteam.com/downloads/4/) to deal with:

File | Recommended Path | Reasoning
---- | ---------------- | ---------
Windows Executable | `/usr/lib/lucas-simpsons-hit-and-run-mod-launcher/lucas-simpsons-hit-and-run-mod-launcher.exe` | The mod launcher Windows binary is executable code, but is not meant to be executed as-is, and should not be added to the PATH.
Default Hacks | `/usr/lib/lucas-simpsons-hit-and-run-mod-launcher/hacks/` | Same reason as above.
Default Mods | `/usr/share/lucas-simpsons-hit-and-run-mod-launcher/mods/` | The mod launcher default mods are non-executable (At least, not conventionally) data, that won't change.

Once the official mod launcher files are in place, next are the files for this Linux launcher:

File | Recommended Path | Reasoning
---- | ---------------- | ---------
[[Mod Launcher Launcher]] | `/usr/bin/lucas-simpsons-hit-and-run-mod-launcher` | The mod launcher Bash script is executable code.
[[Game Launcher]] | `/usr/bin/the-simpsons-hit-and-run` | The game launcher Bash script is executable code.
[[MIME Types]] | `/usr/share/mime/packages/lucas-simpsons-hit-and-run-mod-launcher.xml` | The MIME type `XML` is an add-on package to the existing MIME types.
[[Icons]] | `/usr/share/icons/hicolor/${SIZE}x${SIZE}/apps/lucas-simpsons-hit-and-run-mod-launcher.png`, `/usr/share/icons/hicolor/${SIZE}x${SIZE}/apps/the-simpsons-hit-and-run.png` | The icons are provideded in several different sizes. Specifically, `16x16`, `22x22`, `32x32`, `48x48`, `64x48`, and `256x256`.
[[Desktop Entries]] | `/usr/share/applications/com.donutteam.lucas-simpsons-hit-and-run-mod-launcher.desktop`, `/usr/share/applications/the-simpsons-hit-and-run.desktop` | The desktop entries are ordinary, standard `desktop` files.
[[Duplicate LMLM Checker]] | `/usr/bin/check-for-duplicate-lmlms` | The duplicate LMLM checker Bash script is executable code.

For more clarification on how to implement this specification, see the following examples:
- The [PKGBUILD](https://aur.archlinux.org/cgit/aur.git/tree/PKGBUILD?h=lucas-simpsons-hit-and-run-mod-launcher) [Bash](https://www.gnu.org/software/bash/) package builder script for the [Arch Linux](https://www.archlinux.org/) package.
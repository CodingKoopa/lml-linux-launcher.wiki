**WIP**

Although not mandatory, there are some recommended guidelines that a package for *Lucas' Simpsons Hit & Run Mod Launcher Linux Launcher* should follow.

File | Recommended Path | Reasoning
---- | ---------------- | ---------
Windows Executable | `/usr/lib/lucas-simpsons-hit-and-run-mod-launcher/lucas-simpsons-hit-and-run-mod-launcher.exe` | The mod launcher Windows binary is executable code, but is not meant to be executed as-is, and should not be added to the PATH.
Default Hacks | `/usr/lib/lucas-simpsons-hit-and-run-mod-launcher/hacks/` | Same reason as above.
Default Mods | `/usr/share/lucas-simpsons-hit-and-run-mod-launcher/mods/` | The mod launcher default mods are non-executable (At least, not conventionally) data, that won't change.

File | Recommended Path | Reasoning
---- | ---------------- | ---------
[[Mod Launcher Launcher]] | `/usr/bin/lucas-simpsons-hit-and-run-mod-launcher` | The mod launcher [Bash](https://www.gnu.org/software/bash/) script is executable code.
[[Game Launcher]] | `/usr/bin/the-simpsons-hit-and-run` | The game launcher Bash script is executable code.
[[MIME Types]] | `/usr/share/mime/packages/lucas-simpsons-hit-and-run-mod-launcher.xml` | The MIME type `XML` is an add-on package to the existing MIME types.
[[Icons]] | `/usr/share/icons/hicolor/${SIZE}x${SIZE}/apps/lucas-simpsons-hit-and-run-mod-launcher.png`, `/usr/share/icons/hicolor/${SIZE}x${SIZE}/apps/the-simpsons-hit-and-run.png` | The MIME type `XML` is an add-on package to the existing MIME types.
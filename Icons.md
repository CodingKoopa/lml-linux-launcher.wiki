The mod launcher and game launcher `PNG`s are icons used for the [desktop entries](https://github.com/TheKoopaKingdom/lucas-simpsons-hit-and-run-mod-launcher-linux-launcher/wiki/Desktop-Entries). 

The mod launcher's icons are extracted directly from the mod launcher `EXE`, using these steps:
- Extract the `ICO` from the executable using `wrestool` from `icoutils`: 
```sh
$ wrestool -x -n 32512 lucas-simpsons-hit-and-run-mod-launcher-linux.exe > lucas-simpsons-hit-and-run-mod-launcher-linux.ico`
```
- Convert the `ICO` to a set of `PNG`s using `convert` from ImageMagick: 
```sh
$ convert lucas-simpsons-hit-and-run-mod-launcher-linux.ico lucas-simpsons-hit-and-run-mod-launcher-linux.png
```

Getting the game launcher's icons is a bit different. The icon bundled with the game's `EXE` is low quality, so a high quality recreation by [Lucas Cardellini](https://donutteam.com/forum/profile/lucasc190/) is used. The recreation is 256x256 pixels, and can be resized to the sizes that the mod launcher uses with this Bash code:
```sh
$ for SIZE in 16 22 32 48 64 256; do
  convert -resize ${SIZE}x${SIZE} -filter box the-simpsons-hit-and-run.png the-simpsons-hit-and-run-$SIZE.png
done
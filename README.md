# rofi pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for [rofi](https://github.com/davatorium/rofi).

## Set up

```bash
pimp module install rofi
```

On every theme apply the module writes the theme `pimp.rasi` to `$XDG_CONFIG_HOME/rofi`, which defaults to `~/.config/rofi`. It sets the font, colors, border, radius, padding and window size. rofi reads it each time it opens.

Add this line at the end of `config.rasi` in the same folder. rofi finds `pimp.rasi` there by name:

```
@theme "pimp"
```

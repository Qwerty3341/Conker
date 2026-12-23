# Conker
Conky themes

## Themes
### Blue Clock
<p align="center">
    <img src="img/Blue_Clock.png" alt="Blue Clock Theme" width="300">
</p>

## Installation guide

### Install a theme
Download the theme into your Conky config directory:

```bash
wget -P ~/.config/conky https://raw.githubusercontent.com/Qwerty3341/Conker/refs/heads/main/blue_clock.conf
```

Then run it:

```bash
conky -c ~/.config/conky/blue_clock.conf
```

### Set as default theme (optional)
This replaces your current `conky.conf`.

Go to your config directory:

```bash
cd ~/.config/conky
```

Back up your existing config, if you have one:

```bash
cp conky.conf conky.conf.backup
```

Copy the theme over it and start Conky:

```bash
cp blue_clock.conf conky.conf
conky
```

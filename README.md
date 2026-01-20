# Kitty Configuration 🔥

## This is a config for the kitty terminal with Tokyo Night theme

in the file _~/.config/kitty/kitty.conf_

```
# ----------------------------
# FUENTE
# ----------------------------
font_family      JetBrainsMono Nerd Font
bold_font        auto
italic_font      auto
bold_italic_font auto
font_size        12.5

# ----------------------------
# CURSOR
# ----------------------------
cursor_shape block
cursor_blink_interval 0.5
cursor_stop_blinking_after 15.0

# ----------------------------
# COLORES
# ----------------------------
include theme.conf

# ----------------------------
# TRANSPARENCIA Y FONDO
# ----------------------------
background_opacity 0.90
background_blur 8

# ----------------------------
# ESPACIADO
# ----------------------------
window_padding_width 10
confirm_os_window_close 0

# ----------------------------
# SCROLL
# ----------------------------
scrollback_lines 5000

# ----------------------------
# RENDIMIENTO
# ----------------------------
enable_audio_bell no
repaint_delay 10
input_delay 3

# ----------------------------
# TECLAS ÚTILES
# ----------------------------
map ctrl+shift+enter new_window
map ctrl+shift+w close_window
map ctrl+shift+t new_tab
```

In the file _~/.config/kitty/theme.conf_

```
# Fondo
background #1a1b26
foreground #c0caf5

# Cursor
cursor #c0caf5

# Colores normales
color0  #15161e
color1  #f7768e
color2  #9ece6a
color3  #e0af68
color4  #7aa2f7
color5  #bb9af7
color6  #7dcfff
color7  #a9b1d6

# Colores brillantes
color8  #414868
color9  #f7768e
color10 #9ece6a
color11 #e0af68
color12 #7aa2f7
color13 #bb9af7
color14 #7dcfff
color15 #c0caf5

selection_background #33467c
selection_foreground #c0caf5
```

In bash type _sudo apt install fonts-jetbrains-mono_
Or the nerd version _sudo apt install fonts-firacode_

## bonus:

```
export PS1="\[\e[38;5;81m\]\u@\h \[\e[38;5;141m\]\w \[\e[38;5;214m\]❯\[\e[0m\] "
```
## Cyberpunk 2077 (kitty.conf)

```
# =========================
# CYBERPUNK 2077 THEME
# =========================

background #0a0b14
foreground #e6e6ff
cursor #00fff7
selection_background #2a2d45
selection_foreground #ffffff

# Font
font_family JetBrainsMono Nerd Font
bold_font auto
italic_font auto
font_size 12.5

# Window padding
window_padding_width 12

# Cursor
cursor_shape beam
cursor_beam_thickness 2

# Border
active_border_color #00fff7
inactive_border_color #1a1c2d

# Tabs
tab_bar_style powerline
active_tab_foreground #0a0b14
active_tab_background #00fff7
inactive_tab_foreground #888888
inactive_tab_background #141627

# =========================
# ANSI COLORS
# =========================

color0  #0a0b14
color1  #ff0055
color2  #00ff9c
color3  #ffe600
color4  #00b3ff
color5  #bd00ff
color6  #00fff7
color7  #d0d0ff

color8  #4b4f7a
color9  #ff2a6d
color10 #2bff88
color11 #fff75a
color12 #4dc3ff
color13 #d966ff
color14 #5fffff
color15 #ffffff

# =========================
# PERFORMANCE
# =========================

enable_audio_bell no
repaint_delay 10
input_delay 3
sync_to_monitor yes

# =========================
# TRANSPARENCY (Optional)
# =========================

background_opacity 0.92

```

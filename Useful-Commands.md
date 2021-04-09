# Usefule commands

gist with all useful commands that I use or need and tend to forget since it's just too many, a lot of these are custom key mappings so they might not work by default.

### Vim

some vim commands

```bash
Ctrl + c # compile latex file
Ctrl + l # clear output log from latex compile

Ctrl + w arrow # change window to arrow direction

Ctrl + b # open NerdTree
Ctrl + r # refresh NerdTree

:sp # split horizontally
:vsp split vertically

# Navigation
gg # jump to top of file
G # jump to end of file
ZZ # save and quit
ZQ # quit
\tab # switch to next tab in buffer
\ Shift tab # swithc to previous tab in buffer
/ # search use N and Shift + N to navigate them

# Editing
Ctrl + w # delete word
a # insert mode after character
dd # delete Line
D # delete part of line after cursor
cw # delete next word and enter insert mode
dip # remove all empty lines after cursor
```

### Zathura

```bash
K # Zoom in
J # Zoom out
t # goto top
u # go half page up
d # go half page down
i # invert colors
D # change page mode (dual/single)
```

### Shell Window Tiling

```bash
Super + / # go through applications
Super + y # Tile windows
Super + o # change orientation

Super + enter # adjustment mode
  arrow # move window
  Ctrl + arrow # swap windows
  Shift + arrow # resize
  Super + Shift + down # move window down one workspace
  Super + Shift + right # move window to right monitor

Super + s # stacking mode
Super + g # floating mode
```

### Key Remapping

```bash
xev # gui to find out the keycode of a key
xmodmap -e 'keycode 110=Delete' # remaps the home key to delete
```
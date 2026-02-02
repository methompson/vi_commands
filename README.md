# vi_commands
Small cheat sheet of vi commands that make text editing easier.

## Navigation Commands
- `h` - Move cursor left
- `j` - Move cursor down
- `k` - Move cursor up
- `l` - Move cursor right
- `w` - Move forward one word
- `b` - Move backward one word
- `0` - Move to beginning of line
- `$` - Move to end of line
- `gg` - Move to first line of file
- `G` - Move to last line of file

## Insert Mode Commands
- `i` - Enter insert mode at cursor
- `I` - Enter insert mode at beginning of line
- `a` - Enter insert mode after cursor
- `A` - Enter insert mode at end of line
- `o` - Open new line below and enter insert mode
- `O` - Open new line above and enter insert mode

## Editing Commands
- `dd` - Delete current line
- `dw` - Delete word
- `d$` - Delete from cursor to end of line
- `d0` - Delete from cursor to beginning of line
- `x` - Delete character under cursor
- `yy` - Copy (yank) current line
- `yw` - Copy word
- `p` - Paste after cursor
- `P` - Paste before cursor
- `u` - Undo last change
- `Ctrl+r` - Redo last undone change

## Search and Replace
- `/pattern` - Search forward for pattern
- `?pattern` - Search backward for pattern
- `n` - Repeat search in same direction
- `N` - Repeat search in opposite direction
- `:s/old/new/` - Replace first occurrence in current line
- `:s/old/new/g` - Replace all occurrences in current line
- `:%s/old/new/g` - Replace all occurrences in file

## Save and Exit
- `:w` - Save file
- `:q` - Quit
- `:wq` or `ZZ` - Save and quit
- `:q!` - Quit without saving

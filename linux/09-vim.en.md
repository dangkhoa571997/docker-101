# ⌨️ Vim - From Basics to Advanced

> Vim 8.x / Neovim | Updated: 2026-04-17

---

## 1. What is Vim?

Vim (Vi IMproved) is a highly configurable text editor built to make creating and changing any kind of text very efficient. It is essential when working with VPS/servers where no GUI is available.

---

## 2. Installation

```bash
sudo apt install vim -y         # Ubuntu/Debian
sudo yum install vim -y         # CentOS/RHEL
sudo pacman -S vim              # Arch Linux
brew install vim                # macOS
```

---

## 3. Vim Modes

```
┌─────────────────────────────────────────────────┐
│                   NORMAL MODE                    │
│         (Default upon opening a file)            │
│                                                  │
│   i / a / o / I / A / O                          │
│         │                                        │
│         ▼                                        │
│   INSERT MODE        v / V / Ctrl+V              │
│   (Typing text)      │                           │
│         │            ▼                           │
│         Esc     VISUAL MODE                      │
│                 (Selecting text)                 │
│                      │                           │
│                      Esc                         │
│                                                  │
│   : (colon)                                      │
│         │                                        │
│         ▼                                        │
│   COMMAND-LINE MODE                              │
│   (:w, :q, :wq...)                               │
└─────────────────────────────────────────────────┘
```

> **Golden Rule**: Always return to NORMAL mode when you stop typing. `Esc` = return to NORMAL mode.

---

## 4. Opening and Exiting

```bash
vim file.txt          # Open file (creates it if it doesn't exist)
vim                   # Open empty vim
vim +10 file.txt      # Open and jump to line 10
vim +/pattern file    # Open and search for pattern
vim -R file.txt       # Open read-only
vim -d file1 file2    # Diff mode (compare 2 files)

# Exiting (in NORMAL mode, type :)
:q                    # Quit (fails if there are unsaved changes)
:q!                   # Quit WITHOUT saving (discard changes)
:w                    # Write (save)
:wq                   # Write and quit
:x                    # Write and quit (only writes if changes were made)
:w!                   # Force write (even if read-only)
:wq!                  # Force write and quit
ZZ                    # = :wq (shortcut)
ZQ                    # = :q! (shortcut)
:w newfile.txt        # Save as a new file
:wa                   # Write all open buffers
:qa                   # Quit all open buffers
:qa!                  # Force quit all
```

---

## 5. Navigation (NORMAL mode)

### 5.1 Basic Movement

```
h ← j ↓ k ↑ l →

Memory aids:
  h = left
  j = down (looks like an arrow pointing down)
  k = up
  l = right
```

### 5.2 Word Movement

| Key | Description |
|-----|-------------|
| `w` | Jump forward to the start of a word |
| `W` | Jump forward to the start of a WORD (ignores punctuation) |
| `b` | Jump backward to the start of a word |
| `B` | Jump backward to the start of a WORD |
| `e` | Jump forward to the end of a word |
| `E` | Jump forward to the end of a WORD |
| `ge` | Jump backward to the end of the previous word |

### 5.3 Line Movement

| Key | Description |
|-----|-------------|
| `0` | Start of the line (column 0) |
| `^` | First non-blank character of the line |
| `$` | End of the line |
| `g_` | Last non-blank character of the line |

### 5.4 Screen / File Movement

| Key | Description |
|-----|-------------|
| `gg` | Start of the file |
| `G` | End of the file |
| `50G` or `:50` | Go to line 50 |
| `Ctrl+F` | Page forward (down) |
| `Ctrl+B` | Page backward (up) |
| `Ctrl+D` | Half page down |
| `Ctrl+U` | Half page up |
| `H` | Move to High (top) of screen |
| `M` | Move to Middle of screen |
| `L` | Move to Low (bottom) of screen |
| `zz` | Center screen on current line |
| `zt` | Move current line to top of screen |
| `zb` | Move current line to bottom of screen |

### 5.5 Inline Searching

| Key | Description |
|-----|-------------|
| `f<c>` | Find next character `c` in line |
| `F<c>` | Find previous character `c` in line |
| `t<c>` | Move Till (just before) next character `c` |
| `T<c>` | Move Till (just after) previous character `c` |
| `;` | Repeat last f/F/t/T forward |
| `,` | Repeat last f/F/t/T backward |
| `%` | Jump to matching bracket: `() [] {}` |

---

## 6. Insert Mode — How to enter

| Key | Description |
|-----|-------------|
| `i` | Insert before the cursor |
| `I` | Insert at the beginning of the line |
| `a` | Append after the cursor |
| `A` | Append at the end of the line |
| `o` | Open a new line BELOW and insert |
| `O` | Open a new line ABOVE and insert |
| `s` | Substitute (delete char) and insert |
| `S` | Substitute (delete line) and insert |
| `C` | Change (delete to end of line) and insert |
| `gi` | Insert at the same position where you last inserted |

---

## 7. Editing (NORMAL mode)

### 7.1 Deletion (Cut)

| Key | Description |
|-----|-------------|
| `x` | Delete character under cursor |
| `X` | Delete character before cursor |
| `dd` | Delete (cut) entire line |
| `D` | Delete from cursor to end of line |
| `dw` | Delete to start of next word |
| `de` | Delete to end of current word |
| `d$` | Delete to end of line |
| `d0` | Delete to start of line |
| `dgg` | Delete to start of file |
| `dG` | Delete to end of file |
| `3dd` | Delete 3 lines |
| `d2w` | Delete 2 words |

### 7.2 Copy / Paste (Yank)

| Key | Description |
|-----|-------------|
| `yy` | Copy (yank) entire line |
| `Y` | Copy entire line (= yy) |
| `yw` | Copy to start of next word |
| `ye` | Copy to end of current word |
| `y$` | Copy to end of line |
| `y0` | Copy to start of line |
| `ygg` | Copy to start of file |
| `yG` | Copy to end of file |
| `3yy` | Copy 3 lines |
| `p` | Paste AFTER cursor / below current line |
| `P` | Paste BEFORE cursor / above current line |
| `"*p` | Paste from system clipboard |
| `"+y` | Copy to system clipboard |

### 7.3 Change (Delete + Insert)

| Key | Description |
|-----|-------------|
| `cc` | Change (replace) entire line |
| `cw` | Change word |
| `ce` | Change to end of word |
| `c$` | Change to end of line |
| `ci"` | Change inside `"..."` |
| `ca"` | Change around `"..."` (includes the quotes) |
| `ci(` | Change inside `(...)` |
| `cit` | Change inside HTML/XML tag |
| `r<c>` | Replace single character under cursor with `c` (stays in NORMAL mode) |
| `R` | Replace mode (overwrites text until Esc) |

### 7.4 Undo / Redo

| Key | Description |
|-----|-------------|
| `u` | Undo |
| `U` | Undo all latest changes on one line |
| `Ctrl+R` | Redo |
| `.` | Repeat last change |

---

## 8. Visual Mode — Selecting text

| Key | Description |
|-----|-------------|
| `v` | Visual mode (character wise) |
| `V` | Visual Line mode |
| `Ctrl+V` | Visual Block mode (rectangular selection) |
| `gv` | Reselect previous visual selection |
| `o` | Move cursor to other end of selection |

**After selecting text:**

| Key | Description |
|-----|-------------|
| `d` | Delete (cut) selection |
| `y` | Yank (copy) selection |
| `c` | Change selection |
| `>` | Indent right |
| `<` | Outdent left |
| `~` | Toggle case |
| `U` | Uppercase |
| `u` | Lowercase |
| `=` | Auto-indent |

**Visual Block (Ctrl+V) — Multi-line editing:**

```
Add # to the beginning of multiple lines (commenting):
1. Ctrl+V to start visual block
2. Select lines using j/k
3. I (Shift+i) to Insert at the start of block
4. Type #
5. Esc → Vim adds # to all selected lines

Remove # from multiple lines:
1. Ctrl+V
2. Select the # characters
3. d → Delete
```

---

## 9. Search and Replace

### 9.1 Search

```
/pattern        Search forward
?pattern        Search backward
n               Next match (same direction)
N               Previous match (opposite direction)
*               Search forward for word under cursor
#               Search backward for word under cursor
g*              Like *, but matches partial words

" Search Examples:
/error          Search "error"
/\<error\>      Exact match for "error" (won't match "errors")
/error\c        Case-insensitive search (\c)
/error\C        Case-sensitive search (\C)
/er.*or         Regex: er...or
```

### 9.2 Substitute (:s)

```
:[range]s/pattern/replacement/[flags]

" Simple substitution:
:s/old/new          Replace first occurrence in current line
:s/old/new/g        Replace all in current line (g = global)
:s/old/new/gi       Case-insensitive
:s/old/new/gc       Confirm each replacement (c = confirm)

" Ranges:
:%s/old/new/g       Replace all in file (% = whole file)
:1,10s/old/new/g    Replace in lines 1-10
:.,$s/old/new/g     From current line to end of file
:'<,'>s/old/new/g   Within visual selection

" Flags:
g       Global (all matches in a line)
i       Case-insensitive
c       Confirm
e       Don't throw error if no match found
n       Count matches without substituting

" Practical Examples:
:%s/localhost/example.com/g         " Replace globally
:%s/\s\+$//g                        " Remove trailing whitespaces
:%s/\t/    /g                       " Convert tabs to 4 spaces
:%s/http:/https:/gc                 " Replace with confirmation

" Advanced Regex:
:%s/\(foo\)\(bar\)/\2\1/g           " Swap "foobar" → "barfoo"
:%s/\v(\w+)\s+(\w+)/\2 \1/g        " \v = very magic (less escaping needed)
```

---

## 10. Command-Line Mode (:)

```vim
" ── FILE OPERATIONS ──────────────────────────
:w                  " Write (save)
:w filename         " Save as new filename
:r filename         " Read file and insert below cursor
:r !command         " Insert output of shell command

" ── LINE OPERATIONS ──────────────────────────
:d                  " Delete current line
:10d                " Delete line 10
:10,20d             " Delete lines 10-20
:m 25               " Move current line to after line 25
:10,20m 50          " Move lines 10-20 to after line 50
:t 25               " Copy (transfer) current line to line 25
:10,20t 50          " Copy lines 10-20 to line 50

" ── SHELL COMMANDS ───────────────────────────
:!ls -la            " Run shell command
:!npm run build     " Run npm build
:r !date            " Insert output of date
:.!sort             " Sort current line
:%!sort             " Sort whole file
:%!python3 -m json.tool   " Format JSON

" ── SET OPTIONS ──────────────────────────────
:set number         " Show line numbers
:set nonumber       " Hide line numbers
:set relativenumber " Relative line numbers
:set wrap           " Wrap long lines
:set nowrap         " Don't wrap lines
:set ignorecase     " Case-insensitive search
:set smartcase      " Smart case (case-sensitive if uppercase used)
:set hlsearch       " Highlight search results
:set nohlsearch     " Turn off highlight
:set incsearch      " Highlight while typing search
:set tabstop=4      " Tab width = 4
:set expandtab      " Convert tabs to spaces
:set autoindent     " Auto indent
:set paste          " Paste mode (disables auto-indent temporarily)
:set nopaste        " Disable paste mode
:set syntax=python  " Force syntax highlighting
:set filetype=json  " Force filetype

" Check option value
:set number?
:set tabstop?

" ── BUFFERS ──────────────────────────────────
:ls                 " List open buffers
:b2                 " Switch to buffer 2
:bn                 " Next buffer
:bp                 " Previous buffer
:bd                 " Delete (close) current buffer

" ── WINDOWS (SPLIT) ──────────────────────────
:sp filename        " Open file in horizontal split
:vsp filename       " Open file in vertical split
:sp                 " Horizontal split of current file
:vsp                " Vertical split of current file
" Window navigation: Ctrl+W then h/j/k/l
" Ctrl+W then w : cycle windows
" Ctrl+W then = : equalize sizes
" Ctrl+W then _ : maximize height
" Ctrl+W then | : maximize width
:close              " Close current window
:only               " Close all other windows

" ── TABS ─────────────────────────────────────
:tabnew filename    " Open file in new tab
:tabn               " Next tab (or gt)
:tabp               " Previous tab (or gT)
:tabclose           " Close current tab
:tabs               " List tabs
```

---

## 11. Macros — Automation

```
Recording a macro:
q<letter>       Start recording into register <letter> (a-z)
  ... perform editing steps ...
q               Stop recording

Running a macro:
@<letter>       Execute macro once
@@              Repeat last executed macro
10@a            Execute macro 'a' 10 times

Example:
Macro to delete trailing spaces on a line and move to next:
  qa             Record to 'a'
  $              Go to end of line
  ge             Go to end of last word
  l              Move right one char
  D              Delete to end of line
  j0             Move down, go to start
  q              Stop recording
  100@a          Run 100 times
```

---

## 12. Marks — Bookmarks

```
m<letter>       Create mark at cursor (a-z: local to file, A-Z: global across files)
`<letter>       Jump to mark (exact line and column)
'<letter>       Jump to mark (start of the line)
``              Jump back to position before last jump
''              Jump back to line before last jump
`.              Jump to position of last change
'^              Jump to position of last insert
:marks          View all marks
```

---

## 13. ~/.vimrc Configuration

```vim
" ~/.vimrc - Basic Vim configuration
" Uncomment lines to activate

" ── DISPLAY ──────────────────────────────────
set number              " Show line numbers
set relativenumber      " Relative line numbers
set cursorline          " Highlight current line
set showcmd             " Show incomplete commands
set showmatch           " Highlight matching brackets
set ruler               " Show cursor position
set laststatus=2        " Always show status bar

" ── SEARCH ───────────────────────────────────
set hlsearch            " Highlight search matches
set incsearch           " Incremental search
set ignorecase          " Case insensitive
set smartcase           " Case sensitive if uppercase is used

" ── INDENTATION ──────────────────────────────
set tabstop=2           " Tabs equal 2 spaces
set shiftwidth=2        " Indentation level equals 2 spaces
set expandtab           " Convert tabs to spaces
set autoindent          " Auto indent new lines
set smartindent         " Smart indentation

" ── EDITOR SETTINGS ──────────────────────────
set encoding=utf-8      " UTF-8 encoding
set fileencoding=utf-8
set history=1000        " Keep 1000 lines of command history
set undolevels=1000     " Max number of undo steps
set nobackup            " Don't create backup files
set noswapfile          " Don't create swap files
set clipboard=unnamed   " Use system clipboard
set backspace=indent,eol,start  " Make backspace work normally
set mouse=a             " Enable mouse support

" ── SYNTAX ───────────────────────────────────
syntax on               " Enable syntax highlighting
filetype plugin indent on

" ── KEY MAPPINGS ─────────────────────────────
" Use jj to exit insert mode
inoremap jj <Esc>

" Set leader key to space
let mapleader = " "

" Quick save
nnoremap <leader>w :w<CR>

" Clear search highlighting
nnoremap <leader>h :nohlsearch<CR>

" Window navigation shortcuts
nnoremap <C-h> <C-w>h
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l

" Keep selection after indenting
vnoremap < <gv
vnoremap > >gv

" Remove trailing whitespaces mapped to leader+t
nnoremap <leader>t :%s/\s\+$//<CR>:nohlsearch<CR>

" Color schemes
set t_Co=256
colorscheme desert      " Try: desert, molokai, elflord
```

---

## 14. Text Objects — Smart Editing

```
Structure: [operator][a|i][object]
  a = around (includes whitespace or delimiters)
  i = inner (excludes whitespace or delimiters)

Objects:
  w   = word
  W   = WORD
  s   = sentence
  p   = paragraph
  "   = inside "..."
  '   = inside '...'
  `   = inside `...`
  (   = inside (...)
  )   = inside (...)
  [   = inside [...]
  {   = inside {...}
  <   = inside <...>
  t   = HTML/XML tag

Examples:
  diw   = delete inner word (leaves surrounding spaces)
  daw   = delete around word (deletes trailing space)
  di"   = delete inside quotes
  da"   = delete quotes and everything inside
  ci(   = change inside parentheses
  yit   = yank (copy) inside HTML tag
  dat   = delete around HTML tag
  vip   = visually select inner paragraph
```

---

## 15. Most Used Commands — Quick Reference

```
" ── NAVIGATION ───────────────────────────
gg / G          Top / bottom of file
0 / $           Start / end of line
w / b           Next / previous word
Ctrl+D/U        Half page down / up
%               Jump matching bracket

" ── EDIT ─────────────────────────────────
dd / yy / p     Cut / Copy / Paste line
u / Ctrl+R      Undo / Redo
.               Repeat last action
ciw             Change word
A               Append at end of line
o               Open new line below

" ── SEARCH ───────────────────────────────
/pattern        Search
n / N           Next / previous match
:%s/old/new/g   Replace all
*               Search word under cursor

" ── SAVE / QUIT ──────────────────────────
:w              Save
:wq or ZZ       Save and quit
:q!             Quit without saving
```

---

*Back to: [08-linux-vps.en.md](./08-linux-vps.en.md)*

# ⌨️ Vim - Từ Cơ Bản Đến Nâng Cao

> Vim 8.x / Neovim | Cập nhật: 2026-04-17

---

## 1. Vim là gì?

Vim (Vi IMproved) là text editor mạnh mẽ chạy trong terminal, không thể thiếu khi làm việc với VPS/server vì không có GUI.

---

## 2. Cài đặt

```bash
sudo apt install vim -y         # Ubuntu/Debian
sudo yum install vim -y         # CentOS/RHEL
sudo pacman -S vim              # Arch Linux
brew install vim                # macOS
```

---

## 3. Các Mode trong Vim

```
┌─────────────────────────────────────────────────┐
│                   NORMAL MODE                    │
│         (Mặc định khi mở file)                   │
│                                                  │
│   i / a / o / I / A / O                          │
│         │                                        │
│         ▼                                        │
│   INSERT MODE        v / V / Ctrl+V              │
│   (Nhập văn bản)     │                           │
│         │            ▼                           │
│         Esc     VISUAL MODE                      │
│                 (Chọn text)                       │
│                      │                           │
│                      Esc                         │
│                                                  │
│   : (dấu hai chấm)                               │
│         │                                        │
│         ▼                                        │
│   COMMAND-LINE MODE                              │
│   (:w, :q, :wq...)                               │
└─────────────────────────────────────────────────┘
```

> **Nguyên tắc vàng**: Luôn bắt đầu từ NORMAL mode. `Esc` = về NORMAL mode.

---

## 4. Mở và Thoát Vim

```bash
vim file.txt          # Mở file (tạo mới nếu chưa có)
vim                   # Mở vim không có file
vim +10 file.txt      # Mở và nhảy đến dòng 10
vim +/pattern file    # Mở và tìm kiếm pattern
vim -R file.txt       # Mở read-only
vim -d file1 file2    # Diff mode (so sánh 2 file)

# Thoát (trong NORMAL mode, gõ :)
:q                    # Thoát (nếu không có thay đổi)
:q!                   # Thoát KHÔNG lưu (bỏ thay đổi)
:w                    # Lưu (write)
:wq                   # Lưu và thoát
:x                    # Lưu và thoát (chỉ lưu nếu có thay đổi)
:w!                   # Force lưu (ngay cả file read-only)
:wq!                  # Force lưu và thoát
ZZ                    # = :wq (shortcut)
ZQ                    # = :q! (shortcut)
:w newfile.txt        # Lưu thành file mới
:wa                   # Lưu tất cả buffers
:qa                   # Thoát tất cả buffers
:qa!                  # Force thoát tất cả
```

---

## 5. Di chuyển (NORMAL mode)

### 5.1 Di chuyển cơ bản

```
h ← j ↓ k ↑ l →

Ghi nhớ:
  h = lùi (trái)
  j = xuống (hình chữ j có đuôi chỉ xuống)
  k = lên
  l = tiến (phải)
```

### 5.2 Di chuyển theo từ

| Phím | Mô tả |
|------|-------|
| `w` | Tiến đến đầu từ tiếp theo (word) |
| `W` | Tiến đến đầu WORD tiếp theo (bỏ qua punctuation) |
| `b` | Lùi về đầu từ hiện tại/trước |
| `B` | Lùi về đầu WORD hiện tại/trước |
| `e` | Tiến đến cuối từ hiện tại/tiếp theo |
| `E` | Tiến đến cuối WORD hiện tại/tiếp theo |
| `ge` | Lùi về cuối từ trước |

### 5.3 Di chuyển theo dòng

| Phím | Mô tả |
|------|-------|
| `0` | Đầu dòng (cột 0) |
| `^` | Ký tự đầu tiên không phải space |
| `$` | Cuối dòng |
| `g_` | Ký tự cuối không phải space |

### 5.4 Di chuyển theo trang / file

| Phím | Mô tả |
|------|-------|
| `gg` | Đầu file |
| `G` | Cuối file |
| `50G` hoặc `:50` | Đến dòng 50 |
| `Ctrl+F` | Cuộn xuống 1 trang (Forward) |
| `Ctrl+B` | Cuộn lên 1 trang (Backward) |
| `Ctrl+D` | Cuộn xuống nửa trang (Down) |
| `Ctrl+U` | Cuộn lên nửa trang (Up) |
| `H` | Di chuyển đến dòng đầu màn hình (High) |
| `M` | Di chuyển đến dòng giữa màn hình (Middle) |
| `L` | Di chuyển đến dòng cuối màn hình (Low) |
| `zz` | Center màn hình vào dòng hiện tại |
| `zt` | Đưa dòng hiện tại lên đầu màn hình |
| `zb` | Đưa dòng hiện tại xuống cuối màn hình |

### 5.5 Di chuyển trong màn hình

| Phím | Mô tả |
|------|-------|
| `f<c>` | Tìm ký tự `c` tiếp theo trong dòng (Find) |
| `F<c>` | Tìm ký tự `c` trước trong dòng |
| `t<c>` | Di chuyển đến trước ký tự `c` (Till) |
| `T<c>` | Di chuyển đến sau ký tự `c` (ngược) |
| `;` | Lặp lại f/F/t/T tiếp theo |
| `,` | Lặp lại f/F/t/T ngược lại |
| `%` | Nhảy đến bracket matching: `() [] {}` |

---

## 6. Insert Mode — Các cách vào

| Phím | Mô tả |
|------|-------|
| `i` | Insert trước cursor |
| `I` | Insert đầu dòng (sau space đầu) |
| `a` | Append sau cursor |
| `A` | Append cuối dòng |
| `o` | Tạo dòng mới bên DƯỚI và vào insert |
| `O` | Tạo dòng mới bên TRÊN và vào insert |
| `s` | Xóa ký tự hiện tại rồi vào insert |
| `S` | Xóa cả dòng rồi vào insert |
| `C` | Xóa từ cursor đến cuối dòng rồi vào insert |
| `gi` | Vào insert tại vị trí insert lần cuối |

---

## 7. Chỉnh sửa (NORMAL mode)

### 7.1 Xóa (Delete = Cut)

| Phím | Mô tả |
|------|-------|
| `x` | Xóa ký tự tại cursor |
| `X` | Xóa ký tự trước cursor |
| `dd` | Xóa (cut) cả dòng |
| `D` | Xóa từ cursor đến cuối dòng |
| `dw` | Xóa từ cursor đến đầu từ tiếp theo |
| `de` | Xóa từ cursor đến cuối từ |
| `d$` | Xóa từ cursor đến cuối dòng |
| `d0` | Xóa từ cursor đến đầu dòng |
| `dgg` | Xóa từ cursor đến đầu file |
| `dG` | Xóa từ cursor đến cuối file |
| `3dd` | Xóa 3 dòng |
| `d2w` | Xóa 2 từ |

### 7.2 Sao chép / Dán (Yank / Paste)

| Phím | Mô tả |
|------|-------|
| `yy` | Copy (yank) cả dòng |
| `Y` | Copy cả dòng (= yy) |
| `yw` | Copy từ cursor đến đầu từ tiếp theo |
| `ye` | Copy đến cuối từ |
| `y$` | Copy đến cuối dòng |
| `y0` | Copy đến đầu dòng |
| `ygg` | Copy từ cursor đến đầu file |
| `yG` | Copy từ cursor đến cuối file |
| `3yy` | Copy 3 dòng |
| `p` | Dán SAU cursor / dòng hiện tại |
| `P` | Dán TRƯỚC cursor / dòng hiện tại |
| `"*p` | Dán từ system clipboard |
| `"+y` | Copy vào system clipboard |

### 7.3 Thay đổi (Change = Delete + Insert)

| Phím | Mô tả |
|------|-------|
| `cc` | Xóa cả dòng, vào insert |
| `cw` | Xóa đến đầu từ tiếp theo, vào insert |
| `ce` | Xóa đến cuối từ, vào insert |
| `c$` | Xóa đến cuối dòng, vào insert |
| `ci"` | Xóa nội dung trong `"..."`, vào insert (inner) |
| `ca"` | Xóa cả `"..."` kể cả dấu ngoặc, vào insert (around) |
| `ci(` | Xóa nội dung trong `(...)` |
| `cit` | Xóa nội dung trong HTML tag |
| `r<c>` | Thay ký tự hiện tại bằng `c` (không vào insert) |
| `R` | Replace mode (ghi đè liên tục) |

### 7.4 Undo / Redo

| Phím | Mô tả |
|------|-------|
| `u` | Undo |
| `U` | Undo toàn bộ thay đổi trên dòng |
| `Ctrl+R` | Redo |
| `.` | Lặp lại thay đổi cuối cùng |

---

## 8. Visual Mode — Chọn text

| Phím | Mô tả |
|------|-------|
| `v` | Visual mode (character) |
| `V` | Visual Line mode (chọn cả dòng) |
| `Ctrl+V` | Visual Block mode (chọn hình chữ nhật) |
| `gv` | Chọn lại vùng visual trước đó |
| `o` | Di chuyển đến đầu kia của selection |

**Sau khi chọn:**

| Phím | Mô tả |
|------|-------|
| `d` | Xóa (cut) vùng chọn |
| `y` | Copy vùng chọn |
| `c` | Xóa vùng chọn và vào insert |
| `>` | Indent (thụt vào phải) |
| `<` | Outdent (thụt ra trái) |
| `~` | Toggle case |
| `U` | Uppercase |
| `u` | Lowercase |
| `=` | Auto-indent |

**Visual Block (Ctrl+V) — Chỉnh sửa nhiều dòng cùng lúc:**

```
Thêm # vào đầu nhiều dòng (comment):
1. Ctrl+V để bắt đầu visual block
2. Chọn các dòng bằng j/k
3. I (Insert ở đầu block)
4. Gõ #
5. Esc → Vim sẽ thêm # vào tất cả dòng đã chọn

Xóa # ở đầu nhiều dòng:
1. Ctrl+V
2. Chọn ký tự # trên các dòng
3. d → Xóa
```

---

## 9. Tìm kiếm và Thay thế

### 9.1 Tìm kiếm

```
/pattern        Tìm tiếp theo (forward)
?pattern        Tìm trước đó (backward)
n               Kết quả tiếp theo (cùng hướng)
N               Kết quả trước (ngược hướng)
*               Tìm từ dưới cursor tiếp theo (forward)
#               Tìm từ dưới cursor trước đó (backward)
g*              Tìm tương tự * nhưng khớp một phần

" Ví dụ tìm kiếm:
/error          Tìm "error"
/\<error\>      Tìm chính xác từ "error" (không khớp "errors")
/error\c        Case-insensitive (\c)
/error\C        Case-sensitive (\C)
/er.*or         Regex: er...or
```

### 9.2 Thay thế (:substitute)

```
:[range]s/pattern/replacement/[flags]

" Thay thế đơn giản:
:s/old/new          Thay lần đầu tiên trong dòng hiện tại
:s/old/new/g        Thay tất cả trong dòng hiện tại (g = global)
:s/old/new/gi       Case-insensitive
:s/old/new/gc       Hỏi xác nhận từng lần (c = confirm)

" Range:
:%s/old/new/g       Thay tất cả trong file (% = toàn file)
:1,10s/old/new/g    Thay trong dòng 1-10
:.,$s/old/new/g     Từ dòng hiện tại đến cuối file
:'<,'>s/old/new/g   Trong vùng visual đã chọn

" Flags:
g       Global (tất cả trong dòng)
i       Case-insensitive
c       Confirm (hỏi từng lần)
e       Không báo lỗi nếu không tìm thấy
n       Đếm số lần match (không thay)

" Ví dụ thực tế:
:%s/localhost/example.com/g         " Thay toàn file
:%s/\s\+$//g                        " Xóa trailing spaces
:%s/\t/    /g                       " Tab → 4 spaces
:%s/http:/https:/gc                 " Thay với xác nhận

" Regex nâng cao:
:%s/\(foo\)\(bar\)/\2\1/g           " Swap "foobar" → "barfoo"
:%s/\v(\w+)\s+(\w+)/\2 \1/g        " \v = very magic (ít escape hơn)
```

---

## 10. Command-Line Mode (:)

```vim
" ── FILE OPERATIONS ──────────────────────────
:w                  " Lưu
:w filename         " Lưu thành tên mới
:r filename         " Đọc file và chèn vào dưới cursor
:r !command         " Chèn output của command vào

" ── LINE OPERATIONS ──────────────────────────
:d                  " Xóa dòng hiện tại
:10d                " Xóa dòng 10
:10,20d             " Xóa dòng 10-20
:m 25               " Di chuyển dòng hiện tại xuống dòng 25
:10,20m 50          " Di chuyển dòng 10-20 đến sau dòng 50
:t 25               " Copy dòng hiện tại xuống dòng 25
:10,20t 50          " Copy dòng 10-20 đến sau dòng 50

" ── SHELL COMMANDS ───────────────────────────
:!ls -la            " Chạy lệnh shell
:!npm run build     " Chạy npm build
:r !date            " Chèn output của date vào file
:.!sort             " Sort dòng hiện tại
:%!sort             " Sort toàn file
:%!python3 -m json.tool   " Format JSON

" ── SET OPTIONS ──────────────────────────────
:set number         " Hiện số dòng
:set nonumber       " Tắt số dòng
:set relativenumber " Số dòng tương đối
:set wrap           " Wrap dài
:set nowrap         " Không wrap
:set ignorecase     " Tìm kiếm case-insensitive
:set smartcase      " Tự động detect case
:set hlsearch       " Highlight search results
:set nohlsearch     " Tắt highlight
:set incsearch      " Highlight khi đang gõ search
:set tabstop=4      " Tab = 4 spaces
:set expandtab      " Tab → spaces
:set autoindent     " Auto indent
:set paste          " Paste mode (tắt auto-indent khi paste)
:set nopaste        " Tắt paste mode
:set syntax=python  " Syntax highlighting
:set filetype=json  " Filetype

" Xem giá trị option
:set number?
:set tabstop?

" ── BUFFERS ──────────────────────────────────
:ls                 " Liệt kê buffers đang mở
:b2                 " Switch sang buffer 2
:bn                 " Buffer tiếp theo (next)
:bp                 " Buffer trước (previous)
:bd                 " Đóng buffer hiện tại (buffer delete)

" ── WINDOWS (SPLIT) ──────────────────────────
:sp filename        " Mở file trong horizontal split
:vsp filename       " Mở file trong vertical split
:sp                 " Horizontal split cùng file
:vsp                " Vertical split cùng file
" Di chuyển giữa windows: Ctrl+W + h/j/k/l
" Ctrl+W + w : next window
" Ctrl+W + = : cân bằng kích thước
" Ctrl+W + _ : maximize height
" Ctrl+W + | : maximize width
:close              " Đóng window hiện tại
:only               " Đóng tất cả windows khác

" ── TABS ─────────────────────────────────────
:tabnew filename    " Mở file trong tab mới
:tabn               " Tab tiếp theo (hoặc gt)
:tabp               " Tab trước (hoặc gT)
:tabclose           " Đóng tab
:tabs               " Liệt kê tabs
```

---

## 11. Macros — Tự động hóa thao tác lặp

```
Ghi macro:
q<letter>       Bắt đầu ghi vào register <letter> (a-z)
  ... thực hiện các thao tác ...
q               Dừng ghi

Chạy macro:
@<letter>       Chạy macro một lần
@@              Chạy lại macro lần cuối
10@a            Chạy macro 'a' 10 lần

Ví dụ:
Macro xóa trailing spaces trên dòng:
  qa             Ghi vào register 'a'
  $              Đến cuối dòng
  gelD           Xóa trailing spaces
  j0             Xuống dòng, về đầu
  q              Dừng ghi
  100@a          Chạy 100 lần
```

---

## 12. Marks — Đánh dấu vị trí

```
m<letter>       Đặt mark tại cursor (a-z: local, A-Z: global)
`<letter>       Nhảy đến mark (exact position)
'<letter>       Nhảy đến đầu dòng chứa mark
``              Nhảy lại vị trí trước khi jump
''              Nhảy lại đầu dòng trước khi jump
`.              Vị trí thay đổi cuối cùng
'^              Vị trí insert cuối cùng
:marks          Xem tất cả marks
```

---

## 13. Cấu hình ~/.vimrc

```vim
" ~/.vimrc - Cấu hình Vim cơ bản
" Bỏ comment (#) để kích hoạt

" ── HIỂN THỊ ─────────────────────────────────
set number              " Hiện số dòng
set relativenumber      " Số dòng tương đối
set cursorline          " Highlight dòng hiện tại
set showcmd             " Hiện command đang gõ
set showmatch           " Highlight bracket matching
set ruler               " Hiện vị trí cursor
set laststatus=2        " Luôn hiện status bar

" ── TÌM KIẾM ─────────────────────────────────
set hlsearch            " Highlight kết quả
set incsearch           " Highlight khi đang gõ
set ignorecase          " Case-insensitive
set smartcase           " Smart case (uppercase → case-sensitive)

" ── INDENT ───────────────────────────────────
set tabstop=2           " Tab = 2 spaces
set shiftwidth=2        " Indent = 2 spaces
set expandtab           " Tab → spaces
set autoindent          " Tự động indent
set smartindent         " Smart indent

" ── EDITOR ───────────────────────────────────
set encoding=utf-8      " UTF-8
set fileencoding=utf-8
set history=1000        " Lịch sử command
set undolevels=1000     " Số lần undo
set nobackup            " Không tạo file backup
set noswapfile          " Không tạo swap file
set clipboard=unnamed   " Dùng system clipboard
set backspace=indent,eol,start  " Backspace hoạt động bình thường
set mouse=a             " Hỗ trợ mouse

" ── SYNTAX ───────────────────────────────────
syntax on               " Syntax highlighting
filetype plugin indent on

" ── KEY MAPPINGS ─────────────────────────────
" Dùng jj thay cho Esc
inoremap jj <Esc>

" Leader key
let mapleader = " "     " Space làm leader key

" Lưu nhanh
nnoremap <leader>w :w<CR>

" Tắt highlight sau search
nnoremap <leader>h :nohlsearch<CR>

" Di chuyển giữa windows
nnoremap <C-h> <C-w>h
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l

" Thụt/bỏ thụt lề
vnoremap < <gv
vnoremap > >gv

" Xóa trailing whitespace
nnoremap <leader>t :%s/\s\+$//<CR>:nohlsearch<CR>

" Colors
set t_Co=256
colorscheme desert      " desert, molokai, solarized...
```

---

## 14. Text Objects — Thao tác thông minh

```
Cấu trúc: [operator][a|i][object]
  a = around (bao gồm delimiter)
  i = inner (không bao gồm delimiter)

Objects:
  w   = word
  W   = WORD
  s   = sentence
  p   = paragraph
  "   = trong dấu "..."
  '   = trong dấu '...'
  `   = trong dấu `...`
  (   = trong dấu (...)
  )   = trong dấu (...)
  [   = trong dấu [...]
  {   = trong dấu {...}
  <   = trong dấu <...>
  t   = HTML/XML tag

Ví dụ:
  diw   = xóa từ dưới cursor (không xóa khoảng trắng xung quanh)
  daw   = xóa từ dưới cursor (kèm khoảng trắng)
  di"   = xóa nội dung trong ""
  da"   = xóa cả "" kể cả dấu ngoặc
  ci(   = thay nội dung trong ()
  yit   = copy nội dung trong HTML tag
  dat   = xóa cả HTML tag
  vip   = chọn paragraph
```

---

## 15. Lệnh Hay Dùng Nhất — Quick Reference

```
" ── NAVIGATION ───────────────────────────
gg / G          Đầu / cuối file
0 / $           Đầu / cuối dòng
w / b           Từ tiếp/trước
Ctrl+D/U        Nửa trang
%               Jump bracket

" ── EDIT ─────────────────────────────────
dd / yy / p     Cut / Copy / Paste dòng
u / Ctrl+R      Undo / Redo
.               Lặp lại thao tác cuối
ciw             Thay từ dưới cursor
A               Append cuối dòng
o               Dòng mới bên dưới

" ── SEARCH ───────────────────────────────
/pattern        Tìm
n / N           Tiếp / trước
:%s/old/new/g   Thay tất cả
*               Tìm từ dưới cursor

" ── SAVE / QUIT ──────────────────────────
:w              Lưu
:wq hoặc ZZ     Lưu và thoát
:q!             Thoát không lưu
```

---

*Quay lại: [08-linux-vps.vi.md](./08-linux-vps.vi.md)*

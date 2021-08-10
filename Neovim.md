# Neovim cheat sheet

Most important command: `:help` or `<F1>` in normal mode. Abuse it. `:help
helphelp` is also very useful.`:help word<Tab>` to search through some
options, this is explained in detail in the `helphelp` section of the
`help`. Use `<C-]>` to follow a link in the help, `<C-t>` to go back. All vim
options, functions, features, built-in plugins are documented.

## Lua configuration

Check out [this awesome guide](https://github.com/nanotee/nvim-lua-guide).

## Moving the view

| map | where |
| -- | -- |
| `<C-f>` | screen down |
| `<C-b>` | screen up |
| `<C-d>` | half a screen down |
| `<C-u>` | half a screen up |

## Searching

| map | what |
| -- | -- |
| `/text<CR>` | search for `text` in the buffer, downwards |
| `?text<CR>` | search for `text` in the buffer, upwards |
| `*` | search for the word under the cursor in the buffer, downwards |
| `#` | search for the word under the cursor in the buffer, upwards |
| `n` | next occurence of search |
| `N` | previous occurence of search |

## Buffers

| map | what |
| -- | -- |
| `:bn` | next buffer |
| `:bp` | previous buffer |
| `:bd` | close buffer |

## Windows

| map | what |
| -- | -- |
| `<C-w>s` | split horizontal |
| `<C-w>v` | split vertical |
| `<C-w>h` | move left |
| `<C-w>j` | move down |
| `<C-w>k` | move up |
| `<C-w>l` | move right |
| `<C-w>q` | close |
| `<C-w>o` | close all others |

## Motions

| map | go to… |
| -- | -- |
| `w` | next word |
| `W` | next WORD |
| `b` | previous word |
| `B` | previous WORD |
| `e` | end of word |
| `E` | end of WORD |
| `f*` | next `*` on the line |
| `t*` | before next `*` on the line |
| `F*` | previous `*` on the line |
| `T*` | after previous `*` on the line |
| `^` | beginning of line (after white space) |
| `0` | beginning of line (before white space) |
| `$` | end of line |
| `n` | next occurence of search |
| `N` | previous occurence of search |
| `gg` | beginning of file |
| `G` | end of file |
| `#G` | line `#` |
| `'*` | mark `*` |

Use a number before to repeat the motion; for example: `3E` goes to the end of the third WORD after the cursor.

## Text objects

| map | what |
| -- | -- |
| `iw` | inner word |
| `aw` | outer word |
| `iW` | inner WORD |
| `i(` | inner parentheses |
| `i[` | inner brackets |
| `i{` | inner butterflies |
| `ip` | inner paragraph |

`i*` is always inner, `a*` is always outer. You can also use numbers before a text object.

Examples:

`daw` deletes the word under the cursor.

Given a text that looks like this: `ft_salut(NULL, ft_mabite("est très grande"))` with the cursor on `è`. You could type `c2i(` to get to this state: `ft_salut()` in insert mode, with the cursor inside the parentheses.

## Operators

| map | action |
| -- | -- |
| `d` | delete |
| `c` | change |
| `y` | yank |
| `>` | indent |
| `<` | dedent |
| `g~` | swap case |

They are combined them with text-objects or motions. If you repeat the operator rather than give a text-object or motion, the operator will act line-wise. Use a number before to repeat the operator.

For example, `3>>` will indent 3 lines; `"+yG` will copy lines until the end of the file into the clipboard; `ci(` will delete the text inside the parentheses where the cursor is and enter insert mode.

## Enter insert mode

| map | where |
| -- | -- |
| `a` | after cursor |
| `i` | before cursor |
| `A` | end of line |
| `I` | start of line |
| `o` | next line |
| `O` | previous line |

## Insert mode

| map | what |
| -- | -- |
| `<C-r>+` | paste content of register `+` |
| `<C-t>` | indent |
| `<C-d>` | dedent |
| `<C-p>` | previous completion |
| `<C-n>` | next completion |

## Insert mode, Command mode, Shell

| map | what |
| -- | -- |
| `<C-h>` | deletes the last char |
| `<C-w>` | deletes the last word |
| `<C-u>` | deletes the insertion or line |

## Enter visual

| map | how |
| -- | -- |
| `v` | char |
| `V` | line |
| `<C-v>` | block |

## More advanced stuff

### Registers

When you use the `d`, `c` or `y` operator, the deleted, changed or yanked text
goes into a register. If you don't specify any, the unnamed register is
used.

When you use `p` or `P`, the pasted text comes from a register. When not
specified, the unnamed register is used.

To specify a register, the `"` command is used, then press the key of the
register you want to access. For example, `"rdd` will delete the current line
and put its content into the `r` register. You can then paste it somewhere by
typing `"rp`.

The unnamed register is `"`. The operating system's clipboard is `+`.

### Marks

Marks are "bookmarks". You can set a mark with `m`. You can go to the beginning of the line which is marked with `'`. You can go to the char which is marked with `\``. As for registers, marks are named.

| map | action |
| -- | -- |
| `m*` | set mark named `*` |
| `'*` | go to line marked `*` |
| `\`*` | go to char marked `*` |

For example, `ma` sets a mark named `a`. I can then move around and do stuff elsewhere and return to the precise char marked by typing `\`a`.

Lower case marks (`a`, `b`, etc.) are local to the buffer. Upper case marks (`A`, `B`, etc.) are global. This means you can go to a global mark even if it is in another buffer.

### Macros

Macros are a way to repeat actions automatically. They use the registers so you can make several, write and edit them by manipulating their registers.

| map | action |
| -- | -- |
| `q*` | start recording a macro in register `*` |
| `q` | stop recording -> register `*` contains the sequence of keys pressed during the recording |
| `@*` | read the register `*` and execute the keys in order |
| `@@` | execute the last executed register |

Example:

Record an insertion: `qaoprintf("salut");<Esc>q`. Now, the `a` register contains `oprintf("salut");^e`. Use the macro: `@a`. I have inserted the exact same line again! Woohoo! Now, you could `@@@@@@@@@@@@@@@@@@@@` and re-insert that same line again at will.

This example is of course not very useful but you can rapidly make some pretty big edits when you start getting used to using macros.

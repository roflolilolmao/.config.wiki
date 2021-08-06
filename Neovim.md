# Neovim cheat sheet

Most important command: `:help` or `\<F1>` in normal mode. Abuse it. `:help
helphelp` is also very useful.`:help word\<Tab>` to search through some
options, this is explained in detail in the `helphelp` section of the
`help`. Use `\<C-]>` to follow a link in the help, `\<C-t>` to go back. All vim
options, functions, features, built-in plugins are documented.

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

## Moving the view

| map | where |
| -- | -- |
| `\<C-f>` | screen down |
| `\<C-b>` | screen up |
| `\<C-d>` | half a screen down |
| `\<C-u>` | half a screen up |

## Buffers

| map | what |
| -- | -- |
| `:bn` | next buffer |
| `:bp` | previous buffer |

## Windows

| map | what |
| -- | -- |
| `\<C-w>s` | split horizontal |
| `\<C-w>v` | split vertical |
| `\<C-w>h` | move left |
| `\<C-w>j` | move down |
| `\<C-w>k` | move up |
| `\<C-w>l` | move right |
| `\<C-w>q` | close |
| `\<C-w>o` | close all others |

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
| `gg` | beginning of file |
| `G` | end of file |
| `#G` | line `#` |

## Operators

| map | action |
| -- | -- |
| `d` | delete |
| `c` | change |
| `y` | yank |
| `>` | indent |
| `<` | dedent |
| `g~` | swap case |

They are combined them with text-objects or motions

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
| `\<C-r>+` | paste content of register `+` |
| `\<C-t>` | indent |
| `\<C-d>` | dedent |
| `\<C-p>` | previous completion |
| `\<C-n>` | next completion |

## Insert mode, Command mode, Shell

| map | what |
| -- | -- |
| `\<C-h>` | deletes the last char |
| `\<C-w>` | deletes the last word |
| `\<C-u>` | deletes the insertion or line |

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

`i*` is always inner, `a*` is always outer.

Example: `diw` deletes the word under the cursor.

## Enter visual

| map | how |
| -- | -- |
| `v` | char |
| `V` | line |
| `\<C-v>` | block |

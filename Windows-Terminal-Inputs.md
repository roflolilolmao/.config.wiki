# Windows Terminal Inputs

Terminals handle input in a way that's not intuitive. Programs in the Windows
Terminal will not receive some inputs because of how terminals handle them. For
example, typing `<C-CR>` would send `<CR>` to the program running in the
terminal. The following escape sequences can be added in the terminal settings
to send the input regardless of the terminal's behavior:

```json
"actions":
[
  {
      "command":
      {
          "action": "sendInput",
          "input": "\u001b[27;2;13~"
      },
      "keys": "shift+enter",
      "name": ""
  },
  {
      "command":
      {
          "action": "sendInput",
          "input": "\u001b[27;5;13~"
      },
      "keys": "ctrl+enter",
      "name": ""
  }
]
```

Generally:

| output | input |
| -- | -- |
| \<C-x> | \u001b[27;5;X~ |
| \<S-x> | \u001b[27;2;X~ |
| \<C-S-x> | \u001b[??????~ |

Where `x` is the wanted char and `X` its ascii code.

Some resources regarding this:

- [ascii table](https://www.asciitable.com/)
- terminal
  - [escape sequences](https://github.com/microsoft/terminal/pull/8330)
  - [some illegible stuff](https://github.com/microsoft/terminal/issues/8931)
- escape sequences
  - [shift tab](https://unix.stackexchange.com/questions/238406/why-does-shift-tab-result-in-escape-in-the-terminal)
  - [ctrl-arrow](https://stackoverflow.com/questions/7767702/what-is-terminal-escape-sequence-for-ctrl-arrow-left-right-in-term-linu)
- terminfo
  - [wiki](https://en.wikipedia.org/wiki/Terminfo)
  - [man-terminfo](https://www.man7.org/linux/man-pages/man5/terminfo.5.html)
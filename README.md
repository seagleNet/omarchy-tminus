# tminus

An [Omarchy](https://omarchy.org/) bar widget for
[tminus](https://github.com/seagleNet/tminus) (`t-`), the terminal countdown
timer:

- **In the bar:** the newest running timer, including `--headless` ones that
  live only in the bar. Click to pause, scroll to add or take time. The final
  seconds pulse in the theme's urgent color.
- **In the popup:** every running timer with its controls, and a field to
  start a new one, with `t-`'s own completion.
- **With no timer running:** an hourglass that starts a pomodoro.

![The bar with a running timer](assets/bar.png)
![The bar in the final seconds](assets/bar-alert.png)

<img src="preview.png" alt="The popup with three running timers" width="380"> <img src="assets/popup-completion.png" alt="The popup completing t- options" width="380">

Listed on the
[Omarchy plugin marketplace](https://plugins.omarchy.org/plugin.html?id=seaglenet.tminus).
Requires tminus 0.4 or later
([install instructions](https://github.com/seagleNet/tminus#install)) on the
login shell's `PATH`, or the `command` setting pointing to it. The widget
looks `t-` up once and runs it from there: after moving it, restart the
shell.

## Install

```sh
omarchy plugin add https://github.com/seagleNet/omarchy-tminus --enable
omarchy restart shell
```

It goes beside the clock. Move it with
`omarchy bar move seaglenet.tminus --section right`. After
`omarchy plugin update seaglenet.tminus`, restart the shell again: until then
it keeps running the old code.

## Using it

| In the bar | |
|---|---|
| Left click | Pause or resume. Starts a waiting segment (`--confirm`), dismisses a finished timer. |
| Middle click | Next segment |
| Right click | The popup |
| Scroll | Add or take away `step` |
| Hover | Title, segment, what comes next, the timer's name |

In the popup:

- **Click a row** to show that timer in the bar until it ends.
- **− 1m +**, **pause**, **next** and **stop** control that timer.
- **`>_`** opens a bar-only timer in a terminal with its big clock and effects
  (`q` closes only the window), or focuses a timer's existing window.
- **The field** starts a new timer: `10m:tea`, `25m:work@nord 5m:break x4`,
  `@pomodoro -t "Deep work"`. Tab completes, Up and Down pick, Escape closes.
  A mistake shows under the field.

## Settings

Add settings to the widget's entry in `~/.config/omarchy/shell.json`. They
apply on save:

```json
{ "id": "seaglenet.tminus", "step": "5m", "start": "25m:work 5m:break x4 --notify" }
```

| Setting | Default | What it does |
|---|---|---|
| `command` | `t-` | The tminus binary, if it isn't on the `PATH` (e.g. `~/.cargo/bin/t-`). |
| `name` | | Follow and start only the timer with this name. Empty follows the newest. |
| `step` | `1m` | Time per scroll notch and per − / + click. |
| `start` | `@pomodoro` | What the hourglass and the popup's start button run (`t- <start> --headless`). `""` hides the widget while no timer runs. |

Good to know:

- Add the widget more than once to follow several named timers.
- Typed words go to `t-` as arguments, never to a shell. `--exec` still runs
  a shell command when the timer ends, as you.
- On a vertical bar it shows only the icon.

## Uninstall

```sh
omarchy plugin remove seaglenet.tminus
```

Running timers keep running. Stop them with `t- ctl stop --all`.

## Development

- `BarWidget.qml` holds the UI and the processes. `Logic.js` holds the pure
  logic, which `node --test tests` runs.
- To try a change, copy it over the installed plugin (symlinks are refused)
  and restart the shell. Saving alone keeps the old QML.

  ```sh
  cp -r BarWidget.qml Logic.js manifest.json i18n ~/.config/omarchy/plugins/seaglenet.tminus/
  omarchy restart shell
  ```

  Afterwards, run
  `git -C ~/.config/omarchy/plugins/seaglenet.tminus checkout -- .`, or
  `omarchy plugin update` refuses to run.
- Logs: `journalctl --user -t omarchy-shell`.
- Format with `/usr/lib/qt6/bin/qmlformat -i BarWidget.qml Logic.js`.

Checks CI runs on every push and pull request (qmllint needs Omarchy's shell
for the `qs.*` imports):

```sh
mkdir -p /tmp/imports && ln -sfn /usr/share/omarchy/shell /tmp/imports/qs
/usr/lib/qt6/bin/qmllint -I /tmp/imports BarWidget.qml Logic.js
node --test tests
```

A security workflow also runs Semgrep and zizmor.

## License

[MIT](LICENSE)

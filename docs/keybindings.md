[DSD Toolbox](../README.md) › [Documentation](README.md) › Key bindings

# Key bindings

dsdbox and dsdamp share one keyboard contract, so a person who has learned one app can use the other. Desktop windows follow the GNOME and Apple shortcuts, and the terminal puts the same actions on the keys a full-screen program already uses. Playback, copy and convert keep their own keys, and those keys do not reuse a shared one.

The apps do not change in this pull request. Each edit below is for a follow-up issue. Keys for a front end that is not built yet are the contract for when it is built.

## Where the keys are now

Read on 2026-12-19. dsdbox line numbers are the terminal and desktop sources. dsdamp's terminal UI and skin window are not written yet; the command line is.

### dsdbox terminal

Global handling is `apps/tui/src/app.rs`. Ctrl+C quits before anything else (line 139), including inside a dialog. The help overlay closes on any key (lines 144-146), so `q` there does not quit. With no dialog open: `q` quits (153), `?` and F1 open help (154), `1` to `5` jump in page order (155-157), and Tab moves between the page list and the page (159-162). Page order is Copy a disc, Convert, Upsample, Measure, Results (`apps/tui/src/model.rs` line 7). In the page list, arrows and `hjkl` move, Enter or Right enters the page, Home or `g` jumps to the first page, End or `G` to the last (165-178).

| Screen | Keys | Lines |
|---|---|---|
| Copy a disc | `t` source, `i` ISO file, `e` PS3 address, `o` output folder, `c` connect, `f` format, `a` area, arrows or `hjkl` move, Left or Right changes format or area on those rows only, Enter acts on the row, `y` starts the copy, `x` cancels it | `app.rs` 198-282 |
| Convert and Upsample | `a` add, `o` output folder, `p` or Right next preset, `P` previous preset, `s` or Enter start, `c` cancel, `r` retry, `x` clear finished rows, Delete or `d` remove the row, `e` show the error, Esc or Left back | `app.rs` 293-331 |
| Results | Enter or `o` opens the folder | `app.rs` 334-348 |
| Measure | `p`, Right, Up and Down all cycle the profile; Left and `h` leave the page; `v` cycles the converter; `r` or Enter runs; `x` or `c` cancels | `app.rs` 370-393 |
| PS3 dialog | Esc cancels, Tab or Up or Down switches field, Enter connects, the port takes digits | `app.rs` 422-450 |
| File browser | arrows, Home, End, Page Up and Page Down move; letters narrow the list; `/` or Tab types a path; Esc clears the filter, then closes; Space (when the filter is empty) or Insert marks; Ctrl+A marks all; Ctrl+U clears; Ctrl+O chooses the folder when picking output; Enter or Right opens or adds | `app.rs` 453-569 |
| Path field | arrows, Home, End, and the usual Ctrl+A, Ctrl+E, Ctrl+B, Ctrl+F, Ctrl+U, Ctrl+K, Ctrl+W, Ctrl+D editing | `apps/tui/src/lineedit.rs` 75-92 |

The help overlay (`apps/tui/src/ui.rs` 752-769) does not match the code. It says the browser uses `hjkl` (only arrows move), that `A` and `u` mark and clear (the code uses Ctrl+A and Ctrl+U), and that `c` chooses the output folder (the code uses Ctrl+O, line 516). The status line (204-276) is closer, and it still omits `y` for copy.

An unmerged theme change adds more keys, and its help text is still the old paragraph plus two lines. F1 help, F2 preferences, F3 view the focused row, F4 show the output name, F5 Copy a disc, F6 Upsample, F7 Convert, F8 Measure, F9 a page menu, F10 quit (`app.rs` in that change, `fkey`, about lines 545-564). `t` and `T` cycle the theme, except on Copy a disc where `t` still switches the source. In the two-panel layout, Tab switches panels, and Space or Insert marks. F8 in that map jumps to Measure. In Midnight Commander, F8 deletes.

### dsdbox desktop

`apps/tauri/ui/app.js` lines 49 and 71-74: Alt+1 to Alt+4 switch Copy a disc, Convert, Upsample and Measure. Results has no number. Ctrl or Cmd+O adds files, or opens an ISO on Copy a disc. Ctrl or Cmd+Shift+O chooses the output folder. There is no type-to-find. The same shortcuts are in `apps/tauri/NOTES.md` lines 34-35.

The macOS menu (`apps/tauri/src-tauri/src/main.rs` 307-321) has Add files, Choose output folder, and Quit. Linux and Windows have no menu, so they have no Ctrl+Q and no F1. There is no preferences shortcut. Buttons show a focus ring (`apps/tauri/ui/style.css` line 27). Queue rows are not a keyboard list, and a single queued file cannot be removed from the keyboard. A skip link is the first control (`apps/tauri/ui/index.html` line 13). No control sets an HTML access key; the Alt+number behaviour is only the `keydown` listener.

### dsdamp command line, and the plan

`dsdamp-cli play` reads a letter and Enter (`crates/dsdamp-cli/src/main.rs` 22-23 and 160-170, and the README): `p` or Space toggles pause, `s` stops, `n` is next, `b` is previous, `q` quits, Enter alone prints the position.

The terminal UI and the skin window are still to build ([dsdAmp issue 1](https://github.com/dsd-toolbox/dsdAmp/issues/1), [issue 56](https://github.com/dsd-toolbox/dsdAmp/issues/56)). Issue 56 promises the classic 2.x skin playlist keys. On that skin the transport row is `z` previous, `x` play, `c` pause, `v` stop, `b` next, with `r` repeat and `s` shuffle. `L` opens a file, Ctrl+L opens a location, Shift+L opens a directory, and Insert adds a directory. Arrows change volume and seek on the main window, and move the cursor in the playlist. Ctrl+O on that skin opens a playlist, which is not the platform Open command. Ctrl+V on that skin means stop after the current track, which is the platform Paste command.

## Shared keys

Ctrl below means Cmd on macOS and Ctrl on Linux and Windows. The sources for the desktop column are the [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/reference/keyboard.html) and the [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/keyboards). The terminal column follows keys people already use in a full-screen program: `q`, `?`, `/`, arrows, `hjkl`, and the Midnight Commander function keys where those keys still mean the same thing.

| Action | Desktop | Terminal |
|---|---|---|
| Quit | Ctrl+Q | `q` on the main screen; F10; Ctrl+C |
| Close this window | Ctrl+W | (one window: quit is the row above) |
| Help | F1 | `?` and F1 |
| Shortcut list | Ctrl+? | the same help overlay |
| Preferences | Ctrl+, | F2 |
| Open or add files | Ctrl+O | `o` |
| Find, or type a name to narrow a list | Ctrl+F | `/`, then letters |
| Type a path or location | Ctrl+L | Ctrl+L |
| Select all | Ctrl+A | Ctrl+A |
| Clear the selection | (click with Ctrl, or the menu) | Ctrl+U |
| Toggle one mark | Ctrl+Space | Insert, and Ctrl+Space |
| Back, or close a dialog | Esc | Esc. In a file list, Left, `h` or Backspace goes to the parent folder first |
| Activate | Enter, or Space on a button | Enter |
| Move | Tab, Shift+Tab, arrows | Tab, Shift+Tab, arrows, `h` `j` `k` `l`, Home, End, Page Up, Page Down, `g`, `G` |
| Remove the focused row | Delete | Delete and F8 |
| View the focused item | Alt+Return, and F3 | F3 |
| Menu | F10 | F9 |
| Side pane | F9 | Tab into the page list |
| Sections | Ctrl+1 through Ctrl+5 | `1` through `5` |

Section order in dsdbox is the order it already uses: 1 Copy a disc, 2 Convert, 3 Upsample, 4 Measure, 5 Results. dsdamp does not bind `1` to `5` to anything else. When it grows top-level views, it uses these keys and lists them in its help.

### Rules for every screen

- Quit, help and cancel are always available. In the terminal, F10 and Ctrl+C quit even inside a dialog or a text field. `q` quits only on the main screen. Inside a dialog, `q` is the same as Esc and closes that dialog. Inside a text field, `q` is a letter.
- If a copy, convert, upsample or measure is still running, `q` asks first. A second `q` quits and stops the job. Esc stays. F10 and Ctrl+C still quit immediately: they are the deliberate keys, and Ctrl+C is already what the terminal does.
- Help closes with Esc, `?`, F1 or `q`. Any other key does nothing, so reading the help does not fire the next command. F10 and Ctrl+C still quit.
- Find is `/` or Ctrl+F, then letters. A bare letter is never a search. That is why `j` and `k` can move in the file browser, and why `q` is not swallowed by a filter.
- Arrows move. On the Measure page they move between the converter and the profile; Left and Right change the focused choice. They do not all do the same thing.
- Do not use Alt plus a letter or a digit as a shortcut. GNOME keeps Alt for access keys. Alt+Return is the GNOME properties key and is the exception it already lists.
- F5, F6 and F7 are not page jumps. F5 starts a copy on dsdbox's Copy a disc page, which is what F5 means in a two-panel file manager. F6 and F7 stay free. F8 removes the row, which is what F8 means there, not "open Measure".
- Every action is on a control in the tab order, or on a key in this page. Reordering a list by dragging also has Ctrl+Shift+Up and Ctrl+Shift+Down. Focus is visible. A modal dialog keeps focus until Esc closes it.
- This is the keyboard bar in [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/#keyboard): [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html), [2.1.2 No Keyboard Trap](https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html), [2.1.4 Character Key Shortcuts](https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html), [2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) and [2.5.7 Dragging Movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html). Revised Section 508 points software at those requirements and, in [502](https://www.access-board.gov/ict/#502-interoperability-with-assistive-technology), at a focus cursor assistive technology can follow.
- A single letter in the terminal is allowed because the terminal itself is the focused control, and because a setting can turn letter shortcuts off. With letters off, arrows, Enter, Esc, Tab and the function keys still work. The desktop skin has the same setting. See dsdamp below for the modifier keys that stay when letters are off.

F10 is the menu in a desktop window (GNOME) and quit in the terminal (Midnight Commander). The two front ends do not share one meaning for F10. Ctrl+F4 and other window-manager keys are left to the system.

## dsdbox

Desktop letter shortcuts are not added. The window already uses Ctrl+O and Ctrl+Shift+O; the rest of the shared desktop row is new.

| Key | Does | Change, and why |
|---|---|---|
| Alt+1 to Alt+4 | (removed) | GNOME reserves Alt for access keys, and Results had no key. Ctrl+1 to Ctrl+5 use the same order as the terminal. |
| Ctrl+Q, Ctrl+W | quit, close | Linux and Windows have no quit key today. macOS Quit stays, and gains the same accelerator. |
| F1, Ctrl+? | help and the shortcut list | F1 is the GNOME help key. The About button stays About. |
| Ctrl+, | preferences | Apple and GNOME both use this. The first pane is the output folder, which also stays on Ctrl+Shift+O. |
| Ctrl+F | find in the queue and in Results | The window has no find. Letters do not search. |
| F9, F10 | side pane, menu | GNOME. Linux and Windows need a menu for F10 to open. |
| Delete on a queue row | remove that file | Rows are not a keyboard list today, so a queued file cannot be removed without the mouse. |
| `o` | open or add | Today `o` is the output folder, except on Results where it already opens a folder. One meaning: open. Output moves to Shift+O, next to Ctrl+Shift+O on the desktop. |
| Shift+O | output folder | Was `o`. |
| `a` on a queue | (removed) | Add is `o`. On Copy a disc, `a` still cycles area. |
| `p`, `P` | (removed) | Today `p` is the preset on two pages and the profile on Measure, and on Measure every arrow cycles the profile, so you cannot move between fields. Left and Right change the focused choice. Up and Down move. |
| `c` on a queue or on Measure | (removed as cancel) | `c` connects on Copy a disc and cancels elsewhere. Cancel is `x` on every page. `c` stays "connect". |
| `x` | cancel the running job | Today `x` cancels a copy, clears finished queue rows, and cancels a measurement. Clear finished rows moves to Shift+X. |
| Shift+X | clear finished rows | Was `x` on the queues. |
| `e` on a queue | (removed) | The error is F3, the shared view key. `e` stays the PS3 address. |
| `/` | find | Today `/` types a path, and bare letters search, which eats `hjkl` and `q`. Path entry moves to Ctrl+L. |
| Space | mark, with Insert and Ctrl+Space | Kept. Many laptops have no Insert key. Space is free here because this app does not play. |
| F5 on Copy a disc | start the copy, with `y` and Enter | Not a page jump. `1` already opens the page. |
| F8 | remove the row, with Delete and `d` | Not "open Measure". `4` opens Measure. |
| `t` | switch ISO or PS3 | Does not cycle the theme. The theme is F2. Shift+T may cycle it as an extra, on every page including Copy a disc. |
| F4 | edit the focused field when it can be edited | The unmerged theme change uses F4 to show the output name. That belongs under F2 or F3. |
| Help overlay | matches this table | Today any key closes it, and the text disagrees with the code. Generate the overlay from the keymap table and test that. |

`i` stays a second way to pick an ISO file. `y` stays a second way to start the copy. `s` and Enter stay "start the queue". `s` is not a shared key. In dsdamp's skin it shuffles, and on dsdamp's command line it stops. Those are the other app.

## dsdamp

The skin keeps its classic keys when the skin window is focused and no text field is focused. That is the promise in issue 56, and it meets WCAG 2.1.4 because the keys are active only while that window is focused and a preferences switch can turn them off. They default to on. With them off, the modifier row below, the menus, and the system media keys still play, pause, stop, and move tracks. Turning the letters off also stops using bare arrows for volume and seek; arrows then move focus.

| Key | Does | Notes |
|---|---|---|
| `z` `x` `c` `v` `b` | previous, play, pause, stop, next | The skin's transport row, in the terminal UI and the skin window. |
| Space, `p` | toggle pause | Space is play or pause here, not mark. Mark is Insert or Ctrl+Space. |
| `r`, `s` | repeat, shuffle | Skin and terminal UI. |
| Ctrl+Space | toggle pause | Works with letter shortcuts off. |
| Ctrl+Shift+Z, X, C, V, B | previous, play, pause, stop, next | Same letters as the skin, with modifiers, so they survive the off switch. |
| Ctrl+Shift+. | stop after the current track | Classic Ctrl+V is paste on every platform, so it cannot mean this. |
| Shift+V | stop with a fade | Only while letter shortcuts are on. |
| Left, Right, Up, Down | seek and volume | Only on the skin's main window, and only while letter shortcuts are on. |
| Ctrl+Left, Ctrl+Right | seek | Playlist and terminal, where bare arrows move the row. |
| Ctrl+Up, Ctrl+Down | volume | Same reason. |
| `L`, Ctrl+L, Shift+L | add a file, a location, a directory | Ctrl+L is also the shared "type a location" key. |
| Ctrl+O | add files | Platform Open. The skin's old Ctrl+O (open a playlist) moves to Ctrl+Shift+O. |
| Ctrl+Shift+O | open a playlist | dsdbox uses this chord for the output folder. The two apps do different work; the chord is not shared. |
| Ctrl+N, Ctrl+S | new playlist, save playlist | Matches the platform New and Save. |
| Enter | play the selected row | |
| Delete, F8 | remove the selected rows | F8 is the terminal key. The desktop uses Delete. |
| Ctrl+Delete | crop to the selection | |
| Ctrl+Shift+Delete | clear the playlist | Also Ctrl+N. |
| Ctrl+I | invert the selection | |
| Ctrl+Shift+Up, Ctrl+Shift+Down | move the selected rows | Replaces drag, for WCAG 2.5.7. Classic Alt+Up and Alt+Down stay as aliases only while letter shortcuts are on. |
| Alt+3 | file info | Alias, letter shortcuts on. The shared keys are F3 and Alt+Return. |
| Insert | add a directory in the skin playlist | In the terminal, Insert marks a row, as in dsdbox. Shift+L adds a directory in both. |
| `1` to `5`, F5, F6, F7 | (unused) | Reserved for the shared section keys and for the file-manager meanings. Not transport. |

Command line, typed then Enter. The primary letters do not change: `b` stays previous and `s` stays stop. `z` is a second previous, `v` a second stop, `x` play, `c` pause, `n` next, `p` or Space pause, `R` repeat, `S` shuffle, `q` quit. The skin's `b` for next and `s` for shuffle are not used on this prompt. A line you submit is not the skin's live row, `b` already means back in the README, and `s` already means stop.

## Why a binding changes

Changes to keys that already exist:

| App | From | To | Why |
|---|---|---|---|
| dsdbox terminal | bare letters search in the file browser | `/` searches; letters are commands | `j`, `k` and `q` have to mean the same thing on every screen. The help text already claims `hjkl` work in the browser. |
| dsdbox terminal | `/` types a path | Ctrl+L types a path | `/` is find. Ctrl+L is the shared location key, and the skin already uses it that way. |
| dsdbox terminal | help closes on any key | Esc, `?`, F1 or `q` close it | The next key after you read the help must not fire, and `q` must not quit from inside the overlay. |
| dsdbox terminal | `q` quits from nowhere but the top, and is a search letter in the browser | `q` leaves one level | Quit from a dialog was going to cancel a copy by mistake. F10 and Ctrl+C remain the immediate quit. |
| dsdbox terminal | `o` output folder | `o` open or add, Shift+O output folder | The desktop already uses Ctrl+O for open and Ctrl+Shift+O for the folder. Results already uses `o` to open. |
| dsdbox terminal | `x` cancel or clear finished | `x` cancel, Shift+X clear finished | One key was doing two jobs. |
| dsdbox terminal | `c` cancel on queues and Measure | `x` cancels; `c` only connects | One key was connect and cancel. |
| dsdbox terminal | `p` preset and profile, arrows cycle the profile | Left and Right change the focused choice | Arrows have to move, on Measure as on every other page. |
| dsdbox terminal | unmerged F5 to F8 jump to pages | F5 copies, F8 deletes, F6 and F7 free | F8 deletes in Midnight Commander. Opening Measure instead is a bad surprise. Page numbers already jump. |
| dsdbox terminal | unmerged `t` cycles the theme off the copy page | `t` is the disc source only; theme is F2 | The same letter was about to mean two things. |
| dsdbox desktop | Alt+1 to Alt+4 | Ctrl+1 to Ctrl+5 | Alt is the access-key layer, and Results was unreachable. |
| dsdamp command line | `b` previous, `s` stop | unchanged; `z` `x` `c` `v` `R` `S` added beside them | See the second opinion. The live skin still uses `b` for next and `s` for shuffle. |
| dsdamp skin, when built | Ctrl+O opens a playlist | Ctrl+O adds files; Ctrl+Shift+O opens a playlist | Ctrl+O is Open in GNOME and on macOS. |
| dsdamp skin, when built | Ctrl+V stops after the current track | Ctrl+V stays paste | Paste is the platform key. |

## Second opinion

An independent review on 2026-12-19 disagreed with the first draft of this page. It agreed with one shared scheme, with `/` for find, with F10 meaning menu in the window and quit in the terminal, and with not using F5 to F8 as page jumps. It disagreed on three points, and this page follows it:

- Do not change the command line's `b` and `s`. On a line you type and submit, `b` means back and `s` means stop, which is what the README already says. The skin's `zxcvb` row is for the live window and the terminal UI, where that row is drawn.
- Do not turn the skin's letter keys off by default. With them off and no modifier keys left, the window would not play from the keyboard. They stay on, a preference can turn them off, and Ctrl+Space plus Ctrl+Shift and `z` `x` `c` `v` `b` play even then.
- Do not drop Space as a mark key in the dsdbox terminal. Many laptops have no Insert key. Space marks there. Ctrl+Space marks in both apps, so the player can keep Space for pause.

It also asked for one keymap file that generates the help text and is checked in CI, instead of a crate later and a prose page that can rot. Agreed. The first code change that touches these keys should load one table and test the help overlay against it. A shared crate is only the wrapper once a second Rust program loads that table. This pull request does not add the file: the apps are not being edited here, and an unused file would drift the same way the help overlay already has.

What would reopen the command-line split is a person hitting `b` on the command line and then in the terminal UI and getting the opposite track motion often enough to show up in issues. Until then the shortcut list states the difference in one line.

## A shared keymap

Not a crate in this change. The toolbox rule is that code written twice moves into a shared library. The help overlay is already wrong beside the code, which is that failure with the two copies in one program. The fix is one table, in TOML, that both the help text and the key handler read, with a test that they match. Put that table in with the dsdbox terminal change, not before it. When dsdamp's terminal or skin window is built, if it would copy the table, move the file into a small crate both programs depend on, and generate the dsdbox desktop list from the same source so the web view cannot drift. Building the crate now, with one consumer and no second front end, does not stop the drift this page is here to stop.

## See also

- [Documentation index](README.md)
- [Decisions](../DECISIONS.md)
- [Contributing](../CONTRIBUTING.md)
- [dsdAmp](https://github.com/dsd-toolbox/dsdAmp)
- [dsdbox](https://github.com/dsd-toolbox/dsdbox)

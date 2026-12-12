# Game UI walkthrough, 11 December 2026

endstep.cc released a new game UI. This file lists what the light theme breaks on it.

The extension was built from `main` (e2b904b). The frames are in the folder `walkthrough/`. Open `walkthrough/index.html` in a browser to see them as pairs.

## How the frames were made

- Three guest games against the bot, 1440 x 900, Chromium, extension loaded.
- One live game as a spectator. The player names are blurred.
- Each state has two frames: the light theme (extension on) and the original dark theme (extension switched to Dark in the popup storage, same state).
- The page holds 37 pairs. The frame numbers in this file are the numbers on the page and in the file names of `walkthrough/img/`.

## What the site changed

1. Layout. The board is now `.wr-layout-root` with absolute `.wr-leaf` areas: opponent plate, log, decision, auto-pass, your plate, board, hand, phase tracker, match controls. The user can move and resize each area ("Arrange layout" in the board menu, or Alt and drag).
2. Prompts. A new component, `.pk-*`, replaces the deck sheet (`.wr-ds-active`). It uses a new token family, `--color-key-*`.
3. Battlefield halves. The attribute is now `data-board-view="own|other"`. The old `data-half="self|opp"` is gone.
4. The half without the turn is now near black on purpose (`#020305`, `#050203`). The half with the turn has a strong wash and a 3px line.
5. New: mulligan prompts, cast-choice popover, a window to put triggers in order, arrange mode, a waiting box in the decision area.

## What broke

Each item names the frames and the cause.

### 1. Every prompt is a dark panel with dark text

Frames 01 to 05, 07 to 12, 14.

- Panel `#191510`, title `#3b342d`: 1.48:1. Eyebrow ("ON THE BOARD"): 2.32:1.
- Row labels such as "Play first", "Draw first", "Mulligan", "No blocks" are not readable.
- "Cancel" and "Don't pay" stay readable. Their ink token (`--color-key-ink-soft`) also kept its dark-theme value, so it is light ink on a dark key.

Cause: `tokens.css` has none of the 13 new `--color-key-*` colours, so they keep the dark values. Seven more key tokens are aliases of tokens we do override, so their ink turns dark:

- `--color-key-ink` is `var(--color-text-primary)`: dark ink on the dark panel.
- `--color-key-lit` is `var(--color-text-display)`: the picked state becomes a dark fill.
- `--color-key-lit-ink` is `var(--color-mana-ink-dark)`: dark ink on that dark fill.

All key tokens are defined on `:root`, not on the component. The site has no light variant of the prompt any more. The full list is at the end of this file.

### 2. The red buttons turn salmon

Frames 02, 03, 11, 12, 14. "Keep 7" and "Done" use `--color-key-red` and `--color-key-combat`. The site mixes them with `--color-void`, which is light in our theme. Result: `#de6555` with ink at 3.55:1, key cap at 2.98:1.

### 3. The waiting box and the spectator box are black

Frames 21 and 26. `.pk-frame[data-state=waiting|elsewhere|idle]` uses `--color-key-well` (`#100d08`). The text is dim on black. In the spectator view the Cycle, Leave and Ask buttons are grey on black (1.86:1).

### 4. The cast-choice popover is dark

Frame 10. `.at-card-panel.pk-panel` opens when a card has two ways to cast it (Zurgo Bellstriker: cast or Dash). Same cause as item 1.

### 5. The half without the turn is black

All board frames. Site rules:

- `[data-turn=mine][data-board-view=other] { background-color: #020305 }`
- `[data-turn=opp][data-board-view=own] { background-color: #050203 }`

"The battlefield is empty." is 2.64:1 on it. The floating log and the stack panel sit on the black half.

### 6. The half with the turn has the heavy wash again

Frames 06 to 13 (gold, your turn), 01, 14, 15 (steel blue, opponent turn). The November rules for the 3px line target `[data-turn][data-half]`. They match nothing now.

### 7. The frame tone is gone

Every panel is `.wr-leaf--panel { background: var(--color-surface) }`, so it shows `#f9f6f1`, the card tone. The frame tone `--elt-rail` (`#e5dfd3`) applies only to the hand tray and the stack panel now. The rails are lighter than the table: the opposite of the November decision.

`.wr-rail-left` and `.wr-rail-right` still exist in the site CSS, but the panels do not get the frame tone. `.wr-game-grid` is gone, so the rule that gave the table tone to controls on the board is dead.

### 8. Set stops look like unset stops in the phase tracker

Frames 19 and 20. In the dark theme a set stop is a gold or steel gradient. In the light theme the set and unset halves differ by a small shade only.

Probable cause: our rule for the blade face has a higher specificity than the site rule for `.is-set`. This was not confirmed.

Also: the corner marks of the current phase are almost invisible on the opponent turn (`#c8dcf0d9` on white). In frame 14 the current tile ("Blockers") is empty in the light frame. That frame was possibly caught during the glide animation.

### 9. Arrange mode

Frames 23 to 25.

- Area labels: `.wr-map-label { color: var(--color-text-primary); background: #000000bf }`. Dark ink on black: 1.39:1.
- "Done": `.wr-arrange-btn--primary { color: var(--color-accent) }`. Pale amber on light: 1.49:1.
- "Undo" in the notice "Moved the phase tracker": the same pale amber.
- The outlines and the lifted state use fixed gold colours. The generated block has no rule for them yet.

After a move, the panels keep their colours. The layout itself has no problem.

### 10. Smaller contrast failures

- Damage chip in the log (`.gl-damage-chip`): 3.37:1 and 2.88:1. It appears in 11 states.
- Damage line in the log (`.gl-row-damage`): 4.01:1 on the lighter panel.
- "Concede" in the concede dialog: 2.79:1 (ink `#2d2114` on `#c92324`).
- "size" label in the board menu: 2.56:1.
- Hidden card label in the spectator view: 2.58:1. Known since November.

### 11. Tests and tools

- `npm run test:e2e`: 7 of 8 pass. The game page contrast test fails on the prompt title (1.48:1). The page object still plays a game.
- axe sees only a small part of the damage. It reports 1 to 6 violations per prompt frame, and nothing for the black half.
- `site-colors.ts` without `--write`: 26 new rules to generate, 26 rules that the generator drops, 3 changed.
- `inline-colors.ts` without `--write`: no new inline colour. 4 map entries are no longer on the site.
- `docs/research/original-palette.css` is out of date: 18 new colour and shadow tokens, and 9 names that the site CSS does not define any more. Check the 9 names before removing them.

## Rules that match nothing now

Hand-written rules in `src/theme/light.css`:

- `.wr-game-grid`
- `[data-turn="mine"][data-half="self"]` and `[data-turn="opp"][data-half="opp"]`
- `.wr-ds-active .wr-ds-body`, `.wr-ds-active .wr-ds-banner`, `.wr-ds-active .wr-ds-banner-svg`, `.wr-ds-active .wr-ds-banner-label`
- The `[data-player-anchor="me"]` part of the `.wr-plate` selector
- `.text-\[\#a08658\]`, `.text-\[\#7a6240\]`, `.text-\[\#abc\]`

Generated rules. The generator drops 26 rules when it runs again.

23 of them have a selector that is no longer on the site:

- `.wr-badge` (9 rules)
- `[data-turn][data-half]` (3 rules)
- `.wr-phase-pill-active`, `.wr-phase-group-sep`
- `button.wr-phase-stop-mine:hover:after`, `.wr-phase-stop-mine.wr-phase-stop-active:after`
- `.wr-phase-legend-swatch` (3 rules)
- `.wr-ds-card-name`
- 3 Tailwind arbitrary classes: two `[box-shadow:...]` classes and one `after:bg-[linear-gradient(...)]` class

3 of them have a selector that is still on the site. The site rule changed, and it needs no override now:

- `.wr-phase-stop:focus-visible:after`
- `.wr-mstep.is-current` (2 rules)

## What still works

- Pass priority button, auto-pass buttons, hold priority.
- Player plates, life totals, the log feed, the full log panel.
- Cards, the hand tray, the stack panel, the target arrow, attack frames and attack arrows.
- Graveyard and exile viewers, reveals panel, card inspect.
- Board menu, settings, auto-yields, keyboard shortcuts, decklist.
- "Pass priority until end of turn?" dialog, concede dialog, defeat and victory screens.
- Home, lobby, deck builder.

## Not captured

- Discard to hand size, first strike, a blocked attack with damage.
- Two or more items on the stack.
- Library viewer (the click did not open it), the card context menu, the keywords panel.
- Chat open, the "Get notified" toast, the announcement banner on the game page.

## The new key tokens

All are on `:root`. The first 14 are fixed dark colours.

| Token                    | Dark value | Role                                      |
| ------------------------ | ---------- | ----------------------------------------- |
| `--color-key-panel`      | `#191510`  | Prompt panel, popover panel               |
| `--color-key-well`       | `#100d08`  | Waiting box, fields, tally pill           |
| `--color-key`            | `#2a2318`  | Default key and row                       |
| `--color-key-hover`      | `#352c1e`  | Hover of the default key                  |
| `--color-key-emph`       | `#3a3022`  | Emphasised row ("Play first")             |
| `--color-key-emph-hover` | `#44392a`  | Its hover                                 |
| `--color-key-lit-hover`  | `#f0e3bd`  | Hover of a picked key                     |
| `--color-key-lit-soft`   | `#4a3c22`  | Detail text on a picked row               |
| `--color-key-ring`       | `#8f7e5c`  | Check box and tally borders               |
| `--color-key-ink-soft`   | `#e6dcc4`  | Question text, key label                  |
| `--color-key-cap-ink`    | `#c4b699`  | Key cap text                              |
| `--color-key-source`     | `#221c14`  | Source strip                              |
| `--color-key-gold-down`  | `#a87c2c`  | Gold primary after a press                |
| `--color-stop-opp-ink`   | `#8fb0db`  | Opponent step text in the compact tracker |

Aliases and mixes:

- `--color-key-ink` reads `--color-text-primary`.
- `--color-key-lit` reads `--color-text-display`.
- `--color-key-lit-ink` reads `--color-mana-ink-dark`.
- `--color-key-red` and its hover mix `--color-error` with `--color-void`.
- `--color-key-combat` and its hover mix `--color-combat-attack` with `--color-void`.
- `--shadow-key-edge`, `--shadow-key-edge-down` and `--shadow-key-lift` are black at 42% to 45%.

## How to repeat

1. Build the extension: `npm run build`.
2. Start Chromium with `launchPersistentContext` and the two extension arguments, as `e2e/fixtures.ts` does.
3. Sign in as a guest, paste a deck list, start a game against the bot.
4. To get the dark frame of the same state, open `chrome-extension://<id>/popup.html` and run `chrome.storage.local.set({ theme: "dark" })`. Set it back to `"light"` after the screenshot.
5. The colour tools give a report with no change to the repository when they run without `--write`.

Names that the page object can use: "Play first", "Keep 7", "Mulligan", "Pass Priority", "Auto pay", "Target Forge AI", "Confirm", "Done". Alpha strike is the key `a`. Some clicks need `force: true`.

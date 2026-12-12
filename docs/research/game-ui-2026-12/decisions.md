# Game UI design decisions, 11 and 12 December 2026

The repository owner answered the open design questions of `findings.md`. A draft applies the answers: `docs/research/drafts/game-ui.css`.

The draft is not in `src/theme` yet. It was put on top of the built extension (main, e2b904b) in Chromium. The before and after frames are in the folder `draft/`. Open `draft/index.html` in a browser. In `draft/img/`, `<name>.before.jpg` is the theme as it is now and `<name>.a.jpg` is the draft.

## The decisions

1. Prompt panel: sand `#ecdcbd` (`--elt-decision`), as the November decision panel.
2. Prompt buttons: paper keys (`#f9f6f1`) on the sand panel. The emphasised row ("Play first") takes the red of "Keep" (`#b3261e`) with white ink. Gold primary with dark ink. Red "Done" (`#b93a2b`) with white ink. Picked state: `--es-chosen` with the `--es-chosen-edge` border.
3. Waiting box: a recessed well.
4. Battlefield halves: both in the table tone, a 3px line on the half with the turn, no wash.
5. Frame tone: every panel area takes `#e5dfd3` (`--elt-rail`), wherever the user puts it.
6. Set stops in the phase tracker: solid gold for you, solid steel for the opponent.
7. Arrange mode: light pill with dark text.
8. Damage chip in the log: white on red.

A second option for the buttons, deeper sand keys (`#dfcca3`), was drafted and rejected.

Note on decision 2: the site marks "Play first" as the suggested answer of the prompt (`data-emphasis="primary"`). The rule follows that mark. The suggested answer of other choice prompts turns red too. Only the coin toss was seen with this mark.

## In the draft without a decision

The owner can reject each of these.

- Tracker: white ink for the part of a label that lies over a steel half. Set stops keep full strength on past phases.
- Tracker, current phase: the two halves move 14px out, so the name and the help line stay on the paper centre. The glow becomes a small shadow.
- Pass priority: no glow around the button.
- Disabled primary key: a faded fill.
- Progress bead: deep amber when filled.
- Key caps: a light tint and a thin edge.
- Prompt fields and wells: paper fill with the field border. Not seen in play, so not verified.
- Spectator buttons inside the waiting box: paper fill, a border, secondary text.
- The plain damage line in the log: the deeper red, because it now sits on the frame tone.

## Checked

axe, contrast rule, with the draft: 0 failures in 5 states.

- Your priority on the opponent turn.
- Attackers prompt.
- Opening hand.
- Mulligan with a card picked.
- Coin toss with the red "Play first".

## Not checked

- Firefox and Safari. The draft needs `:has()`, `translate`, `color-mix()` and `background-clip: text`.
- Discard to hand size, scry or pile prompts, number fields, a warning key, two items on the stack, chat.
- The waiting box alone on the screen. The frames show it under a prompt window and in the spectator view.

## Not changed by the draft

- The gold wash on top of the hand tray (the site's "your move" cue).
- Hidden card label in the spectator view (2.58:1), "Concede" in the concede dialog (2.79:1), "size" label in the board menu (2.56:1).

## For the fix

- Section 1 of the draft belongs in `src/theme/tokens.css`. The other sections belong in the hand-written part of `src/theme/light.css`.
- The comments in the draft are for the review. The project rule allows no comments in the code.
- Run `site-colors.ts --write` after the hand-written rules are in. It then skips the selectors that the hand-written rules cover.
- The rules for the old game UI stay, in case the site goes back to it. They move to a new file, `src/theme/legacy-board.css`, that `light.css` imports. The owner decided this on 12 December. The date to remove the file is open.

# KeyDrill

An offline typing trainer for memorising a keyboard layout and typing faster. It's one HTML file with no dependencies, no build step and no network access. Open it in any browser.

![KeyDrill screenshot](Screenshot_6.jpg)

## Features

- **Layouts:** QWERTY, AZERTY, QWERTZ, Dvorak, Colemak. It reads physical key positions, so it works with any OS layout.
- **Modes:** single keys with a finger guide, words built from the keys you've unlocked, and custom pasted text.
- **Memorisation:** unlock keys gradually, home row first. "Hide labels" blanks the keyboard for recall practice and reveals the right key after a mistake.
- **Adaptive practice:** tracks errors and reaction time per key and shows your weakest keys more often.
- **Stats:** live WPM, accuracy, best WPM, and a per-key heatmap. Everything is saved in the browser (localStorage).

## Usage

Download `keydrill.html` and open it. `Esc` restarts the current round.

## Limitations

Lowercase letters and the punctuation keys in the letter rows only. No number row or Shift yet.

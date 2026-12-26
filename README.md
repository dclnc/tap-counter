# Tap Counter

A simple desktop counter: two big panels, one count each, saved in the browser.

**Live:** https://dclnc.github.io/tap-counter/

- **Click** Online or **E&R** to add one.
- **Minus button** or **right-click** takes one off. Counts never go below zero.
- Keyboard: Tab to a panel, Enter/Space adds, Backspace/Delete takes one off.
- **Reset** sets both back to zero. **Undo reset** adds the old counts back, until the page is closed or reloaded.
- Counts persist in `localStorage`.
- Each click plays a synthesised mechanical key-switch sound (press + release); taking one off plays a softer double click.

On narrow screens the panels stack vertically.

Hosted on GitHub Pages from this repo’s `main` branch.

`app-style.css` is a copy of the shared app style. Change the master copy, then replace this one.

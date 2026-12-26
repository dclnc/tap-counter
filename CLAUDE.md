# Tap Counter: notes for agents

A one-page counter. All the code is in `index.html`, with no packages and no build step.

## Going live
- Anything merged to `main` goes live at https://dclnc.github.io/tap-counter/ within a minute or so. Treat a merge as a release, and ask first.

## Check a change
There are no automated tests, so open the page in a browser and check each of these:
- Clicking a panel adds one. The minus button and right-click take one off, and the count never goes below zero.
- Enter or Space adds one, and Backspace or Delete takes one off.
- Reset clears both counts, and Undo reset brings them back.
- Counts are still there after a reload.
- It works at phone width, where the panels stack.

Say which of these you checked.

## Keep these as they are
- Don't rename the storage key `tap-counter-v1` or change the shape of what it saves. Counts are kept only in the browser, so a change would make them appear lost.
- `app-style.css` is a copy from the `app-style` skill. Change the master copy, then replace this one.

# Getting around in Emacs

If you're new to Emacs, it's worth taking the time to read the tutorial. You can open it from inside Emacs Live using <kbd>M-h t</kbd> (should be <kbd>Alt+h</kbd> followed by <kbd>t</kbd>). This will explain most of the basic operations and navigation.

Here's a quick list of useful and basic combinations, most are covered by the tutorial but if you're familiar with another editor this may provide you with an early productivity boost:

* <kbd>C-x C-f</kbd> - Open a file
* <kbd>C-x b</kbd> - Switch to an already open file
* <kbd>C-x C-s</kbd> - Save
* <kbd>C-_</kbd> - Undo
* <kbd>C-x u</kbd> - Visual Undo!

* <kbd>C-x 2</kbd> - Horizontal split
* <kbd>C-x 3</kbd> - Vertical split
* <kbd>C-x o</kbd> - Switch to the next split pane
* <kbd>C-x 0</kbd> - Close current split pane
* <kbd>C-x 1</kbd> - Close all other split panes and leave the current

* <kbd>C-g</kbd> - Cancel a command or dialog
* <kbd>C-x C-c</kbd> - Quit Emacs

# Using paredit

Emacs Live comes bundled with paredit which keeps your parens and square brackets balanced at all times. It takes some getting used to but makes working with Lisp expressions much easier. Some basic points to keep in mind are:

* You can't remove the closing paren, when you remove the opening paren the closing paren will be removed automatically.
* The contents inside parens have to be moved out before you can remove them

As a beginner you may find stumble upon some ways to unbalance the parens. If this happens use <kbd>C-q )</kbd> to insert a literal close paren. Once the parens are balanced you can go back to editing as usual.

The main manipulations key commands are:

* <kbd>C-x C-f</kbd> - Open a file

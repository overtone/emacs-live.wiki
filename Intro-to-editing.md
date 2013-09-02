# Getting around in Emacs

If you're new to Emacs, it's worth taking the time to read the tutorial. You can open it from inside Emacs Live using <kbd>M-h t</kbd> (should be <kbd>Alt+h</kbd> followed by <kbd>t</kbd>). This will explain most of the basic operations and navigation.

Here's a quick list of useful and basic combinations, most are covered by the tutorial but if you're familiar with another editor this may provide you with an early productivity boost:

<kbd>C-x C-f</kbd> - Open a file

<kbd>C-x b</kbd> - Switch to an already open file

<kbd>C-x C-s</kbd> - Save

<kbd>C-_</kbd> - Undo

<kbd>C-x u</kbd> - Visual Undo!

<kbd>C-x 2</kbd> - Horizontal split

<kbd>C-x 3</kbd> - Vertical split

<kbd>C-x o</kbd> - Switch to the next split pane

<kbd>C-x 0</kbd> - Close current split pane

<kbd>C-x 1</kbd> - Close all other split panes and leave the current

<kbd>C-g</kbd> - Cancel a command or dialog

<kbd>C-x C-c</kbd> - Quit Emacs

The tutorial covers all these and more, so give it a read through and get hacking!

# Working with paredit

Emacs Live comes bundled with paredit which keeps your parens and square brackets balanced at all times. It takes some getting used to but makes manipulating Lisp expressions (sets of parens) much quicker.

One stumbling block for me is that you won't be allowed to remove closing parens. The closing paren will instead be removed when you remove it's opening match. But you can't remove that before the expression is empty. For example if you have a buffer like this (pipe represents the cursor):

```
(|saw)
```

You can't backspace to delete the whole form. You have to first remove the `saw`. Thankfully paredit gives you a number of commands to move inner expressions out of the way.

The main manipulations key commands are:

<kbd>C-)</kbd> - "Slurp" the next expression into this expression

<kbd>C-(</kbd> - "Slurp" the previous expression into this expression

<kbd>C-}</kbd> - "Barf" the current expression out to the right of it's parent expression

<kbd>C-{</kbd> - "Barf" the current expression out to the left of it's parent expression

<kbd>C-M-j</kbd> - Wrap the closest closing paren around the next expression: `(|) saw` to `(|saw)`

<kbd>C-M-y</kbd> - Opposite the above, pull the nearest closing paren closer to the opening, leaving one expression outside: `(|saw)` to `(|) saw`. Note, you can then delete empty parens with <kbd>Del</kbd>

<kbd>C-M-e</kbd> - Move the closest opening paren forward, over the next expression: `(|saw)` to `|saw()`

<kbd>C-M-s</kbd> - Move the closest opening paren back, enclosing the previous expression: `saw(|)` to `(saw|)`

As a beginner you may find stumble upon some ways to unbalance the parens. If this happens use <kbd>C-q )</kbd> to force insert a close paren. Once the parens are balanced you can go back to editing as usual.

To see all the paredit commands and get more info about how it works check out [the source](http://mumble.net/~campbell/emacs/paredit.el) and look for "setq paredit-commands"
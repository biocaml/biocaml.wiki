This page explains how to see and remove trailing white space in your favorite editor.

**Emacs**

You can see trailing white space in a special color, for example red:

    (face-spec-set 'trailing-whitespace
                   '((((class color) (type tty)) (:background "blue"))
                     (((class color) (background light))(:background "indian red"))
                     (((class color) (background dark)) (:background "indian red"))
                     ))

Then add to tuareg the following hook:

    (add-hook 'tuareg-mode-hook
              #'(lambda ()
                  (setq show-trailing-whitespace t)))

You can remove traling white space with `M-x delete-trailing-whitespace`.  Bind it to a key; for example:

    (global-set-key [f4] 'delete-trailing-whitespace)

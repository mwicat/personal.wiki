## Emacs Windows integration

setx HOME c:\cygwin\home\%USERNAME%

## Pretty print expression

pp-macroexpand-expression
pp-macroexpand-last-sexp

## CEDET

http://alexott.net/en/writings/emacs-devenv/EmacsCedet.html

``bzr clone bzr://cedet.bzr.sourceforge.net/bzrroot/cedet/code/trunk cedet``

``emacs -Q -l cedet-build.el -f cedet-build``

```lisp
(load-file "~/emacs/cedet/common/cedet.el")
(global-ede-mode t)
(semantic-load-enable-code-helpers)
(require 'semantic-ia)
(require 'semantic-gcc)
```
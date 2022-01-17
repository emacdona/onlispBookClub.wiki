A macroexpand hook is a function that allows you to intercept the act of expanding a macro form.

For example, the function [macroexpand-1](http://www.lispworks.com/documentation/HyperSpec/Body/f_mexp_.htm) takes a macro form and calls the the macro expansion function yielding the form that the macro transforms into:
```
(macroexpand-1 '(when (< x 3) (format t "X is too small!~%")))
(IF (< X 3)
    (FORMAT T "X is too small!~%"))
```

More precisely, `macroexpand-1` calls the function named by [\*macroexpand-hook\*](http://www.lispworks.com/documentation/HyperSpec/Body/v_mexp_h.htm#STmacroexpand-hookST), which by default is [funcall](http://www.lispworks.com/documentation/HyperSpec/Body/f_funcal.htm#funcall). 

```
*macroexpand-hook*
FUNCALL
```

However, `funcall` can be replaced by a custom function. The replacement function must take 3 arguments:
* The expander for the macro (i.e., the function you defined via `defmacro`)
* The macro form to be expanded
* An environment object (implicitly provided by `macroexpand-1`)

Here is the CLHS example:
```
(defun hook (expander form env)
  (format t "Now expanding: ~S~%" form)
  (funcall expander form env))

(defmacro machook (x y) `(/ (+ ,x ,y) 2))
```

Note that the replacement hook may simply be a wrapper around `funcall`.

The hook can be temporarily installed by rebinding `*macroexpand-hook*`:
```
(let ((*macroexpand-hook* #'hook)) (macroexpand-1 '(machook 1 2)))
Now expanding: (MACHOOK 1 2)
(/ (+ 1 2) 2)
T
```

Or the replacement can be permanently installed:
```
(setf *macroexpand-hook* #'hook)
```

There are 2 important caveats to remember:
1. The hook function should not contain any macros itself. If some other hook besides the default `funcall` has been installed when a new hook `defun` is evaluated, a lot of verbose output will be produced.
2. If the hook function is malfunctioning, restore the original value using `setq` not the macro `setf`:
```
(setq *macroexpand-hook* #'funcall)
```

The following version allows custom debugging of any of the 3 values: expander, form, or env
```
(defvar *macroexpand-debug* nil)

(defun hook (expander form env)
  (case *macroexpand-debug*
    (expander (format t "Macro expansion function: ~S~%" expander))
    (form (format t "Macro form: ~S~%" form))
    (env (format t "Environment: ~S~%" env)))
  (funcall expander form env))
```

Initially, the behavior is the same as the default behavior:
```
(macroexpand-1 '(and p q r))
(IF (IF P
        Q)
    R)
T
```

But debugging can be enabled for `expander`, `form`, or `env`:
```
(setf *macroexpand-debug* 'form)
FORM
(macroexpand-1 '(and p q r))
Macro form: (AND P Q R)
(IF (IF P
        Q)
    R)
T
```

Finally, here is a tracing mechanism for macros similar to [`trace`](http://www.lispworks.com/documentation/HyperSpec/Body/m_tracec.htm) and `untrace` for functions:
```
(defvar *macro-trace-list* '())

(defmacro macro-trace (&optional macro)
  (if macro
      `(pushnew ',macro *macro-trace-list*)
      '*macro-trace-list*))

(defmacro macro-untrace (&optional macro)
  (if macro
      `(setf *macro-trace-list* (delete ',macro *macro-trace-list*))
      '(setf *macro-trace-list* '())))

(defun hook (expander form env)
  (if (member (first form) *macro-trace-list*)
      (progn (format t "Trace: ~S~%" form)
             (let ((result (funcall expander form env)))
               (format t "Result: ~S~%" result)
               result))
      (funcall expander form env)))

(setf *macroexpand-hook* #'hook)
```

Enable tracing for `cond`:
```
(macro-trace cond)
(COND WHEN)

(macroexpand-1 '(cond ((evenp x) :even) (t :odd)))
Trace: (COND ((EVENP X) :EVEN) (T :ODD))
Result: (IF (EVENP X)
            :EVEN
            (THE T :ODD))
(IF (EVENP X)
    :EVEN
    (THE T :ODD))
T
```

Disable:
```
(macro-untrace cond)
(WHEN)
```
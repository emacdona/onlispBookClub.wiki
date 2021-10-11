The value NIL occupies a very important role in Common Lisp. In a broad sense, it is similar to the value `null` in Java or a `NULL` pointer in C, representing the absence of a value, or nothing. However, there are a number of details to keep in mind that are not relevant in those other languages.

1. NIL represents the absence of a value. As such, it is used as the sentinel value to terminate lists:

        [*|*]--->[*|*]--->[*|*]--->NIL
          |        |        |
          v        v        v
          A        B        C
2. Consequently, NIL is also used to represent the empty list itself: 

        (length '(a b c)) => 3
        (length '(b c))   => 2
        (length '(c))     => 1
        (length '())      => 0
        (length nil)      => 0
3. NIL is the only value that is considered to be _false_ in Common Lisp. The value T is the canonical value to represent _true_, however, any non-NIL value evaluates as true.

4. Accordingly, NIL and T are the only values of type `BOOLEAN`:

        (typep 'nil 'boolean)   => T ; T for true
        (typep 't 'boolean)     => T
        (typep 'false 'boolean) => NIL ; NIL for false
        (typep 'true 'boolean)  => NIL

To summarize what we've seen so far:
* NIL is a symbol: `(symbolp nil) => T`
* The name of this symbol is the string "NIL": (symbol-name nil) => "NIL"
* NIL is a list: `(listp nil) => T`
* The symbol NIL is equivalent to the syntax for an empty list:

        (listp '()) => T
        (eq nil ()) => T
* NIL is a BOOLEAN value that represents false.

NIL is the only object that is both a symbol and a list. As the empty list, it is also the only list that is not a CONS object. Since all objects in Common Lisp are either CONSes or ATOMs, this means that NIL is an atom like all other symbols:

        (consp nil) => NIL
        (atom nil) => T


One might expect that since NIL is not a CONS, it might not be meaningful to consider its CAR and CDR (FIRST and REST, respectively), which refer to the constituent parts of a CONS object. But experience has shown that it is a useful convention to define both the CAR and CDR of NIL (the empty list) to also be NIL:

        (car nil) => NIL
        (cdr nil) => NIL
        (car '()) => NIL
        (cdr '()) => NIL
        (first '()) => NIL
        (rest '()) => NIL

But take care, since this is also true of the list `(())`, a single-element nested list whose sole member is the empty list:

        [*|*]--->NIL
         |
         v
        NIL
        (car '(())) => NIL
        (cdr '(())) => NIL

Given that NIL is a symbol, we might ask what value that symbol represents. Quite sensibly, the symbol NIL names what is known as a [constant variable](http://www.lispworks.com/documentation/HyperSpec/Body/03_abaac.htm) whose value is simply itself. That is to say, the value of the variable named `NIL` is the value NIL, which can be interpreted as false or an empty list depending on the context. Despite the puzzling name "constant variable" it would certainly be troublesome if the _false_ value could be redefined:

        nil => NIL
        (symbol-value nil) => NIL
        (constantp nil) => T

While it's true that the symbol NIL and the empty list () are equivalent notations, it isn't right to consider them interchangeable. In a trivial sense, NIL is a symbol whereas () represents list syntax to the reader. So it is incorrect to apply a package prefix to a non-symbol:

        (eq nil common-lisp:nil) => T
        (eq nil common-lisp:()) => debugger invoked on a SB-INT:SIMPLE-READER-ERROR
                                   illegal terminating character after a colon: #\(

It requires a deeper understanding of the Lisp reader to understand that the symbolic expressions `NIL` and `()` both produce the form whose value is the symbol object whose name is NIL.

On a deeper level, these two aspects of NIL connote different meanings. `NIL` should be used to represent a null value or false. `()` should be reserved for the empty list. This is reflected in two functions that are operationally equivalent: NOT and NULL. In effect, both test whether an object is NIL:

        (not nil) => T
        (null nil) => T

However, NOT should be used as a logical operator to invert the truth value of its argument:

        (not t) => NIL
        (not (< 2 3)) => NIL
        (not (evenp 7)) => T

In contrast, NULL should be used to test whether an object is an empty list:

        (null '(a b c)) => NIL
        (null '()) => T

Incidentally, since NIL is a constant variable, there is no need to ever quote it. Likewise, due to the fact that the empty list () is not a CONS, it is not subject to the evaluation rule for CONSes. Consequently, it need not be quoted either. But it is common practice to quote the empty list anyway out of consistency with other lists being used as data rather than as forms to be evaluated:

        (eq 'nil nil) => T
        (eq '() ()) => T
        (cons 'a ()) => (A)
        (cons 'a '()) => (A)
        (cons 'a '(b c)) => (A B C)

Finally, there are a few more esoteric facts about NIL that you will probably never need to consider:
* NIL is the sole object of type `null`
* NIL is the name of a type of which no object is a member. It is an empty type and a subtype of all types. All objects are of type T. No object is of type NIL.

In other words:

        (typep nil '(and symbol list boolean atom null)) => T
        (and (symbolp nil) (listp nil) (atom nil) (null nil) (constantp nil) (not nil) (eq nil '()) (typep nil 'boolean) (typep nil 'null)) => T
        (typep nil 'nil) => NIL ; False. Nothing is of type NIL
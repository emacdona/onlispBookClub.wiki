## Primary Goals

### Set up a Lisp Development Environment

Since we'll be reading a book on programming, we'll need to be able to *write* and *run* programs in Lisp.

#### Implementations

A list of implementations can be found [here](https://common-lisp.net/implementations).

##### Ed's thoughts on Implementations

You're free to check out the commercial implementations, but I would recommend against it. For one, you may be surprised weeks into using it. For example, LispWorks offers a free version for personal use, but it restricts program sizes. It would really suck to find out halfway through the book that you ran into that limit.

Besides, the open source implementations work just fine. I've played with [SBCL](http://www.sbcl.org/) and [CLISP](https://clisp.sourceforge.io/) in the past. Both can be installed via the package manager on Ubuntu. My gut tells me that you should choose one of these two... whichever one installs more easily on your platform of choice.

[ABCL](https://common-lisp.net/project/armedbear/) sounds terribly interesting to me -- it runs on the JVM! -- but, at least to start with, I plan on using SBCL. My reason for using SBCL is that I want to *try* to use emacs, and rumor has it that SBCL offers the best emacs integration experience.

If you find other implementations on the internet, feel free to check them out. However, make SURE that you're using a Common Lisp implementation! Don't make the mistake of downloading an implementation of the wrong "Lisp", eg: [Arc, Scheme, Emacs Lisp, Racket, ...](https://en.wikipedia.org/wiki/Lisp_(programming_language)) 

### Read On Lisp

The goal is to read the first 17 chapters of On Lisp by Paul Graham. Electronic versions of the book can be downloaded [here](http://www.paulgraham.com/onlisp.html). Instructions for how to obtain a printed copy can be found [here](https://www.lurklurk.org/onlisp/onlisp.html).

On Lisp assumes some knowledge of Common Lisp. A good reference for filling in gaps is Practical Common Lisp by Peter Seibel, available for free [here](https://gigamonkeys.com/book/).


## Secondary Goals

### Emacs

[Emacs](https://www.gnu.org/software/emacs/) is one of the best (and arguably *the* best) environments for writing Lisp. Since we're only going to be writing small, exercise type programs... this is a pretty low-risk opportunity to force yourself to learn emacs.

It runs on everything and has [amazing documentation](https://www.gnu.org/software/emacs/manual/html_node/emacs/index.html).

#### Ed's thoughts on emacs

My plan is to use this book club as an excuse to use emacs -- at least until I get frustrated with it and revert back to vi. Part of this effort will involve me exploring a lot of different emacs configuration, which I will document in a new wiki page.

### Literate Programming

[Literate Programming](https://en.wikipedia.org/wiki/Literate_programming) is style of programming envisioned by Donald Knuth. With my current limited knowledge, the best I can summarize it is like this:

You write comments in your code explaining in plain English what it does, with the intent of using tools that can, from the same source, compile your program *or* a set of documentation describing what it does.

This goal is really ill-defined, but I want to use this project as an opportunity to at least explore Literate Programming. This seems to be the [Lisp implementation](https://github.com/mmontone/erudite/) that Google search results think I should check out.
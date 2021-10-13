## Portacle
Came across [this](https://portacle.github.io/), and it looks terribly interesting. Never tried it. Warning: looks like it commits you to Emacs.

## Ed's Environment
I've created a shell script that starts a Docker container (and builds the image if necessary). It's got a bunch of tools all configured just how I like them. So please don't modify it -- but DO feel free to copy it and use it as a base for your own environment. I'm able to start it by running:
`enenvironments/ed/env.sh`

I doubt it will work on Windows, and I'm not even certain it will work on Mac. If I get time, I may try to make it work for those platforms... but I plan on doing my development on a Linux host.

### Lisps
I was able to get `clisp`, `sbcl`, *and* `abcl` installed.

### Other languages
Since `abcl` requires Java, I used that as an excuse to put all my favorite Java tools in the container: `sdkman`, `maven`, `gradle`, `ant`, and `kotlin`. Since this is a Lisp group, I also added `leiningen`. See the `Dockerfile` if your curious how I did it. It's trivially easy once you've got `sdkman` installed. 

### X
I actually have X-Windows working. I did this by mounting a volume to the Unix domain socket (or whatever those things are called) that allows me to communicate with the host's X server. If you're looking to port this to Mac or Windows, it means you'll need to install an X Server. You might also want to communicate with it via TCP instead of Unix domain sockets -- b/c the latter requires a bind mount... which suck on Mac and Windows.

### Editors
#### Vim
I installed vim with some of my favorite plugins (`fugitive`, `pathogen`) for when I get frustrated with `emacs`.

#### Emacs
I installed `emacs` via `spacemacs`. I started with vanilla `emacs` and got a little frustrated. Then I realized that `spacemacs` was pretty agreeable, so I installed it.

##### Emacs Notes
This is just a place for me to log things I learn about emacs that don't really belong in comments in configuration files.

In lisp-mode, I seemed to need to hit esc twice to get back to vi command mode in spacemacs. [This](https://evil.readthedocs.io/en/latest/faq.html) cleared up the issue, at least. Now I run emacs in a window instead of the terminal.



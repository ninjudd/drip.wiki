Here's how to integrate Drip with your favorite JVM languages. If your language of choice is missing, please add it. If you need help getting it working, join us in [#flatland](irc://irc.freenode.net/#flatland) on IRC.

## Clojure &mdash; Leiningen

You can use Drip with [Leiningen](https://github.com/technomancy/leiningen) to
make tasks faster. For now, you'll need to install Drip and then check out the
`drip` branch of Leiningen. Then add the following to your `~/.lein/leinrc`
file:

    LEIN_JAVA_CMD=${LEIN_JAVA_CMD-drip}

If you want to temporarily disable or bypass Drip, you can set LEIN_JAVA_CMD 
back to java in your shell.

Leiningen support for Drip is still experimental, so please report any problems you have in [#flatland](irc://irc.freenode.net/#flatland).
To use drip with Scala, first you need to download Scala:

    curl http://www.scala-lang.org/downloads/distrib/files/scala-2.9.2.tgz > scala-2.9.2.tgz
    tar xzf scala-2.9.2.tgz
    cd scala-2.9.2

Then set the `JAVACMD` environment variable:

    export JAVACMD=drip

Now you can run code like this:

    bin/scala -e 'println(4 * 5 * 6 * 9)'

Or start a repl:

    bin/scala
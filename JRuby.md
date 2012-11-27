To use Drip with JRuby, first you need to download a JRuby jar:

    curl http://jruby.org.s3.amazonaws.com/downloads/1.6.7.2/jruby-complete-1.6.7.2.jar > jruby.jar

Then you can run some code like this:

    drip -cp jruby.jar org.jruby.Main -e 'puts 8 * 8'

Drip also works with the `jruby` launcher:

    curl http://jruby.org.s3.amazonaws.com/downloads/1.6.7.2/jruby-bin-1.6.7.2.tar.gz > jruby-1.6.7.2.tgz
    tar xzf jruby-1.6.7.2.tgz
    cd jruby-1.6.7.2

Just set the JAVACMD environment variable:

    export JAVACMD=$(which drip)

Or provide a path if drip is not on your PATH:

    export JAVACMD=~/bin/drip

Now you can run code like this:

    bin/jruby -e 'puts 9 * 9'

## Performance

JRuby starts up quite a bit faster with Drip.

    $ drip kill
    $ time java -cp jruby.jar org.jruby.Main -e 'puts 8 * 8' # 64
    real    0m1.637s
    user    0m1.950s
    sys     0m0.116s
    $ time drip -cp jruby.jar org.jruby.Main -e 'puts 8 * 8' # 64
    real    0m0.178s
    user    0m0.049s
    sys     0m0.053s

The `jruby` script optimizes startup time, but it is still faster with Drip.

    $ drip kill
    $ time bin/jruby -e 'puts 9 * 9' # 81
    real    0m0.676s
    user    0m0.670s
    sys     0m0.090s
    $ time bin/jruby -e 'puts 9 * 9' # 81
    real    0m0.184s
    user    0m0.057s
    sys     0m0.059s
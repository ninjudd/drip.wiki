To use Drip with JRuby, first you need to download a JRuby jar:

    curl http://jruby.org.s3.amazonaws.com/downloads/1.6.7.2/jruby-complete-1.6.7.2.jar > jruby.jar

Then you can run some code like this:

    drip -cp jruby.jar org.jruby.Main -e 'puts 8 * 8'

## Performance

JRuby starts up quite a bit faster with Drip.

    $ drip kill
    $ time drip -cp jruby.jar org.jruby.Main -e 'puts 8 * 8' # 64
    real    0m1.637s
    user    0m1.950s
    sys     0m0.116s
    $ time drip -cp jruby.jar org.jruby.Main -e 'puts 8 * 8' # 64
    real    0m0.178s
    user    0m0.049s
    sys     0m0.053s
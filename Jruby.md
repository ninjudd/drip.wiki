To use drip with JRuby, first you need to download a JRuby jar:

    curl http://jruby.org.s3.amazonaws.com/downloads/1.6.7.2/jruby-complete-1.6.7.2.jar > jruby.jar

Then you can run some code like this:

    drip -cp jruby.jar org.jruby.Main -e 'puts 8 * 8'


Visit the **[NetRexx website](http://www.netrexx.org/)** for more information about NetRexx.

To install `drip` follow the instructions for your OS as given on the main [Github page](https://github.com/flatland/drip).

For the typical NetRexx development grunt work (edit/compile/test) `drip` can be used as simply as:
```
  drip -cp $CLASSPATH myprog
```
As a simple drop-in for the `java` command, your usual aliases will apply.  Fancier usage (NetRexx compilation, e.g.) is left as an exercise for the reader.  Note: The `NetRexxC.sh` script as distributed calls `java` directly on lines 44 and 52.

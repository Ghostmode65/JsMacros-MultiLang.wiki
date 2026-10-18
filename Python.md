## Graalvm
Download a [Graalvm](https://github.com/graalvm/graalvm-ce-builds/releases/) release. Extract the folder and have minecraft runs `jvm/bin/java`. <br>
Prism launcher -> Settings -> Java -> Java Executable , Use browse and just click on java in `jvm/bin/`.


## Switching Python Engines 
Legacy has jython running by default, in settings this can be switched to run Graalpy. <br>
Community and Reloaded run Graalpy by default, in settings this can be switched to run jython. <br>

## Graalpy
Graalpy comes with all its native libraries. +100mb


## Jython (wagyourtail)

Jython doesn't auto-coerce functions to consumers, so use the extra `library: consumer` <br>

### Methods <br>
`toConsumer(function)` <br>
Example: `consumer.toConsumer(func)`<br>
<br>
`toBiConsumer(function)` <br>
Example: `consumer.toBiConsumer(func)` <br>


consumers aren't automatically created from py functions so use: <br>
```
from java.util.function import Consumer

class jc(Consumer):
    def __init__(self, fn):
        self.accept=fn
same thing for BiConsumers basically.```
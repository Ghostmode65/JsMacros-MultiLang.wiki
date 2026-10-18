All libraries provided by JsMacros need a : rather than a . because of how methods of classes are accessed in lua. ie. Chat:log("test")

## Settings <br>
In settings you can enable Luava on versions running Java 21 and up <br>
luava JIT has less supported error handling, scripts can leak and can't be killed, jsmacros likely can't stop the script even if forcibly closed. Huge Speed increase for non java calls.


splitGlobalContext (Requires `useGlobalContext` to also be enabled) <br>
In Lua you can't normally communicate between 2 running scripts, and attempting to run multiply scripts with `useGlobalContext` causes scripts to lock up and crash . `splitGlobalContext` separates globals into separate pools allowing multiply scripts to run while still keeping global functionality. 2 scripts in different pools can't access each other's globals. 


## Methods

### JavaWrapper

`JavaWrapper:toDouble()` <br>
`JavaWrapper:toFloat()` <br>
`JavaWrapper:toInteger()` <br>
`JavaWrapper:toLong()` <br>
`JavaWrapper:unicode(symbol or code)` Lua 5.2 does not support utf8 Unicode 

`Javawrapper:pcall()` and `Javawrapper:xpcall()` to pass down error object. <br>
- `.result` returns a table, this is where anything returned will be. Example: `table.unpack(response.result)` or `response.result[1]` <br>
- `.error` return a error helper with | `.file` | `.getString` | `.line` <br>

`JavaWrapper:list(<class>):`, returns methods/fields as a table, <br>
- `methods(getDeclared <boolean>)` <br>
- `fields(getDeclared <boolean>)` <br>

### GlobalContext

`GlobalContext:release()`  <br>
`GlobalContext:destroyPool(<name>)` <br>
`GlobalContext:getPool()` returns global pool name <br>
`GlobalContext:isGlobal()` <br>
- `GlobalContext:loadscript(script str , name)` load a script into a existing or new pool, similar function to `loadscript()`
- Force a script into a global pool with `--@gobal-force` on line 1. <br>

When `GlobalContext:release()` is used in a script, it doesn't have to be at the last line. It will turn all its global variables into local variables and split off from the pool. Globals in the pool still remain.  <br>


### luava

Run luava instances while using LuaJ.

`JavaWrapper:luava(JIT, async) returns luavaHelper` <br>
`luavaHelper:execute(string or file)`  <br>
- Globals, functions, modules, and compiled-code caches persist between executions. <br>
- When async is not enabled it can return values, else nil. <br>
`luavaHelper:close()` <br>
`luavaHelper:isClosed()` <br>
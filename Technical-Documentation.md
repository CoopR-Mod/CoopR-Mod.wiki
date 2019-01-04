# Preface
The following text will cover all CoopR-Mod specific technical details.
## Debugging
CoopR-Mod defines several macros for logging. This is the logging format:
```
[<machine>] COOPR.<addon>.<level> - "the log text"
```
So if you use a INFO log macro `INFO("this works")` in a function that is defined in the **lobby** addon and the function is only executed on the server the output would look like this:
```
[Server] COOPR.LOBBY.info - "this works"
```

| Name| Example | in RPT | 
| ------------- |:-------------|:-------------| 
|INFO|INFO("This is an information")||
|INFO2|INFO2("This is an information about %1", "stuff I saw")| |


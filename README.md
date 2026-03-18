# glisten

Simple python logging library - because I write this code in every project.

## Usage

```
import glisten

log = glisten.log.Logger('.log')

log.warn('A warning message')
```

produces:

`>>> [Warning] A warning message`.

You can set `verbose_mode` to False to suppress terminal messages (though it will always log to disk):

```
import glisten

log = glisten.log.Logger('.log', verbose_mode=False)

log.warn('Terminal can\'t see this')
```

will produce no terminal output, but `.log` will contain `[Warning] Terminal can't see this`. Note that the file output is always overwritten when the logger is instantiated.

Newlines get nicely formatted:

```
import glisten

log = glisten.log.Logger('.log')

log.warn("""This is a long message.
It spans multiple lines.
I like pizza.""")
```

produces:

```
[Warning] This is a long message.
    |     It spans multiple lines.
    |     I like pizza.
```

## Log types

The following table describes the spec. In each, the function signature looks like `log.function("Foobar!")`

| Human readable name | Function name | Sample output     | Header colour |
| ------------------- | ------------- | ----------------- | ------------- |
| Warning             | warn()        | [Warning] Foobar! | Yellow        |
| Error Message       | error()       | [Error] Foobar!   | Red           |
| Information         | info()        | [Info] Foobar!    | Cyan          |
| Status              | status()      | [Status] Foobar!  | Green         |


## Deprecations

`glisten` also provides a deprecation wrapper as a function decoration. One can use it as follows:

```
import glisten
log = glisten.log.Logger('.log')

@log.deprecate
def my_deprecated_function():
    return
```

Any time this function is called, glisten will output `[Deprecation] Function "my_deprecated_function" is deprecated.`, and log it to file.
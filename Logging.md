Every file/class which should be able to log something, needs to create a new instance of Logger:

```javascript
const Logger = global.req('classes/Log.class');

// class
class Something {
    constructor() {
        this._logger = new Logger();
    }
}

// or plain
const logger = new Logger();
```
This enables the Logger to detect the calling file and provide better log messages.

Right now Logger logs directly to the console and errors to `log/errors.log`. Normally `trace` and `debug` messages aren't shown, only in developer mode you'll be able to see them.

The following log functions are available (and are prioritized in that order):

- off
- trace
- debug
- info
- warn
- error
- fatal
- all

They can be used like this: 
`this._logger.warn('Some thing', someVariable);`. 

### Stack trace
If you use `.error()` or `.fatal()` you'll notice, that a stack trace is automatically added. If you want to add this on another function as well, for example for debugging purposes, you can use the Logger like this:
`this._logger.withStack.debug(something);`. 

The prefix `.withStack` can be added to every log function to append the stack trace.

### Example
![Logger Example](https://dev.jukn.de/LoggerExample.png)
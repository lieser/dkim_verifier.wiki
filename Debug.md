Use the following preferences to control debugging. Note that these may change in the future.

### extensions.dkim_verifier.debug
This can also be set through the add-ons option dialog.

##### False
The default. Overall log level is set to "Error". This means that logging messages with a lower level than "Error" are not shown.
##### True
Overall log level is set to "All". Use *extensions.dkim_verifier.logging.console* and *extensions.dkim_verifier.logging.dump* to set the log level in detail.


### extensions.dkim_verifier.logging.console
Log level for the *Error Console*. Available log levels are "Fatal", "Error", "Warn", "Info", "Config", "Debug", "Trace", "All".

Default is "Debug".

### extensions.dkim_verifier.logging.dump
Log level for the native console. Available log levels are "Fatal", "Error", "Warn", "Info", "Config", "Debug", "Trace", "All".

Default is "Debug".

### extensions.dkim_verifier.debugLevel
#### 0
The default.
#### 2
The canonicalized body of the currently viewed message is saved to the *bodyCanon.txt* file in the systems temporary directory.

### extensions.dkim_verifier.sql.logging.console
If this preference exists, it specifies which SQL logging messages are shown in the *Error Console*. Available log levels are "Fatal", "Error", "Warn", "Info", "Config", "Debug", "Trace", "All".

### extensions.dkim_verifier.sql.logging.dump
If this preference exists, it specifies which SQL logging messages are shown in the native console. Available log levels are "Fatal", "Error", "Warn", "Info", "Config", "Debug", "Trace", "All".
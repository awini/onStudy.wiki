Logging configuration locates in  log_config.py file.
Now exist two handlers:
1) File Handler with level INFO. File locates in ./logs dir.
2) Stream Handler with level DEBUG (use ONLY if sets.DEBUG == True)

Loggers are sets up for 'handlers', 'db', 'scripts' dirs. For main.py uses logger 'main'.

For set up logger in py file use:

    from logging import getLogger
    log = getLogger(__name__)

and then you 'log' for send log messages (log.debug('some msg'), log.info('some msg 2'), etc...)

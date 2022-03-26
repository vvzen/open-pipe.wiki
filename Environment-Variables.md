# Environment variables

All of the environment variables used by OpenPipe are prefixed with OPENPIPE, so that one can easily inspect them by doing something like:

```bash
$ env | grep OPENPIPE
```

### OPENPIPE_LOG

By default, it's not set. Set it to "DEBUG" to enable additional debugging. Set it to something like DEBUG %(asctime)s-%(filename)s: to specify a custom string for the logging formatter used by OpenPipe.

### OPENPIPE_CONFIG_PATH

Search path of the configuration files (.toml) used by OpenPipe.
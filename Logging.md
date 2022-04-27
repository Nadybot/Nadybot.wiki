# Configuring logging

Nadybot uses Monolog for logging. This is one of the most powerful logging frameworks for PHP, yet surprisingly lightweight at its core.
To configure it, Nadybot uses a single .json file that holds all information about what to log where, without you requiring to do any coding.

## Modifying the configuration

Because `conf/logging.json` is part of the git repository, you will have to create your own copy, edit it, and then tell the bot where to find it with `--log-config=<filename>`. So something like `php main.php --log-config=conf/my_logging.json conf/config.php`.

> **WARNING**
> Do not edit the stock logging configuration

## Use cases

### Log errors into a separate file

This will make all errors with level "error" and higher log into `log/<bot name>.<dimension>/nadybot_<year>-<month>.errors` - so 1 file per month. If you wish to change this to 1 file per day, modify the `"dateFormat": "Y-m"` to `"dateFormat": "Y-m-d"` 

```diff
                        "dateFormat": "Y-m"
                    }
                }
            },
+           "errors": {
+               "type": "rotating_file",
+               "formatter": "file",
+               "options": {
+                   "fileName": "nadybot.errors",
+                   "maxFiles": 0,
+                   "level": "error"
+               },
+               "calls": {
+                   "setFilenameFormat": {
+                       "filenameFormat": "{filename}_{date}",
+                       "dateFormat": "Y-m"
+                   }
+               }
+           }
        },
        "channels": {
            "*": "notice"
        }
    }
}
```
# Aliases

You can add aliases for search terms in the config:

Example aliases config:
```toml
[aliases]
ff = "firefox"
vic = "voice"
```

this will let you use "ff" to search for firefox and any apps that start with "firefox" etc.

however this takes priority over your search term, so if you were to try to use "ff" to search for an app other than firefox, it won't work
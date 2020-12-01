# User functions

You can use your own user functions as long as ALL the nodes on your network have these functions registered and as soon as the database is loaded, otherwise the nodes will not agree on the result of transactions (if these functions are used for writing).

Notice that only DETERMINISTIC functions are allowed, for the same reason.

If there are nodes with different programming languages then make sure that the functions return exactly the same values regardless of the language.

Notice also that these functions can be called on a different thread. Avoid using the database on them.

If possible, code these functions in C in a loadable extension and use it on all the nodes.


# Loadable extensions

You can use loadable extensions as long as ALL the nodes on your network have these extensions loaded, otherwise the nodes will not agree on the result of transactions (if extensions are used for writing).

Extensions should be loaded via URI when opening the database, like this:

```
"file:data.db?blockchain=on&...&extension=<extension_path>"
```


# Spatialite

If your application complies with the Spatialite license then you can use it with AergoLite.

Follow the instructions above for loadable extensions.

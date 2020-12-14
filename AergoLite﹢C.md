You can use AergoLite on C in a very similar way we use SQLite on it.
The difference is the arguments on URI and the checking for database readiness just after opening it.

Example:

```C
#include "sqlite3.h"

int main() {
  sqlite3 *db;
  int rc;

  rc = sqlite3_open("file:test.db?blockchain=on&discovery=local:4329&password=test", &db);
  // if (rc != SQLITE_OK) ...

  puts("waiting approval...");

  while(1){
    int result;
    rc = db_query_int32(&result, db, "PRAGMA db_is_ready");
    //if (rc != SQLITE_OK) ...
    if (result == 1) break;
    sleep_ms(1000);
  }

  puts("the local database is ready");

  // now the application can access the database using common SQLite interface

}
```

Then compile the application linking it to the AergoLite library:

### Linux and Mac

```
gcc app.c -o app -laergolite
```

### Windows

```
gcc app.c -o app -L/path/to/aergolite -lsqlite3
```


## Additional code examples

Signing a transaction from the blockchain admin:

```C
static void on_sign_transaction(sqlite3_context *context, int argc, sqlite3_value **argv){
  char *data = sqlite3_value_text(argv[0]);
  char signature[128], result[256];

  printf("transaction to be signed: %s\n", data);
  sign(data, privkey, signature);
  snprintf(result, sizeof(result), "%s:%s", pubkey, signature);  /* both in hex format */
  sqlite3_result_text(context, result, -1, SQLITE_TRANSIENT);
}

sqlite3_create_function(db, "sign_transaction", 1, SQLITE_UTF8 | SQLITE_DETERMINISTIC,
  NULL, &on_sign_transaction, NULL, NULL);
```

Receiving a notification of a processed transaction:

```C
static void on_processed_transaction(sqlite3_context *context, int argc, sqlite3_value **argv){
  long long int nonce = sqlite3_value_int64(argv[0]);
  char *status = sqlite3_value_text(argv[1]);

  printf("transaction %lld: %s\n", nonce, status);

  sqlite3_result_null(context);
}

sqlite3_create_function(db, "transaction_notification", 2, SQLITE_UTF8 | SQLITE_DETERMINISTIC,
  NULL, &on_processed_transaction, NULL, NULL);
```

Receiving notification of local db update:

```C
static void on_db_update(sqlite3_context *context, int argc, sqlite3_value **argv){
  puts("update received");
  sqlite3_result_null(context);
}

sqlite3_create_function(db, "update_notification", 1, SQLITE_UTF8 | SQLITE_DETERMINISTIC,
  NULL, &on_db_update, NULL, NULL);
```

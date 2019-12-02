We can use a modified version of the [SQLite JDBC Driver](https://github.com/xerial/sqlite-jdbc) to interface with AergoLite

Here are the steps to use it:

### 1. Install AergoLite on your computer

### 2. Download the modified JDBC driver

The `jar` file can be downloaded from [here](https://github.com/Willena/sqlite-jdbc-crypt/releases)

You may also need the [JSON parser](http://litesync.io/json-20140107.jar)

Put them on the same folder as your java/class files.

### 3. Compile a native AergoLite wrapper

```
cd aergolite
make amalgamation
cd ..
git clone --depth=1 https://github.com/aergoio/aergolite-jdbc
cd aergolite-jdbc
make native SQLITE_SOURCE="/path/to/aergolite/amalgamation"
cd ..
```

### 4. Compile and run your java application

On Linux and Mac:

```
javac -classpath ".:sqlite-jdbc-3.30.1.jar:json-20140107.jar" <your_app.java>
java -classpath ".:sqlite-jdbc-3.30.1.jar:json-20140107.jar" <your_app>
```

On Windows:

```
javac -classpath ".;sqlite-jdbc-3.30.1.jar;json-20140107.jar" <your_app.java>
java -classpath ".;sqlite-jdbc-3.30.1.jar;json-20140107.jar" <your_app>
```


### Example code

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import org.json.*;

public class Node2 {

  public static void main(String[] args) {
    Connection connection = null;

    try {
      // set the path to and name of the generated native driver
      System.setProperty("org.sqlite.lib.path", "/path/to/libsqlitejdbc");
      System.setProperty("org.sqlite.lib.name", "libsqlitejdbc.jnilib");

      // create a database connection
      String uri = "file:data.db?blockchain=on&discovery=tcp://127.0.0.1:1234";
      connection = DriverManager.getConnection("jdbc:sqlite:" + uri);

      // print some text
      System.out.println("the local database is open");

      Statement statement = connection.createStatement();
      // check if the tables were created
      while (true) {
        ResultSet rs = statement.executeQuery("PRAGMA blockchain_status");
        rs.next();
        String result = rs.getString(1);
        System.out.println("status: " + result);
        JSONObject obj = new JSONObject(result);
        if (obj.getInt("blockchain.last_block") > 1) break;
        Thread.sleep(3000);
      }

      // print some text
      System.out.println("block 2 applied. listing devices");

      ResultSet rs = statement.executeQuery("select * from devices");
      while (rs.next()) {
        // read the result set
        System.out.println("name = " + rs.getString("name"));
        System.out.println("id = " + rs.getInt("id"));
      }

      // keep the app open
      while (true) { Thread.sleep(1000); }
    }
    catch (SQLException e) {
      System.err.println(e.getMessage());
    }
    catch (Exception e) {
      System.out.println(e);
    }
    finally {
      try {
        if (connection != null) connection.close();
      }
      catch (SQLException e) {
        // connection close failed.
        System.err.println(e);
      }
    }
  }
}
```

Signing a transaction from the blockchain admin:

```java
      Function.create(connection, "sign_transaction", new Function() {
        protected void xFunc() {
          String txn = value_text(0);
          System.out.println("txn to be signed: " + txn);
          byte[] signature = sign(txn, privkey);
          result(bytesToHex(pubkey) + ":" + bytesToHex(signature));
        }
        private byte[] sign(String data, byte[] pk) {
          return ...;  // it must use the secp256k1 elliptic curve
        }
      });
```

Receiving a notification of a processed transaction:

```java
      Function.create(connection, "transaction_notification", new Function() {
        protected void xFunc() {
          long nonce = value_long(0);
          String status = value_text(1);
          System.out.println("transaction " + nonce + ": " + status);
          result();
        }
      });
```

Receiving notification of local db update:

```java
      Function.create(connection, "update_notification", new Function() {
        protected void xFunc() {
          System.out.println("update received");
          result();
        }
      });
```
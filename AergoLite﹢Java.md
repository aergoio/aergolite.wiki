--- DRAFT ---

We can use a modified version of the [SQLite JDBC Driver](https://github.com/xerial/sqlite-jdbc) to interface with AergoLite

Here are the steps to use it:

1. Install AergoLite on your computer

2. Download the modified JDBC driver

```
wget litesync.io/sqlite-jdbc-3.15.1.jar
wget litesync.io/json-20140107.jar
```

3. Run your java application using a command line like this:

Linux and Mac:

```
java -classpath ".:sqlite-jdbc-3.15.1.jar:json-20140107.jar" <your_class>
```

Windows:

```
java -classpath ".;sqlite-jdbc-3.15.1.jar;json-20140107.jar" <your_class>
```


### Example code

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import org.json.*;

public class Node2
{
  public static void main(String[] args)
  {
    Connection connection = null;
    try
    {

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
      while(rs.next())
      {
        // read the result set
        System.out.println("name = " + rs.getString("name"));
        System.out.println("id = " + rs.getInt("id"));
      }

      // keep the app open
      while (true) { Thread.sleep(1000); }
    }
    catch (SQLException e)
    {
      System.err.println(e.getMessage());
    }
    catch (Exception e)
    {
      System.out.println(e);
    }
    finally
    {
      try
      {
        if(connection != null)
          connection.close();
      }
      catch (SQLException e)
      {
        // connection close failed.
        System.err.println(e);
      }
    }
  }
}
```

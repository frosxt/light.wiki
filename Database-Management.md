light currently supports MySQL and MongoDB management. The functionality allows you to connect to a database, using the appropriate parameters, and it also allows you to disconnect from a database securely.

The Database Handler classes implement `IDatabase` and `IHandler`. The `IDatabase` interface provides basic methods for database handling, which the inheritor classes utilise. The `IHandler` interface provides methods for loading and unloading the handler and allows the database handlers to be stored in a `HandlerManager` to be accessed easily. For more information on `IHandler`s, please see the appropriate wiki section.

## Creating your own database handler
You can create your own database handler by creating a class which extends the `IDatabase` interface.
This would look like such:
``` java
public class ExampleDatabaseHandler implements IDatabase {
    
    @Override
    public void connect() {
        // Connecting the database logic
    }

    @Override
    public void disconnect() {
        // Disconnecting the database logic
    }

    @Override
    public boolean isConnected() {
        // Check if the database is connected logic
    }
}
```

## Connecting to a Mongo Database
A Mongo Database can be connected to by extending the `MongoDatabaseHandler` class and parsing the proper parameters in the super() constructor.
This can be done as follows:
``` java
public class ExampleMongoDatabase extends MongoDatabaseHandler {
    public ExampleMongoDatabase() {
        super(hostname, port, username, password, databaseName, sslEnabled);
    }
}
```

## Connecting to a MySQL Database
A MySQL Database can be connected to by extending the `SQLDatabaseHandler` class and parsing the proper parameters in the super() constructor.
This can be done as follows:
``` java
public class ExampleSQLDatabase extends SQLDatabaseHandler {
    public ExampleSQLDatabase() {
        super(hostname, port, username, password, databaseName);
    }
}
```

# Extra information
* Methods for executing queries and other operations will need to be created yourself
* If you don't register the database as a handler, then you will need to execute the `connect()` method to connect the database. This should be done from the subclasses constructor.
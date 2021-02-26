# Database (Pure Abstract Class)

### Purpose

This is an abstract (pure virtual) class so that extensions to the library are able to have a constant interface for developers.

### Usage

Since this is a base abstract class this is the minimum a database will be able to do. Certain extension may provide more functionality, but for generically linking up to a database, this is the interface.

### Running Queries

Here is an example of inserting data into the database. (SQL may vary slightly depending on database used.)

Examples will use the `Database` class as if it were a concrete class, but in real life, it is abstract and this can not be done. You will need to use an extension that creates a true concrete class.

```c++
#include <Database.hpp>
using namespace simplex; //Easier example reading

int main()
{
    Database connection{"username","password","localhost","Main"};
    connection.query("CREATE TABLE testing(col1 INTEGER);");
    connection.query("INSERT INTO testing (col1) VALUES (1);");
    connection.query("INSERT INTO testing (col1) VALUES (2);");
    
    DataTable result = connection.query("SELECT * FROM testing;");
}
```

Ouput
```
DataTable named result
+--------+
| col1   |
+--------+
| 1      |
|--------|
| 2      |
+--------+
```

### Prepared Statements

The other way to use the database is with prepared statements. Example will do simliar to the above.

```c++
#include <Database.hpp>
#include <SmartRef.hpp>
using namespace simplex; //Easier example reading

int main()
{
    Database connection{"username","password","localhost","Main"};
    connection.query("CREATE TABLE testing(col1 INTEGER);");

    //Notice receiving ownership of a pointer so putting it in a SmartRef
    SmartRef<DatabaseStatement> lifeManager = connection.prepare("INSERT INTO testing (col1) VALUES (?);");
    DatabaseStatement& statement = lifeManager.getRef();

    statement.bind(1);
    statement.execute();

    statement.bind(2).execute();
    
    SmartRef<DatabaseStatement> lifeManager2 = connection.prepare("SELECT * FROM testing WHERE col1 = ? or col1 = ?;");
    DatabaseStatement& statement2 = lifeManager2.getRef();
    
    DataTable result = statement2.bind(1).bind(2).execute();
    DataTable result1 = statement2.bind(1).bind(3).execute();
}
```

Ouput
```
result       result1
+--------+   +--------+
| col1   |   | col1   |
+--------+   +--------+
| 1      |   | 1      |
|--------|   +--------+
| 2      |
+--------+
```
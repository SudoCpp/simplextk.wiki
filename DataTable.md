# DataTable

### Purpose

The `DataTable` class is designed to be a generic way to store string and numerical data. Also, support is being added for memory locations. In the future the `Database` class will also use DataTable's to better represent the data being received from a database.

### Usage

The `DataTable` is comprised of multiple `DataRow` classes, which contain multiple `DataCell` classes. With this design data is able to be expressed as a table with rows and columns. The columns are named and have a type associated with them. If a data is being added with the incorrect type it will throw an exception during runtime. (Unfortunately types are determined at runtime using "reflection". If you apply that term extremely roughly.)

### Example Usage

```c++
#include <simplextk.hpp>
//For easier reading
using namespace simplex;

int main()
{
    DataTable table{};
    table.addColumn<int>("Key").addColumn<string>("Title").addColumn<string>("Author").addColumn<int>("Year");
    table.addRow(1, "Gone With The Wind", "Margaret Mitchell", 1936);
    table.addRow(2, "The Hunger Games", "Suzanne Collins", 2008);

    Console::WriteLine("Table row:0 cell:1: " + table[0][1].getValue<string>());
    Console::WriteLine("Table row:1 cell:2: " + table.getRow(1).getCell(2).getValue<string>());
    Console::WriteLine("Table row:1 cell:3: " + table[1]["Year"].getValue<string>()); //Get number as string
    Console::WriteLine("Years Apart: " + string::FromNumber(table[1][3].getValue<int>() - table[0][3].getValue<int>())); //Get value as numbers and work with them.

    return 0;
}
```

```
Output:
Table row:0 cell:1: Gone With The Wind
Table row:1 cell:2: Suzanne Collins
Table row:1 cell:3: 2008
Years Apart: 72
```
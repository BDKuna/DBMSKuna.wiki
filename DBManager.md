# DBManager

## General overview
The DBManager is the class that implements all the needed methods to interact with the database, including:
- Creating tables
- Deleting tables
- Selecting data
- Inserting data
- Deleting data
- Creating indexes
- Deleting indexes
- Importing CSVs

All methods have correct error-handling to ensure no crashes happen.

The DBManager class is a singleton, meaning all instances of it will be the same object.

## Usage
To use the DBManager, import it from core/dbmanager.py as follows:
```python
from core.dbmanager import DBManager
```

And initialize the object as follows:
```python
dbmanager = DBManager()
```

## Schemas
Some methods may require an Schema object, which contains all the information needed for the method to work. The schemas can be found on core/schema.py.

For example, when creating a table, you need a TableSchema object that has Column objects defined as follows:
```python
class Column:
    def __init__(self, name, data_type : DataType, is_primary = False, index_type = IndexType.NONE, varchar_length = None, index_name = None):
        self.name = name
        self.data_type = data_type
        self.is_primary = is_primary
        self.index_type = index_type
        self.index_name = index_name
        self.varchar_length = varchar_length

class TableSchema:
    def __init__(self, table_name: str = None, columns: list[Column] = None):
        self.table_name = table_name.lower() if table_name else None
        self.columns = columns if columns else []
        
        # etc.
```

To build these object is an easier manner, you can use our Builders for these object, found in core/schemabuilder.py.

## Creating tables
To create a table, you first need to build a TableSchema object, and call the `create_table()` method, which requires the table schema, and a `if_not_exists` bool. If `if_not_exists` is True, the method won't throw an error if the table already exists.

## Deleting tables
To delete a table, you need to call the `drop_table()` method, which requires a table name and a `if_exists` bool. If `If_exists` is True, the method won't throw an error if the table doesn't exist.

## Selecting data
To select data, you first need to build a SelectSchema object, and call the `select()` method, which requires the select schema.

## Inserting data
To insert data, you need to call the `insert()` method, which requires a table name, a list of values to be inserted, and a list of column names that specify the order of the values.

## Deleting data
To delete data, you need to first build a DeleteSchema object, and call the `delete()` method, which requires the delete schema.

## Creating indexes
To create an index, you need to call the `create_index()` method, which requires a table name, an index name, a list of columns to be indexed (as of now only indexing on 1 column is supported), and an IndexType object found on core/schema.py.

## Deleting indexes
To delete an index, you need to call the `drop_index()` method, which requires a table name and an index name.

## Importing CSVs
To import a csv, you need to call the `import_csv()` method, which requires a table name and the path of the csv.
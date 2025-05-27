# DBManager Technical Explanation

**Most of the code extracts shown in this section are simplified for brevity**. The complete code for the DBManager can be found [here](https://github.com/BDKuna/DBMSKuna/blob/main/core/dbmanager.py).

## The DBManager class
The DBManager is a singleton class defined as follows:

```python
class DBManager:
    _instance = None

    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super(DBManager, cls).__new__(cls)
            cls._instance._initialized = False
        return cls._instance

    def __init__(self):
        if self._initialized:
            return
        self.tables_path = f"{os.path.dirname(__file__)}/../tables"
        self.logger = logger.CustomLogger("DBManager")
        self.indexes = {}
        self._initialized = True

    def error(self, error : str):
        raise RuntimeError(error)
```

As such we ensure that all instances of DBManager are the same.

## File management
All data that needs to be stored on secondary memory is stores on the tables directory, where one directory per table will be created. On each table, we save the table's metadata on metadata.dat, the table's records on {table_name}.dat, and each index on {table_name}_{column_name}_{index_type}.dat.

The table's metadata is a TableSchema object saved using the pickle library. A TableSchema object is defined as follows:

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

The DBManager has methods for getting and saving this metadata, defined as follows:

```python
    def get_table_schema(self, table_name : str) -> TableSchema:
        path = f"{self.tables_path}/{table_name}"
        if os.path.exists(path):
            with open(f"{path}/metadata.dat", "rb") as file:
                return pickle.load(file)
        else:
            self.error("table doesn't exist")

    def save_table_schema(self, table_schema : TableSchema, path : str) -> None:
        with open(f"{path}/metadata.dat", "wb") as file:
            pickle.dump(table_schema, file)
```

Each index creates its own files when initialized if needed, and if the files already exist, they are read instead. As such, when we want to use an index, we use the following method:

```python
def get_index(self, table_schema : TableSchema, column_name : str):
        index_name = f"{table_schema.table_name}.{column_name}"
        if index_name in self.indexes:
            return self.indexes[index_name]
        index = None
        for column in table_schema.columns:
            if column.name == column_name:
                index_type = column.index_type
                match index_type:
                    case IndexType.AVL:
                        index = AVLTree(table_schema, column)
                    case IndexType.ISAM:
                        index = ISAMIndex(table_schema, column)
                    case IndexType.HASH:
                        index = ExtendibleHashTree(table_schema, column)
                    case IndexType.BTREE:
                        index = BPlusTree(table_schema, column)
                    case IndexType.RTREE:
                        index = RTreeIndex(table_schema, column)
                    case IndexType.NONE:
                        index = NoIndex(table_schema, column)
                    case _:
                        pass
        self.indexes[index_name] = index
        return index
```

## Creating tables
To create a table, we use a TableSchema object. The method to create a table is defined as follows:

```python
    def create_table(self, table_schema : TableSchema, if_not_exists : bool = False) -> None:
        path = f"{self.tables_path}/{table_schema.table_name}"
        if os.path.exists(path):
            if not if_not_exists:
                self.error("table already exists")
            else:
                return
        else:
            if not table_schema.columns:
                self.error("the table must have at least 1 column")

            counter = Counter(column.name for column in table_schema.columns)

            repeats = [name for name, count in counter.items() if count > 1]
            if len(repeats) > 0:
                self.error(f"the table can't have multiple columns with the same name (repeated names: {','.join(repeats)})")

            counter = Counter(column.is_primary for column in table_schema.columns)
            if counter[True] == 0:
                self.error(f"the table must have a primary key")
            if counter[True] > 1:
                self.error(f"the table can only have one primary key")
            
            for column in table_schema.columns:
                # check errors and set default index types
            
            os.makedirs(path)
            self.save_table_schema(table_schema, path)

            for column in table_schema.columns:
                print(column.index_type)
                self.get_index(table_schema, column.name)
            
            self.logger.info("Table created successfully")
```

After checking for posible errors, we create a new directory of the table. As explained previously, the table will be created on tables/{table_name}. We then call `save_table_schema()`, iterate on every column and initialize all the indexes calling `get_index()`.

## Deleting tables


## Selecting data


## Inserting data


## Deleting data


## Creating indexes


## Deleting indexes


## Importing CSVs

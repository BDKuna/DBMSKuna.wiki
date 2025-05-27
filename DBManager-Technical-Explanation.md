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

## Schemas

## File management
All data that needs to be stored on secondary memory is stored on the tables directory, where one directory per table will be created. On each table, we save the table's metadata on metadata.dat, the table's records on {table_name}.dat, and each index on {table_name}_{column_name}_{index_type}.dat.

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

## The Record File
The RecordFile class is in charge managing the physical storing of the data. It works as a heap file with free list nodes, such that it ensures that a record always stays on the same position on the file, and deletions are handled efficiently. Like this, when an index points to a position on the heap file, that pointer will always be valid.

The full code for the Record File can be found [here]().

The RecordFile implements methods that will help append a new record, read a position, delete a position, and clear the file, defined as follows:

```python
	def append(self, record: Record) -> int:
		"""Append a record to the file and return its position"""
		self.logger.warning(f"APPENDING Record {record.values}")
		if self._get_header() == -1:
			return self._append_node(record)
		tdel_pos = self._get_header() # position of the record to delete
		del_node = self._read_node(tdel_pos) # read the node to delete
		self._set_header(del_node.next_del) # update the header to the next free record
		self._patch_node(tdel_pos,FreeListNode(record)) # append the new record to the deleted node
		return tdel_pos
	
	def read(self, pos: int) -> Record:
		"""Read a record from the file at the given position"""
		self.logger.warning(f"READING Record at pos {pos}")
		node = self._read_node(pos)
		if node.next_del == -2:
			return node.record
		else:
			self.logger.notFoundRecord(self.filename, pos)
			return None
	
	def delete(self, pos: int)-> Record:
		"""Delete a record at the given position and add it to the free list"""
		self.logger.warning(f"DELETING Record at pos {pos}")
		tdel_node = self._read_node(pos) #to delete node
		tdel_node.next_del = self._get_header()
		self._set_header(pos)
		self._patch_node(pos, tdel_node)
		return tdel_node.record

	def clear(self):
		self.logger.info("Cleaning data, removing files")
		os.remove(self.filename)
```

For this, we need a Record object, that will store the record values and related information like the table schema. It alsos handles the packing and unpacking of data using the struct library. The Record class is defined as follows:

```python
class Record:
	def __init__(self, schema: TableSchema, values: list):
		self.schema = schema
		self.values = values
		self.id = values[0] # no deberia estar esto
		self.format = utils.calculate_record_format(schema.columns)
		self.size = struct.calcsize(self.format)
		self.logger = logger.CustomLogger(f"RECORD-{schema.table_name}".upper())
```

The packing and unpacking methods are defined as follows:
```python
	def pack(self):
		packed = []
		for col, val in zip(self.schema.columns, self.values):
			if col.data_type == DataType.POINT:
				packed.append(val[0])
				packed.append(val[1])
			elif col.data_type == DataType.VARCHAR:
				packed.append(utils.pad_str(val, col.varchar_length))
			else:
				packed.append(val)
		return struct.pack(self.format, *packed)

	@classmethod
	def unpack(cls, schema:TableSchema, raw_bytes):
		format = utils.calculate_record_format(schema.columns)
		values = list(struct.unpack(format, raw_bytes))
		final_values = []
		i = 0
		col_idx = 0
		while col_idx < len(schema.columns):
			col = schema.columns[col_idx]
			if col.data_type == DataType.VARCHAR:
				final_values.append(values[i].decode().strip("\x00"))
				i += 1
			elif col.data_type == DataType.FLOAT:
				final_values.append(round(float(values[i]), 6))
				i += 1
			elif col.data_type == DataType.POINT:
				x = round(float(values[i]), 6)
				y = round(float(values[i+1]), 6)
				final_values.append((x, y))
				i += 2
			else:
				final_values.append(values[i])
				i += 1
			col_idx += 1

		return cls(schema, final_values)
```
The packing and unpacking of data depends on the DataType of the column.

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

            # check that there are no repeated columns

            # check that exactly one primary key exists
            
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
To delete a table we simply remove the directory tables/{table_name} as follows:

```python
def drop_table(self, table_name : str, if_exists : bool = False) -> None:
        path = f"{self.tables_path}/{table_name}"
        if os.path.exists(path):
            shutil.rmtree(path)
        else:
            if not if_exists:
                self.error("table doesn't exist")
            else:
                return
```

## Selecting data
To select data, we use a SelectSchema object. The method is defined as follows:

```python
def select(self, select_schema : SelectSchema) -> dict[str, list]:
        table = self.get_table_schema(select_schema.table_name)
        column_names = [column.name for column in table.columns]
        if not select_schema.all:
            # check that selected columns exist
        
        if select_schema.limit != None:
            # check that the limit is positive

        if select_schema.condition_schema.condition:
            bitmap = self.select_condition(table, select_schema.condition_schema.condition)
        else:
            bitmap = bitarray(1)
            bitmap.setall(1)
        if select_schema.order_by == None:
            result = self.retrieve_data(table, bitmap, select_schema.limit)
        else:
            result = self.retrieve_data(table, bitmap)
            # order data
        if not select_schema.all:
            # map data to the selected columns
        final_result = []
        for record in result:
            if record:
                # transform tuples into strings
                final_result.append(record.values)
        return {
            'columns': column_names if select_schema.all else select_schema.column_list,
            'records': final_result
        }
```

This method uses `select_condition()` and `retrieve_data()`. The full explanation of `select_condition()` can be seen [here](DBManager-Technical-Explanation#evaluating-conditions). The full explanation of `retrieve_data()` can be seen [here](DBManager-Technical-Explanation#retrieving-data).

For now, we can assume that `retrieve_data()` returns a list of Records and it needs a table schema, and a bitmap, where the bit n + 1 represents that we want to retrieve the Record on the nth position of the RecordFile, and if the first bit is 1, it means we also want to retrieve the rest of the data (from the final bit onwards, as the length of the bitmap may not be the length of the RecordFile). We can also assume that `select_condition()` returns a bitmap where the bit n + 1 represents that the Record on the nth position of the RecordFile fulfills the condition, and the first bit represents if the rest of the data that isn't on the bitmap fulfills the condition.

As such, after calling `retrieve_data()` we now have a list of Records, and we return the list of columns and a list of values of each Record.

## Inserting data
To insert data, we need a table name, a list of values, and a list of columns that map the order of the values. The method is defined as follows:

```python
    def insert(self, table_name:str, values: list, columns: list):
        tableSchema: TableSchema = self.get_table_schema(table_name)
        table_columns = [column.name for column in tableSchema.columns]

        # check that the specified columns match the table's columns and the number of values match the number of columns

        # reorder values

        for i, value in enumerate(reordered_values):
            # check that inserted values correspond to each column's data type
            # if the inserted value is a string, check that it doesn't exceed the varchar limit

        record = Record(tableSchema, reordered_values)
        record_file = RecordFile(tableSchema)
        pos = record_file.append(record)

        for i, column in enumerate(tableSchema.columns):
            index = self.get_index(tableSchema, column.name)
            if index:
                index.insert(pos, record.values[i])
```
To insert data, we need to first build a Record object with the values, get the Record File, insert the Record and get the position it was inserted in. Now that we have the position, we can iterate over the columns, and if they have an index, we insert the value and position on the index. As such, we also correcty update all indexes to ensure they point to the new record.

## Deleting data
To delete data, we need a DeleteSchema. The method is defined as follows:

```python
def delete(self, delete_schema : DeleteSchema) -> None:
        table = self.get_table_schema(delete_schema.table_name)
        bitmap = self.select_condition(table, delete_schema.condition_schema.condition)
        result = self.retrieve_data_and_delete(table, bitmap)
        for record in result:
            for pos, value in enumerate(record.values):
                index = self.get_index(table, table.columns[pos].name)
                index.delete(value)
```

This method uses `select_condition()` and `retrieve_data_and_delete()`. The full explanation of `select_condition()` can be seen [here](DBManager-Technical-Explanation#evaluating-conditions). The full explanation of `retrieve_data_and_delete()` can be seen [here](DBManager-Technical-Explanation#retrieving-data).

As explained previously, select_condition will return a bitmap of the values that fulfill the condition. `retrieve_data_and_delete()` does the same thing as `retrieve_data()` except that when retrieveing a Record, it also deletes it from the RecordFile.

To ensure the integrity of the indexes, we iterate the results, get the corresponding index, and delete the value from it.

## Creating indexes
To create an index, we need a table name, an index name, a list of columns, and an index type. The method is defined as follows:

```python
    def create_index(self, table_name : str, index_name : str, columns : list[str], index_type : IndexType = None):
        if len(columns) > 1:
            self.error(f"Index on more than one column not supported")
        column_name = columns[0]
        table_schema = self.get_table_schema(table_name)
        column = None
        for i in table_schema.columns:
            if i.name == column_name:
                column = i
                break
        # check that columns exists and it doesn't already have an index

        # set default index if no index type is specified
        
        # check that the index supports the data type

        column.index_type = index_type
        column.index_name = index_name

        self.get_index(table_schema, column_name)

        path = f"{self.tables_path}/{table_name}"
        self.save_table_schema(table_schema, path)

        record_file = RecordFile(table_schema)
        pos = 0
        max_pos = record_file.max_id()

        indexes = table_schema.get_indexes()
        column_index = table_schema.columns.index(column)
        index_structure = indexes[column.name]
        print(index_type)
        if index_type == IndexType.ISAM:
            index_structure.build_index()
            test_isam_integrity(index_structure)
        else:
            while pos < max_pos:
                record = record_file.read(pos)
                if record is not None:
                    value = record.values[column_index]
                    index_structure.insert(pos, value)
                pos += 1
```
When creating the index, we need to get the respective TableSchema, and update the column we want to index. We change the index_type and index_name to the specified values, and call `get_index()` to initialize the index. We then read every value on the RecordFile, and insert the newly indexed value and position into the new index.

## Deleting indexes
To delete an index, we need a table name and an index name. The method is defined as follows:

```python
def drop_index(self, table_name : str, index_name : str) -> None:
        table_schema = self.get_table_schema(table_name)
        for column in table_schema.columns:
            if column.index_name == index_name:
                index = self.get_index(table_schema, column.name)
                # check that the column has an index and it isn't the primary key
                index.clear()
                column.index_type = IndexType.NONE
                column.index_name = None
                path = f"{self.tables_path}/{table_schema.table_name}"
                self.save_table_schema(table_schema, path)
                return
        self.error(f"Index with name '{index_name}' on table '{table_name}' doesn't exist")
```
When deleting an index, we simply call the `clear()` method on the index, which removes the related files, and we then update the column on the TableSchema such that it doesn't have an index and we save the TableSchema.

## Importing CSVs
To import a CSV, we need a table name and a path to the CSV. The method is defined as follows:

```python
    def import_csv(self, table_name: str, csv_path: str):
        table_schema: TableSchema = self.get_table_schema(table_name)

        with open(csv_path, newline='', encoding='utf-8') as csvfile:
            reader = csv.reader(csvfile)
            header = next(reader)

            for col_name in header:
                # check that the columns exist on the table

            column_types = [
                table_schema.get_column_by_name(col_name).data_type for col_name in header
            ]

            for row_num, row in enumerate(reader, start=2):
                if not row or all(cell.strip() == '' for cell in row):
                    continue
                try:
                    converted = [
                        utils.convert_value(value, col_type)
                        for value, col_type in zip(row, column_types)
                    ]
                    self.insert(table_name, converted, header)
                except Exception as e:
                    raise RuntimeError(f"Error en fila {row_num}: {e}")
```
We open the csv, read each row, transform each value into the corresponding data type according to the TableSchema, and we call the `insert()` method to insert the values.

## Retrieving data


## Evaluating conditions

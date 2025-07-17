# DBManager Technical Explanation Part II

**Most of the code extracts shown in this section are simplified for brevity**. The complete code for the DBManager can be found [here](https://github.com/BDKuna/DBMSKuna/blob/main/core/dbmanager.py).

This is the second part of the technical explanation of the DBManager. The first part can be found [here](DBManager-Technical-Explanation)

## New features
For this part of the project, we needed to handle the TEXT type for table columns, meaning we needed to support variable-length columns. Aditionally we needed to handle the use of the GiST index for operations with columns of TEXT type.

## Variable-length columns
To handle variable-length columns, the following logic was applied: When inserting a new entry on a table that has a column of TEXT type, we write the string on a separate file, where all the strings of the entries will be stored. Then we calculate two integers, one for the position in the separate file were the string was stored, and a second integer for the length of the string, and we store those two integers on the main data file of the table as if it were a normal non-variable-length column. As such, tables themselves only physically store two integers when dealing with a column of TEXT type. Then, to read the column, we read the two integers, go the file were texts are stored in the specified position, and read the specified length of bytes.

To implement this logic, the TextFile class was created, which implements all the necesary methods:

```python
class TextFile:
    def __init__(self, file_path):
        self.data_path = f"{file_path}_data.dat"
        self.lengths_path = f"{file_path}_lengths.dat"
    
    def initialize(self):
        with open(self.data_path, "wb") as _:
            pass
        with open(f"{self.lengths_path}_lengths.dat", "wb") as _:
            pass
    
    def read(self, pos: int, length: int) -> str:
        with open(self.data_path, "rb") as f:
            f.seek(pos)
            text = f.read(length).decode('utf-8')
            return text
    
    def write(self, text: str) -> tuple[int, int]:
        with open(self.data_path, "ab") as f:
            pos = f.tell()
            encoded_text = text.encode('utf-8')
            length = len(encoded_text)
            f.write(encoded_text)
        with open(self.lengths_path, "ab") as f:
            f.write(struct.pack('i', length))
        return (pos, length)
    
    def read_all(self) -> list[str]:
        res = []
        with open(self.data_path, "rb") as data:
            with open(self.lengths_path, "rb") as lengths:
                while True:
                    packed_length = lengths.read(4)
                    if not packed_length:
                        break
                    length = struct.unpack('i', packed_length)[0]
                    text = data.read(length).decode('utf-8')
                    res.append(text)
        return res
```

The following methods were implemented: `initialize()` to create two files, one for the data, and another one where we only store the lengths of the entries (which will be useful later), `read()`, that recieves the position and length of the entry to read, and simply goes to that position and reads the specified length of bytes, `write()` which appends the recieved string to the file, and calculates and returns the position and length, and finally `read_all()`, which uses the file where all the lengths were stored, to read all the entries and return them as a list of strings.

Now, we can use this class on the DBManager to insert and read text data. To inserting data, the following changes were made to the `insert()` method:

```python
def insert(self, table_name:str, values: list, columns: list):
    tableSchema: TableSchema = self.get_table_schema(table_name)
   
# ...

    for i, value in enumerate(reordered_values):
        if tableSchema.columns[i].data_type == DataType.TEXT:
            path = f"{self.tables_path}/{table_name}/{table_name}_{tableSchema.columns[i].name}"
            (pos, length) = TextFile(path).write(value)
            reordered_values[i] = (pos, length)

# ...

```
Before physically inserting the data on the main data file, we iterate through all the values, and if one of the values is of data type TEXT, then we use the TextFile class to write the value and get the position and length, which we store on the list of values that will be later physically inserted on the main data file.

To select data, the following changes were made to the `select()` method:

```python
def select(self, select_schema : SelectSchema) -> dict[str, list]:
    table = self.get_table_schema(select_schema.table_name)

# ...

    for record in result:
        if record:
            for i, value in enumerate(record.values):
                if isinstance(value, tuple):
                    if isinstance(value[0], float):
                        record.values[i] = str(value)
                    else: # Text type
                        path = f"{self.tables_path}/{table.table_name}/{table.table_name}_{selected_columns[i].name}"
                        record.values[i] = TextFile(path).read(value[0], value[1])
            final_result.append(record.values)
```

After getting the results of the operations, we iterate through them, and if one of the values on one of the records is a tuple of two integers, then we are dealing with the two integers that represent the position and length of a string (in this case we detect this by the first element of the tuple not being a float, as that means we are dealing with a tuple of POINT type, and the only other tuple that exists is the tuple that represents a TEXT type). As such, we use the TextFile class to read this string and we append it to then final result that will be returned at the end of the method.

## The GiST index
Some modifications had to be made in order to use the GiST index. Firstly, when creating the index, we need to initialize it, and as so the `create_index()` method was modified as follows:

```python
def create_index(self, table_name : str, index_name : str, columns : list[str], index_type : IndexType = None):

# ...

    elif index_type == IndexType.GIST:
        path = f"{self.tables_path}/{table_name}/{table_name}_{column_name}"
        index_path = processingDatasetOnInvertedFile(path)
        self.indexes[f"{table_name}.{column_name}"] = index_path
        InvertedIndex(index_path).buildIndex()
```

If we are dealing with a GiST index, then we need to process all the data on the table, and build the index with that data. For that, we first call the `processingDatasetOnInvertedFile()` method, defined as follows:

```python
def processingDatasetOnInvertedFile(path: str) -> str:
    index_path = path + "_inv.dat"
    doc_path = path + "_doc.dat"

    if os.path.exists(index_path):
        return index_path
    if os.path.exists(doc_path):
        os.remove(doc_path)

    indexer = TextIndexer(index_path, doc_path)

    texts = TextFile(path).read_all()

    for idx, text in enumerate(texts):
        if idx % 1000 == 0:
            print(f"Processing {idx} text")
        indexer.add_document(str(idx), text)

    indexer.finalize()
    return index_path
```

This method reads all the texts using the `read_all()` method from the TextFile class, and adds all the texts to a TextIndexer object, which manages the creation of the index. Finally, we return the path were the index is stored, so that the DBManager can use it.

Then the DBManager simply calls the `buildIndex()` method of the InvertedIndex object to build it. The index path is also stored on a map to be used later.

Once the index is created, no more data can be inserted and no data can be deleted, and as such, the `insert()` and `delete()`methods were changed to reflect this:

```python
def insert(self, table_name:str, values: list, columns: list):
    tableSchema: TableSchema = self.get_table_schema(table_name)

    for column in tableSchema.columns:
        if column.index_type == IndexType.GIST:
            self.error("Data cannot be inserted on a table with a GiST index")
```

```python
def delete(self, delete_schema : DeleteSchema) -> None:
    table = self.get_table_schema(delete_schema.table_name)
    for column in table.columns:
        if column.index_type == IndexType.GIST:
            self.error("Data cannot be deleted on a table with a GiST index")
```

The `select()` method was changed to deal with the GiST index as follows:

```python
def select(self, select_schema : SelectSchema) -> dict[str, list]:
    table = self.get_table_schema(select_schema.table_name)

# ...
    self.limit = select_schema.limit
    self.knn = False
    if select_schema.condition_schema.condition:
        bitmap = self.select_condition(table, select_schema.condition_schema.condition)
```

The knn variable is set to false, the limit variable is set to the query's LIMIT value, and the the `select_condition()` method is called, which evaluates all the conditions of the query. If a `@@` operation is used during this, thee knn variable is set to True. The `select_condition()` method was modified as follows to support the `@@` operation:

```python
def select_condition(self, table_schema : TableSchema, condition : Condition) -> bitarray:
    condition_type = type(condition)
    if condition_type == BinaryCondition:
        op = condition.op

# ...

        if column.data_type == DataType.TEXT:
            if utils.get_data_type(condition.right.value) != DataType.VARCHAR:
                self.error(f"value '{condition.right.value}' is not of data type {column.data_type}")
            self.knn = True
            match op:
                case BinaryOp.KNNTEXT:
                    index_path = self.get_index(table_schema, condition.left.column_name)
                    result = InvertedIndex(index_path).searchQuery(condition.right.value, self.limit)
                    self.knn_result = [(int(i[0]), i[1]) for i in result]
                    return self.list_to_bitmap([int(i[0]) for i in result])
                case BinaryOp.KNNMULTI:
                    self.error("<-> operator not supported")
                case _:
                    self.error("operation not supported for TEXT type")
```

If we are dealing with a TEXT column, we first check that the operation is being made with a string (in this case represented by a VARCHAR type), we set the knn variable to true, and if a KNNTEXT (`@@`) operation is being used, we get the index_path from the map, use the InvertedIndex class to do a search query, inputing the string and the LIMIT value of the query saved on the limit variable. The `searchQuery()` method returns a list of tuples, each containing the id of the text and a the similarity score. The id is saved as a string, and as such we transform it into a integer and save it on the knn result. Apart from this, we create a list of only the ids, transform it into a bitmap and return it so that other operations can be done a combined with this one. Note that the KNNMULTI `<->` operation is not supported by this and must be done separetely without the parser or DBManager.

After this, we return to the `select()` method:

```python
    if self.knn:
        (result, ids) = self.retrieve_data(table, bitmap)
        id_map = dict(zip(ids, result))
        reordered_result = []
        for id, score in self.knn_result:
            if id in id_map:
                new_record = id_map[id]
                new_record.values.append(score)
                reordered_result.append(new_record)
        result = reordered_result
```

If a knn operation was done, we retrieve the data, using the `retrieve_data()`, which was modified to also return the ids of the results, and we reorder the results acording to the score provided by the knn operation. The ids and scores were stored on the knn_result variable, and so we iterate through those results, and if the id is on the retrieved data, the append that record to the reordered_result list. Aditionally, before appending it, we also add the score to the record, so that it is also included on the result. As such, we now have ordered the results acording to the score of the knn operation.

After this, this other modification was made on the `select()` method:

```python
    if self.knn:
        new_column = Column('score', DataType.FLOAT)
        selected_columns.append(new_column)
        table.columns.append(new_column)
        select_schema.column_list.append('score')
        column_names.append('score')
```

As we have included the score on the records, we also need to create a new column on the result for the score. As such, we create and append a new column 'score' of data type FLOAT to all the relevant lists that use the columns.
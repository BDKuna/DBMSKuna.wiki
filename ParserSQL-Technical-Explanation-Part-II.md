# SQL Parser Technical Explanation Part II

This is the second part of the technical explanation of how the parser works. The first part can be seen [here](ParserSQL-Technical-Explanation).

## New features
For the second part of the proyect, we needed to handle the use of columns of type TEXT, the new GiST index, and new operations involving these features.

## Scanner
**Most of the code extracts shown in this section are simplified for brevity**. The complete code for the scanner can be found [here](https://github.com/BDKuna/DBMSKuna/blob/main/parserSQL/scanner.py).

### Tokens
New tokens were added to the scanner, explained in the following table:

| Token      | Description                                                                     |
|------------|---------------------------------------------------------------------------------|
| KNNTEXT    | KNN operation for texts `@@`                                                    |
| KNNMULTI   | KNN operation for multimedia data `<->`                                         |

Aditionally, the index `GiST` was added to the token `INDEXTYPE` and the data type `TEXT` was added to the token `DATATYPE`

### Escaping single quotes
Due to how the scanner worked, it was impossible to include single quotes `'` on a string, as the scanner interpreted the single quote as the end of the string. To solve this, the single quote can be escaped by using a backslash: `\'`. The logic for escaping single quotes was added to the scanner as follows:

```python
elif c == "'": # start of a string
    state = 3

# ...

elif state == 3:
    self.current += 1
    self.pos += 1
    c = self.input[self.current]
    if c == '\\':
        c = self.input[self.current + 1]
        if c == "'":
            self.current += 1
            self.pos += 1
            string_val += self.input[self.current]
    elif c == "'":
        self.current += 1
        self.pos += 1
        return Token(Token.Type.STRINGVAL, string_val)
    elif c == '\0':
        return Token(Token.Type.ERR)
    else:
        string_val += self.input[self.current]
```

If the `\` character is read, and it is followed by a `'`, then we interpret it as a single quote and add `'` to the variable `string_val`. In all other cases we simply add the read character to the variable `string_val`. Finally, when we read a single quote by itself, the string ends and so we return a token STRINGVAL with `string_val` as its text.

## Parser
**Most of the code extracts shown in this section are simplified for brevity**. The complete code for the parser can be found [here](https://github.com/BDKuna/DBMSKuna/blob/main/parserSQL/parser.py).

### Text data type and GiST index type
To add the new features to the parser, we simply needed to include the TEXT data type in all relevant places and the GiST index type in all relevant places. For example, when defining a column in a table creation, the TEXT data type was added and the GiST index type was added as follows:

```python
if not self.match(Token.Type.DATATYPE):
    self.error("expected valid data type after column name")
match self.previous.lexema:
    case "INT":
        column_definition.data_type = DataType.INT
    
# ...

    case "TEXT":
        column_definition.data_type = DataType.TEXT
    case _:
        self.error("unknown data type")
```

```python
if not self.match(Token.Type.INDEXTYPE):
    self.error("expected valid index type in column definition")
match self.previous.lexema:
    case "AVL":
        column_definition.index_type = IndexType.AVL
    
# ...

    case "GIST":
        column_definition.index_type = IndexType.GIST
    case _:
        self.error("unknown index type")
```

For this, the IndexType and DataType classes were also modified to include the TEXT data type and the GiST index type.

### KNN operations
To add the KNN operations for text and multimedia data, the `parse_simple_condition()` method was modified to include the KNNTEXT and KNNMULTI operations as follows:

```python
match self.previous.type:
    case Token.Type.LT:
        simple_condition.op = BinaryOp.LT
    
# ...

    case Token.Type.KNNTEXT:
        simple_condition.op = BinaryOp.KNNTEXT
    case Token.Type.KNNMULTI:
        simple_condition.op = BinaryOp.KNNMULTI
    case _:
        self.error("unknown conditional operator")
```

```python
elif simple_condition.op == BinaryOp.KNNTEXT:
    if not self.match(Token.Type.STRINGVAL):
        self.error("expected a string after @@ operation")
    simple_condition.right = ConditionValue(self.previous.lexema)
elif simple_condition.op == BinaryOp.KNNMULTI:
    if not self.match(Token.Type.STRINGVAL):
        self.error("expected a string after <-> operation")
    simple_condition.right = ConditionValue(self.previous.lexema)
```

When matching a KNNTEXT or KNNMULTI token, a string is required after, as these operations are always done with strings. Aditionally, the KNNTEXT and KNNMULTI operations were added to the BinaryOp class.


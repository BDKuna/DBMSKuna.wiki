# SQL Parser Technical Explanation

This is a technical explanation of how the parser works. An explanation of the parser's usage can be seen [here](ParserSQL).

The parsing process has three major steps, [scanning](ParserSQL-Technical-Explanation#scanner), [parsing](ParserSQL-Technical-Explanation#parser) and [interpreting](ParserSQL-Technical-Explanation#interpreter).

## Scanner
**Most of the code extracts shown in this section are simplified for brevity**. The complete code for the scanner can be found [here]().

The purpose of the scanner is to transform the entire input string into recognizable tokens. As such, we define the tokens via the Token class:
```python
class Token:
    class Type:
        (
            LPAR, RPAR, SELECT, FROM, WHERE, INSERT, INTO, VALUES, UPDATE, SET, DELETE, 
            CREATE, TABLE, DROP, AND, OR, NOT, AS, ORDER, BY, LIMIT, ID, STAR, BETWEEN,
            EQ, NEQ, LT, GT, LE, GE, COMMA, DOT, SEMICOLON, NUMVAL, FLOATVAL, STRINGVAL,
            BOOLVAL, PRIMARY, KEY, DATATYPE, INDEX, ON, USING, INDEXTYPE, ERR, END, 
            WITHIN, RECTANGLE, CIRCLE, KNN, ASC, DESC, IF, EXISTS
        ) = range(54)

    token_names = [
        "LPAR", "RPAR", "SELECT", "FROM", # etc.
    ]

    def __init__(self, token_type, lexema=""):
        self.type = token_type
        self.lexema = lexema
```

The full description of each token can be seen [here]().

Then the Scanner class is created as follows:

```python
class Scanner:
    def __init__(self, input):
        self.input = input + '\0'
        self.first = 0
        self.current = 0
        self.line = 1
        self.pos = 1

    def start_lexema(self) -> None:
        self.first = self.current

    def get_lexema(self) -> str:
        return self.input[self.first:self.current]
```

A lexema is the string that represents the current token's value. For example, an LPAR's lexema is `'('`, a SELECT's lexema is `'SELECT'`, and a NUMVAL's lexema might be `'5'`.

We then define a method to get the next token in the input, which is based around a DFA. The purpose of the DFA is to recognize which type of token the current lexema is. A token may end on a space, a new line, or any character that generally represents a space (defined using python's `isspace()` method). If the token is recognized as an ID, it ends on the first non alphanumeric character. If it's recognized as a number, it ends on the first non numeric character (unless it's a dot `.`). If it's recognized as a string, it ends on the first instance of a single quote (`'`).

The method and some states are shown here:

```python
def next_token(self) -> Token:
        state = 0
        self.start_lexema()
        c = self.input[self.current]
        while True:
            if state == 0:
                c = self.input[self.current]
                if c.isspace():
                    if c == '\n':
                        self.line += 1
                        self.pos = 1
                    self.current += 1
                    self.pos += 1
                    self.start_lexema()
                    state = 0
                elif c == '\0':
                    return Token(Token.Type.END)
                elif c == '(':
                    self.current += 1
                    self.pos += 1
                    return Token(Token.Type.LPAR)
                elif c == ')':
                    self.current += 1
                    self.pos += 1
                    return Token(Token.Type.RPAR)
                elif c == '*':
                    self.current += 1
                    self.pos += 1
                    return Token(Token.Type.STAR)
                elif c == ';':
                    self.current += 1
                    self.pos += 1
                    return Token(Token.Type.SEMICOLON)
                elif c.isdigit():
                    state = 1
                elif c == "'":
                    state = 3
                elif c.isalpha():
                    state = 4
                else:
                    return Token(Token.Type.ERR)
```

For single characters like `;` or `*`, we simply return the corresponding tokens. For other cases, we go to a new state. In this case, we go to state 1 to tokenize a number, state 3 to tokenize a string and state 4 to tokenize an ID or keyword.



## Parser
The complete code for the parser can be found [here]().

## Interpreter
The complete code for the interpreter can be found [here]() (it's the same file as the parser).

## Tokens
These are the tokens used in the scanner. Note that not all tokens are used.

| Token      | Description                                                                     |
|------------|---------------------------------------------------------------------------------|
| LPAR       | Left parenthesis `(`                                                            |
| RPAR       | Right parenthesis `)`                                                           |
| SELECT     | Keyword for selecting data                                                      |
| FROM       | Keyword indicating the data source (table)                                      |
| WHERE      | Keyword for filtering rows                                                      |
| INSERT     | Keyword for inserting data                                                      |
| INTO       | Keyword indicating the target table in INSERT                                   |
| VALUES     | Keyword indicating the values to insert                                         |
| UPDATE     | Keyword for modifying existing data                                             |
| SET        | Keyword indicating columns to update and their new values                       |
| DELETE     | Keyword for deleting data                                                       |
| CREATE     | Keyword for creating tables or indexes                                          |
| TABLE      | Keyword that follows CREATE or DROP and indicates a table creation or deletion  |
| DROP       | Keyword for deleting tables or indexes                                          |
| AND        | Keyword for AND operator                                                        |
| OR         | Keyword for OR operator                                                         |
| NOT        | Keyword for NOT operator                                                        |
| AS         | Keyword used for aliasing columns or tables                                     |
| ORDER      | Keyword for ordering selection results                                          |
| BY         | Keyword that follows ORDER                                                      |
| LIMIT      | Keyword that limits the number of returned rows                                 |
| ID         | Identifier (e.g., column or table name)                                         |
| STAR       | Asterisk `*`, means "all columns"                                               |
| BETWEEN    | Keyword for range comparison operator                                           |
| EQ         | Equality operator `=`                                                           |
| NEQ        | Not equal operator `!=` or `<>`                                                 |
| LT         | Less than operator `<`                                                          |
| GT         | Greater than operator `>`                                                       |
| LE         | Less than or equal `<=`                                                         |
| GE         | Greater than or equal `>=`                                                      |
| COMMA      | Comma `,`                                                                       |
| DOT        | Period `.`                                                                      |
| SEMICOLON  | Statement terminator `;`                                                        |
| NUMVAL     | Integer numeric literal                                                         |
| FLOATVAL   | Float numeric literal                                                           |
| STRINGVAL  | String literal                                                                  |
| BOOLVAL    | Boolean literal (`TRUE` or `FALSE`)                                             |
| PRIMARY    | Keyword for primary key definition                                              |
| KEY        | Keyword that follows PRIMARY                                                    |
| DATATYPE   | Data type (e.g., INT, VARCHAR)                                                  |
| INDEX      | Keyword to define an index                                                      |
| ON         | Keyword indicating the table in an index creation or deletion                   |
| USING      | Keyword indicating the index type                                               |
| INDEXTYPE  | Specifies the type of index (e.g., BTREE, HASH)                                 |
| WITHIN     | Keyword for containment operations                                              |
| RECTANGLE  | Keyword that follows WITHIN and indicates a rectangle definition                |
| CIRCLE     | Keyword that follows WITHIN and indicates a circle definition                   |
| KNN        | Keyword for K-Nearest Neighbors operation                                       |
| ASC        | Keyword that indicates a sort in ascending order                                |
| DESC       | Keyword that indicates a sort in descending order                               |
| IF         | Keyword that specifies a condition in CREATE and DROP instructions              |
| EXISTS     | Keyword that follows IF and indicates if a table exists                         |
| ERR        | Token representing an error                                                     |
| END        | Token indicating the end of the input                                           |




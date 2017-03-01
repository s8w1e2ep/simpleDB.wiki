# Require
- jdk - 1.8+
- Memory limit - 2GB
- Thread-safe
- Project build - Maven
- Can not use any library of serialization
- The size of Cell limit - 10MB

# Usage
```java
File f = new File("admin.impl");
if(!f.exists()){
    throw new Exception("admin.impl is not exist.");
}
FileInputStream fis = new FileInputStream("admin.impl");
Properties prop = new Properties();
prop.load(fis);
Admin admin = new SimpleAdmin(prop);
```

# Introduction
* Interface
 - Cell
 - Table
 - Admin

You must implement these interface.

# API
## Cell
| return | function |
|---|---|
|byte[]|getRowArray()|
|int|getRowOffset()|
|int|getRowLength()|
|byte[]|getColumnArray()|
|int|getColumnOffset()|
|int|getColumnLength()|
|byte[]|getValueArray()|
|int|getValueOffset()|
|int|getValueLength()|

## Table
| return | function |
|---|---|
|boolean|insert(Cell)|
|boolean|insertIfAbsent(Cell)|
|void|delete(byte[])|
|boolean|delete(byte[], byte[])|
|Iterator<Cell>|get(byte[])|
|Optional<Cell>|get(byte[], byte[])|
|String|getName()|
|void|close|

## Admin
| return | function |
|---|---|
|void|createTable(String)|
|List<String>|listTables()|
|boolean|tableExists(String)|
|Table|openTable(String)|
|void|deleteTable(String)|
|void|close|



The goal of this library is to provide a better connection and high performance for reading and writing to the ClickHouse database.

## Connect to database
A single connection or a pool connection can be used to connect to a database. Pool connections are recommended in most cases, however
to use chpool you  have to use `https://github.com/vahid-sohrabloo/chconn/chpool` and use `Connect` with database URL
```go
package main

import (
	"context"
	"log"

	"github.com/vahid-sohrabloo/chconn/chpool"
)

func main() {
	db, err := chpool.Connect(context.Background(), "password=something")
	if err != nil {
		log.Fatal(err)
	}
defer conn.Close()
        ...
}
...
```
database URL connection is very like libpq of PostgreSQL you can read it here
[https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING)
excepts in the URI you should use  `clickhouse://` and also you can set this Env
```
CHHOST
CHPORT
CHDATABASE
CHUSER
CHPASSWORD
CHCLIENTNAME
CHCONNECT_TIMEOUT
CHSSLMODE
CHSSLKEY
CHSSLCERT
CHSSLROOTCERT
```

# Exec
If you want to send a query that is not select and insert query (like create table) you can use `Exec` method
For example
```go
package main

import (
	"context"
	"log"

	"github.com/vahid-sohrabloo/chconn/chpool"
)

func main() {
	db, err := chpool.Connect(context.Background(), "password=something")
	if err != nil {
		log.Fatal(err)
	}

	_, err = db.Exec(context.Background(), `DROP TABLE IF EXISTS example_table`)
	if err != nil {
		panic(err)
	}

	_, err = db.Exec(context.Background(), `CREATE TABLE  example_table (
		uint64 UInt64,
		uint64_nullable Nullable(UInt64)
	) Engine=Memory`)
	if err != nil {
		panic(err)
	}
}
```

# Write
You can write data to ClickHouse using `Insert`, which returns `conn.InsertStmt`
ClickHouse recommends inserting data in packets of at least 1000 rows, or no more than a single request per second.
Therefore, with prepared columns, you can do this easily.
You can see all columns here
[https://pkg.go.dev/github.com/vahid-sohrabloo/chconn@v1.0.1/column](https://pkg.go.dev/github.com/vahid-sohrabloo/chconn@v1.0.1/column)
every columns has some methods to read and write data.
For example
```go
package main

import (
	"context"
	"log"
	"time"

	"github.com/vahid-sohrabloo/chconn/chpool"
	"github.com/vahid-sohrabloo/chconn/column"
)

func main() {
	db, err := chpool.Connect(context.Background(), "password=something")
	if err != nil {
		log.Fatal(err)
	}

	_, err = db.Exec(context.Background(), `DROP TABLE IF EXISTS example_table`)
	if err != nil {
		panic(err)
	}

	_, err = db.Exec(context.Background(), `CREATE TABLE  example_table (
		uint64 UInt64,
		uint64_nullable Nullable(UInt64)
	) Engine=Memory`)
	if err != nil {
		panic(err)
	}

	uint64Col := column.NewUint64(false)
	nullUint64 := column.NewUint64(true)
	rows := 10000000 // One hundred million rows- insert in 10 times
	numInsert := 10
	for i := 0; i < numInsert; i++ {
		uint64Col.Reset()
		nullUint64.Reset()
		for y := 0; y < rows; y++ {
			uint64Col.Append(uint64(i))
			if i%2 == 0 {
				nullUint64.AppendIsNil(false)
				nullUint64.Append(uint64(i))
			} else {
				nullUint64.AppendIsNil(true)
				nullUint64.AppendEmpty()
			}
		}

		ctxInsert, cancelInsert := context.WithTimeout(context.Background(), time.Second*30)
		// insert data
		insertStmt, err := db.Insert(ctxInsert, "INSERT INTO example_table (uint64,uint64_nullable) VALUES")
		if err != nil {
			cancelInsert()
			panic(err)
		}
		err = insertStmt.Commit(ctxInsert, uint64Col, nullUint64)
		if err != nil {
			cancelInsert()
			panic(err)
		}
		cancelInsert()
	}
}
```
As you can see, you use a couple of functions to append data
### Simple and Not Nullable data
You Can use `Append` function to add  data. or if you want to add an empty data is it better to call `AppendEmpty`
### Nullable data
It is possible to use `AppendP` with a pointer, but it will have a slight performance impact.
Therefore, you can use *AppendIsNil* to determine whether this value is null or not, and `Append` and `AppendEmpty` to append the main data.
You must call `AppendEmpty` if your data is null (like the example above).

### Array Data
Array Columns have two parts. To begin, you must write array offsets (length) and main data
for example for `Array(Int64)`
```go
colArrayValues := column.NewInt64(false)
colArray := column.NewArray(colArrayValues)
valArray := []int64{1, 2}
colArray.AppendLen(len(valArray))
for _, v := range valArray {
	colArrayValues.Append(v)
}
stmt.Commit(context.Background(),colArray)
```

### Low Cardinality
Changes the internal representation of other data types to be dictionary-encoded.
for more information please read [https://clickhouse.com/docs/en/sql-reference/data-types/lowcardinality/](https://clickhouse.com/docs/en/sql-reference/data-types/lowcardinality/)

You can write to dictionary with `AppendDict` and `AppendDictP` for nullable data.
For example
```go
col := column.NewString(false)
colLC := column.NewLC(col)
col.AppendDict([]byte("example"))
stmt.Commit(context.Background(),colLC)
```

Please attention for Low Cardinality and Array Columns you should only pass LC or Array Column not main Data

if you want to see more about writing data you can see [columns unit tests](https://github.com/vahid-sohrabloo/chconn/tree/master/column)

### FixedString
You can use `Raw` column with size of FixedString to write data

### Uint128, Uint256, Int128, Int256, Decimal128, Decimal256
In Golang, this kind of data is not supported natively, and `chconn` doesn't try to write a library to deal with it.
Columns of this type are actually aliases of `Raw` with their sizes in `chconn`.
It is possible to use any library that supports this data type.

# Select
If you want to run a select query you can use this `Select`, `SelectWithSetting`, or `SelectCallback`.

You can use `Select` if you want to select without any setting or progress and profile callback

You can use `SelectWithSetting` if you want to select with the setting but you don't need progress and profile callback

You can use `SelectCallback` if you want to select with the setting and  progress and profile callback

##TODO  more data for reading data
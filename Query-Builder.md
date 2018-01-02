The query builder contains many methods to build queries. These queries can then be executed by one of the execution methods:

* Select
	* `get` Gets a list of rows based on the query
	* `first` Gets the first item found based on the query; adds a `limit 1` to the query for optimization
	* `value` Gets the value from a specific column from the first row based on the query; adds a `limit 1` to the query for optimization
	* `values` Gets the values from a specific column from all the rows based on the query
	* `chunk` Gets all the rows based on the query but executes selects them in chunks using a `limit x, y`
	* `firstOrFail` Gets the first row based on the query; if the row is not found an error will be thrown (use a `try/catch` with this)
* Other
	* `insert` Inserts records into the database
	* `update` Updates records in the database based on the query (this command will throw an error if `safeAlter = true` and there is no `where` clause)
	* `delete` Deletes records in the database based on the query (this command will throw an error if `safeAlter = true` and there is no `where` clause)

Here are the commands that are currently supported. Most commands take a `raw` argument with a single parameter. When using `raw` make sure to escape input as this is not done with a `raw` argument.

## select/addSelect

`select` sets the select statement, if there was a defined select it will get removed and replaced with this one. On the other hand there is `addSelect` which will append select values to the select statement.

```js
// The select statement will just contain 'gender'
await db.table('example').addSelect('bio', 'dob').select('gender').first()
// The select statement will contain all three items
await db.table('example').select('bio', 'dob').addSelect('gender').first()
```

## join/leftJoin/rightJoin

Joining upon tables can be done using one of the join commands and each one takes 3 or 4 arguments. When using 3 arguments the `=` operator is implied.

```js
await db.table('example').join('example2', 'example.id', 'example2.id').where('example.id', 2).first()
await db.table('example').join('example2', 'example.id', '!=', 'example2.id').where('example.id', 2).first()
```

### Advanced Joins

Some joins are more advanced than a basic join such that it has more than one column join or requirement.

```js
await db.table('example').join('example2', join => {
  join.on('example.A', 'example2.B').where('example.A', 10)
}).get()
```

With that example we can see that it will create a join that joins on two columns. It also has a where, that specifics that `example.A` has a value of `10`

```sql
select * from example join example2 on example.A = example.B and example.A = 10
```

## where

The where clause can be added one of two ways. You can pass two parameters, which would be the column and value and the `=` operator will be implied. Otherwise you can pass three parameters, which would be the column, operator, then the value.

```js
await db.table('example').where('id', 10).get()
await db.table('example').where('id', '!=', 10).get()
```

## orWhere

The orWhere clause, will add an `or where` to the query, the order of this should be at some point after the previous where. This can be used the same way as `where`

```js
await db.table('example').orWhere('id', 10).get()
await db.table('example').orWhere('id', '!=', 10).get()
```

## whereNull/whereNotNull

The these two take multiple column names to test if the item is null or not.

```js
await db.table('example').whereNull('account_activated').get()
await db.table('example').whereNotNull('bio', 'dob').get()
```

## between/notBetween

This takes three arguments and one optional argument, the column and the two values to check between. The optional argument is the condition, which can be `condition.and` which is the default, or it can be `condition.or`.

```js
await db.table('example').between('dob', '2000-01-01', '2020-01-01').get()
await db.table('example').notBetween('id', 10, 20).get()
```

## setValue

setValue is used when doing an update or an insert. It is used to set the value of a column

```js
await db.table('example').where('id', 10).setValue('dob', '1990-01-01').update()
```

## limit

This sets the limit of items to return for the query. The first parameter is the limit while the second optional parameter is the offset. If the offset value is not passed, the offset will not get reset to zero but keep the current offset.

```js
await db.table('example').limit(10).get()
await db.table('example').limit(10, 100).get()
```

## offset

This sets just the offset for the limit, so if only the offset needs to be changed, this will adjust that for the final query.

```js
// The offset for this query will be 50
await db.table('example').limit(10, 100).offset(50).get()
```
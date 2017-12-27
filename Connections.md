You have the ability to have many connections, this is done through the `initdb` function. Once called it will make all connections that you have defined to your database(s). Each connection will accept options that will tell the query builder how to connect, how queries can run and other things.

**Note:** `initdb` should only be run once in the entire application. Calling it more than once could create unexpected connection results and/or queries.

Here are a list of options that can be set for each connection:

* `default: boolean = undefined` This determines if this is the default connection to connect to. This is optional if there is only one connection. If there is more than one connection this value should be set otherwise unexpected connections may be selected.
* `safeAlter: boolean = true` This determines if the the query builder should allow for mass updates/deletes with or without a `where` clause. By default this is set to true, so all update/delete queries must have a `where` clause if using the query builder. Raw queries are not affected (those using `db.update` and `db.delete`)
* `dumpQueries: boolean = false` This determines if the queries for that connection should be dumped to the console or not. This is helpful for debugging queries and will output an object containing the query string, placeholder value array and the connection that was used to make the query.
* `saveNonDirtyRows: boolean = false` This determines if updates should update non-dirty rows. By default dirty rows are not updated in the database.
* `connection: Settings` This the database connection object. See [Connection Options](https://www.npmjs.com/package/mysql#connection-options) for more information.

# Examples

## Basic connection
```js
initdb({
  connectionA: {
    default: true,
    connection: {
      host: 'localhost',
      user: 'root',
      password: '',
      database: 'database1'
    }
  },
  connectionB: {
    connection: {
      host: 'localhost',
      user: 'root',
      password: '',
      database: 'database2'
    }
  }
});
```

## Utilizing A Connection

Connecting to a specific connection:

```js
await db.connection('connectionB').table('my_table').where('user_id', 100).first()
```

Connecting to the default connection:

```js
await db.table('my_table').where('user_id', 100).first()
```

Within a model you can use the `connection` option.

```js
export users extends model {
  constructor() {
    super({
      table: 'users',
      connection: 'connectionB'
    })
  }
}
```
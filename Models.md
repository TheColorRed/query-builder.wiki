# Initialization

Models get initialized through the constructor of the model. There are multiple options that the model can accept and will adhere to. These options are as follows:

* `table` This option is required for each model, it helps the query builder decide which table this query will execute on. This option is required.
* `connection` This option is the connection name that relates to the key in `initdb()`.
* `primaryKey` This option is an array of table columns that make up the primary key.
* `fillable` This option is an array of columns that are allowed to be inserted/updated.
* `hidden` This option is an array of columns that will be removed when calling `toArray()` or `toJson()`.
* `columns` This is a list of all the columns in the table. It is currently only used when calling `hasColumn()`.
* `attributes` This is a list of columns that are dynamically added when calling `toArray()` or `toJson()`.

# Examples

## Basic
This is a basic example for a users table:

```js
export class users extends model {
  constructor() {
    super({
      table: 'users',
      primaryKey: ['id'],
      fillable: ['username', 'password', 'email'],
      hidden: ['password']
    });
  }
}
```

## Attributes

This example shows how to use attributes. First you create your attribute name(s) in the constructor, then you create a method prefixed with `get` and postfixed with `Attribute`. The middle part of the function will be a camel case version of the name where underscores are converted to camel case. To set the value of the attribute the function should return a value. 

* `name -> getNameAttribute()`
* `full_name -> getFullNameAttribute()`
* `fullName -> getFullNameAttribute()`

The attribute function will only be executed once `toArray()` or `toJson()` is called. The return value will be saved into the same name as defined in the `attributes` array.

```js
export class users extends model {
  constructor() {
    super({
      table: 'users'
      attributes: ['fullName']
    });
  }

  getFullNameAttribute() {
    return this.attributes.first + ' ' + this.attributes.last
  }
}
```

## Custom methods

Custom methods may be created within the model, these methods can use all the query builder methods that are predefined. Your custom method should return an instance of `Builder` in order to chain methods.

```js
export class users extends model {
  constructor() {
    super({
      table: 'users'
    });
  }

  static userid(id) {
    // 1. Create a proper instance of the users model
    // 2. Call the non-static method userid defined below
    return this.create().userid(id)
  }

  userid(id) {
    return this.where('id', id)
  }
}
```

Take note here that we have two methods. This is not required, but it does allow us to call `userid` in two different ways:

```js
await new users.userid(123).first() // This calls the non-static method
await users.userid(123).first() // This calls the static method then calls the non-static method
```

The only reason for doing it this way is for ease-of-use. When creating a static method you must call `this.create()` first which will do the task of creating a proper instance of the model. The predefined methods such as `where` will call `this.create()` for you, so you don't necessarily have to do it your self

```js
export class users extends model {
  constructor() {
    super({
      table: 'users'
    });
  }

  static ageRange(min_age, max_age) {
    // The built in static method between automatically calls this.create()
    // We do not have to call it ourselves now
    return this.between('age', min_age, max_age)
  }
}
```

Like before, we can call our method statically:

```js
await users.ageRange(18, 100).get()
```
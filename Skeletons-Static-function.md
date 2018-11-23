# Skeletons static function

## same options

Every schema defined function has a `options` argument that has at least three basic property :

### options.required

* type: `Boolean`
* default: `true`

If data is undefined, validation will fail.

```js
new Skeletons({
  a: Number
}).validate({})
// data.a got undefined, validation filed
```

to allow undefined value, set required to false

```js
new Skeletons({
  a: Skeletons.Number({
    required: false
  })
})
```

### options.default

* type: `Boolean`,`Number (Not NaN)`,`String`,`null`
* default: `undefined`

Allow you to defined an exact value (except undefined), which can be different from your type.

Sometimes your data type might be different when it representing an "empty" value, for example using `null` when there's no object.

```js
new Skeletons(Skeletons.Object({
  default: null
}))
```

Notice: define `options.default` means that 

if data value equal (strict equal `===`, so passing something like Object `{}` will not work) to this value, validation pass, and will not check other rules (validator, data type...).

### options.validator

* type: `Function`

Passing a function as a validate rule which **return `true` or `false`**.

```js
validator(value, data)
```

First parameter **value** is the value at data position mapping to your schema,

the second parameter **data** represent the whole data you're validating.

```js
const datasource = {
  a: 120,
  b: 240
}

new Skeletons({
  a: Skeletons.Number({
    validator: (val, data) => {
     // in this case, val = 120, data = datasource
     return val === data.b*2
    }
  }),
  b: Number
})
```

## schema defined functions

Below are schema defined functions and their extra options

### Skeletons.Number

define a number

**options.allowNaN**
* type: `Boolean`
* default: `true`

allow a `NaN` value or not.

```js
// defined calculable numbers
const cal_schema = Skeletons.Number({
  allowNaN: false
})
```

### Skeletons.Boolean

define a Boolean

### Skeletons.Null

define a `null` value. See [Must Know](https://github.com/timtnleeProject/skeletons#must-know).

### Skeletons.String

define a string

### Skeletons.Array

define an Array

**options.item**
* type: [Schema](https://github.com/timtnleeProject/skeletons#define-schema)

Define the schema for **every item** in this array.

For example, a series of coordinate: 
```js
new Skeletons(Skeletons.Array({
  item: {
    x: Skeletons.Number({ allowNaN:false }),
    y: Skeletons.Number({ allowNaN:false }),
  }
}))
//[ {x:1, y:4}, {x:23, y:48} ]
```

### Skeletons.Object

define an object `{}`

**options.class**
* type: `Function`

Define object to be an instance of this class.

```js
new Skeletons(Skeletons.Object({
  class: Date
})).validate(new Date())
```

**options.object**
* type: [object-literal schema](https://github.com/timtnleeProject/skeletons#use-object-literal-to-define-keysvalues)
Define keys and schema for each key of this object.

```js
new Skeletons(Skeletons.Object({
  default: null,
  object: {
    a: Number
  }
})).validate({
  a: 1
})
```

**options.extraKey**
* type: `Boolean`
* default: `false`

0.0.7 new options, allow keys that are not defined in the schema.

```js
new Skeletons(
  Skeletons.Object({
    extraKey: true,
    object: {
      a: Number
    }
  })
).validate({a: 1, b: 'extra key allowed'})
```

### Skeletons.MapObject

You might use a mapping object, which has dynamic keys.
Using MapObject to allow an object that has any number of keys.

**options.keyValidator**
* type: `Function`

If keys have a specific pattern, you can pass a function to validate keys.
 
```js
keyValidator(key, data)
```

The first parameter is the key string,
the second parameter is the whole data.

**options.item**
* type: [Schema](https://github.com/timtnleeProject/skeletons#define-schema)

Define a schema for every key in the object.

```js
new Skeletons.MapObject({
  keyValidator: (key, _data) => key.length === 5,
  item: Boolean
}).validate({
  sjdke: true,
  cocpp: false,
})
```

### Skeletons.Any

define a value that can be any type(except undefined).

**options.include**
* type: `[Schema, Schema,...]`
a list of [schema](https://github.com/timtnleeProject/skeletons#define-schema), if data matches one of them, validation success, otherwise validation failed.

**options.exclude**
* type: `[Schema, Schema,...]`
a list of [schema](https://github.com/timtnleeProject/skeletons#define-schema), if data matches one of them, validation failed.

`options.exclude` and `options.include` cannot be set in the same schema.

### Skeletons.Function

define a function

### Skeletons.Symbol

define a Symbol

## other function

### Skeletons.typeof(data)

**return**: string

type of data can be `string`,`number`,`boolean`,`null`,`undefined`,`symbol`,`object`,`function`,`array`,

see [Must Know](https://github.com/timtnleeProject/skeletons#must-know)

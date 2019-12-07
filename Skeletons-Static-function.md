# Skeletons static function

## same options

Every schema defined function has a `options` argument that has at least three basic properties:

### options.required

* type: `Boolean`
* default: `true`

If data is `undefined`, validation will fail.

```js
new Skeletons({
  a: Number
}).validate({})
// data.a got undefined, validation filed
```

To allow undefined value, set `required` to `false`

```js
new Skeletons({
  a: Skeletons.Number({
    required: false
  })
})
```

### options.default

* type: `Boolean`,`Number` (not `NaN)`,`String`,`null`
* default: `undefined`

Allows you to define a default value (except `undefined`) which can have any type, because sometimes, your data type might be different when it represents an "empty" value. For example using `null` when there's no object.

```js
new Skeletons(Skeletons.Object({
  default: null
}))
```

Notice: Defined `options.default` means that if data equals (strict equal `===`, so passing something like Object `{}` will not work) to this value, validation will pass and that the other rules will not be checked (validator, data type...).

### options.validator

* type: `Function`

Passing a function that validate a rule which **return `true` or `false`**.

```js
validator(value, data)
```

- The first parameter `value` is the value at data position mapping to your schema,
- The second parameter `data` represents the whole data that you're validating.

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

### options.strictEquals (since 0.2.1)

- type: `any`

The data that we are verifying have to be equal to this value.

Notice: `options.strictEquals` uses the `===` operator, so passing something like Object `{}` will not work.

```js
// define a schema that match only `0`
const nullNumberSchema = new Skeletons(Skeletons.Number({
    strictEquals: 0
});
```

## schema defined functions

Below are schema defined functions and their extra options:

### Skeletons.Number

Defines a number.

**options.allowNaN**
* type: `Boolean`
* default: `true`

Allows a `NaN` value or not.

```js
// define calculable numbers
const calculableNumberSchema = Skeletons.Number({
  allowNaN: false
})
```

**options.min** (since 0.2.1)
- type: `number`

The minimum value that the number can take.

```js
// define positive numbers
const positiveNumberSchema = Skeletons.Number({
  min: 0
})
```

**options.max** (since 0.2.1)
- type: `number`

The maximum value that the number can take.

```js
// define a number that is bellow or equals to the unsigned 8 bits integer limit (256)
const numberBellowOrEquals256Schema = Skeletons.Number({
  max: 256
})
```

### Skeletons.Boolean

Defines a Boolean.

### Skeletons.Null

Defines a `null` value. See [Must Know](https://github.com/timtnleeProject/skeletons#must-know).

### Skeletons.String

Defines a string.

**option.match** (since 2.0.1)
- type: `RegExp`

Defines a regular expression that the string have to match.

```js
// define a word that contains only vowels
const vowelsWordSchema = new Skeletons(Skeletons.String({
  match: /^[aeiouy]*$/
})
```

**options.minLength** (since 0.2.1)
- type: `number`

The minimum length of the string.

```js
// define non empty string
const nonEmptyStringSchema = Skeletons.String({
  minLength: 1
})
```

**options.maxLength** (since 0.2.1)
- type: `number`

The maximum length of the string.

```js
// define a string that can be processed by the Bcrypt algorithm (up to 72 characters)
const bcryptReadyStringSchema = Skeletons.String({
  maxLength: 72
})
```

### Skeletons.Array

Defines an Array.

**options.item**
* type: [Schema](https://github.com/timtnleeProject/skeletons#define-schema)

Defines the schema for **every item** in this array.

For example, a series of coordinates: 
```js
new Skeletons(Skeletons.Array({
  item: {
    x: Skeletons.Number({ allowNaN: false }),
    y: Skeletons.Number({ allowNaN: false }),
  }
}))
//[ {x: 1, y: 4}, {x: 23, y: 48} ]
```

**options.minLength** (since 0.2.1)
- type: `number`

The minimum length of the array.

```js
// define non empty array
const nonEmptyArraySchema = Skeletons.Array({
  minLength: 1
})
```

**options.maxLength** (since 0.2.1)
- type: `number`

The maximum length of the array.

```js
// define an array that can have up to 1000 values
const upTo1000ValuesArray = Skeletons.Array({
  maxLength: 1000
})
```

### Skeletons.Object

Defines an object `{}`.

**options.class**
* type: `Function`

Defines that the object has to be an instance of this class.

```js
new Skeletons(Skeletons.Object({
  class: Date
})).validate(new Date())
```

**options.object**
* type: [object-literal schema](https://github.com/timtnleeProject/skeletons#use-object-literal-to-define-keysvalues)
Defines keys and schemas for each key of this object.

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

0.0.7 new option, allows keys that are not defined in the schema.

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

You might want to use a mapping object which has dynamic keys.
Use MapObject to allow an object that has any number of keys.

**options.keyValidator**
* type: `Function`

If keys have a specific pattern, you can pass a function to validate them.
 
```js
keyValidator(key, data)
```

- The first parameter is the key string.
- The second parameter is the whole data.

**options.item**
* type: [Schema](https://github.com/timtnleeProject/skeletons#define-schema)

Defines a schema for every key in the object.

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

Defines a value that can be any type (except `undefined`).

**options.include**
* type: `[Schema, Schema,...]`
A list of [schemas](https://github.com/timtnleeProject/skeletons#define-schema); if data matches one of them, validation succeeds, otherwise, validation fails.

**options.exclude**
* type: `[Schema, Schema,...]`
A list of [schemas](https://github.com/timtnleeProject/skeletons#define-schema); if data matches one of them, validation fails.

`options.exclude` and `options.include` cannot be set in the same schema.

### Skeletons.Function

Defines a function.

### Skeletons.Symbol

Defines a Symbol.

## other function

### Skeletons.typeof(data)

**return**: string

Type of data can be `string`,`number`,`boolean`,`null`,`undefined`,`symbol`,`object`,`function` or `array`.

see [Must Know](https://github.com/timtnleeProject/skeletons#must-know)

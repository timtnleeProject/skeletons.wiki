# Skeletons static functions

## Table of Content

- [Schema Factories](#schema-factories)
  - [Skeletons.*](#skeletons)
    - [options.default](#optionsdefault)
    - [options.required](#optionsrequired)
    - [options.strictEquals](#optionsstrictequals)
    - [options.validator](#optionsvalidator)
  - [Skeletons.Any](#skeletonsany)
    - [options.exclude](#optionsexclude)
    - [options.include](#optionsinclude)
  - [Skeletons.Array](#skeletonsarray)
    - [options.item](#optionsitem)
    - [options.maxLength](#optionsmaxlength)
    - [options.minLength](#optionsminlength)
  - [Skeletons.Boolean](#skeletonsboolean)
  - [Skeletons.Function](#skeletonsfunction)
  - [Skeletons.MapObject](#skeletonsmapobject)
    - [options.item](#optionsitem-1)
    - [options.keyValidator](#optionskeyvalidator)
  - [Skeletons.Null](#skeletonsnull)
  - [Skeletons.Number](#skeletonsnumber)
    - [options.allowNaN](#optionsallownan)
    - [options.max](#optionsmax)
    - [options.min](#optionsmin)
  - [Skeletons.Object](#skeletonsobject)
    - [options.class](#optionsclass)
    - [options.extraKey](#optionsextrakey)
    - [options.object](#optionsobject)
  - [Skeletons.String](#skeletonsstring)
    - [options.match](#optionsmatch)
    - [options.maxLength](#optionsmaxlength-1)
    - [options.minLength](#optionsminlength-1)
  - [Skeletons.Symbol](#skeletonssymbol)
- [Miscellaneous](#miscellaneous)
  - [Skeletons.typeof](#skeletonstypeof)

## Schema Factories

Schema Factories are functions that can be used to build schemas. Each schema factory has an `options` argument wich is an object.

```js
const schema = new Skeletons(Skeletons./* schema factory */({
  /* first option name */: /* value */,
  /* second option name */: /* value */,
  /* etc... */
}))
```

### Skeletons.*

The `options` argument of any schema factory has, at least, these basic properties:

#### options.default

- **type**: `Boolean` | `Number` (≠ `NaN`) | `String` | `null`
- **added in**: 0.0.0

Allows you to define a default value (except `undefined`) which can have any type, because sometimes, your data type might be different when it represents an "empty" value. For example using `null` when there's no object.

```js
new Skeletons(Skeletons.Object({
  default: null
}))
```

Notice: Defined `options.default` means that if data equals (strict equal `===`, so passing something like Object `{}` will not work) to this value, validation will pass and that the other rules will not be checked (validator, data type...).

#### options.required

- **type**: `Boolean`
- **default**: `true`
- **added in**: 0.0.0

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

#### options.strictEquals

- **type**: `any`
- **added in**: 0.2.1

The data that we are verifying have to be equal to this value.

Notice: `options.strictEquals` uses the `===` operator, so passing something like Object `{}` will not work.

```js
// define a schema that match only `0`
const nullNumberSchema = new Skeletons(Skeletons.Number({
    strictEquals: 0
});
```

#### options.validator

- **type**: `Function`
- **added in**: 0.0.0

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

### Skeletons.Any

Defines any value except `undefined`.

#### options.exclude

- **type**: `Schema[]` (see "[define schema](https://github.com/timtnleeProject/skeletons#define-schema)")
- **restriction**: can't be used with [options.include](#optionsinclude)
- **added in**: 0.0.0

A list of [schemas](https://github.com/timtnleeProject/skeletons#define-schema); if data match one of them, validation fails.

#### options.include

- **type**: `Schema[]` (see "[define schema](https://github.com/timtnleeProject/skeletons#define-schema)")
- **restriction**: can't be used with [options.exclude](#optionsexclude)
- **added in**: 0.0.0

A list of [schemas](https://github.com/timtnleeProject/skeletons#define-schema); if data match them, validation succeeds, otherwise, validation fails.

### Skeletons.Array

Defines an Array.

#### options.item

- **type**: `Schema` (see "[define schema](https://github.com/timtnleeProject/skeletons#define-schema)")
- **added in**: 0.0.0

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

#### options.maxLength

- **type**: `number`
- **added in**: 0.2.1

The maximum length of the array.

```js
// define an array that can have up to 1000 values
const upTo1000ValuesArray = Skeletons.Array({
  maxLength: 1000
})
```

#### options.minLength

- **type**: `number`
- **added in**: 0.2.1

The minimum length of the array.

```js
// define non empty array
const nonEmptyArraySchema = new Skeletons(Skeletons.Array({
  minLength: 1
}))
```

### Skeletons.Boolean

Defines a Boolean.

### Skeletons.Function

Defines a function.

### Skeletons.MapObject

You might want to use a mapping object which has dynamic keys.
Use MapObject to allow an object that has any number of keys.

#### options.item

- **type**: `Schema` (see "[define schema](https://github.com/timtnleeProject/skeletons#define-schema)")
- **added in**: 0.0.0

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

#### options.keyValidator

- **type**: `Function`
- **added in**: 0.0.0

If keys have a specific pattern, you can pass a function to validate them.
 
```js
keyValidator(key, data)
```

- The first parameter is the key string.
- The second parameter is the whole data.

### Skeletons.Null

Defines a `null` value. See "[must know](https://github.com/timtnleeProject/skeletons#must-know)".

### Skeletons.Number

Defines a number.

#### options.allowNaN

- **type**: `Boolean`
- **default**: `true`
- **added in**: 0.0.0

Allows a `NaN` value or not.

```js
// define calculable numbers
const calculableNumberSchema = new Skeletons(Skeletons.Number({
  allowNaN: false
}))
```

#### options.max

- **type**: `Number`
- **added in**: 0.2.1

The maximum value that the number can take.

```js
// define a number that is bellow or equals to the unsigned 8 bits integer limit (256)
const numberBellowOrEquals256Schema = new Skeletons(Skeletons.Number({
  max: 256
}))
```

#### options.min

- **type**: `Number`
- **added in**: 0.2.1

The minimum value that the number can take.

```js
// define positive numbers
const positiveNumberSchema = new Skeletons(Skeletons.Number({
  min: 0
}))
```

### Skeletons.Object

Defines an object `{}`.

#### options.class

- **type**: `Function`
- **added in**: 0.0.0

Defines that the object has to be an instance of this class.

```js
new Skeletons(Skeletons.Object({
  class: Date
})).validate(new Date())
```

#### options.extraKey

- **type**: `Boolean`
- **default**: `false`
- **added in**: 0.0.7

Allows keys that are not defined in the schema.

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

#### options.object

- **type**: `Object` (see "[object literal](https://github.com/timtnleeProject/skeletons#object-literal)")
- **added in**: 0.0.0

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

### Skeletons.String

Defines a string.

#### options.match

- **type**: `RegExp`
- **added in**: 0.2.1

Defines a regular expression that the string have to match.

```js
// define a word that contains only vowels
const vowelsWordSchema = new Skeletons(Skeletons.String({
  match: /^[aeiouy]*$/
})
```

### options.maxLength

- **type**: `number`
- **added in**: 0.2.1

The maximum length of the string.

```js
// define a string that can be processed by the Bcrypt algorithm (up to 72 characters)
const bcryptReadyStringSchema = new Skeletons(Skeletons.String({
  maxLength: 72
}))
```

### options.minLength

- **type**: `number`
- **added in**: 0.2.1

The minimum length of the string.

```js
// define non empty string
const nonEmptyStringSchema = new Skeletons(Skeletons.String({
  minLength: 1
}))
```

### Skeletons.Symbol

Defines a Symbol.

## Miscellaneous

### Skeletons.typeof

**return**: string

Type of data can be `string`,`number`,`boolean`,`null`,`undefined`,`symbol`,`object`,`function` or `array`.

see [Must Know](https://github.com/timtnleeProject/skeletons#must-know)

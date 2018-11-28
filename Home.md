Welcome to the skeletons wiki!

If you find any mistake in Readme.md or this wiki, please let me know :) 

* [Document](https://github.com/timtnleeProject/skeletons/wiki/Document)
* [Static Function](https://github.com/timtnleeProject/skeletons/wiki/Skeletons-Static-function)
* [Warnings](https://github.com/timtnleeProject/skeletons/wiki/Warnings)

## Examples

### Check Function arguments

#### object literal

```javascript
function myFunction(name, type, callback){
    // validate arguments
    new Skeletons({
      '0': String,
      '1': Skeletons.Number({
        allowNaN: false,
        required: false
      }),
      '2': Skeletons.Function({
        required: false
      })
    },{
      dataName: 'myFunction arguments',
      throw: true
    })
    .validate(arguments)
    //...
  }

myFunction('Hello')
myFunction('Hello',0, function(){
  //...
})
```

```javascript
function myFunction(options={}){
  // validate
  new Skeletons({
    name: String,
    code: Skeletons.Number({ required: false }),
    callback: Skeletons.Function({ required: false })
  },{
    dataName: 'myFunction arguments',
    throw: true
  })
  .validate(options)
  //...
}
  
myFunction({ name: 'Hello' })
myFunction({
  name: 'Hello',
  code: 0, 
  callback: ()=>{}
})
```

#### array literal

rest parameter

```javascript
function myFunction(...args){
  // validate
  new Skeletons([
    String,
    Skeletons.Number({
      allowNaN: false,
      required: false
    }),
    Skeletons.Function({
      required: false
    })
  ],{
    dataName: 'myFunction arguments',
    throw: true
  })
  .validate(args)
  //...
}

myFunction('Hello')
myFunction('Hello',0, function(){
  //...
})
```

### Schema

#### Not NaN Number

```javascript
const schema = Skeletons.Number({ allowNaN: false })
```

#### Mapping Object

ex: Here's a data using id as object keys

```javascript
const room = {
  idkfd: {
    name : 'have fun',
    members: 4,
    id: 'idkfd'
  },
  ckclo: {
    name : 'My room',
    members: 2,
    id: 'ckclo'
  }, 
  ppqkd: {
    name : 'User0001\'s room',
    members: 8,
    id: 'ppqkd'
  } 
}
```

schema will be

```javascript
const schema = Skeletons.MapObject({
  keyValidator: (k, data)=> k === data[k].id,
  item: {
    name: String,
    members: Number,
    id: String
  }
})
```
**access validator parameters correctly.**

we want to access `data[k?].x` in validator but don't know the key

```javascript
const schema = Skeletons.MapObject({
  item: {
    a: Number,
    b: Skeletons.Number({
      validator: (v, d)=>{
        //we want to access data[k?].x but don't know the key
      }
    })
  } 
})
```
separate the schema

```javascript
const child_schema = {
  a: Number,
  b: Skeletons.Number({
    validator: (v, d)=>{
      //now we can access d.a
    }
  })
}
const schema = Skeletons.MapObject({
  item: child_schema
}) 
```
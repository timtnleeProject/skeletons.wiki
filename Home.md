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

#### Mapping Object keys

Here's a data storing room information.

```javascript
const room = {
  bkoop: {
    id: 'bkoop',
    inroom: 3,
    members: ['Tim','Joe']
  },
  mmnqa: {
    id: 'mmnqa',
    inroom: 1,
    members: ['Jeff']
  }
}
```

You define the schema, and find a problem:

You want to validate 'inroom' to be the length of 'members', but the data is a map object, you don't know the keys.

```javascript
const rule = new Skeletons(Skeletons.MapObject({
  keyValidator: (k, d)=>{
    return k === d[k].id
  },
  item: {
    id: String,
    inroom: Skeletons.Number({
      validator:(v,d)=>{
        //don't know what key will be
        //return v === d["??"].members.length
      }
    }),
    members: Skeletons.Array({
      item: String
    })
  }
}))
```

You can use the validator/keyValidator `store` options

```javascript
const rule = new Skeletons(Skeletons.MapObject({
  keyValidator: (k, d, store)=>{
    store.room = d[k] //set store.room
    return k === d[k].id
  },
  item: {
    id: String,
    inroom: Skeletons.Number({
      validator:(v,d,store)=>{
        return v === store.room.members.length //get store.room
      }
    }),
    members: Skeletons.Array({
      item: String
    })
  }
}))
```

`store` exposes an object `{}` passes through all validation steps.

Now you can validate the data.


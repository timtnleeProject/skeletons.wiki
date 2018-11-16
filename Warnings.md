## Warnings

```js
warnings [ warn {} ]
```

**Type**: `array`

warnings is an array contains warn objects

warn object has four properties

|property|type|description|
|-|-|-|
|warn.code|number|warning code|
|warn.log|string|warning message|
|warn.type|string|warning type|
|warn.depth|array|An array contains series of keys point to the position that warning occurs.|

### warning code/type table

|code|type|description|
|-|-|-|
|0|Unexpected Type|You define type `a` but got `b`|
|2|Value invalid|validator return false|
|5|Unknown Property|object key not defined|
|6|keyValidator failed|keyValidator return false (Skeletons.MapObject)|
|7|Types Not Matched|include/exclude not match (Skeletons.Any)|
|8|Class Not Matched|object not the instance of that class (Skeletons.Object)|
|99|Wrong Schema|Invalid Schema|
### Usage

```javascript
var mpc =        require( "mpc" );

var directory =  "/path/to/your/project";
var components = mpc.parseDir( directory );
```

### API

#### mpc.parseAll( list, options )

`list` – an _Array_ of file and directory names.

Returns an _Array_ of _components_.
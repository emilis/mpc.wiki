### Usage

First install the _mpc_ package with npm:

```bash
npm install mpc --save
```

Then you can use it in your project code:

```javascript
var mpc =        require( "mpc" );

var directory =  "/path/to/your/project";
var components = mpc.parseDir( directory );
```

### API

#### mpc.parseAll( list, options )

`list` – an _Array_ of file and directory names.

Returns an _Array_ of _components_.
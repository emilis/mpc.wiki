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

#### mpc( options, ...args )

- `options` – parser options _Object_.
- The rest of the arguments should be file and directory names (_strings_).

Returns an _Array_ of _components_.


#### mpc.parseAll( list, options )

- `list` – an _Array_ of file and directory names.
- `options` – optional parser options _Object_.

Returns an _Array_ of _components_.


#### mpc.parseFile( fileName, options )

- `fileName` – _string_.
- `options` – optional parser options _Object_.

Returns an _Array_ of _components_ (with one element in this case).


#### mpc.parseDir( dirName, options )

- `dirName` – _string_ (directory name ).
- `options` – optional parser options _Object_.

Returns an _Array_ of _components_ found in the directory.


#### mpc.parseComponent( path, options )

- `path` – _string_ component file name without the extension.
- `options` – optional parser options _Object_.

Returns an _Array_ of _components_ (with 0-1 elements in this case).


#### mpc.getParts( component, partName )

- `component` – _component_ _Object_.
- `partName` – _string_ part name.

Returns an _Array_ or _part objects_ (there can be multiple parts with the same name in an MPC file).


#### mpc.getPartContent( component, partName )

- `component` – _component_ _Object_.
- `partName` – _string_ part name.

Returns contents of the first part with the name in the component (_string_).


#### mpc.hasPart( component, partName )

- `component` – _component_ _Object_.
- `partName` – _string_ part name.

Returns `true` if the component has a part with the provided name, `false` otherwise.


#### mpc.hasParts( component, partNames )

- `component` – _component_ _Object_.
- `partNames` – _Array_ of part names.

Returns `true` if the component has at least one part from the `partNames` Array.


#### mpc.getRequirements( component )

- `component` – _component_ _Object_.

Returns an _Object_ with keys for requirement _import names_ and values for full paths to required components, e.g.:

```javascript
{ jQuery: "/path/to/your/project/lib/jquery/jquery" }
```


#### mpc.getExports( component )

- `component` – _component_ _Object_.

Returns an _Object_ with keys for _export names_ and values for _internal names_, e.g.:

```javascript
{ publicValueName: "privateValueName" }
```

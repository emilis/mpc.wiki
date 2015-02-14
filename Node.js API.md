##  Usage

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

##  API

### mpc( options, ...args )

- `options` – parser options _Object_.
- The rest of the arguments should be file and directory names (_strings_).

Returns an _Array_ of _components_.


### mpc.parseAll( list, options )

- `list` – an _Array_ of file and directory names.
- `options` – optional parser options _Object_.

Returns an _Array_ of _components_.


### mpc.parseFile( fileName, options )

- `fileName` – _string_.
- `options` – optional parser options _Object_.

Returns an _Array_ of _components_ (with one element in this case).


### mpc.parseDir( dirName, options )

- `dirName` – _string_ (directory name ).
- `options` – optional parser options _Object_.

Returns an _Array_ of _components_ found in the directory.


### mpc.parseComponent( path, options )

- `path` – _string_ component file name without the extension.
- `options` – optional parser options _Object_.

Returns an _Array_ of _components_ (with 0-1 elements in this case).


### mpc.getParts( component, partName )

- `component` – _component_ _Object_.
- `partName` – _string_ part name or _Array_ of _string_ part names.

Returns an _Array_ or _part objects_ (there can be multiple parts with the same name in an MPC file).


### mpc.getPartContent( component, partName )

- `component` – _component_ _Object_.
- `partName` – _string_ part name or _Array_ of _string_ part names.

Returns contents of the first part with the name in the component (_string_).


### mpc.hasPart( component, partName )

- `component` – _component_ _Object_.
- `partName` – _string_ part name.

Returns `true` if the component has a part with the provided name, `false` otherwise.


### mpc.hasParts( component, partNames )

- `component` – _component_ _Object_.
- `partNames` – _Array_ of part names.

Returns `true` if the component has at least one part from the `partNames` Array.


### mpc.getRequirements( component, options )

- `component` – _component_ _Object_.
- `options` – optional parser options _Object_.

Returns an _Object_ with keys for requirement _import names_ and values for full paths to required components, e.g.:

```javascript
{ jQuery: "/path/to/your/project/lib/jquery/jquery" }
```


### mpc.getExports( component )

- `component` – _component_ _Object_.

Returns an _Object_ with keys for _export names_ and values for _internal names_, e.g.:

```javascript
{ publicValueName: "privateValueName" }
```

##  Types and Values

### Parser Options

An _Object_ with keys similar to the options of the [command-line utility](CLI-Utility):

- `recursive` – `true`/`false` Include all required components recursively.
- `sort` – `true`/`false` Sort components by dependency order.
- `includePath` – an _Array_ of directory paths: Look for dependencies in these directories.
- `parts` – an _Array_ of part names: return only specified components having the parts.
- `fillRequirements` – `true`/`false` If true, will add `requiredComponents` property to every component in the result. This property will be an _Object_ with keys for requirement names and values for _component objects_.


### Component Object

Example:

```javascript
{
    name:   "/path/to/your/component",
    parts: [ partObject,... ]
}
```

### Part Object

Example:

```javascript
{
    offset:     12,
    length:     123,
    fileName:   "/path/to/your/component.mpc",
    partName:   "yourPart",
    content:    "your part content will be here"
}
```


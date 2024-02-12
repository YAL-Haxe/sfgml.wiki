
Note: `-` and `_` are interchangeable in compiler directives

## General

### -D sfgml_version=ver

Forces compiler features to target a specific GM version.  
Otherwise this will be detected and set automatically.

Particularly for old versions, workarounds may be available for oddities with built-in GM functions.

### -D sfgml-ext-file=name
When generating an extension, this allows you to choose which file will be repopulated.

### -D sfgml-extension
Read-only - indicates that we are outputting to an extension.

### -D sfgml-next
Indicates that we are targeting GMS≥2.

Can be set manually when targeting a `.gml` file; is automatically set when targeting a `.yy._`

### -D sfgml_modern
Indicates that we are targeting GMS≥2.3.

You can also check for this in your code as `#if sfgml.modern`.

## Names

### -D sfgml-main=name

For GMS&lt;2.3, sets the name of the "entry point" function
(the one that will be initializing globals before calling your actual `main`).

### -D sfgml-trace=name
Changes the name of the function/script that will be called when Haxe's top-level `trace` is called (default is `trace`).

### -D sfgml-local=prefix
Changes the prefix for local variables (default is `_`).

This is necessary since as of 2.3 macros and resource names can shadow local variable names.

### -D sfgml-field-prefix=prefix
Most noticeable in GMS≥2.3, the aforementioned shadowing issue also applies to `obj.field` access.

As a radical measure, this will prefix every `.field` with the given prefix to avoid collisions.

### -D sfgml-snake-case
Forces all non-`@:native`/`@:expose` types to be in snake_case convention (also see `@:snakeCase`).



## Documentation/hinting

### -D sfgml-header=string
Includes a custom comment-header in the output, usually used for copyright/version information.
`\n` will be replaced by line breaks.

### -D sfgml-timestamp=bool
Whether to include a timestamp and processing time in the output's header (default: true).


### -D sfgml-gmx-doc=bool
Whether to expose @:doc functions in the extension.

### -D sfgml-gmx-macro-doc=bool
Whether to include additional extension macros with documentation text where available
```
a_macro
a_macro /* doc text */
```
this somewhat improves auto-completion in GMS1, but may cause compilation errors on some platforms.

### -D sfgml-no-code-doc=bool
Whether to omit JSDoc comments from output (default: false).

### -D sfgml-arg-types=bool
Whether to include argument types in JSDoc - `func(a:int, b:int)` as opposed to `func(a, b)` (default: true).

## Formatting


### -D sfgml_spaces
Uses (4) spaces instead of tabs for indentation.

### -D sfgml-verbose-brackets
Uses `{}` in places where it's usually optional (such as around an if-block containing a single statement).


## Structure

### -D sfgml_linear
In GMS≥2.3, forces types to be array-based (as was pre-2.3) by default rather than struct-based.

This can be overridden on per-type basis using `@:gml.linear` and `@:gml.struct`.

### -D sfgml_dot_static=bool
In GMS≥2.3, static fields are placed on the type object by default (`MyType.myField`).

Setting this def to `false` uses a pre-2.3 schema (`MyType_myField`).

This can be overridden on per-type basis using `@:gml.dot_static` and `@:gml.flat_static`.

### -D sfgml-dyn-methods=bool
Whether to treat all methods in array-based types as dynamic.

Saves from marking them by hand, but has some minor performance impact.

### -D sfgml-field-names=bool
Allocates additional indexes for array-based types to hold names of each field (default: false).

Makes it easier to look at these in the debugger.

### -D sfgml-print-if=gml_code
Wraps every single function implementation/static initializer in the given condition.

When used with a macro name, can be used to strip out Haxe-generated code depending on configuration.

### -D sfgml-keep-local-functions
Given
```haxe
static function one() {
	var two = function() { trace("two!"); }
}
```
this will move `two` into a separate function, as if you wrote:
```haxe
static function one_lf() {
	trace("two!");
}
static function one() {
	var two = one_lf;
}
```
This is the default behaviour when targeting GMS 2.2 or older,
where there are no function literals.

### -D sfgml-hint-var-types=bool
Whether to include type hints after local variables `var a/*:int*/` (default: false).

### -D sfgml-legacy-meta=bool
Whether to store type metadata in array-based types as a second row (`val[1,0]`)
instead of prefix-item in the first row (`val[0]`).
This is only included for backwards compatibility and will cause issues when trying to import code to GMS≥2.3 / attempts to target HTML5 in GMS≥2.2 (default: false).

### -D sfgml-split=path
When targeting a 2.3 script, this option allows to split the code across multiple scripts.

This can improve readability and IDE performance when viewing/debugging the scripts.  
To prevent side effects, init code will continue to reside in the "entrypoint" script.

The path is relative to project directory and should point to a file with `package.className->scriptName` pairs
(package.className being the same as what would show up in `#region` title in debug builds; can be overriden using `@:gml.regionName("new_name")`).

Target split-scripts should already exist in the project to be overwritten.

Examples:
```js
// This line does not have an arrow and is ignored
my.class->scr_myClass
my.enum->scr_myEnum // this comment will be exported to the script
// spaces around names/arrow will be auto-trimmed
MyEnumTools -> scr_myEnum // will be appended to the same script as above (no warranties on order)
my.pkg.*->scr_myPkg // will export everything starting with `my.pkg.` to scr_myPkg
```



## API

### -D sfgml_native_bytes
Uses GML buffers in place of `haxe.io.Bytes`. Note that this adds a `destroy()` method that must be called to free the memory.

### -D sfgml_native_stringbuf
Uses GML buffers for `StringBuf`. This is faster, but:
1. `toString()` can only be called once per buffer.
2. `toString()` _must_ be called to free up memory.

Most uses of `StringBuf` adhere to these rules, but it is a thing to keep in mind.


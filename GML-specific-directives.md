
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



## Names

### -D sfgml-main=name

For GMS<2.3, sets the name of the "entry point" function
(the one that will be initializing globals before calling your actual `main`).

### -D sfgml-trace=name
Changes the name of the function/script that will be called when Haxe's top-level `trace` is called (default is `trace`).

### -D sfgml-local=prefix
Changes the prefix for local variables (default is `_`).

This is necessary since as of 2.3 macros and resource names can shadow local variable names.

### -D sfgml-field-prefix=prefix
Most noticeable in GMS≥2.3, the aforementioned shadowing issue also applies to `obj.field` access.

As a radical measure, this will prefix 

## Documentation/hinting

### -D sfgml-gmx-doc=bool
Whether to include JSDoc even when generating an extension
(read: the user won't be able to see it inside the official IDE)

### -D sfgml-timestamp=bool
Whether to include a timestamp and processing time in the output's header (default: true)

## Structure

<a whole lot more to do>
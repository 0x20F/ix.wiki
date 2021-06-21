Whenever including variables within a file, there are some helper functions that can be used to manipulate or change the included variable.
<br/>

## Modifiers
Each helper can accept modifiers, and each modifier can tweak the initial value in some way.
<br/>
Each modifier is separated by a `;` and is declared using the CSS format: `property-name: value;`. 
<br/>
This means that if your modifier name was, say, `alpha`, you'd pass it on to the helper as `alpha: 0.5`.
<br/>
<br/>
All the helpers and their modifiers are explained here:
<br/>
> Note: ix variables can be used within the helper modifiers as well as environment variables.


<br/>

### `include`
Include an entire file within the current one. If the file contains `ix` variables, they'll be parsed as well.

**Example:**
```bash
${{ include $HOME/file.txt }}

# Note that if you'd like to interpolate an ix
# variable within a path, you'll have to escape it with `[`, `]`
${{ include [config.value]/menu/script }}
```

<br/>

### `hex`
Take in an `rgb`/`rgba` value and convert it to a hex color.
> Note: The input value **must** be rgb/rgba, even though they can be converted to argb, argb in itself doesn't work as an input value.

**Parameters:**
- `alpha`: define a custom alpha field for the color. Has to be a value from `0` to `1`, including the `0`. `.5` won't work for example, it has to be `0.5` and it'll equate to `50%`.
- `argb`: tell the helper whether the color should be output in `#AARRGGBB` format. Default is `#RRGGBBAA`.

**Example:**
```bash
# Normal rgb values
${{ hex rgb(255, 255, 255) }}

# Normal rgba values
${{ hex rgba(255, 255, 255, 0.4) }}

# Works from other ix variables as well (if defined)
${{ hex colors.black }}

# Custom opacity can be added to the color
${{ hex colors.black; alpha: 0.5 }}
```

<br/>

### `rgb`
Take in a `hex` value and convert it to `rgb`/`rgba`.

**Parameters:**
- `alpha`: optional parameter to define a custom alpha field for the color. Has to be a value from `0` to `1`, including the `0`. `.5` won't work for example, it has to be `0.5` and it'll equate to `50%`.

**Example:**
```bash
# Normal hex values
${{ rgb #181b21 }}

# Normal hex values with alpha channel
${{ rgb #181b21ff }}

# Works from ix variables as well (if defined)
${{ rgb colors.black }}

# Custom opacity can be added to the color
${{ rgb colors.black; alpha: 0.4 }}
```

<br/>

### `uppercase`
Turn text to uppercase.

**Example:**
```bash
# From ix variable
${{ uppercase config.value }}
```

<br/>

### `lowercase`
Turn text to lowercase.

**Example:**
```bash
# From ix variable
${{ lowercase config.value }}
```
## Command-line Arguments

There are a few useful command-line arguments that can be used to customize how `ix` works, such as:

<br/>

### `-c` | `--config`
Overwrite the default configuration file path. 
<br/>
Path must also contain the configuration file name.
<br/>
The default filename is `ixrc` but this can be overwritten.

<br/>

### `-d` | `--directory`
Overwrite the default directory where `ix` will look for files to parse.
<br/>
The directory will be parsed recursively, all the way to the lowest depth.

<br/>

### `-f` | `--field`
Get the value of a specific field from the configuration and return it directly to `stdout`.
<br/>
Helpers can be used in combination with the field right from the command-line.
<br/>
**Example:**
```bash

# Without helpers
ix -f colors.black

# With helpers
ix -f "hex colors.black"
```

<br/>

### `--full`
Ignore the cache and parse every `ix` compatible file within the given directory.

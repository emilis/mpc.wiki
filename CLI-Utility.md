### Usage

    mpc [OPTIONS] DIR/FILE [DIR/FILE...]

### Description

**mpc** extracts information about Multi-Part Components from files and directories.

It can filter components by parts they have. **mpc** understands the _requirements_ part and can sort components by dependency order, include requirements into results. You can also execute simple operations on the matched components, e.g. concatecate their part contents.

### Options

    -a / --all                 Include all files (not only *.mpc).
    -r / --recursive           Include all required components recursively.
    -s / --sort                Sort components by dependency order.
    -i / --include-path d1:d2  Look for dependencies in these directories.
    -p / --parts p1,p2,..      Output only specified parts / components having the parts.
    -f / --format fmt          Output component information in specified format. One of: csv/json.
    -c / --cat                 Output concatenated part contents (requires -p).
    -h / --help                Print this help message.
    -v / --version             Print version information.
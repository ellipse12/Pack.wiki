To get started with Pack first make sure you have python3 installed. Then using whatever package manager is popular with python nowadays (pip is shown). Install TomlKit 
```bash
python3 -m pip install tomlkit
```
or
```bash
pip install tomlkit
```
then you can run it using:
```bash
python3 pack [args] [options]
```

You can also add pack to path by making it executable
```bash
chmod +x pack
```
And then move it to a folder that is in PATH.

Note that the default search location for config files is ~/.pack you can change it by setting the PACK environment variable.

Then you can use it like:
```bash
pack [args] [options]
```

# Editing
To edit your configuration you can either navigate to `~/.pack` and edit `pack.toml` or you can use
```bash
pack edit
```
to edit it using your default editor (defined by $EDITOR or if not defined defaults to nano)
or you can pass one into like (using neovim):
```bash
pack edit nvim
```

To get started with your configuration see [[Quick Start]]


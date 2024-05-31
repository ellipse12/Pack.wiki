To get started with Pack first make sure you have python installed and that it is at least version 3. Then using whatever package manager is popular with python nowadays (pip is shown). Install TomlKit 
```bash
python3 -m pip install tomlkit
```
or
```bash
pip install tomlkit
```
then you can run it using:
```bash
python3 pack.py [args] [options]
```

**Recommended**
You can also use the install.sh script to install pack globally after you install the dependencies above (make sure that pack.py is in the same directory) 
```bash
chmod u+x install.sh
./install.sh
```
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

To get started with your configuration see the [[Quick Start]]


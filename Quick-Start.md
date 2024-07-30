Pack uses [TOML](toml.io) to configure everything. It also uses the concepts of _packages_ and _systems_ to allow it to be "cross" platform. 

Here is an example configuration to get started, just edit it to suit your own system
```toml
[pack]
system = "" #change to the system you define below
packages = ["python"] #here is where all of your installed packages go

[system.YOUR_SYSTEM_HERE.packages]
python = "python3" #here is where you define the package name specific to your system
#the first part of the expression (python), can be named anything, and is what you put in the packages list above

[system.YOUR_SYSTEM_HERE.commands]
install = "sudo apt-get install ${package.id}" #this is the command that is run for every package above, 
#replace it with the package manager of your system (if you are on arch (by the way) you could replace it with "pacman -S ${package.id})
uninstall = "sudo apt-get remove ${package.id}" #both of these are required!

```

### Commands
After you create this basic config, some convenience commands can now be used

```
pack install
```
This will run the install command on all of the new packages in `pack.packages`

```
pack clean
```
This will run the uninstall command on all of the removed packages in pack.packages (if you remove the pack.lock file this will do nothing!)

```
pack add [package]
```
This will add the specified package to your package list , and if the system package is not present then it will add it as `package = "package"`

```
pack remove [package]
```
this will remove the package from your packages list (it will _not_ uninstall any packages, nor will it remove the package from the system packages map)

```
pack run [command]
```
this will run an arbitrary command from `system.your_system.commands`.
for example if you have
```toml
[system.apt.commands]
install = #...
echo = "echo Hello, World!"
```
Then run:
```
pack run echo
-> Hello, World!
```

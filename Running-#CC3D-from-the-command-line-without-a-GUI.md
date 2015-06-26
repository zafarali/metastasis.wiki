Turns out there is a way to run CC3D from the command line without invoking the GUI. However, it does not handle relative paths unfortunately.

1. First `cd` into the installation of CC3D

2. `cp` your project folder from wherever it was to the CC3D folder. Ensure that you have absolute path imports in the `sys.path.append(...ABSOLUTE PATH HERE...)`

3. Next run the following command, hopefully it will run.
```
./runScript.command -i MetastasisV1/MetastasisV1.cc3d 
```
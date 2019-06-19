Installing Atom via the RPM works fine,
however from fedora 29 the following error was shown when trying to delete a folder from the atom file-tree view:
```
The following file couldn't be moved to the trash.
Is gvfs-trash installed?
```
Turns out, gvfs-trash was deprecated, and removed in fedora 29.
Atom can use GIO instead, by exporting: 
```
ELECTRON_TRASH=gio
```
Set this in ```.bash_profile```.
Remember to log out and back in to refresh the bash profile
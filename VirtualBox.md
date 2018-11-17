For that one Windows VM I need.

# Install BirtualVox

The virtualbox package from the RPM Fusion Free Repo works fine,
be sure to also install the VirtualBox Extension Pack from [here](https://www.virtualbox.org/wiki/Downloads)

# USB passthrough

To enable USB passthrough and some other features, use the the host command:
```
sudo usermod -a -G vboxusers $USERNAME
```

# PS
`ctrl+home` shows the menu.
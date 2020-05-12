Sometimes we need a full Linux Terminal, in this how-to we explain how to install one of them. **Terminator**

1. Install any X-Server like VcXSrv or X410.
2. Install terminator

```bash
sudo dnf install dbus-x11 terminator
```
3. Create a shorcut in your Windows desktop
```bash
wslusc --gui --icon /usr/share/pixmaps/terminator.png  --name Terminator /usr/bin/terminator
```

You can start it, typing `terminator`, at command prompt or using the shortcut

![](https://user-images.githubusercontent.com/8397379/81688178-bb15f500-9459-11ea-97cc-4e3e83f1c5e9.png)

There is currently no good graphical way to save and restore AppCenter purchase history, but this can be done using the Terminal.

To save your AppCenter purchases to a file, you can run the following command:
```bash
    gsettings get io.elementary.appcenter.settings paid-apps > purchases.ini
```

To restore AppCenter purchases from a previously saved file
```bash
   gsettings set io.elementary.appcenter.settings paid-apps "$(< purchases.ini)"
```
**Quit the app if it's already running.**

In order to point the desktop application to a self-hosted installation, you'll need to edit the _settings.json_ file.

This file is located under the following path:

- `%APPDATA%\Active Collab Desktop\` on Windows
- `$XDG_CONFIG_HOME/active-collab-desktop/` or `~/.config/active-collab-desktop/` on Linux
- `~/Library/Application Support/Active Collab Desktop/` on Mac OS X

**Note for Mac OS X**  
The tilde `~` is a shortcut to the user's home directory, which expands to `/Users/yourusername/`

**If the file doesn't exist yet, create an empty file and insert the following content:**

```json
{"acURL": "https://yourdomain.com/your-active-collab-installation"}
```

**If the file already exists, it may look like this:**

```json
{"lastWindowState": {"x": 1092, "y": 188, "width": 1493, "height": 907}}
```

Now simply add `, "acURL": "https://yourdomain.com/your-active-collab-installation"` right before the last ending curly bracket. Your file should now look like this:

```json
{"lastWindowState": {"x": 1092, "y": 188, "width": 1493, "height": 907}, "acURL":" https://yourdomain.com/your-active-collab-installation"}
```

Go start the application and you should be presented with the login to your self-hosted installation of Active Collab!
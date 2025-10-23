# Making an extension for the _Extensia_ update

kPad searches for files in its plugin folder found at:

- `~/Library/Application Support/kPad/plugins` on Mac,
- `~/.config/kpad/plugins` on Linux,
- and `%APPDATA%\Local\kPad\Plugins` on Windows.

It's made so creating an extension is fairly easy. You need two files in a folder:

```
extension_name
|_ metadata.json
|_ logic.py
```

The `metadata.json` contains all the needed metadata for a plugin. Example:

```json
{
   "name": "MyCoolKPadPlugin",
   "author": "MyCoolUsername",
   "version": "6.7",
   "website": "https://github.com/MyCoolUsername/MyCoolKPadPlugin/",
   "desc": "Makes all text uppercase."
}
```

Fairly easy. The logic (`logic.py`) isn't hard either. An example:
```python
def action(textbox):
    text_in_box = textbox.get_text_from_box() # This will return a string.
    text_in_box.upper()
    textbox.clear_text_from_box()
    textbox.insert_text_from_start_of_box()
```

Binds are also available, by using `bind(sequence, callback)`. Just make sure that the command for `callback` is inside the `action()` command.

Publish it to a GitHub repo, with a name like `kpad-plugin-[PLUGIN_NAME]`.

Look in the source code for all commands available.
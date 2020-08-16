# modules.json

While MBBSEmu allows you to run a single Module from the command line, using a modules.json file allows you to specify any number of modules to be loaded when you run MBBSEmu. You can specify a modules.json file using the `-C <fileName>` command line switch.

The modules.json file is a simple JSON file that lists an array of modules with their `Identifier` and `Path`

**`Identifier`** : This is the unique name given to the MajorBBS/Worldgroup module. This is usually the DLL name (Example: `TSGARN`)

**`Path`**: This is the absolute path on the file system to the folder containing the module (Example: `c:\dos\modules\telearena\`). Using this path variable, modules can now live in their own folders vs. having to all be installed in a single directory as MajorBBS/Worldgroup required.

**Note**: Because the file is JSON, on Windows platforms you must escape the backslash in the path with `\\` (See Below)

# Example File

```json
{
  "Modules": [
    {
      "Identifier": "LUNATIX",
      "Path": "c:\\dos\\modules\\lunatix\\"
    },
    {
      "Identifier": "TSGARN",
      "Path": "c:\\dos\\modules\\telearena\\"
    },
    {
      "Identifier": "RTSLORD",
      "Path": "c:\\dos\\modules\\lord\\"
    },
    {
      "Identifier": "DIALCHAT",
      "Path": "c:\\dos\\modules\\dialchat\\"
    }
  ]
}
```
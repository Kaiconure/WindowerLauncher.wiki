## Overview
Double-clicking on `WindowerLauncher.exe` will launch the tool in command line mode, which is where you're able to configure, save, and even run your profiles. This page gives you a rundown of the commands that are available.

All commands must be entered in the following format:

```bash
WindowerLauncher.exe <mode> [<argument-list>]
```

Each mode and its available arguments are listed below. Arguments are specified as `-<argument-name>`. Arguments with a value will be specified as `-<argument-name>:<argument-value>`. If an argument value contains whitespace characters, you'd use `-<argument-name>:"<argument-value>"` (not the double-quotes around the value).

Here are some samples of properly formatted arguments:

- `-force`
- `-name:MyStuff`
- `-name:"My Stuff"`
- `-name:"My Stuff" -locale:US -force`

## WindowerLauncher Modes
### Save mode
#### Description
Save your **current** PlayOnline login data into a specific named profile.

#### Arguments
- `name` - **required** Sets the name you want to save this profile as.
- `-locale` - **optional** Sets the PlayOnline locale you'd like to use, based on the version(s) you have installed. If not specified, it will use the first locale it finds on your system ordered as `US`, `JP`, and then `EU`.
- `-force` - **optional** Allows you to overwrite an existing profile with the same name. By default, WindowerLauncher will *not* overwrite profiles without your direct permission.


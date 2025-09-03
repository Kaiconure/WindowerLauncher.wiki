# Overview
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

# WindowerLauncher Modes
## Mode: save
### Description
Save your **current** PlayOnline login data into a specific named profile.

### Arguments
- `-name` - **required** Sets the name you want to save this profile as.
- `-locale` - **optional** Sets the PlayOnline locale you'd like to use, based on the version(s) you have installed. If not specified, it will use the first locale it finds on your system ordered as `US`, `JP`, and then `EU`.
- `-force` - **optional** Allows you to overwrite an existing profile with the same name. By default, WindowerLauncher will *not* overwrite profiles without your direct permission.

### Sample
```bash
WindowerLauncher.exe save -name:ProfileEpsilon -force
```

----
## Mode: run
### Description
Activates (installs the appropriate `login_w.bin` file for) a profile and launches Windower. The pre-existing `login_w.bin` file will be backed up first. 

Note that WindowerLauncher is smart enough to detect when your `login_w.bin` file exactly matches the one you're about to activate, and it will _not_ try to overwrite in that case. There's no need for file and backup churn when the data you need is already present.

### Arguments
- `-name` - **required** The name of the profile to activate.
- `-locale` - **optional** Sets the PlayOnline locale you'd like to use, based on the version(s) you have installed. If not specified, it will use the first locale it finds on your system ordered as `US`, `JP`, and then `EU`.
- `-leave` - **optional** Specifies the maximum number of backup files you want to leave around after your previous profile is backed up. If not specified, WindowerLauncher uses a default value of 10. This prevents you from having an ever-growing number of backups while still preserving some level of rollback opportunity for you if things get crazy.

### Sample
```bash
WindowerLauncher.exe run -name:ProfileEpsilon -leave:3
```

----
## Mode: activate
### Description
This is the exact same thing as `run` above, except it does **not** launch Windower.

### Sample
```bash
WindowerLauncher.exe activate -name:ProfileEpsilon -leave:5
```

----
## Mode: new
### Description
Creates and activates a fresh, new PlayOnline profile. This will be an empty, unnamed profile that can be used to set up a new set of accounts to sign in as. 

> **Important** Once configured, you should most certainly run a `save` command on your new profile to avoid losing it the next time you switch profiles.

### Arguments
- `-locale` - **optional** Sets the PlayOnline locale you'd like to use, based on the version(s) you have installed. If not specified, it will use the first locale it finds on your system ordered as `US`, `JP`, and then `EU`.
- `-launch` - **optional** When specified, Windower will be launched once the new, blank profile is created so that you can easily get it configured.

### Sample
```bash
WindowerLauncher.exe new -launch
```

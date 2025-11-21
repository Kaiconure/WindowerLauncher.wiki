# Overview
Double-clicking on `WindowerLauncher.exe` will launch the tool in command line mode, which is where you're able to configure, save, and even run your profiles. This page gives you a rundown of the commands that are available.

All commands must be entered in the following format:

```bash
wl <mode> [<argument-list>]
```

> **Note** As of WindowerLauncher 1.0.5, the `wl` shorthand alias can be used instead of fully typing out `WindowerLauncher.exe` in the command line. Either option works, but I've updated the documentation to use the more concise format.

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
- `-count` - **optional** Specifies a number between 1 and 4 (inclusive) that controls the number of Windower instances to launch when this profile shortcut is run. Defaults to 1 if not specified.
- `-core:<base-core>` - **optional** Sets the first core that will be used for affinity assignment. Cores are numbered 0 to one less than your total virtual core count. On a 24-core system, the numbering would start at 0 and end at 23. Affinities are not assigned if this argument is not specified, and you will allow Windows to do its default thing.
- `-ncore:<count>` - **optional** When specified, this is the number of adjacent cores that each affinity assignment will include. Will default to 1 if no value is provided.


### Sample
```bash
wl save -name:ProfileEpsilon -force -count:4
```

---

## Mode: savebin, sb
### Description
Save your **current** PlayOnline login bin file to a named profile, without updating the underlying profile configuration. This is similar to `save`, but allows you to simply sync changes from POL into the profile while leaving everything else alone. Think of password changes or profile name updates done within PlayOnline.

### Arguments
- `-name` - **required** Sets the name you want to save this profile as.
- `-locale` - **optional** Sets the PlayOnline locale you'd like to use, based on the version(s) you have installed. If not specified, it will use the first locale it finds on your system ordered as `US`, `JP`, and then `EU`.
- `-force` - **optional** Allows you to overwrite an existing profile with the same name. By default, WindowerLauncher will *not* overwrite profiles without your direct permission.

### Sample
```bash
wl savebin -name:Main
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
- `-count` - **optional** Specifies a number between 1 and 4 (inclusive) that controls the number of Windower instances to launch. Defaults to 1 if not specified.
- `-core:<base-core>` - **optional** Sets the first core that will be used for affinity assignment. Cores are numbered 0 to one less than your total virtual core count. On a 24-core system, the numbering would start at 0 and end at 23. Affinities are not assigned if this argument is not specified, and you will allow Windows to do its default thing.
- `-ncore:<count>` - **optional** When specified, this is the number of adjacent cores that each affinity assignment will include. Will default to 1 if no value is provided.


### Sample
```bash
wl run -name:ProfileEpsilon -leave:3
```

----
## Mode: activate
### Description
This is the exact same thing as `run` above, except it does **not** launch Windower.

### Sample
```bash
wl activate -name:ProfileEpsilon -leave:5
```

----
## Mode: id
### Description
Examines your currently active PlayOnline `login_w.bin` file, and tries to match it up against your profiles. Effectively, this is a way to identify which profile is currently active.

### Arguments
- `-locale` - **optional** Sets the PlayOnline locale you'd like to use, based on the version(s) you have installed. If not specified, it will use the first locale it finds on your system ordered as `US`, `JP`, and then `EU`.

### Sample
```bash
wl id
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
wl new -launch
```

----
## Mode: sysinfo, si
### Description
Show basic system info for later reference. Currently, this command will display the total number of physical and virtual cores on your system.

### Sample
```bash
wl sysinfo
```

----
## Mode: affinitize
### Description
Assigns processor affinities to already-running instances of pol.exe.

### Arguments
- `-core:<base-core>` - Sets the first core that will be used for affinity assignment. Cores are numbered 0 to one less than your total virtual core count. On a 24-core system, the numbering would start at 0 and end at 23.
- `-ncore:<count>` - **optional** When specified, this is the number of adjacent cores that each affinity assignment will include. Will default to 1 if no value is provided.
- `-force` - **optional** By default, the affinitize command will _not_ update affinities for processes that already have an explicitly assigned affinity. Specifying this option tells WindowerLauncher to do it anyway.
- `-readonly` or `-ro` - **optional** When specified, affinities will _not_ actually be assigned and you can just view what it would do if run again. Note that if new pol.exe instances are started, or existing ones exit, differences will certainly occur when run again.

### Sample
```bash
wl affinitize -core:2 -ncore:2
```

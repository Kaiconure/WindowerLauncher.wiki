## Introduction
WindowerLauncher allows for managing any number of named POL profiles. Saving profiles is something that you'll primarily do for one of three reasons:

1. At the very start of your WindowerLauncher experience, in order to save your original/current setup to a named profile.
2. After setting up new, secondary profiles, so you can switch back to them later.
3. After making account changes in the PlayOnline application, such as changing which accounts are associated with a given profile.

>**Note** Step #1 is particularly important, as you'll most likely want to be sure you can return to your original setup later. This should be the first thing you do after installing WindowerLauncher for the first time.

>**Warning** It's important that you don't "interleave" profiles when signing in. Due to how POL works (a single `login_w.bin` file), you'll need to get all desired accounts from one profile signed in to PlayOnline before you activate another profile.

## How to save your profile
WindowerLauncher is configured via the command line, but I've tried to make it as easy as possible. And once you've got your profiles setup, you'll very rarely need to worry about the command line again.

For your convenience, you'll find a file in your WindowerLauncher installation folder named `Command Prompt.cmd`. Double-clicking this will launch a Windows command prompt that's fully configured for running WindowerLauncher commands.

WindowerLauncher supports several "modes", and the one we're concerned with here is the `save` mode. In this mode, your _current_ PlayOnline login setup can be saved to a named profile. Profiles can be named whatever you want, so long as they:

1. Do not use illegal file name characters (no backslashes, colons, etc), and
2. Do not use spaces, unless you know how to deal with that in the command line.

For now, let's assume we're setting up your very first profile based on your pre-existing POL configuration. To make it easy, let's call the profile `Main`.

To save this profile, just type the following into the command prompt and hit the `Enter` or `Return` key:

```
WindowerLauncher.exe save -name:Main
```

> **Warning** If you get a permissions error (UnauthorizedAccessException or something similar), you may need to run the command prompt as administrator. This will typically only happen if you have Windower installed into Program Files and have strict security settings enabled. To do so, right-click on `Command Prompt.cmd` (instead of double-clicking) and click on *Run as administrator*.

Once this is done, you'll have a shortcut on your desktop named **Main (US) - WindowerLauncher** (you may see a different locale if you're not running the US version). From now on, double-clicking this shortcut will activate this exact profile and launch Windower. It's as easy as that!

> **Pro Tip** Profiles are saved into a `profiles` subdirectory under WindowerLauncher. Here, you'll find each profile you've saved, organized by locale. You'll also find a profile batch file (.bat), which is convenient for anyone running Windower out of DropBox/GoogleDrive/OneDrive/etc from different PC's. Since shortcuts don't allow relative paths, batch files are necessary in this particular case. This is all about making your profiles 100% portable. 

Once you're comfortable here, you can proceed to the [[Creating new profiles]] guide to learn how to setup additional profiles to switch between.

## Advanced options
### Updating an existing profile
Making changes to an existing profile involves activating it (via the aforementioned shortcut), launching into POL, and then performing whatever tweaks you want there. Once satisfied, you'll run the same command you did earlier to save the profile _except_ with an additional `-force` option.

```
WindowerLauncher.exe save -name:Main -force
```

With `-force`, you will be allowed to save over a profile that already exists. The profile and shortcut will be updated, and you can proceed as normal.

### Using specific locales
By default, WindowerLauncher will search for POL installations in the following order: `US`, `JP`, `EU`

If you have multiple versions installed, you can force WindowerLauncher to use a specific one via the `-locale` option. For example, the following command could be used to save a profile against the EU version of POL:

```
WindowerLauncher.exe save -name:EuroCrew -locale:EU
```

Your desktop shortcut (which would be `EuroCrew (EU) - WindowerLauncher` in this case) would configure your EU login files before launching Windower.

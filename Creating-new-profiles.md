> **Warning** It is important to save your original profile before you create a new one for the first time. Refer to [[Saving your profile]] if you haven't done so already.

>**Warning** It's important that you don't "interleave" profiles when signing in. Due to how POL works (a single `login_w.bin` file), you'll need to get all desired accounts from one profile signed in to PlayOnline before you activate another profile.

## How to create your secondary profiles
At this point, you are already familiar with the WindowerLauncher command line tool. In case you need a refresher, recall that you'll find a file in your WindowerLauncher installation folder named `Command Prompt.cmd`. Double-clicking this will launch a Windows command prompt that's fully configured for running WindowerLauncher commands.

The first step in creating a new profile is to create a new, blank POL login file. To do so, run the following command:

```
WindowerLauncher.exe new -launch
```

> **Warning** If you get a permissions error (UnauthorizedAccessException or something similar), you may need to run the command prompt as administrator. This will typically only happen if you have Windower installed into Program Files and have strict security settings enabled. To do so, right-click on `Command Prompt.cmd` (instead of double-clicking) and click on *Run as administrator*.


*Note: Keep the command line window open for now, as we'll need to come back shortly.*

The `-launch` command is optional, but saves you a manual step. It will cause Windower to launch against your new profile, allowing you to easily set up your new account logins.

> **Pro Tip** If you **do not** want to auto-launch Windower, you can manually run POL via any normal means. However, **do NOT use a WindowerLauncher profile shortcut as this will activate another profile which is not what you want.** Windower.exe itself is fine, as is the "Play" button in your Steam library.

Once in POL, you should see the "First-time experience". Just click on through, and setup the accounts you want to use with this profile. Once satisfied, it might be a good idea to exit POL (though this may not be necessary).

Now, we'll save all the settings you just configured in POL to a new profile. For the sake of this example, we'll name the profile "Secondary". Run the following in your command prompt:

```
WindowerLauncher.exe save -name:Secondary
```

At this point, you'll have a desktop shortcut named `Secondary (US) - WindowerLauncher` (the locale may vary) which can be used to activate this profile and launch Windower. Take a look at the [[Saving your profile]] page for more details on the `save` command, as well as information about advanced options.
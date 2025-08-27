**Note: It is important to save your original profile before you create a new one for the first time. Refer to [[Saving your profile]] if you haven't done so already.**

## How to create your secondary profiles
At this point, you are already familiar with the WindowerLauncher command line tool. In case you need a refresher, recall that you'll find a file in your Windower4 installation folder named `WindowerLauncher Command Prompt.cmd`. Double-clicking this will launch a Windows command prompt that's fully configured for running WindowerLauncher commands.

The first step in creating a new profile is to create a new, blank POL login file. To do so, run the following command:

```
WindowerLauncher.exe new
```

*Note: Keep the command line window open for now, as we'll need to come back shortly.*

At this point, you can launch POL via any normal means, **but do NOT use a WindowerLauncher profile shortcut as this will activate another profile.** Windower.exe itself is fine, as is your trusty old Steam shortcut.

Once in POL, you should see the "first time experience". Just click on through, and setup the accounts you want to use with this profile. Once satisfied, it might be a good idea to exit POL (though this may not be necessary).

Now, we'll save all the settings you just configured in POL to a new profile. For the sake of this example, we'll name the profile "Secondary". Run the following in your command prompt:

```
WindowerLauncher.exe save -name:Secondary
```

At this point, you'll have a desktop shortcut named `Secondary - WindowerLauncher` which can be used to activate this profile and launch Windower. Take a look at the [[Saving your profile]] page for more details on the `save` command, as well as information about advanced options.
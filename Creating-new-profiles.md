> **Warning** It is important to save your original profile before you create a new one for the first time. Refer to [[Saving your profile]] if you haven't done so already.

>**Warning** It's important that you don't "interleave" profiles when signing in. Due to how POL works (a single `login_w.bin` file), you'll need to get all desired accounts from one profile signed in to PlayOnline before you activate another profile.

## How to create your secondary profiles
At this point, you are already familiar with the WindowerLauncher command line tool. In case you need a refresher, recall that you just need to double-click `WindowerLauncher.exe` to get the appropriate prompt.

The first step in creating a new profile is to create a new, blank POL login file. To do so, run the following command:

```
WindowerLauncher.exe new -launch
```

> **Note** Keep the command prompt window open for now, as we'll need to come back shortly.

The `-launch` command is optional, but saves you a manual step. It will cause Windower to launch against your new profile, allowing you to easily set up your new account logins.

> **Pro Tip** If you **do not** want to auto-launch Windower, you can manually run POL via any normal means. However, **do NOT use a WindowerLauncher profile shortcut as this will activate another profile which is not what you want.** Windower.exe itself is fine, as is the "Play" button in your Steam library.

Once in POL, you should see the "First-time experience". Just click on through, and setup the accounts you want to use with this profile. Once satisfied, it might be a good idea to exit POL (though this may not be necessary).

Now, we'll save all the settings you just configured in POL to a new profile. For the sake of this example, we'll name the profile "Secondary". Run the following in your command prompt:

```
WindowerLauncher.exe save -name:Secondary
```

At this point, you'll have a desktop shortcut named `Secondary (US) - WindowerLauncher` (the locale may vary) which can be used to activate this profile and launch Windower. Take a look at the [[Saving your profile]] page for more details on the `save` command, as well as information about advanced options.

> **Important** If you make *any* changes to a profile, you will need to save it again (with the `-force` option) for those changes to stick. This goes for anything from changing the profile's name, to accepting the PlayOnline terms of service. Forgetting to save after making changes will cause those changes to be lost the next time you start up.
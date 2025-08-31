> **Note** This guide assumes that you've already run through the [[Installation Guide]]. It is a concise, direct walkthrough of the steps to setup profiles for the six accounts required to fill out a full multiboxing party.

> **Note, Part Deux** This guide assumes that your PlayOnline environment is currently configured with your four "main" accounts.

## The setup
1. Open your WindowerLauncher folder in Windows Explorer, and double-click `WindowerLauncher.exe`. This will open the command prompt required to configure your profiles. Accept the elevated "User Account Control" prompt, and do not close this window until you have completed the walkthrough.
2. We need to save your current profile so that we can switch back to it later. To do so, run the following command:
```bash
WindowerLauncher save -name:Main
```
> *If this command was successful, proceed to step #3 below. Otherwise, scroll down to the troubleshooting section.*
3. Now, we will need to create a new, blank profile. To do so, run the following command:
```
WindowerLauncher new -launch
```
4. You should see a new Windower window. Load it like normal, until you enter PlayOnline. At this point, you should be presented with the "First Run Experience" which will look like you have no accounts setup. Don't worry, this is exactly what we want.
5. Set up your remaining two accounts in your new PlayOnline instance, then exit the PlayOnline application.
6. Go back to your command prompt, and run the following command:
```bash
WindowerLauncher save -name:Secondary
```
> *If this command was successful, proceed to step #7 below. Otherwise, scroll down to the troubleshooting section.*
7. Your profiles are now fully set up! You should see two shortcuts on your desktop:
    - *Main (US) - WindowerLauncher* 
    - *Secondary (US) - WindowerLauncher*
> *You may see JP or EU instead of US. That's fine, it just means you're using a different PlayOnline locale.*
8. From this point forward, all you need to do is double-click the appropriate profile shortcut and PlayOnline will be configured properly. It's important to call out that you should log in to *all* relevant accounts in a given profile before switching profiles and proceeding. Sign in to all four Main accounts, then switch to Secondary and sign in to those two.

> **Important** If you make any changes to a profile, you will need to save it (with `WindowerLauncher save -name:<<name>> -force`) for those changes to stick. This goes for anything from changing the profile's name, to accepting the PlayOnline terms of service. Forgetting to save after making changes will cause those changes to be lost the next time you start up.

You're done! Feel free to close the command prompt. Happy gaming!

## Troubleshooting
### Can't save a profile because it already exists
You may see something like this when trying to save a profile:

<p align="center">
<img alt="Profile already exists" src="https://github.com/user-attachments/assets/703c2813-a317-4495-8e05-15cdf9a98045" />
</p>

Like the message says, you can't save over an existing profile unless you use the `-force` option. Whatever save command you were running just needs to have `-force` added at the end. For example

```bash
WindowerLauncher save -name:Main -force
WindowerLauncher save -name:Secondary -force
```

Just be sure you're using the right profile before you overwrite it.





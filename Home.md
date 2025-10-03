## Welcome to WindowerLauncher!
[WindowerLauncher](https://github.com/Kaiconure/WindowerLauncher/) is a tool to launch Windower4 while managing multiple POL login profiles. It's mainly targeted at anyone with 5+ accounts, to simplify working around the 4-account limit set by POL.

It works by safely organizing multiple versions of your `login_w.bin` file, with backups, to allow you to easily switch between named profiles.

WindowerLauncher *always* backs up your `login_w.bin` before replacing it. The last 10 versions can be found as timestamped files in a subdirectory named `.wlbackups` under where your `login_w.bin` file is located. By default, that would be something like this for a Steam install:

- `C:\Program Files (x86)\Steam\steamapps\common\FFXINA\SquareEnix\PlayOnlineViewer\usr\all\.wlbackups`

You can manually restore from these backups if necessary. You may also consider creating your own *original* backup somewhere safe, just in case you decide to go all the way back at some point.

> **Important** To get the most out of your multiboxing experience, I cannot stress enough the importance of [dgVoodoo2](https://github.com/dege-diosg/dgVoodoo2) or similar. If you're not using it, you're probably making things harder on yourself.
>
> Also, once you're set up you should check out [[Processor Affinity for Multiboxers]] to determine if it's something that could work for you.

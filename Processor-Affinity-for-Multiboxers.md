> **Note** If you've already got FFXI up and running, you can take a look at [[Setting Affinity at Runtime]]. That page will show you how to play around with settings before committing to the persistent configurations outlined in this document below.

## Introduction
WindowerLauncher introduced _processor affinity controls_ in the v1.0.6 release. These settings allow you to bind your Windower, PlayOnline, and FFXI instances to _specific_ CPU cores rather than allowing Windows to dynamically control that at runtime. 

Why would you want to do this, and what benefit does it have?

First of all, this is _not_ something you want to do unless you're running multiple concurrent instances of the game (i.e. multiboxing scenarios) and have noticed periods of "frame skipping" on one or more of your toons. Theoretically, higher concurrency numbers should result in greater performance gains by assigning an affinity. 

> With just one or two instances, it's possible you'd actually see a _decrease_ in performance by removing Windows' ability to pick the right core for you at any given time.

As for the benefits, here's a non-exhaustive list:

- FFXI has its roots in the PS2 and its single-core Emotion Engine processor. It makes minimal use of multithreading in any of its primary pipelines, and wasn't really designed with the idea that it could be run on any number of CPU cores throughout its process lifetime. Single-core performance is more important than multi-core performance.
- FFXI was designed well before modern shader pipelines were a reality, so you will notice that the performance difference between a GTX 1080 and an RTX 5080 is almost non-existent. In some ways, other than the amount of video memory available for things like high res textures, there's really nothing to show for the much newer (and more expensive) hardware.
  - Note: If you are not using [dgVoodoo2](https://github.com/dege-diosg/dgVoodoo2) or something similar, you **really** need to jump on the bandwagon. Not only does this significantly improve stability and interoperability with modern Windows features (for example, you can lock your computer without crashing the game), but it also helps take large swathes of the rendering burden off of your overburdened CPU. Multiboxers not using this are shooting themselves in the foot.
- Because FFXI is so heavily CPU-bound, having multiple instances of the game assigned to the same core creates unnecessary resource competition between your instances. Why let the OS decide to randomly schedule two of your toons on the same core?
- Each core has its own L1 and L2 cache (generally speaking), and by assigning each game instance to their own core you will significantly reduce the possibility of "cache thrashing" between your toons. This thrashing can become a noticeable performance bottleneck.
- Modern CPU's are better about this than they used to be, but when scheduling a process between cores there will be an inherent hit from moving certain types of memory objects around (mainly back to the L1 and L2 cache we spoke about above).

## How to use it

> **Important** I highly recommend you use the new [[Overlapping Affinities]] option. Windows can sometimes get itself tied in knots when a CPU-heavy process restricts itself to a single physical core. By using overlapping affinity assignment, each toon can share some of its cores with the two toons immediately adjacent to it. This is essentially a controlled sharing of resources between your toons, and leads to a much more stable environment.

WindowerLauncher gives you two new command line arguments to play with:

- `-core:<number>` - Set the core you want to assign to this instance. Cores are numbered 0 to one less than the number of virtual cores on your system. So an 8 core system could use cores 0 through 7.
- `-ncore:<count>` - Set the number of cores you want to assign to this instance.
- `-overlap:<count>` - Newly introduced with v1.0.7.0. Sets the number of cores that should be shared from one toon to the next. This is provided to improve stability, and to allow for _controlled_ sharing of processors between toons. Refer to [[Overlapping Affinities]] once you're familiar with affinities in general for information on how to make use of this feature.

You can run the following command to easily show the number of physical and logical cores available on your system:

```bash
wl sysinfo
```

On my computer, the output looks like this:

<img alt="Sample system info output." src="https://github.com/user-attachments/assets/fc01beb2-1bda-4e81-b0c6-24ae3b2d34e3" />

For me, each core is split into two virtual cores. What I've found is that assigning each instance to the two virtual cores on a physical core leads to the best performance. I've also found that skipping over the first physical core (0 and 1) works best.

To launch a single game instance, I could use something like this:

```
wl run -name:Main -core:2 -ncore:2
```

Upon doing so, you'd see output similar to the following:

<img alt="Running a single instance on cores 2 and 3." src="https://github.com/user-attachments/assets/01a30558-ba06-44f2-b4cc-7f9e7296bff2" />

You can still use the `-count:<count>` argument to launch multiple instances at once. If you do so, WindowerLauncher will automatically assign each instance to the next core(s) available on your system.

```bash
wl run -name:Main -core:2 -ncore:2 -count:4
```

In this case, the output would look like this:

<img alt="Running four instances, each on two distinct cores." src="https://github.com/user-attachments/assets/1b400632-ba60-4a07-8af3-ea50dacbd4c7" />

These settings can be applied to your `save` commands as well. Doing so will update your shortcuts to automatically launch with your configured affinity assignments.

## Working with secondary profiles
To properly use core affinity with your secondary profile, let's just look at the output from the main profile above. The last assigned core was 9, so let's start with 10:

```bash
wl run -name:Secondary -core:10 -ncore:2 -count:2
```

The only relevant differences here are `-core:10` (so we pick up from where Main left off) and `-count:2` (we just want our last two toons loaded up).

<img alt="Launching our secondary profile." src="https://github.com/user-attachments/assets/89d61afb-5fb2-4fc0-8ec4-fbf02f49e850" />

That's all there is to it!

## Conclusion
Note that processor affinity is an advanced topic, and depending on your hardware and other variables you may see either significant improvements or none at all.

There's also a chance that this could increase the instability of your system. If that happens, don't worry -- just exit out of the game and launch without any `-core` or `-ncore` arguments and things will go back to normal

Power users can also update affinities on the fly using the Windows Task Manager application, but that is beyond the scope of this article.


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
WindowerLauncher gives you two new command line arguments to play with:

- `-core:<number>` - Set the core you want to assign to this instance. Cores are numbered 0 to one less than the number of virtual cores on your system. So an 8 core system could use cores 0 through 7.
- `-ncore:<count>` - Set the number of cores you want to assign to this instance.

You can run the following command to easily show the number of physical and logical cores available on your system:

```bash
wl sysinfo
```

On my computer, the output looks like this:

<img alt="Sample system info output" src="https://github.com/user-attachments/assets/fc01beb2-1bda-4e81-b0c6-24ae3b2d34e3" />

For me, each core is split into two virtual cores. What I've found is that assigning each instance to the two virtual cores on a physical core leads to the best performance. I've also found that skipping over the first physical core (0 and 1) works best.

To launch a single game instance, I could use something like this:

```
wl run -name:Main -core:2 -ncore:2
```

Upon doing so, you'd see output similar to the following:

<img alt="Running a single instance on cores 2 and 3" src="https://github.com/user-attachments/assets/01a30558-ba06-44f2-b4cc-7f9e7296bff2" />





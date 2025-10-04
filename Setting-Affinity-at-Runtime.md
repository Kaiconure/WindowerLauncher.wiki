> **Note** Once you've got your settings tuned in, you can take a look at [[Processor Affinity for Multiboxers]]. That's the original documentation page, and it shows how to set up your profiles to always run with the affinities you prefer.

## Introduction
WindowerLauncher introduced _runtime processor affinity controls_ in the v1.0.6.1 release. This allows you to set affinities for `pol.exe` processes that are already running, thus giving you a way to experiment with affinity assignments without shutting down and relaunching the game. These settings are _not_ persisted, and would have to be run again the next time you launch the game. Refer to [[Processor Affinity for Multiboxers]] for setting up persistent settings that will automatically be re-applied when launching your profiles.

Refer to the relevant section of the [Command line cheat sheet](https://github.com/Kaiconure/WindowerLauncher/wiki/Command-line-cheat-sheet#mode-affinitize) wiki for specific usage instructions.

I want to restate an important callout from the original [[Processor Affinity for Multiboxers]] documentation:

> With just one or two instances, it's possible you'd actually see a decrease in performance by removing Windows' ability to pick the right core for you at any given time.

Processor affinity is intended to help alleviate performance issues experienced by multiboxers, as it gives each game instance its own dedicated set of processors to run on.

## Sample Scenario
On my system with 12 physical cores and 24 virtual cores (sometimes referred to as "threads" in marketing documentation), I assign each toon exclusive access to both virtual cores within a single physical core. I also start with core #2, and leave #0-1 to the OS.

The command I'd run looks like this:

```bash
wl affinitize -core:2 -ncore:2
```

The `-core:2` argument says to start at core #2, as we described above. The `-ncore:2` says that each instance should have two cores assigned. The output would look something like the following if you had 6 instances of FFXI up and running, which is exactly what we wanted.

<p>&nbsp;</p>

<img alt="Core affinity assignment at runtime." src="https://github.com/user-attachments/assets/025a9649-6f68-409d-a429-b691beae008f" />

<p>&nbsp;

This command is likely what anyone with six toons and 14+ virtual cores would want to consider using as a baseline.

## Important Note
Long-term, it would _probably_ make sense to have this done as described in [[Processor Affinity for Multiboxers]] rather than doing it manually every time. I can't say with certainty, but I believe that having the affinity assigned _before_ launching into FFXI is probably less error prone.

<p>&nbsp;</p>

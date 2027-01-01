---
title: Profiling
---

When profiling, it's important to know what x86 code the recompiled RISC-V code corresponds to.

For this, you should use the newer perf jitdump interface.

# Usage

Start a game with the option enabled:
```
FELIX86_PERF_JITDUMP=1 felix86 /path/to/my/game
```
or simply set it in the Steam profile of the game:
```sh
# Set APPID to your Steam game id. It can be found in the store page URL
# For example, Half-Life 2 is 220, as seen in its URL: https://store.steampowered.com/app/220/HalfLife_2/
export APPID=220
cat >> ~/.config/felix86/profiles/steam/$APPID.toml <<'EOF'

[Debugging]
perf_jitdump = true
EOF
```

Then you can capture some samples:
```shell
export PID=1234
perf record -k mono -e cpu-clock -F 499 -m 8 -p $PID -o perf.data
```

And report, after injecting the emitted jit data:
```shell
perf inject --jit -i perf.data -o jit.data
perf report -i jit.data
```

x86 ELF symbols can also be emitted with `FELIX86_PERF_SYMBOLS`, although this option is rarely used and is badly optimized.

## Measuring stats


### IPC

After finding a hot thread, you can use this:
```sh
perf stat -e cycles:u,instructions:u -t $TID --timeout 5000
```

Dividing instructions by cycles gets you IPC.

If the IPC is low, this means the CPU is stalled a lot.


You can measure more stats with `perf`:
```sh
perf stat -e instructions:u,L1-icache-load-misses:u,iTLB-load-misses:u,branch-misses:u -t $TID --timeout 5000
```


### `L1-icache-load-misses`

Probably too much code is in use at once. It needs to be more compact, better hot block placement, fewer duplicate blocks if any.

### `iTLB-load-misses`

Hot code is probably scattered and would best be placed together, or the code cache lost its huge pages.

### `branch-misses`

Indirect jump or return prediction may be failing, or the game's `if` statements are just unpredictable.

### Making use of the data

Generally, the numbers are useful for comparing two builds for performance regressions. You can get a count of misses per thousand instructions by multiplying by 1000 and dividing by instruction count.
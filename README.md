# BtcMole — World's Fastest Bitcoin Puzzle Solver (as of November 2026)

To the best of the author's knowledge, BtcMole is the world's
fastest program for solving Bitcoin puzzles given only the P2PKH
address. On a single NVIDIA GeForce RTX 5090 it sustains
**over 9.5 billion keys per second** in long-running puzzle search.

BtcMole is a tool for solving Bitcoin puzzles (#71 and higher) and for
recovering forgotten private keys when you know the key range and your
own P2PKH address.

GPU acceleration — NVIDIA via CUDA and AMD via ROCm / HIP — is
available on **Linux x86-64** and **Windows x86-64**. CPU-only
operation is supported on every platform: **Linux x86-64**,
**Windows x86-64**, **macOS arm64**, **macOS x86-64**, **Linux arm**,
**Linux arm64**, and **Android through Termux**. Pre-built binaries
for every supported platform are published in this repository as ZIP
archives.

## Why BtcMole instead of an open-source solver?

Puzzle solving is a **winner-takes-all race** — only one
participant ever finds the key. On the same hardware, a solver
that is roughly **30% faster** gives you dramatically better odds
of being that one.

## Quick start

```
# 1. Full throttle! Unleash every GPU you have on Bitcoin Puzzle #71
#    — and let the CPU join in too.
bm101 bf -pz 71 +cpu +cuda +amdgpu

# 2. Recover a forgotten wallet — known address, known approximate range.
bm101 bf --address 1XYZ... --range 100000:1FFFFF +cpu +cuda

# 3. Dig in the public pool and earn pool-time.
#    (Launch the @BtcMoleBot mini-app to obtain a session number.)
bm101 dig -s <session>

# 4. Reserve a small slice of an AMD GPU that also drives a monitor.
#    Cutting the GPU load by 5–20% on a card that runs your desktop
#    can speed digging up overall (less GPU↔compositor contention)
#    and keeps the UI responsive.
bm101 dig -s <session> -cpu -cuda +amdgpu:90%
```

On Linux / macOS prepend `./` to the binary name (`./bm101 ...`).
Substitute your actual release number for `101` (see
[A note on the executable name](#a-note-on-the-executable-name)).

## Features

- Highly optimised secp256k1 modular arithmetic for CPU (amd64, arm64, arm) and GPU (NVIDIA, AMD).
- Full GPU stack out of the box. A single command can drive cards
  from both vendors and the CPU at the same time.
    - **NVIDIA** via CUDA — compute capability 5.0 and up.
    - **AMD on Linux** — every architecture from **GCN 3-4** (R9
      Fury and the Polaris RX 400 / RX 500 series) through
      **GCN5 / Vega**, **CDNA 1-3**, and **RDNA 1-4** is supported.
      With ROCm HSA 6.4.4, the Linux build adds support for RDNA 4
      (Radeon RX 9060 and RX 9070 families, Radeon AI PRO R9700)
      and RDNA 3.5 graphics in select Ryzen AI 300 and Ryzen AI Max 300 APUs.
    - **AMD on Windows** — every architecture covered by the current
      Adrenalin driver branch: **GCN 4 / Polaris** (RX 470 / 480 /
      570 / 580 / 580 2048SP / 590), **GCN5 / Vega**, and **RDNA
      1-4** (RX 5000 / 6000 / 7000 / 9000 series). Cards in the
      legacy Adrenalin branch (R9 Fury / Nano / Tonga / HD 7000
      series) do **not** work on Windows. **Radeon VII / Vega 20** —
      no user reports received yet, presumably works but status on
      Windows unconfirmed.
- Per-class and per-card tuning: `+cuda:N`, `+amdgpu:50%`,
  per-card lists, reserving compute units for the desktop GPU,
  capping CPU thread counts.
- Resumable bruteforce. Every interrupted run picks up exactly where
  it stopped: per-CPU and per-GPU state files are written atomically
  next to a progress map.
- Random sector selection in offline search, so that different users
  running the program independently are unlikely to retread the same
  key ranges.
- Offline `bf` runs bruteforce on your hardware. The `dig` and
  `jump` modes join the pool. When `jump` starts, it reports how many
  herd blocks come from your saved herd, are reassigned from other
  users, or are generated locally.
- Built-in self-update via `bmXXX upgrade`.
- Ready-to-run binaries for Linux x86-64, Windows x86-64, Linux arm /
  arm64, macOS arm64 / x86-64, and Android through Termux. No build
  toolchain, no driver SDKs, no runtime dependencies beyond the GPU driver.

### AMD Radeon GPUs with the `gfx1201` target

BtcMole 1.0.0 uses wave64 and round-robin wave scheduling in its GPU kernel
for `dig` and `bf` on `gfx1201`. A paired kernel benchmark on an RX 9070
showed about 7% higher throughput compared with BtcMole 0.9.9.

### Kangaroo acceleration on AMD RDNA 4

BtcMole 1.0.1 uses a cooperative wave32 kernel for `kang` and `jump` on
`gfx12`. Each workgroup runs 23 jump waves and one batch inversion wave,
with signed jump coordinates in local data share and batched journal reads.
The kernel was verified against the CPU implementation on an RX 9070.

## Performance

Real key-search throughput, measured by running the program on actual
Bitcoin Puzzle targets — not synthetic benchmarks.

### GPUs

| Device                   | Architecture        | SM / CU |   Speed (keys/s) |
|--------------------------|---------------------|---------|------------------|
| NVIDIA GeForce RTX 5090  | Blackwell (SM_120)  | 170 SM  |    9 523 Mkey/s  |
| NVIDIA GeForce RTX 4090  | Ada Lovelace (SM_89)|  128 SM |    6 872 Mkey/s  |
| NVIDIA GeForce RTX 5080  | Blackwell (SM_120)  |  84 SM  |    4 551 Mkey/s  |
| NVIDIA CMP 90HX          | Ampere (SM_86)      |  50 SM  |    1 912 Mkey/s  |
| AMD Instinct MI300X      | CDNA3               | 304 CU  |  2 744.6 Mkey/s  |
| AMD Radeon RX 580 2048SP | GCN4                |  32 CU  |      243 Mkey/s  |
| AMD Radeon R9 Fury       | GCN3                |  56 CU  |      224 Mkey/s  |
| AMD Radeon 660M iGPU     | RDNA2               |   6 CU  |       82 Mkey/s  |

### CPUs (x86-64)

| Device                          | Architecture          | Threads |   Speed (keys/s) |
|---------------------------------|-----------------------|---------|------------------|
| XEON PLATINUM 8568Y+  |   Emerald Rapids  |  96          | 360 Mkey/s |
| AMD EPYC 7713          | Zen 3                 | 128     |      365 Mkey/s  |
| Intel Core i9-14900KF           | Raptor Lake (Hybrid)  |  32     |      179 Mkey/s  |
| AMD Ryzen 5 5500                | Zen 3                 |  12     |       58 Mkey/s  |
| AMD Ryzen 5 7535HS              | Zen 3+                |  12     |       37 Mkey/s  |

### CPUs (arm64)

| Device                              | Architecture           | Threads |   Speed (keys/s) |
|-------------------------------------|------------------------|---------|------------------|
| Xiaomi 11 Lite (Snapdragon 780G)    | ARMv8.2 (Cortex-A78)   |   8     |    14.00 Mkey/s  |
| OnePlus 8 Pro (Snapdragon 865)      | ARMv8.2 (Cortex-A77)   |   8     |    12.63 Mkey/s  |
| Samsung Galaxy Note 9 (Exynos 9810) | ARMv8.2 (Mongoose M3)  |   8     |     8.12 Mkey/s  |

All figures are sustained long-run throughput.

More user-contributed numbers for individual devices are collected in
the Telegram user group — see the link below.

### Kangaroo mode (`bmXXX kang`, puzzles with a known public key)

Head-to-head with RCKangaroo v4.0 on the same card, DP 14:

| GPU                        | BtcMole        | RCKangaroo v4.0 | Advantage              |
|----------------------------|----------------|-----------------|------------------------|
| NVIDIA RTX 5090            | ~20 100 Mkey/s | ~19 000 Mkey/s  | ~6% faster             |
| NVIDIA RTX 4090            | ~14 700 Mkey/s | ~14 400 Mkey/s  | ~2% faster             |
| NVIDIA RTX 5070 Ti (250 W) |  ~8 600 Mkey/s |  ~7 700 Mkey/s  | ~12% faster            |
| NVIDIA CMP 90HX            |  ~2 900 Mkey/s |  ~1 800 Mkey/s  | keys found ~13% sooner |

## Device selection tips

- **Ryzen APU integrated GPUs** (Vega-class and RDNA2-class iGPUs
  baked into modern Ryzen processors) are detected as regular AMD
  cards and work fine. There is no point in running `+cpu` together
  with the iGPU on the same chip — they share one power budget, so
  the CPU side will only steal watts and add little to the total
  speed. Use `+amdgpu -cpu`.
- **If you have a discrete NVIDIA card**, you usually do not need
  the CPU at all. A modern CUDA GPU is dramatically more
  energy-efficient than any CPU on this workload — adding `+cpu`
  alongside `+cuda` typically buys a single-digit-percent speedup
  while consuming a lot of extra wall power. `+cuda -cpu` is almost
  always the right default.

## Which build to download

Pre-built archives live in three OS folders at the root of this
repository:

- [`linux/`](linux/) — Linux builds (x86-64 + arm / arm64).
- [`windows/`](windows/) — Windows x86-64 builds.
- [`macos/`](macos/) — macOS builds (arm64 + x86-64).

For Linux x86-64 and Windows x86-64 there are four ZIPs in every
release; they differ in which GPU back-ends are compiled into the
binary:

| Suffix          | NVIDIA | AMD | When to use it                                             |
|-----------------|--------|-----|------------------------------------------------------------|
| (no suffix)     | no     | no  | CPU-only machine, or you do not want any GPU code at all.  |
| `_cuda`         | yes    | no  | The machine has NVIDIA GPU(s) only.                        |
| `_amdgpu`       | no     | yes | The machine has AMD GPU(s) only.                           |
| `_gpu`          | yes    | yes | Mixed NVIDIA + AMD machine (or you don't know in advance). |

Example: on a Linux box with an NVIDIA RTX card take
[`linux/bm101.linux_amd64_cuda.zip`](linux/bm101.linux_amd64_cuda.zip);
on a Linux box with an AMD card take
[`linux/bm101.linux_amd64_amdgpu.zip`](linux/bm101.linux_amd64_amdgpu.zip);
on a Linux box with both — take
[`linux/bm101.linux_amd64_gpu.zip`](linux/bm101.linux_amd64_gpu.zip).

The CPU-only build
([`linux/bm101.linux_amd64.zip`](linux/bm101.linux_amd64.zip) /
[`windows/bm101.windows_amd64.zip`](windows/bm101.windows_amd64.zip))
is the smallest and has no GPU runtime requirements at all — useful on
servers / VPS with no GPU. The GPU builds also work fine without a
GPU (they just fall back to CPU), but they are larger because they
embed precompiled GPU kernels.

The `_cuda` and `_gpu` builds load the NVIDIA CUDA driver
(`libcuda.so.1` on Linux, `nvcuda.dll` on Windows) dynamically at run
time — there is no link-time dependency, so the binary still starts on
a machine that has no NVIDIA driver and simply runs without CUDA. If
the driver is installed in a non-standard location, set the
`BM_CUDA_LIB` environment variable to the full path of that library
and only that path will be used, e.g.
`BM_CUDA_LIB=/opt/cuda/lib64/libcuda.so`.

For the other platforms ([Linux arm](linux/bm101.linux_arm.zip),
[Linux arm64](linux/bm101.linux_arm64.zip),
[macOS arm64](macos/bm101.darwin_arm64.zip),
[macOS x86-64](macos/bm101.darwin_amd64.zip)) only the CPU build is
published — there is no `_cuda` / `_amdgpu` / `_gpu` variant for
those.

## A note on the executable name

Every release of the program ships with the version number baked into
the executable file name: `bmXXX`, where `XXX` is the three-digit
version. For example, the current release
[`linux/bm101.linux_amd64.zip`](linux/bm101.linux_amd64.zip) unpacks
to an executable called `bm101`. The next release will be
named `bm102`, then `bm103`, and so on.

In the command examples below the program is therefore invoked as
`bmXXX` — substitute the actual version of the binary you have
downloaded. For instance, if you are using release 1.0.1 the commands
look like `bm101 bf ...` and `bm101 dig ...`.

The exact form of the command also depends on your operating system:

- On **Linux** and **macOS** the executable in the current directory
  is invoked with a leading `./`, e.g. `./bm101 bf -pz 71`.
- On **Windows** the leading `./` is not used; the command is simply
  `bm101 bf -pz 71` (or `bm101.exe bf -pz 71`).

The examples in the rest of this document are written without `./`
for brevity; add it on Linux/macOS.

## Android

There is no native Android build, but the Linux arm/arm64 binaries
work inside [Termux](https://termux.dev/). The exact step-by-step
instructions for setting Termux up and running BtcMole on a phone
are kept up to date in the user group — start here:
[https://t.me/c/2550754303/425/451](https://t.me/c/2550754303/425/451)
(or check the Telegram channel for the latest pinned message).

## Two modes of operation

### 1. Bruteforce mode (`bmXXX bf`)

Offline search across a key range on your own hardware. Two ways to
specify the target:

- `bmXXX bf -pz N` — search for Bitcoin puzzle number `N` (any `N` in
  1..160). The address and the key range for the puzzle are built in.
- `bmXXX bf --address <P2PKH> --range <start:end>` — search for an
  arbitrary P2PKH address inside an arbitrary hex key range.

You can mix device classes freely on the same task, for example
`+cpu +cuda +amdgpu` to engage every available CPU core and every
detected GPU at the same time. Per-class fine tuning is available
(`+cuda:N`, `+amdgpu:50%`, per-card lists, etc.).

How bruteforce mode works:

- The chosen key range is split into sectors. A progress map file
  (`bf_<id>.map`) is created next to the binary.
- Every running manager (one per CPU pool, one per GPU card) claims a
  free sector from the shared map, processes it, and marks the sector
  as done. Several cards on the same machine cooperate through this
  map without overlapping work.
- Sectors are picked at random rather than sequentially. This is done
  so that different users running the program independently do not
  end up doing the same work — without coordination, each instance
  is unlikely to repeat key ranges already searched by someone else.
- Progress is checkpointed to disk. On `Ctrl+C`, crash, or reboot the
  next launch resumes from the saved state of each device — the
  current sector continues from the exact point it was interrupted at.
- When a key is found, the result is saved to a `FOUND_*.txt` file in
  the working directory and the run stops.

This mode is fully offline — no network access is required after the
binary is downloaded.

### 2. Pool mode (`bmXXX dig`)

Online cooperative search coordinated by a server. Many participants
work on the same puzzle in parallel; each client receives work
assignments from the server and reports back.

To use pool mode you need to register in the Telegram bot
[@BtcMoleBot](https://t.me/BtcMoleBot) and follow the instructions it
gives you (you will receive a session identifier that you pass to the
program with `-s <session>`).

Announcements and progress updates are posted in the Telegram channel
[https://t.me/BtcMole](https://t.me/BtcMole).

There is also a Telegram group for users of the program where you can
ask questions, share experience and discuss settings with other
participants:
[https://t.me/+AIPjS1v-u3FlZjZi](https://t.me/+AIPjS1v-u3FlZjZi).

If you run into trouble with pool mode (registration, session,
payouts, anything that does not work as expected) please contact the
support account on Telegram: [@BtcMoleSup](https://t.me/BtcMoleSup).

## After a key is found

When the program locates the private key for the target address, it
writes a result file in the current working directory and stops the
run:

- `FOUND_PUZZLE_<N>.txt` — for puzzle searches, including `bf -pz N`
  and `kang -pz N`.
- `FOUND_KEY_<address>.txt` — for custom targets specified with
  `bf --address ...` or `kang --pubkey ...`.

If you want to see in advance what a successful find looks like —
both the console output and the contents of the result file — run
the program once against a small Bitcoin puzzle whose answer is
already public. For example:

```
bm101 bf -pz 30
```

This finishes in seconds on any modern hardware. The console will
print a `TREASURE KEY FOUND!` line, the program will stop, and a
file named `FOUND_PUZZLE_30.txt` will appear in the current working
directory. Open that file to see the result format end-to-end. That
is exactly what you will get when you recover one of your own
wallets or solve a low-difficulty puzzle with `bf`.

The encrypted puzzle result described here applies to `bf -pz N` for
Bitcoin puzzles #71–160. It includes instructions for contacting the
author. The `kang` command always shows and saves the private key in
compressed WIF, decimal, and hexadecimal.

## Updating the program (`bmXXX upgrade`)

The program can download a fresh release of itself. Run (with `./` on
Linux/macOS, without on Windows):

```
bmXXX upgrade
```

It will contact the official download server, check whether a newer
release is available for the same platform variant as your current
binary, and if so download the matching ZIP and extract the new
executable into the **current working directory**.

A few things to keep in mind:

- The new binary has a different file name — `bmYYY` on Linux/macOS or
  `bmYYY.exe` on Windows, where `YYY` is the new version number. Your
  old `bmXXX` file is **not** deleted; you can remove it manually
  once you are sure the new version works.
- After the upgrade, run the program using the new file name (e.g.
  `./bm102 dig -s ...` instead of `./bm101 dig -s ...`).
- Map and state files (`bf_*.map`, `bf_*.{cpu,cuda_N,amdgpu_N}.state`)
  are kept and are picked up by the new version, so your bruteforce
  progress is preserved.

If you do not follow the Telegram channel or the user group, running
`upgrade` from time to time is a simple way to stay on a recent
version.

## Interesting facts

While developing BtcMole, lead developer
[keymole](https://github.com/keymole) took part in cognitive stimulation
sessions under the supervision of Andrei Kuznetsov at the Laboratory for
the Study of Human Intelligence and Dynamic Neurodetection, which he
heads.

## Contacts

- **Telegram channel** (announcements, releases, news):
  [https://t.me/BtcMole](https://t.me/BtcMole)
- **Telegram user group** (questions, setup help, sharing experience):
  [https://t.me/+AIPjS1v-u3FlZjZi](https://t.me/+AIPjS1v-u3FlZjZi)
- **Support** (registration, sessions, payouts, anything that does
  not work as expected):
  [@BtcMoleSup](https://t.me/BtcMoleSup)
- **Author**: [@keymole](https://t.me/keymole)

## License

See [LICENSE](LICENSE).

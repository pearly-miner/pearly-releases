# Pearly

Pearly mines **Pearl (PRL)** and **Ycash (YEC)** on NVIDIA GPUs and Apple silicon Macs. Use the command-line miner for Linux and Windows or the Mac app.

**[Download the latest release](https://github.com/pearly-miner/pearly-releases/releases/latest)** · [pearly.dev](https://pearly.dev)

Pearly is free to download, with a **2% developer fee** for each coin. This repository holds binary releases only. Pearly is proprietary software; the licence and third-party notices are included in each package.

## Choose a download

| Platform | Pearly 2.0.6 download | Interface |
|---|---|---|
| macOS, Apple silicon | [Pearly-2.0.6.dmg](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.6/Pearly-2.0.6.dmg) | Mac app |
| Linux, x86-64, NVIDIA | [pearly-2.0.6-linux-x86_64.tar.gz](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.6/pearly-2.0.6-linux-x86_64.tar.gz) | Command line |
| Windows, x86-64, NVIDIA | [pearly-2.0.6-windows-x86_64.zip](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.6/pearly-2.0.6-windows-x86_64.zip) | Command line |
| HiveOS, NVIDIA | [pearly-2.0.6.tar.gz](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.6/pearly-2.0.6.tar.gz) | Custom miner |




## Linux and Windows

Install an NVIDIA driver before running Pearly. The CUDA development toolkit is not required.

- **Linux.** The x86-64 build runs with glibc 2.31 or later, including Ubuntu 20.04.
- **Windows:** x86-64; tested on Windows 11 Enterprise LTSC 2024. The C++ runtime is included. The executable is not Authenticode-signed; verify the download using its checksum.
- **NVIDIA hardware coverage.** In each native package’s `MANIFEST.json`, `previous_hardware_qualification` identifies the preceding 2.0.6 executable used for hardware tests. It lists GPUs and drivers that passed both coins, configurations tested only at stock, and configurations awaiting a physical test.

The command-line examples below use one GPU and one pool. Use `devices` to list GPUs and `--help` for available options.

### Linux quick start

Extract the archive and enter its directory:

```sh
tar -xzf pearly-2.0.6-linux-x86_64.tar.gz
cd pearly-2.0.6-linux-x86_64
./pearly --version
./pearly devices
./pearly selftest --zk
```

Mine Pearl, using Kryptex as an example:

```sh
./pearly --url stratum+ssl://prl.kryptex.network:8048 --wallet YOUR_PEARL_ADDRESS.WORKER
```

Mine Ycash, using zpool as an example:

```sh
./pearly ycash pool --url stratum+ssl://equihash192.mine.zpool.ca:52192 --user YOUR_YCASH_ADDRESS.WORKER --password 'c=YEC,zap=YEC'
```

Replace the address and worker placeholders with your own. Use a payout address for the coin you are mining.

### Windows quick start

Extract the ZIP, open PowerShell in the extracted directory containing `pearly.exe`, then run:

```powershell
.\pearly.exe --version
.\pearly.exe devices
.\pearly.exe selftest --zk
```

Pearl:

```powershell
.\pearly.exe --url stratum+ssl://prl.kryptex.network:8048 --wallet YOUR_PEARL_ADDRESS.WORKER
```

Ycash:

```powershell
.\pearly.exe ycash pool --url stratum+ssl://equihash192.mine.zpool.ca:52192 --user YOUR_YCASH_ADDRESS.WORKER --password 'c=YEC,zap=YEC'
```

Use **Ctrl-C in the miner's console** to stop cleanly. An independent recovery process also handles console-close and miner-only forced termination. An OS crash, a hung driver or killing the recovery process can still prevent restoration; follow any recovery instructions printed by Pearly.

### Pearl GPU settings

Omitting clock, voltage and memory controls leaves existing settings untouched, including settings applied by HiveOS or RabidOS. Clock and power changes require permission from the NVIDIA driver.

| Option | Effect |
|---|---|
| `--device N` | Select the CUDA device listed by `pearly devices` |
| `--power-limit WATTS` | Request a power cap for the selected GPU |
| `--core-offset MHZ` | Request a core-clock offset |
| `--mem-clock auto` | Opt into an 810 MHz memory lock when the automatic policy permits it |
| `--mem-clock 810` | Explicitly request an 810 MHz memory lock |
| `--mem-clock 0` | Default: leave memory clocks untouched, including any existing lock |

On Windows, desktop processes can cause automatic mode to leave memory clocks with the driver. You can explicitly request `--mem-clock 810`, but it can improve efficiency on some cards and reduce hashrate on others. It is not a universal tuning recommendation.

A clean exit clears the core offset before releasing memory/core clock locks set by Pearly and restores the previous power cap. If the offset cannot be cleared, Pearly retains the core lock and prints recovery instructions; do not release that lock while the offset remains applied. Releasing a clock lock returns control to the driver; it does not reconstruct a lock previously set by another tool. If another tool manages memory clocks, omit the memory option or use `--mem-clock 0`. Omit `--core-offset` and `--gpu-coffset` when preserving an external core offset; an explicit zero requests a change.

### Multiple GPUs with native Pearl commands

Use `rig --devices all` to select every visible NVIDIA GPU:

```sh
./pearly rig --devices all --url stratum+ssl://prl.kryptex.network:8048 --wallet YOUR_PEARL_ADDRESS --worker rig --dashboard on
```

For a subset, use `--devices 0,2`. Run `./pearly devices` to list the available IDs. On Linux, all mining workers inherit the rig supervisor’s process group. Send `SIGSTOP` or `SIGCONT` to the group to pause or resume every card. Send `SIGTERM` to the supervisor or the group for a graceful shutdown. If paused, follow `SIGTERM` with `SIGCONT` to the group so cleanup can run.

### SRBMiner-style Pearl launches

Common SRBMiner PearlHash arguments are accepted:

```sh
./pearly --algorithm pearlhash --disable-cpu --pool prl.kryptex.network:8048 --tls true --wallet YOUR_PEARL_ADDRESS.WORKER --gpu-id 0
```

On Windows, replace `./pearly` with `.\pearly.exe`. Use `--gpu-id 0,1` to select multiple GPUs, or omit it to select all visible NVIDIA GPUs. A scalar setting applies to all selected GPUs; comma-separated settings require an explicit device list and follow that list's order. For example, `--gpu-id 2,0 --gpu-coffset 100,0` requests +100 MHz on GPU 2 and zero on GPU 0. This is a syntax example, not an overclock recommendation.

Pearly uses one worker and pool connection per GPU, with a shared wallet and pool. SRB-style memory controls are also omitted by default; use `--gpu-mclock -9999` to explicitly leave them untouched.

`--dashboard auto` prints periodic tables among the logs. `--dashboard on` pins the dashboard above scrolling logs in a terminal; `--dashboard off` uses plain logs. Redirected output remains plain text. Pearl’s periodic hashrate reports start at 10, 20 and 30 seconds, then repeat every 30 seconds. Each reading divides completed work by elapsed wall time during the trailing 30 seconds, using the available history at startup. NVIDIA pool workers show user shares as pending while queued, proving or awaiting a pool reply, and print a final tally on graceful shutdown.

On NVIDIA, the Pearl pool status line shows `local proof drops`. For example, `local proof drops 3 (1 failed, 2 skipped)` means one candidate failed Pearly’s local check and Pearly skipped two more candidates from that batch. Those three candidates never reached the pool. The TH/s line measures completed GPU work. To compare two voltage settings, compare the difficulty credited by the pool per second over equal intervals. A GPU that misses a candidate entirely gives Pearly nothing to check.

Unsupported options produce an error, including the management API, failover lists and SRB tuner/cache options. `--disable-cpu` disables CPU hashing, not Pearl's required CPU proof generation. The standalone Ycash command uses one GPU; the HiveOS adapter can manage multiple Ycash workers.

If you set a board power limit, record its original value first with `nvidia-smi --query-gpu=uuid,power.limit --format=csv`. A normal exit or Ctrl-C restores that value. If the miner is forcibly killed, its power limit can remain applied. Stop the affected miner and complete any printed voltage and clock recovery first. Then run `nvidia-smi -i GPU-UUID -pl WATTS` with driver-management privileges, substituting the card’s UUID and the original limit in watts. Run the query again to verify the result.

## Kernel selection

Run `pearly --device 0 kernels` to see the default and the bundled choices for GPU 0. Omit `--kernel` or use `--kernel auto` to follow the default. To try a specific implementation, pass its name, for example `--kernel 5070Ti_1` on an RTX 5060 Ti. Pearly checks architecture compatibility and reports which kernel and GPU it used.

The name follows the kernel across GPUs. Numbers increase as new kernels for the same primary target ship. In 2.0.6, a command pinned to `5070Ti_0` selects the older kernel even on a 5070 Ti. To follow the current desktop 5070 Ti or 5090 default, use `auto`.

On a desktop RTX 5060, `5070Ti_1` passed both CPU-reference proof checks. Requesting `3090_0` on that card reports its CUDA capability (12.0) and the kernel’s required capability (8.6).

The desktop 5070 and 5080 use `5070Ti_0` by default. The desktop 5070 Ti uses `5070Ti_1` and the desktop 5090 uses `5090_1`. The Mac app offers its three Metal kernels in Settings.

## Fan control and core lock mode

`--fan 70` requests 70% on every controllable board fan of the selected GPU. Omission leaves the existing fan policy untouched. The request is checked against the driver, and a separate recovery process restores the previous automatic or manual policy on exit. Support depends on the card and driver; a refused request is an error. In SRB-style launches, use `--gpu-fan` or `--gpu-fan0`; `-1` leaves a selected card unchanged. Per-GPU lists follow the explicit `--gpu-id` order. Individual fan-channel and temperature-target options are not implemented.

`--lock-cclock-mode pinned` is the default when a core lock is requested. `--lock-cclock-mode ceiling` requests only an upper clock bound and can reduce power on supported cards. If the driver refuses an explicit core lock, memory clock or core offset, Pearly stops and identifies the flag. An automatic setting can be skipped. A successfully applied core lock can settle below the requested speed under load. Never release a retained lock before clearing a retained offset or completing voltage recovery.

## NVIDIA efficiency controls

On Linux and Windows, Pearly queries the NVIDIA driver for the controls that you request. You can try a setting on a previously untested GeForce RTX 50-series model. The driver must expose the control, and the setting must pass the loaded checks. `pearly efficiency-info` shows what the driver reports for your GPU.

- `--efficiency-tuner` measures and confirms a setting on the current card. With `--core-offset 0`, it searches the voltage curve; a nonzero manual core offset selects the supported offset path. It can take up to 15 minutes, may keep the original settings when no candidate qualifies, and does not guarantee a gain on every card. Automatic curve tuning was checked on the 3090, 4090, 5070 Ti and 5090.
- `--vcore-target MILLIVOLTS` requests a measured core voltage at a fixed clock. Pearly verifies the setting under mining load. Reaching 750 mV at a practical mining clock depends on the GPU and the exact driver. In rig mode, a dash skips one card in a `--vcore-target` or `--gpu-vddc-offset` list.
- `--gpu-vddc-offset MILLIVOLTS` accepts the SRB flag spelling. Physical support is card- and driver-dependent. Ampere uses guarded curve control by default when the core offset is zero. Other supported paths depend on the card and requested settings. A request can be refused during loaded verification and restored; the accepted command-line range is not a promise that every value works. Use the measured clock and rate to assess the effect of the setting.
- `--fabric-clock-ratio` requests the fabric clock as a fraction of the graphics clock on RTX 50-series cards whose drivers expose an adjustable ratio. Use a fixed `--lock-cclock` from 1,000 to 3,600 MHz in `pinned` mode.
- In 2.0.5 tests with standalone fabric controls on two desktop RTX 5090 cards running Windows driver 621.40, a 0.600 ratio at 2,317 MHz graphics produced 1,380 MHz fabric on one card and 1,380–1,387 MHz on the other. The nearest available step was 1,387 MHz. Both cards applied the 700 mV fabric floor, mined valid shares and restored their settings. At 2,392 MHz graphics, one card reached 1,425 MHz fabric, one step below the nearest measured clock of 1,432 MHz.
- The combined profile of a 2,400 MHz pinned graphics clock, 750 mV core target, 0.600 fabric ratio and 700 mV fabric floor is **unsupported on desktop RTX 5090 with Windows driver 621.40**. One card reached 750 mV, then stopped with CUDA error 700 during combined qualification. The voltage guardian restored the voltage and fabric settings. The 2,400 MHz graphics lock and 810 MHz memory lock remained active.
- If Pearly reports that it retained dependent clock locks, stop the miner and run `pearly efficiency-recover GPU-UUID` under the same account. Replace `GPU-UUID` with the affected card’s UUID. Confirm voltage recovery on that card with `pearly --device N efficiency-info`, using its device number from `pearly devices`. If Pearly owned both locks and the card normally uses default clocks, release the graphics lock with `nvidia-smi -i GPU-UUID -rgc`, then release the memory lock with `nvidia-smi -i GPU-UUID -rmc`. If a rig manager controls the clocks, reapply its intended profile after voltage recovery.
- `--fabric-min-mv` sets the minimum voltage of the separate fabric rail. The measured voltage can be higher under load. This option also requires a fixed core clock from 1,000 to 3,600 MHz. Use `pearly efficiency-info` to inspect driver support. Use manual fabric controls separately from `--power-save 1` and `--efficiency-tuner`.
- `--power-save 1` requests a separate auxiliary-rail efficiency search on supported 50-series cards. It retains a setting only after measured verification; savings vary and a run may restore the original setting.

- `--override-voltage-cap` opts into a larger manual cut. A larger cut can hang the GPU. Driver limits, loaded checks and recovery still apply. If the miner requests recovery, first stop the affected miner, then run the printed `pearly efficiency-recover GPU-UUID` command.
- Pearly reports throughput and measured graphics clock during loaded voltage validation. In pinned mode it stops and restores after two consecutive ten-second work windows with both a throughput loss greater than 5% and a measured clock more than 30 MHz below the stock baseline. Ceiling mode warns and continues.
- On an RTX 5080, Pearly 2.0.6 on Linux driver 580.95.05 averaged 270.2 W at stock, 262.3 W at fabric ratio 0.60 and 260.4 W at ratio 0.50, with a 2,670 MHz graphics lock and 700 mV fabric minimum. Reported throughput stayed within 0.01% of 228 TH/s across five-minute measurements. The receiver credited 98.7% and 100.7% of the bracketing stock rate at the two settings.
- On Linux 620.73.04, one RTX 5070 Ti at a requested 2,070 MHz and fabric ratio 0.60 held 2,047 MHz graphics and 1,237 MHz fabric, one supported bin above the 1,230 MHz nearest measured target. Both normal and forced stops restored the controls.
- One RTX 5090 hung twice during validation at 750 mV and 2,400 MHz on Linux 620.73.04. On the repeat, after the miner exited, the printed recovery command returned `Restored`. Readback confirmed the original voltage controls, and both clock locks released without a reboot. Another RTX 5090 completed the same settings and restored after normal and forced stops.

With `--efficiency-tuner`, zero for `--gpu-vddc-offset` or `--vcore-target` leaves that manual setting disabled. A nonzero manual value conflicts with automatic tuning. Use a fixed clock already suitable for your card. These controls are available in Pearl pool, benchmark, solo and rig modes; they do not tune Ycash. A fault or unresolved restoration stops further changes and retains recovery information. On Linux and Windows, a saved voltage recovery requirement also blocks a restart that omits voltage flags. `pearly efficiency-info` reports available interfaces, and `pearly efficiency-recover GPU-...` handles a retained transaction by GPU UUID. Follow the miner's diagnostic instructions rather than resetting clocks out of order.

## HiveOS

Use the separate custom-miner download in the table above. It requires an NVIDIA rig, a HiveOS image with glibc 2.31 or newer, including Ubuntu 20.04-based images, Python 3 and jq. The same package supports Pearl and Ycash, per-GPU statistics and miner restart.

In your flight sheet, choose **Configure in miner → Custom → Setup Miner Config**. Set the miner name to `pearly` and the installation URL to:

```text
https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.6/pearly-2.0.6.tar.gz
```

Use `pearlhash` for Pearl or `equihash192` for Ycash, your wallet and worker template, and your pool's URL and password. The package README has the complete flight-sheet fields and supported extra arguments. All visible NVIDIA GPUs are selected by default. Configure each clock or voltage setting in one place to avoid competing HiveOS and Pearly controls.

## Pools

Use the host, port, payout-address format and password specified by your pool. A `stratum+ssl://` URL enables TLS with certificate and hostname verification by default. A `stratum+tcp://` URL uses plain TCP.

Pearl 2.0.0 was checked with Kryptex, Peryn, SkyPool, 2Miners, JetskiPool, Suprnova, PearlFortune, LuckyPool, HeroMiners, AlphaPool, k1pool, pooly.ca and BaikalMine. Ycash was checked with daPool, zpool and pooly.ca. These checks establish accepted shares at the tested endpoints, not a guarantee for every regional endpoint or future pool configuration.

Pearl negotiates proof compression with the pool. Pools that do not support compressed proofs receive smaller workloads, which can reduce hashrate. Compression adapts to supported expansion-ratio limits, including HeroMiners' limit.

The miner and NVIDIA dashboard default to English. Use `--lang zh` for Simplified Chinese or `--lang en` for English. This flag overrides `PEARLY_LANG` for that launch. The Mac app also supports Simplified Chinese.

## Mac

The Mac app targets **macOS 26.0 or later** on an **Apple silicon Mac**. On an M5 Max, the signed 2.0.6 engine ran all three named Metal kernels against the CPU reference and verified a Pearl proof. Runtime operation on macOS 26 remains unverified. M1–M4 Macs have not been tested: Ycash may work, but those chips lack the M5's GPU matrix hardware used for Pearl. Intel Macs are not supported.

1. Open the DMG and drag **Pearly** onto **Applications**.
2. Open Pearly, choose a coin, and enter your payout address and pool.
3. If you do not have an address, choose **Use built-in address**.

The app is signed with a Developer ID and notarized by Apple. Its default pools are Kryptex for Pearl and daPool for Ycash; you can change either.

**Updating:** quit the old app, then replace it in Applications. Your saved addresses, pools, settings and recovery phrases are preserved.

### Mac app features

- **Separate settings for each coin.** Switch between Pearl and Ycash; each keeps its address, pool and worker name. Changes to these settings take effect when mining restarts.
- **Built-in payout addresses.** Pearly can generate an address and recovery phrase: 12 words for Pearl Wallet or 24 for Ywallet. The phrase stays in your Mac's Keychain and is shown only after Touch ID or your password. Write it down and import it into the corresponding wallet to access your mined coins. Ycash also offers the private key for Ywallet's Sweep.
- **Live dashboard.** See hashrate, GPU power, efficiency, accepted shares and estimated earnings. The menu bar provides a compact readout.
- **GPU sharing.** The dashboard shows Pearly's share of the GPU. Display activity and other apps can reduce mining speed.
- **Update notices.** Pearly checks for new releases and offers an update when one is available.
- **Keeps the Mac awake.** While mining on the power adapter, Pearly prevents idle sleep; the display can still turn off.


## Developer fee

There is a 2% dev fee. Pearly reserves **one GPU operation in fifty** for the developer: one launch for Pearl or one solve for Ycash. The 2% schedule applies to pool and solo mining. It is a share of scheduled work, not a guaranteed fraction of elapsed time, accepted shares or payouts.

## Verify your download

Download `SHA256SUMS` from the **same release** as your package. Compute the archive's SHA-256 and compare it with the matching line in that file:

macOS:

```sh
shasum -a 256 Pearly-2.0.6.dmg
```

Linux:

```sh
sha256sum pearly-2.0.6-linux-x86_64.tar.gz
```

Windows PowerShell:

```powershell
Get-FileHash .\pearly-2.0.6-windows-x86_64.zip -Algorithm SHA256
```

## Help and reports

For command-line options, run `./pearly --help`, `./pearly pool --help` or `./pearly ycash pool --help` (use `.\pearly.exe` on Windows).

When reporting a problem in [Issues](https://github.com/pearly-miner/pearly-releases/issues), include the Pearly version, operating system, GPU model, NVIDIA driver version if applicable, command line and relevant log lines. Remove wallet addresses and passwords from anything you post. Never post a recovery phrase or private key.

## Hardware test coverage

The hardware results come from the preceding 2.0.6 candidate. Subsequent updates added the language flag, made English the default, and added guidance to voltage-cap errors. The hardware tests were not repeated for these changes.

| GPU configurations | Linux 2.0.6 | Windows 2.0.6 |
| --- | --- | --- |
| RTX 3050 6 GB, RTX 3050 8 GB, RTX 3070 Ti desktop, RTX 3080 Ti, RTX 3090 Ti | Pearl stock tests passed with automatic and explicit kernel selection. Full native qualification is outstanding. | Untested |
| RTX 3080 12 GB, RTX 3070 Ti Laptop GPU, RTX 4070 Laptop GPU | Untested | Untested |

These GPUs can still try compatible kernels and driver-supported controls. The native package manifests identify each tested or untested configuration.

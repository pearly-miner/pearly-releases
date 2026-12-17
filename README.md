# Pearly

Pearly mines **Pearl (PRL)** and **Ycash (YEC)** on NVIDIA GPUs and Apple silicon Macs. Use the command-line miner for Linux and Windows or the Mac app.

**[Download the latest release](https://github.com/pearly-miner/pearly-releases/releases/latest)** · [pearly.dev](https://pearly.dev)

Pearly is free to download, with a **2% developer fee** for each coin. This repository holds binary releases only. Pearly is proprietary software; the licence and third-party notices are included in each package.

## Choose a download

| Platform | Pearly 2.0.10 download | Interface |
|---|---|---|
| macOS, Apple silicon | [Pearly-2.0.10.dmg](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.10/Pearly-2.0.10.dmg) | Mac app |
| Linux, x86-64, NVIDIA | [pearly-2.0.10-linux-x86_64.tar.gz](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.10/pearly-2.0.10-linux-x86_64.tar.gz) | Command line |
| Windows, x86-64, NVIDIA | [pearly-2.0.10-windows-x86_64.zip](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.10/pearly-2.0.10-windows-x86_64.zip) | Command line |
| HiveOS, NVIDIA | [pearly-2.0.10.tar.gz](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.10/pearly-2.0.10.tar.gz) | Custom miner |

## Linux and Windows

Install an NVIDIA driver before running Pearly. The CUDA development toolkit is not required.

- **Linux.** The x86-64 build runs with glibc 2.31 or later, including Ubuntu 20.04.
- **Windows.** The x86-64 build includes the C++ runtime. The executable has no Authenticode signature. [Check the download](#verify-your-download) before running it.
- **NVIDIA hardware.** See [hardware test coverage](#hardware-test-coverage) for the models tested before the final help update.

The command-line examples below use one GPU and one pool. Use `devices` to list GPUs and `--help` for available options.

### Linux quick start

Extract the archive and enter its directory:

```sh
tar -xzf pearly-2.0.10-linux-x86_64.tar.gz
cd pearly-2.0.10-linux-x86_64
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

To preserve an external core offset, omit `--core-offset` and `--gpu-coffset`. An explicit zero requests a change. Releasing a clock lock returns control to the driver. If another tool set a lock, reapply its profile after recovery.

### Multiple GPUs with native Pearl commands

Use `rig --devices all` to select every visible NVIDIA GPU:

```sh
./pearly rig --devices all --url stratum+ssl://prl.kryptex.network:8048 --wallet YOUR_PEARL_ADDRESS --worker rig --dashboard on
```

For a subset, use `--devices 0,2`. Run `./pearly devices` to list the available IDs. On Linux, all mining workers inherit the rig supervisor’s process group. Send `SIGSTOP` or `SIGCONT` to the group to pause or resume every card. Send `SIGTERM` to the supervisor or the group for a graceful shutdown. If paused, follow `SIGTERM` with `SIGCONT` to the group so cleanup can run. Wait for the supervisor to exit before restarting. When Pearly controls voltage, shut down gracefully for longer pauses.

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

Pearly checks for pool replies between proof uploads. If proofs are waiting to upload for several seconds, a warning in the console reports the queue length and age of the oldest proof.

A local cancellation means a verified share expired before Pearly sent it. Pool rejections are counted separately.

本地取消表示已验证的份额在发送前过期。矿池拒绝的份额单独统计。

## Pearl hardware presets

Use `pearly --device 0 pool --preset boost-hashrate --url POOL_URL --wallet WALLET` with your pool and wallet. Run one miner per GPU. Leave manual clocks and voltage settings unset. You can still choose a compatible kernel, power limit and fan setting.

| Preset | Behavior |
| --- | --- |
| `boost-hashrate` | Uses automatic clock settings on supported NVIDIA cards. |
| `find-max-hashrate` | Tests core offsets and keeps the higher setting only when it improves performance. |
| `boost-efficiency` | Uses a fixed clock and targets 650 mV. |
| `find-max-efficiency` | Tests lower clock settings at 650 mV and saves the best work per joule. |

The last three presets support the desktop RTX 5090 family and RTX 5070 Ti. A search can take several minutes and may stop on a GPU fault. Both efficiency presets require a supported driver and elevated privileges. **The GPU can hang at 650 mV.** Check for existing clock locks and offsets first. Leave settings managed by another tool alone.

### Pearl 硬件预设

使用上面的命令并填入矿池地址和钱包。每张显卡运行一个矿工进程。使用预设时请勿手动设置频率或电压。仍可选择兼容的内核、功耗上限和风扇设置。

- `boost-hashrate` 对支持的 NVIDIA 显卡使用自动频率设置。
- `find-max-hashrate` 测试核心频率偏移量，只有性能提升时才保留较高的设置。
- `boost-efficiency` 使用固定频率，目标核心电压为 650 mV。
- `find-max-efficiency` 在 650 mV 下测试较低的频率，保存每焦耳工作量最高的设置。

后三种预设支持桌面版 RTX 5090 系列和 RTX 5070 Ti。搜索可能需要几分钟，显卡出现故障时可能停止。两个能效预设都需要受支持的驱动和管理员权限。**650 mV 可能导致显卡无响应。** 请先检查已有的频率锁定和偏移量。不要更改由其他工具管理的设置。

## Kernel selection

Run `pearly --device 0 kernels` to see the default and the bundled choices for GPU 0. Omit `--kernel` or use `--kernel auto` to follow the default. To try a specific implementation, pass its name, for example `--kernel 5070Ti_1` on an RTX 5060 Ti. Pearly checks architecture compatibility and reports which kernel and GPU it used.

The name follows the kernel across GPUs. Numbers increase as new kernels for the same primary target ship. A command pinned to `5070Ti_0` selects the older kernel even on a 5070 Ti. To follow the current desktop 5070 Ti or 5090 default, use `auto`.

| Kernel | Automatic selection |
| --- | --- |
| `3090_0` | Ampere GeForce RTX 30-series desktops and laptops |
| `4090_0` | Ada GeForce RTX 40-series desktops and laptops, and RTX 3050 A Laptop GPU |
| `5060Ti_0` | Desktop and laptop RTX 5050 and 5060 models, including desktop RTX 5060 Ti |
| `5070Ti_0` | Desktop RTX 5070 and 5080, and laptop RTX 5070 through 5090 |
| `5070Ti_1` | Desktop RTX 5070 Ti |
| `5090_0` | Available by explicit selection |
| `5090_1` | Desktop RTX 5090, 5090 D and 5090 D v2 |
| `general_0` through `general_3` | General-purpose CUDA implementations. Auto times compatible choices when a tuned default is unavailable. |

Automatic kernel selection now supports additional workstation and data-center GPUs. Use `--kernel` to try another compatible implementation.

自动内核选择现已支持更多工作站和数据中心显卡。可使用 `--kernel` 尝试其他兼容的内核。

Rig and SRB-style commands accept one kernel name for all selected cards, or a comma-separated list in device order. Use `auto` for cards that should follow their default.

## NVIDIA settings and recovery

Pearly leaves externally applied core, voltage and memory settings untouched when their controls are omitted. This includes settings applied by HiveOS, RabidOS or another tool. Do not pass an explicit zero core offset when you want to preserve an external positive offset. Native `--mem-clock 0` makes that behavior explicit; `--mem-clock 810` requests a lock, and `--mem-clock auto` opts into a conditional 810 MHz lock subject to display and ownership checks. SRB-style launches also leave memory untouched when `--gpu-mclock` is omitted; `--gpu-mclock -9999` explicitly skips it. An explicit request must be observed under startup load; a refused or ineffective request stops with an error. In particular, `--mem-clock 405` does not enable another miner's driver-table modification and may be refused. Windows auto mode retains its conservative process-ownership check; an explicit memory lock is available when appropriate.

If the driver denies an explicit clock or core offset, Pearly stops and reports the flag and required privilege. Automatic clock choices can be skipped. Use Ctrl-C for a clean stop. On Linux and HiveOS, if Pearl pool mining receives a terminal hangup signal (`SIGHUP`), Pearly finishes queued shares and shuts down cleanly.

在 Linux 和 HiveOS 上，使用矿池挖掘 Pearl 时，如果收到终端挂断信号（`SIGHUP`），Pearly 会处理完队列中的份额，然后正常退出。

Pearly restores settings it owns, clears the core offset before releasing the core lock, and uses an independent recovery process for supported controls. Killing all recovery processes, an OS crash or a hung driver can still prevent restoration. Follow any reported recovery instructions; do not release a retained core lock while an offset is still applied. If another tool removes a core lock during mining, a positive offset can remain active until shutdown. Stop Pearly before changing a lock it owns.

If you set a board power limit, record its original value first with `nvidia-smi --query-gpu=uuid,power.limit --format=csv`. A normal exit or Ctrl-C restores that value. If the miner is forcibly killed, its power limit can remain applied. Stop the affected miner and complete any printed voltage and clock recovery first. Then run `nvidia-smi -i GPU-UUID -pl WATTS` with driver-management privileges, substituting the card’s UUID and the original limit in watts. Run the query again to verify the result.

## Fan control and core lock mode

`--fan 70` requests 70% on every controllable board fan of the selected GPU. Omission leaves the existing fan policy untouched. The request is checked against the driver, and a separate recovery process restores the previous automatic or manual policy on exit. Support depends on the card and driver; a refused request is an error. In SRB-style launches, use `--gpu-fan` or `--gpu-fan0`; `-1` leaves a selected card unchanged. Per-GPU lists follow the explicit `--gpu-id` order. Individual fan-channel and temperature-target options are not implemented.

`--lock-cclock-mode pinned` is the default when a core lock is requested. `--lock-cclock-mode ceiling` requests only an upper clock bound and can reduce power on supported cards. A driver-accepted clock can settle below the requested value under load. For a manual undervolt Pearly checks the voltage and verifies work at the settled speed. Never release a retained lock before clearing a retained offset or completing voltage recovery.

## NVIDIA efficiency controls

On Linux and Windows, Pearly queries the NVIDIA driver for the controls that you request. You can try a setting on a previously untested GeForce RTX 50-series model. The driver must expose the control, and the setting must pass the loaded checks. `pearly efficiency-info` shows what the driver reports for your GPU.

- `--efficiency-tuner` measures and confirms a setting on the current card. With `--core-offset 0`, it searches the voltage curve; a nonzero manual core offset selects the supported offset path. It can take up to 15 minutes, may keep the original settings when no candidate qualifies, and does not guarantee a gain on every card.
- In a native rig, `--devices 0,1 --lock-cclock 1500 --core-offset 0 --vcore-target 750,800` requests 750 mV on GPU 0 and 800 mV on GPU 1. Use `750,-` to leave GPU 1’s voltage target alone. The dash also skips a `--gpu-vddc-offset` entry. Other settings still apply to that GPU. Each card verifies its own target under load.
- `--vcore-target MILLIVOLTS` requests a measured core voltage and verifies it under load. Without `--override-voltage-cap`, supported RTX 50-series drivers enforce a 750 mV floor cap. On older R580 drivers a 750 mV request can settle at a much lower clock. In `--lock-cclock-mode ceiling`, check the measured clock and hashrate. On Windows R595 and R596, Pearly declines the affected core adjustment.
- `--override-voltage-cap` opts into larger manual core-voltage cuts and, on supported GeForce RTX 50-series drivers (Linux 595 and newer, or Windows 617.42 and newer, where the driver exposes native core-floor control), allows `--vcore-target` below 750 mV (down to the 500 mV command-line bound in 5 mV steps). Actual minimum core voltage and stable clock limits depend on each individual card: board voltage regulators typically stop lowering core voltage around ~650 mV even when a lower target is requested, in which case Pearly restores the original state and suggests the measured voltage. In `--lock-cclock-mode pinned` (the default), if a below-750 mV target settles more than 30 MHz below `--lock-cclock`, Pearly restores the original settings and prints both `--lock-cclock` and `--lock-cclock-mode ceiling` options for the measured settled speed. Step down gradually in 5–10 mV or 15–30 MHz increments and verify stability on each card. After a forced stop, wait for the affected miner to exit and run `pearly efficiency-recover GPU-UUID` before restarting. The guardian may already have restored voltage while dependent clock locks still need recovery. A CUDA 700 or Xid may clear after recovery. If recovery fails, or the NVIDIA driver explicitly reports that a reset is required, stop the affected miner and reload the driver or reboot the host or VM.
- `--fabric-clock-ratio` sets the fabric clock as a fraction of the graphics clock on RTX 50-series cards whose drivers expose an adjustable ratio. For example, `0.60` requests 60%. Both manual fabric settings require a fixed `--lock-cclock` between 1,000 and 3,600 MHz. For the ratio, also specify `--lock-cclock-mode pinned`. Ratios from 0.1 to 1.2 are accepted.
- The actual fabric clock can differ slightly from the requested ratio. Use `pearly efficiency-info` to check the measured graphics and fabric clocks.
- The combined profile of a 2,400 MHz pinned graphics clock, 750 mV core target, 0.600 fabric ratio and 700 mV fabric floor is **unsupported on desktop RTX 5090 with Windows driver 621.40**. This combination can cause CUDA error 700 and leave the graphics and memory clocks locked even after voltage recovery.
- **Retained clock locks.** Stop the affected miner and wait for it to exit. Under the same account, run `pearly efficiency-recover GPU-UUID`. Replace `GPU-UUID` with the card’s printed UUID.
  - **Linux.** After an interrupted voltage session, Pearly verifies voltage recovery and a zero core offset before releasing any lock. It can release locks only on RTX 50-series cards, and only if the lock still matches Pearly’s request and no such lock was in place before that run. If `clocks.retry` lists settings, rerun recovery. Restart stays blocked until those errors clear. Rerunning recovery leaves settings in `clocks.left` unchanged. Review the reasons before restarting. Use a suggested reset command only after verifying that Pearly owned that lock, voltage has recovered, the core offset is zero and no other tool needs the lock.
  - **Windows.** Find the card number `N` with `pearly devices`. Confirm voltage recovery with `pearly --device N efficiency-info` and verify the core offset is zero. If Pearly owned both locks and the card normally uses default clocks, run `nvidia-smi -i GPU-UUID -rgc` for graphics, then `nvidia-smi -i GPU-UUID -rmc` for memory. If a rig manager controls the clocks, reapply its profile after voltage recovery.
- **时钟锁定未解除。** 停止受影响的矿工进程，等待其退出。使用同一账户运行 `pearly efficiency-recover GPU-UUID`，将 `GPU-UUID` 替换为提示中显示的显卡 UUID。
  - **Linux。** 电压控制意外中断后，Pearly 会先确认电压已恢复、核心频率偏移量为零，再解除锁定。仅 RTX 50 系列显卡支持自动解除锁定，且锁定值必须仍与本次运行设置的值一致，运行前也没有同类锁定。如果 `clocks.retry` 列出了设置，请重新运行恢复命令。错误解决前，该卡无法重新启动挖矿。再次运行恢复命令也不会更改 `clocks.left` 中的设置，请在重新启动前查看原因。仅在确认该锁定由 Pearly 设置、电压已恢复、核心频率偏移量为零且其他工具不再需要该锁定后，才可执行提示中的重置命令。
  - **Windows。** 运行 `pearly devices` 查找显卡编号 `N`，用 `pearly --device N efficiency-info` 确认电压已恢复，并核实核心频率偏移量为零。如果两项锁定均由 Pearly 设置，且显卡平时使用默认频率，请先运行 `nvidia-smi -i GPU-UUID -rgc` 解除核心频率锁定，再运行 `nvidia-smi -i GPU-UUID -rmc` 解除显存频率锁定。如果频率由矿机管理软件控制，请在电压恢复后重新应用其配置。
- `--fabric-min-mv` sets the lower voltage limit on the separate fabric rail. The measured fabric voltage can sit above that floor under load. The setting accepts 650 to 1,200 mV up to the card’s stock fabric minimum. Both fabric settings accept per-GPU lists with `-` to skip a card. Use manual fabric controls separately from `--efficiency-tuner` and `--power-save 1`. Support depends on the exact driver version. Tested versions include Linux 620.73.04 and Windows 617.42 and 621.47. Use `pearly efficiency-info` to inspect support for your driver, measured clocks and rail readings.
- `--gpu-vddc-offset MILLIVOLTS` accepts the SRB flag spelling. Physical support is card- and driver-dependent. Ampere uses guarded curve control by default when the core offset is zero. Other supported paths depend on the card and requested settings. A request can be refused during loaded verification and restored; the accepted command-line range is not a promise that every value works. Use the measured clock and rate to assess the effect of the setting.
- `--power-save 1` requests a separate auxiliary-rail efficiency search on supported 50-series cards. It retains a setting only after measured verification; savings vary and a run may restore the original setting.
- On supported GeForce RTX 50-series cards, a pinned `--vcore-target` above the card’s voltage floor with `--override-voltage-cap` can proceed to verification if the stock clock settles 31–75 MHz below the requested lock on a second measurement. Pearly keeps the requested lock and checks the voltage and work under load.
- Pearly reports throughput and measured graphics clock during loaded voltage validation. In pinned mode it stops and restores after two consecutive ten-second work windows with both a throughput loss greater than 5% and a measured clock more than 30 MHz below the stock baseline. Ceiling mode warns and continues.
- A desktop RTX 5090 can hang at 750 mV with a 2,400 MHz core lock on Linux driver 620.73.04. Check stability on each card and follow the recovery instructions if the miner stops.

With `--efficiency-tuner`, zero for `--gpu-vddc-offset` or `--vcore-target` leaves that manual setting disabled. Use a fixed clock already suitable for your card. These controls are available in Pearl pool, benchmark, solo and rig modes; they do not tune Ycash. A fault or unresolved restoration stops further changes and retains recovery information. On Linux and Windows, a saved voltage recovery requirement also blocks a restart that omits voltage flags. `pearly efficiency-info` reports available interfaces, and `pearly efficiency-recover GPU-...` handles a retained transaction by GPU UUID. Follow the miner's diagnostic instructions rather than resetting clocks out of order.

### Optional 650 mV examples for desktop RTX 5090 and RTX 5070 Ti on Linux

Lowering the voltage can reduce both board power and hashrate. The following Linux examples also change the graphics clock and fabric settings. A stable combination on one card can fail on another card of the same model.

**The override can hang the GPU.** Start with a stable setting and lower the voltage in 5–10 mV steps, testing one card at a time. These examples assume no external tuning. Use `./pearly devices` to find your card, adjust `--device 0` and replace `YOUR_PEARL_ADDRESS`. Both commands use the default kernel and require a pinned core clock.

**Desktop RTX 5090**

```sh
./pearly --device 0 pool --url stratum+ssl://prl-us.kryptex.network:8048 --wallet YOUR_PEARL_ADDRESS.rig \
  --lock-cclock 1750 --lock-cclock-mode pinned --mem-clock 810 \
  --vcore-target 650 --override-voltage-cap --fabric-clock-ratio 0.55 --fabric-min-mv 650
```

**Desktop RTX 5070 Ti**

```sh
./pearly --device 0 pool --url stratum+ssl://prl-us.kryptex.network:8048 --wallet YOUR_PEARL_ADDRESS.rig \
  --lock-cclock 1650 --lock-cclock-mode pinned --mem-clock 810 \
  --vcore-target 650 --override-voltage-cap --fabric-clock-ratio 0.56 --fabric-min-mv 650
```

Voltage checks can take several minutes. In Pearl pool mode, Pearly can mine and submit verified shares while the checks run. An accepted share does not mean the voltage setting has passed. Pearly may still restore the original settings or stop if a check fails.

电压检查可能需要几分钟。在 Pearl 矿池模式下，Pearly 可以在检查期间挖矿并提交已验证的份额。矿池接受份额并不代表电压设置已通过检查。如果检查失败，Pearly 仍可能恢复原始设置或停止挖矿。

Compare the measured clocks, board power and accepted work with your usual settings. If Pearly refuses the combination, follow any recovery instructions before returning to your last stable settings. If you lower the lock, keep `pinned` while using a fabric ratio.

## HiveOS

Use the separate custom-miner download in the table above. It requires an NVIDIA rig, a HiveOS image with glibc 2.31 or newer, including Ubuntu 20.04-based images, Python 3 and jq. The same package supports Pearl and Ycash, per-GPU statistics and miner restart.

In your flight sheet, choose **Configure in miner → Custom → Setup Miner Config**. Set the miner name to `pearly` and the installation URL to:

```text
https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.10/pearly-2.0.10.tar.gz
```

Use `pearlhash` for Pearl or `equihash192` for Ycash, your wallet and worker template, and your pool's URL and password. The package README has the complete flight-sheet fields and supported extra arguments. All visible NVIDIA GPUs are selected by default. Configure each clock or voltage setting in one place to avoid competing HiveOS and Pearly controls.

## Pools

Use the host, port, payout-address format and password specified by your pool. A `stratum+ssl://` URL enables TLS with certificate and hostname verification by default. A `stratum+tcp://` URL uses plain TCP.

Earlier Pearl tests covered Kryptex, Peryn, SkyPool, 2Miners, JetskiPool, Suprnova, PearlFortune, LuckyPool, HeroMiners, AlphaPool, k1pool, pooly.ca and BaikalMine. Ycash was checked with daPool, zpool and pooly.ca. These checks establish accepted shares at the tested endpoints, not a guarantee for every regional endpoint or future pool configuration.

Pearl negotiates proof compression with the pool. Pools that do not support compressed proofs receive smaller workloads, which can reduce hashrate. Compression adapts to supported expansion-ratio limits, including HeroMiners' limit.

The miner and NVIDIA dashboard default to English. Use `--lang zh` for Simplified Chinese or `--lang en` for English. This flag overrides `PEARLY_LANG` for that launch. The Mac app also supports Simplified Chinese.

## Mac

The Mac app targets **macOS 26.0 or later** on an **Apple silicon Mac**. The signed 2.0.10 app passed automated tests for both coins on an M5 Max running macOS 27.2.1. We have not tested it on macOS 26 or on M1–M4 Macs. Ycash may work on those chips, but they lack the M5's GPU matrix hardware used for Pearl. Intel Macs are unsupported.

1. Open the DMG and drag **Pearly** onto **Applications**.
2. Open Pearly, choose a coin, and enter your payout address and pool.
3. If you do not have an address, choose **Use built-in address**.

The app is signed with a Developer ID and notarized by Apple. Its default pools are Kryptex for Pearl and daPool for Ycash; you can change either.

**Updating the app**

Quit the old app, then replace it in Applications. Keep a private backup of your recovery phrase before upgrading.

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

Download `SHA256SUMS` from the [same release](https://github.com/pearly-miner/pearly-releases/releases/tag/v2.0.10) as your package. Compute the archive's SHA-256 and compare it with the matching line in that file:

macOS:

```sh
shasum -a 256 Pearly-2.0.10.dmg
```

Linux:

```sh
sha256sum pearly-2.0.10-linux-x86_64.tar.gz
```

Windows PowerShell:

```powershell
Get-FileHash .\pearly-2.0.10-windows-x86_64.zip -Algorithm SHA256
```

## Help and reports

For command-line options, run `./pearly --help`, `./pearly pool --help` or `./pearly ycash pool --help` (use `.\pearly.exe` on Windows).

When reporting a problem in [Issues](https://github.com/pearly-miner/pearly-releases/issues), include the Pearly version, operating system, GPU model, NVIDIA driver version if applicable, command line and relevant log lines. Remove wallet addresses and passwords from anything you post. Never post a recovery phrase or private key.

## Hardware test coverage

These results apply to the Pearly 2.0.10 build immediately before the final command-line help update. We changed only the help text, rebuilt the Linux and Windows executables and checked the English and Chinese help. We did not repeat hardware tests on the final executables. HiveOS uses the same Linux executable.

On the earlier build, 13 of 19 GPU configurations passed Pearl and Ycash mining tests on both operating systems. The Linux and Windows packages list the tested models and drivers under `prior_build_coverage` in `MANIFEST.json`.

| GPU | Linux | Windows |
| --- | --- | --- |
| RTX 3060, RTX 3060 Ti, RTX 3070, RTX 3080 10 GiB, RTX 3080 Ti, RTX 3090, RTX 3090 Ti, RTX 4090, RTX 5060 Ti, RTX 5070, RTX 5070 Ti, RTX 5080, RTX 5090 | Both coins passed | Both coins passed |
| Desktop RTX 3070 Ti | Stock Pearl tests and live Ycash mining passed. The kernel log was unavailable. | Untested |
| RTX 3050 6 GiB, RTX 3050 8 GiB, RTX 3070 Ti Laptop GPU, RTX 3080 12 GiB, RTX 4070 Laptop GPU | Untested | Untested |

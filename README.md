# Pearly

Pearly mines **Pearl (PRL)** and **Ycash (YEC)** on NVIDIA GPUs and Apple silicon Macs. Use the command-line miner for Linux and Windows or the Mac app.

**[Download the latest release](https://github.com/pearly-miner/pearly-releases/releases/latest)** · [pearly.dev](https://pearly.dev)

Pearly is free to download, with a **2% developer fee** for each coin. This repository holds binary releases only. Pearly is proprietary software; the licence and third-party notices are included in each package.

## Choose a download

| Platform | Pearly 2.0.12 download | Interface |
|---|---|---|
| macOS, Apple silicon | [Pearly-2.0.12.dmg](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.12/Pearly-2.0.12.dmg) | Mac app |
| Linux, x86-64, NVIDIA | [pearly-2.0.12-linux-x86_64.tar.gz](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.12/pearly-2.0.12-linux-x86_64.tar.gz) | Command line |
| Windows, x86-64, NVIDIA | [pearly-2.0.12-windows-x86_64.zip](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.12/pearly-2.0.12-windows-x86_64.zip) | Command line |
| HiveOS, NVIDIA | [pearly-2.0.12.tar.gz](https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.12/pearly-2.0.12.tar.gz) | Custom miner |

## Linux and Windows

Install an NVIDIA driver before running Pearly. The CUDA development toolkit is not required.

- **Linux.** The x86-64 build runs with glibc 2.31 or later, including Ubuntu 20.04.
- **Windows.** The x86-64 build includes the C++ runtime. The executable has no Authenticode signature. [Check the download](#verify-your-download) before running it.
- **NVIDIA hardware.** See [hardware test coverage](#hardware-test-coverage) for the results by GPU and operating system.

The command-line examples below use one GPU and one pool. Use `devices` to list GPUs and `--help` for available options.

### Linux quick start

Extract the archive and enter its directory:

```sh
tar -xzf pearly-2.0.12-linux-x86_64.tar.gz
cd pearly-2.0.12-linux-x86_64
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

Use **Ctrl-C in the miner's console** to stop cleanly. After a forced stop, check the [recovery instructions](#nvidia-settings-and-recovery) before restarting. A power limit can remain active.

### Ycash GPU settings

On supported NVIDIA GPUs, `pearly ycash pool --help` and `pearly ycash bench --help` list the manual clock, power, fan and voltage controls. Test each card separately. Unstable voltage settings can hang the GPU. The efficiency tuner and hardware presets are available only for Pearl.

- For `--vddc-transport curve`, set a core clock with `--lock-cclock` and a nonzero `--gpu-vddc-offset`. Omit `--core-offset 0` even if the Chinese help suggests adding it. Ycash does not accept that option.
- `--hold-crossbar` measures the initial crossbar clock under Ycash load and tries to maintain it after locking the core clock. Use `--lock-cclock-mode pinned` and omit `--fabric-clock-ratio`. The maximum ratio of crossbar to core clock is 1.2.

### Ycash 显卡设置

在受支持的 NVIDIA 显卡上，运行 `pearly ycash pool --help` 或 `pearly ycash bench --help` 可查看手动频率、功耗、风扇和电压选项。请逐卡测试。电压设置不稳定可能导致显卡无响应。能效调优器和硬件预设仅适用于 Pearl。

- 使用 `--vddc-transport curve` 时，请通过 `--lock-cclock` 锁定核心频率，并将 `--gpu-vddc-offset` 设为非零值。请忽略中文帮助中关于添加 `--core-offset 0` 的提示，Ycash 不接受该选项。
- `--hold-crossbar` 会在 Ycash 负载下测量初始互连频率，并在核心锁频后尝试保持该频率。请使用 `--lock-cclock-mode pinned`，同时省略 `--fabric-clock-ratio`。互连频率与核心频率的比值最高为 1.2。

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

`--dashboard auto` prints periodic tables among the logs. `--dashboard on` pins the dashboard above scrolling logs in a terminal; `--dashboard off` uses plain logs. Redirected output remains plain text. Pearl’s periodic hashrate reports start at 10, 20 and 30 seconds, then repeat every 30 seconds. A correction to the hashrate calculation can make the displayed rate slightly lower than in 2.0.11, even at the same throughput. NVIDIA pool workers show user shares as pending while queued, proving or awaiting a pool reply, and print a final tally on graceful shutdown.

On NVIDIA, the Pearl pool status line shows `local proof drops`. For example, `local proof drops 3 (1 failed, 2 skipped)` means one candidate failed Pearly’s local check and Pearly skipped two more candidates from that batch. Those three candidates never reached the pool. The TH/s line measures completed GPU work. To compare two voltage settings, compare the difficulty credited by the pool per second over equal intervals. A GPU that misses a candidate entirely gives Pearly nothing to check.

Unsupported options produce an error, including the management API, failover lists and SRB tuner/cache options. `--disable-cpu` disables CPU hashing, not Pearl's required CPU proof generation. The standalone Ycash command uses one GPU; the HiveOS adapter can manage multiple Ycash workers.

If proof uploads fall behind, the console reports how many proofs are waiting and how long the oldest has waited.

A local cancellation means a verified share expired before Pearly sent it. Pool rejections are counted separately.

本地取消表示已验证的份额在发送前过期。矿池拒绝的份额单独统计。

## Pearl hardware presets

Use `pearly --device 0 pool --preset boost-hashrate --url POOL_URL --wallet WALLET` with your pool and wallet. Run one miner per GPU. Leave manual clocks and voltage settings unset. You can still choose a compatible kernel, power limit and fan setting.

| Preset | Behavior |
| --- | --- |
| `boost-hashrate` | Applies predefined settings directly. Matching ASUS RTX 5090 cards on Linux can use a tested undervolt. |
| `find-max-hashrate` | Compares core offsets and eligible undervolted clocks, then saves the verified winner. |
| `boost-efficiency` | Uses a fixed core clock and a voltage setting for your GPU model. |
| `find-max-efficiency` | Compares energy efficiency and favors higher hashrate when results are close. |

`find-max-hashrate` reports the saved setting, measured rate and last calibration time when it reuses a result. A change to the search method or eligible settings triggers a new search. Older results without that information need one fresh search. Add `--recalibrate` for a fresh search on this start. Hardware safety exclusions still apply. In pool or rig mode, `--verify-hashrate` requests full checks when applying a hashrate preset.

Both searches fully verify a new undervolted setting before saving it. Pearly uses fast checks by default when it reapplies a saved setting.

On eligible ASUS RTX 5090 cards, confirming a new pinned hashrate winner requires a pool with compatible gzip support. If the pool cannot run the same workload, Pearly stops before applying the winner. Use `boost-hashrate` for a direct start on that pool.

The RTX 4060 Ti (8 GB and 16 GB) supports `boost-hashrate` and `find-max-hashrate` only. All four presets support the RTX 4060, RTX 4060 Laptop GPU, desktop RTX 5090 family and desktop RTX 5070 Ti.

A search can take several minutes and may stop on a GPU fault. Both efficiency presets require a supported driver and elevated privileges. **The GPU can hang during voltage adjustment.** Check for existing clock locks and offsets first. Leave settings managed by another tool alone.

### Pearl 硬件预设

使用上面的命令并填入矿池地址和钱包。每张显卡运行一个矿工进程。使用预设时请勿手动设置频率或电压。仍可选择兼容的内核、功耗上限和风扇设置。

- `boost-hashrate` 直接应用预定义的设置。符合条件的华硕 RTX 5090 显卡可在 Linux 下使用经过测试的降压设置。
- `find-max-hashrate` 比较核心频率偏移量以及符合条件的降压锁频设置，并保存验证通过的最佳设置。
- `boost-efficiency` 使用固定的核心频率和适合该显卡型号的电压设置。
- `find-max-efficiency` 比较各项设置的能效。能效接近时，优先选择算力较高的设置。

复用结果时，`find-max-hashrate` 会显示保存的设置、实测算力和上次校准时间。搜索方法或可用设置变化时会自动重新搜索。缺少这些记录的旧结果需要重新搜索一次。添加 `--recalibrate` 可在本次启动时重新搜索，仍会跳过因安全原因而排除的设置。在矿池和多卡模式下，添加 `--verify-hashrate` 可在应用算力预设时执行完整检查。

两种搜索都会先对新选出的降压设置进行完整检查，通过后才会保存。再次应用已保存的设置时，Pearly 默认进行快速检查。

在符合条件的华硕 RTX 5090 上，验证新的锁频算力设置需要矿池支持兼容的 gzip 压缩。如果矿池无法提供相同的工作负载，Pearly 将在应用该设置前停止。可用 `boost-hashrate` 在该矿池直接启动。

RTX 4060 Ti（8 GB 和 16 GB）仅支持 `boost-hashrate` 和 `find-max-hashrate`。RTX 4060、RTX 4060 Laptop GPU、桌面版 RTX 5090 系列和桌面版 RTX 5070 Ti 支持全部四种预设。

搜索可能需要几分钟，显卡出现故障时可能停止。两个能效预设都需要受支持的驱动和管理员权限。**调整电压可能导致显卡无响应。** 请先检查已有的频率锁定和偏移量。不要更改由其他工具管理的设置。

## Kernel selection

For most rigs, leave `--kernel` unset or use `--kernel auto`. Pearly chooses a compatible kernel for each GPU, including models it doesn’t recognize.

Run `pearly --device 0 kernels` to see the default and available choices for GPU 0. Replace `0` with the card number from `pearly devices`.

To try another kernel, pass its name with `--kernel`. An explicit choice stays pinned while that kernel is available. For rig and SRB-style commands, use one name for all selected cards or a comma-separated list in device order. Use `auto` for any card that should follow its default.

大多数矿机可省略 `--kernel` 或使用 `--kernel auto`。Pearly 会为每张显卡选择兼容的内核，包括未识别型号的显卡。

运行 `pearly --device 0 kernels` 可查看 0 号显卡的默认内核和可选内核。要查看其他显卡，请将 `0` 替换为 `pearly devices` 显示的显卡编号。

如需试用其他内核，请通过 `--kernel` 指定名称。只要该内核仍可用，即使默认内核发生变化，Pearly 也会继续使用您指定的内核。使用多卡命令或 SRB 风格命令时，可为所有选中的显卡指定同一个内核，也可按设备顺序指定用逗号分隔的内核列表。要让某张显卡使用默认内核，请在对应位置填写 `auto`。

**Upgrading from an earlier version?** Replace each retired kernel name in your command or flight sheet with `auto`. If you prefer a specific kernel, choose one from the device’s current list. A single retired name prevents the entire rig from starting.

**从旧版本升级时**，请将启动命令或飞行表中已停用的内核名称逐一改为 `auto`。如需指定内核，请从该显卡当前的可用列表中选择。只要有一个已停用的名称，整台矿机就无法启动挖矿。

**Retired names / 已停用的内核名称**

`3090_0`, `3090_1`, `3090_2`, `3090_3`, `3070TiM_0`, `4090_0`, `4070M_0`

## NVIDIA settings and recovery

Pearly leaves externally applied core, voltage and memory settings untouched when their controls are omitted. This includes settings applied by HiveOS, RabidOS or another tool. Do not pass an explicit zero core offset when you want to preserve an external positive offset. Native `--mem-clock 0` makes that behavior explicit; `--mem-clock 810` requests a lock, and `--mem-clock auto` opts into a conditional 810 MHz lock subject to display and ownership checks. SRB-style launches also leave memory untouched when `--gpu-mclock` is omitted; `--gpu-mclock -9999` explicitly skips it. An explicit request must be observed under startup load; a refused or ineffective request stops with an error. In particular, `--mem-clock 405` does not enable another miner's driver-table modification and may be refused. Windows auto mode retains its conservative process-ownership check; an explicit memory lock is available when appropriate.

If the driver denies an explicit clock or core offset, Pearly stops and reports the flag and required privilege. Automatic clock choices can be skipped. Use Ctrl-C for a clean stop. On Linux and HiveOS, if Pearl pool mining receives a terminal hangup signal (`SIGHUP`), Pearly finishes queued shares and shuts down cleanly.

在 Linux 和 HiveOS 上，使用矿池挖掘 Pearl 时，如果收到终端挂断信号（`SIGHUP`），Pearly 会处理完队列中的份额，然后正常退出。

On a clean shutdown, Pearly restores settings it owns and clears the core offset before releasing the core lock. A separate process assists with recovery for supported controls. Killing all recovery processes, an OS crash or a hung driver can still prevent restoration. Follow any reported recovery instructions; do not release a retained core lock while an offset is still applied. If another tool removes a core lock during mining, a positive offset can remain active until shutdown. Stop Pearly before changing a lock it owns.

If you set a board power limit, record its original value first with `nvidia-smi --query-gpu=uuid,power.limit --format=csv`. A normal exit or Ctrl-C restores that value. If the miner is forcibly killed, its power limit can remain applied. Stop the affected miner and complete any printed voltage and clock recovery first. Then run `nvidia-smi -i GPU-UUID -pl WATTS` with driver-management privileges, substituting the card’s UUID and the original limit in watts. Run the query again to verify the result.

## Fan control and core lock mode

`--fan 70` requests 70% on every controllable board fan of the selected GPU. Omission leaves the existing fan policy untouched. The request is checked against the driver, and a separate recovery process restores the previous automatic or manual policy on exit. Support depends on the card and driver; a refused request is an error. In SRB-style launches, use `--gpu-fan` or `--gpu-fan0`; `-1` leaves a selected card unchanged. Per-GPU lists follow the explicit `--gpu-id` order. Individual fan-channel and temperature-target options are not implemented.

`--lock-cclock-mode pinned` is the default when a core lock is requested. `--lock-cclock-mode ceiling` requests only an upper clock bound and can reduce power on supported cards. A driver-accepted clock can settle below the requested value under load. For a manual undervolt Pearly checks the voltage and verifies work at the settled speed. Never release a retained lock before clearing a retained offset or completing voltage recovery.

## NVIDIA efficiency controls

On Linux and Windows, Pearly queries the NVIDIA driver for the controls that you request. You can try a setting on a previously untested GeForce RTX 50-series model. The driver must expose the control, and the setting must pass the loaded checks. `pearly efficiency-info` shows what the driver reports for your GPU.

Pearl and Ycash use short checks under load by default for manual voltage and fabric settings. Add `--verify-undervolt` for the full checks when trying a new setting or investigating instability. You can also use it with either Pearl efficiency preset. Both modes keep voltage limits, monitoring and recovery.

手动设置核心电压或互连参数时，Pearl 和 Ycash 默认在负载下进行快速检查。尝试新设置或排查不稳定问题时，请加上 `--verify-undervolt` 进行完整检查。两个 Pearl 能效预设也支持此选项。两种模式均保留电压限制、监控和恢复功能。

- `--efficiency-tuner` measures and confirms a setting on the current card. With `--core-offset 0`, it searches the voltage curve; a nonzero manual core offset selects the supported offset path. It can take up to 15 minutes, may keep the original settings when no candidate qualifies, and does not guarantee a gain on every card.
- In a native rig, `--devices 0,1 --lock-cclock 1500 --core-offset 0 --vcore-target 750,800` requests 750 mV on GPU 0 and 800 mV on GPU 1. Use `750,-` to leave GPU 1’s voltage target alone. The dash also skips a `--gpu-vddc-offset` entry. Other settings still apply to that GPU. Each card verifies its own target under load.
- `--vcore-target MILLIVOLTS` requests a measured core voltage and verifies it under load. Without `--override-voltage-cap`, supported RTX 50-series drivers enforce a 750 mV floor cap. On older R580 drivers a 750 mV request can settle at a much lower clock. In `--lock-cclock-mode ceiling`, check the measured clock and hashrate. On Windows R595 and R596, Pearly declines the affected core adjustment.
- `--override-voltage-cap` allows larger manual core voltage reductions. On supported GeForce RTX 50-series cards, you can request a `--vcore-target` below 750 mV if the driver exposes the control (Linux 595 or newer, Windows 617.42 or newer). The command accepts targets down to 500 mV in 5 mV steps. Your card may have a higher minimum. If the card cannot reach the requested voltage or sustain the requested pinned clock, Pearly may restore the original settings and suggest alternatives based on the measured values. Reduce voltage or clock speed gradually and verify stability on each card. After a forced stop, wait for the affected miner to exit and run `pearly efficiency-recover GPU-UUID` before restarting. The guardian may already have restored voltage while dependent clock locks still need recovery. A CUDA 700 or Xid may clear after recovery. If recovery fails, or the NVIDIA driver explicitly reports that a reset is required, stop the affected miner and reload the driver or reboot the host or VM.
- `--fabric-clock-ratio` sets the fabric clock as a fraction of the graphics clock on RTX 50-series cards whose drivers expose an adjustable ratio. For example, `0.60` requests 60%. Both manual fabric settings require a fixed `--lock-cclock` between 1,000 and 3,600 MHz. For the ratio, also specify `--lock-cclock-mode pinned`. Ratios from 0.1 to 1.2 are accepted.
- The actual fabric clock can differ slightly from the requested ratio. Use `pearly efficiency-info` to check the measured graphics and fabric clocks.
- The combined profile of a 2,400 MHz pinned graphics clock, 750 mV core target, 0.600 fabric ratio and 700 mV fabric floor is **unsupported on desktop RTX 5090 with Windows driver 621.40**. This combination can cause CUDA error 700 and leave the graphics and memory clocks locked even after voltage recovery.
- **Retained clock locks.** Stop the affected miner and wait for it to exit. Under the same account, run `pearly efficiency-recover GPU-UUID`. Replace `GPU-UUID` with the card’s printed UUID.
  - **Linux.** After an interrupted voltage session, Pearly verifies voltage recovery and a zero core offset before releasing any lock. On RTX 50-series cards, RTX 4060, RTX 4060 Laptop GPU and RTX 4060 Ti, it can release a lock only if the lock still matches Pearly’s request and no such lock was in place before that run. If `clocks.retry` lists settings, rerun recovery. Restart stays blocked until those errors clear. Rerunning recovery leaves settings in `clocks.left` unchanged. Review the reasons before restarting. Use a suggested reset command only after verifying that Pearly owned that lock, voltage has recovered, the core offset is zero and no other tool needs the lock.
  - **Windows.** Find the card number `N` with `pearly devices`. Confirm voltage recovery with `pearly --device N efficiency-info` and verify the core offset is zero. If Pearly owned both locks and the card normally uses default clocks, run `nvidia-smi -i GPU-UUID -rgc` for graphics, then `nvidia-smi -i GPU-UUID -rmc` for memory. If a rig manager controls the clocks, reapply its profile after voltage recovery.
- **时钟锁定未解除。** 停止受影响的矿工进程，等待其退出。使用同一账户运行 `pearly efficiency-recover GPU-UUID`，将 `GPU-UUID` 替换为提示中显示的显卡 UUID。
  - **Linux。** 电压控制意外中断后，Pearly 会先确认电压已恢复、核心频率偏移量为零，再解除锁定。RTX 50 系列显卡、RTX 4060、RTX 4060 Laptop GPU 和 RTX 4060 Ti 支持自动解除锁定，且锁定值必须仍与本次运行设置的值一致，运行前也没有同类锁定。如果 `clocks.retry` 列出了设置，请重新运行恢复命令。错误解决前，该卡无法重新启动挖矿。再次运行恢复命令也不会更改 `clocks.left` 中的设置，请在重新启动前查看原因。仅在确认该锁定由 Pearly 设置、电压已恢复、核心频率偏移量为零且其他工具不再需要该锁定后，才可执行提示中的重置命令。
  - **Windows。** 运行 `pearly devices` 查找显卡编号 `N`，用 `pearly --device N efficiency-info` 确认电压已恢复，并核实核心频率偏移量为零。如果两项锁定均由 Pearly 设置，且显卡平时使用默认频率，请先运行 `nvidia-smi -i GPU-UUID -rgc` 解除核心频率锁定，再运行 `nvidia-smi -i GPU-UUID -rmc` 解除显存频率锁定。如果频率由矿机管理软件控制，请在电压恢复后重新应用其配置。
- `--fabric-min-mv` sets the lower voltage limit on the separate fabric rail. The measured fabric voltage can sit above that floor under load. The setting accepts 650 to 1,200 mV up to the card’s stock fabric minimum. Both fabric settings accept per-GPU lists with `-` to skip a card. Use manual fabric controls separately from `--efficiency-tuner` and `--power-save 1`. Support depends on the exact driver version. Use `pearly efficiency-info` to inspect support for your driver, measured clocks and rail readings.
- `--gpu-vddc-offset MILLIVOLTS` accepts the SRB flag spelling. Physical support is card- and driver-dependent. For Pearl on Ampere, use a zero core offset with this option. Other supported paths depend on the card and requested settings. A request can be refused during loaded verification and restored; the accepted command-line range is not a promise that every value works. Use the measured clock and rate to assess the effect of the setting.
- `--power-save 1` requests a separate auxiliary-rail efficiency search on supported 50-series cards. It retains a setting only after measured verification; savings vary and a run may restore the original setting.
- The measured clock can settle below your requested lock. Check the actual clock and hashrate under load.
- During full voltage checks, Pearly reports throughput and the measured graphics clock when available. If both stay too low, pinned mode stops mining and restores the original settings. Ceiling mode warns and continues.
- A desktop RTX 5090 can hang at 750 mV with a 2,400 MHz core lock on Linux driver 620.73.04. Check stability on each card and follow the recovery instructions if the miner stops.

With `--efficiency-tuner`, zero for `--gpu-vddc-offset` or `--vcore-target` leaves that manual setting disabled. Use a fixed clock already suitable for your card. The automatic tuner works in Pearl pool, benchmark, solo and rig modes. For manual Ycash controls, see [Ycash GPU settings](#ycash-gpu-settings). A fault or unresolved restoration stops further changes and retains recovery information. On Linux and Windows, a saved voltage recovery requirement also blocks a restart that omits voltage flags. `pearly efficiency-info` reports available interfaces, and `pearly efficiency-recover GPU-...` handles a retained transaction by GPU UUID. Follow the miner's diagnostic instructions rather than resetting clocks out of order.

### Checking a manual voltage setting

**The voltage override can hang the GPU.** Start with a stable configuration and test one card at a time. A setting that works on one GPU can fail on another of the same model. Lowering voltage can reduce both power use and hashrate. Avoid changing clocks or voltage with another tool during the test.

For a full check in Pearl pool mode on Linux, replace the placeholders with your pool, wallet, a supported clock in MHz and a voltage in mV appropriate for your card. Use `./pearly devices` to check the GPU number. This example leaves the voltage cap in place.

```sh
./pearly --device 0 pool --url POOL_URL --wallet YOUR_PEARL_ADDRESS.rig \
  --lock-cclock CLOCK_MHZ --lock-cclock-mode pinned --core-offset 0 \
  --vcore-target VOLTAGE_MV --verify-undervolt
```

Full checks can take several minutes. In Pearl pool mode, Pearly may submit verified shares during the checks. An accepted share alone does not confirm stability. Wait for the final result. If a check fails, Pearly may restore the original settings or stop. Follow any recovery instructions before restarting.

Compare measured clocks, board power and pool-credited work with your usual settings. If you use a fabric ratio, keep `--lock-cclock-mode pinned` when adjusting the core clock.

### 检查手动电压设置

**解除电压限制可能导致显卡无响应。** 请从稳定的配置开始，每次只测试一张显卡。即使型号相同，不同显卡能稳定运行的设置也可能不同。降低电压可能同时降低功耗和算力。测试时请勿用其他工具调整频率或电压。

上面的 Linux 命令在 Pearl 矿池模式下执行完整检查，并保留电压限制。请用实际的矿池地址、钱包地址、显卡支持的核心频率（MHz）和合适的电压（mV）替换占位符。用 `./pearly devices` 确认显卡编号。

完整检查可能需要几分钟。检查期间，Pearly 仍可向矿池提交已验证的份额。矿池接受份额并不代表设置已通过稳定性检查，请等待最终结果。如果检查失败，Pearly 可能恢复原始设置或停止运行。请按提示完成恢复后再重新启动。

请对比调整前后的实测频率、显卡功耗和矿池认可的工作量。使用互连频率比时，调整核心频率请保留 `--lock-cclock-mode pinned`。

## HiveOS

Use the separate custom-miner download in the table above. It requires an NVIDIA rig, a HiveOS image with glibc 2.31 or newer, including Ubuntu 20.04-based images, Python 3 and jq. The same package supports Pearl and Ycash, per-GPU statistics and miner restart.

In your flight sheet, choose **Configure in miner → Custom → Setup Miner Config**. Set the miner name to `pearly` and the installation URL to:

```text
https://github.com/pearly-miner/pearly-releases/releases/download/v2.0.12/pearly-2.0.12.tar.gz
```

Use `pearlhash` for Pearl or `equihash192` for Ycash, your wallet and worker template, and your pool's URL and password. The package README has the complete flight-sheet fields and supported extra arguments. All visible NVIDIA GPUs are selected by default. Configure each clock or voltage setting in one place to avoid competing HiveOS and Pearly controls.

## Pools

Use the host, port, payout-address format and password specified by your pool. A `stratum+ssl://` URL enables TLS with certificate and hostname verification by default. A `stratum+tcp://` URL uses plain TCP.

Earlier Pearl tests covered Kryptex, Peryn, SkyPool, 2Miners, JetskiPool, Suprnova, PearlFortune, LuckyPool, HeroMiners, AlphaPool, k1pool, pooly.ca and BaikalMine. Ycash was checked with daPool, zpool and pooly.ca. These checks establish accepted shares at the tested endpoints, not a guarantee for every regional endpoint or future pool configuration.

Pearly negotiates proof compression with the pool automatically. Pools with limited or no compression support can reduce hashrate.

The miner and NVIDIA dashboard default to English. Use `--lang zh` for Simplified Chinese or `--lang en` for English. This flag overrides `PEARLY_LANG` for that launch. The Mac app also supports Simplified Chinese.

## Mac

The Mac app requires **macOS 26.0 or later** on an **Apple silicon Mac**. Intel Macs are unsupported. The last automated mining tests for both coins used Pearly 2.0.11 on an M5 Max running macOS 27.2.1. We did not repeat the mining or interactive upgrade tests for 2.0.12. We have not tested macOS 26 or M1–M4 Macs. Ycash may work on those chips, but they lack the M5 GPU matrix hardware used for Pearl.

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

Download `SHA256SUMS` from the [same release](https://github.com/pearly-miner/pearly-releases/releases/tag/v2.0.12) as your package. Compute the archive's SHA-256 and compare it with the matching line in that file:

macOS:

```sh
shasum -a 256 Pearly-2.0.12.dmg
```

Linux:

```sh
sha256sum pearly-2.0.12-linux-x86_64.tar.gz
```

Windows PowerShell:

```powershell
Get-FileHash .\pearly-2.0.12-windows-x86_64.zip -Algorithm SHA256
```

## Help and reports

For command-line options, run `./pearly --help`, `./pearly pool --help` or `./pearly ycash pool --help` (use `.\pearly.exe` on Windows).

When reporting a problem in [Issues](https://github.com/pearly-miner/pearly-releases/issues), include the Pearly version, operating system, GPU model, NVIDIA driver version if applicable, command line and relevant log lines. Remove wallet addresses and passwords from anything you post. Never post a recovery phrase or private key.

## Hardware test coverage

We tested affected GPUs on earlier 2.0.12 builds. Stock checks included the RTX 4060, 4070 Ti, 5060 Ti and 5070 Ti on Linux and the RTX 4060 Ti and 5070 Ti on Windows. We did not repeat GPU tests after the final help and message updates.

**Windows desktop RTX 4060.** We did not test the full `find-max-efficiency` search and restart sequence on this combination.

HiveOS uses the Linux executable. The Linux and Windows packages record hardware coverage for each executable in `MANIFEST.json`. The `untested_builtin_kernels` field lists server kernels without hardware tests for that build.

我们在 2.0.12 的早期版本上测试了受此次更新影响的显卡。默认设置下的测试包括 Linux 上的 RTX 4060、4070 Ti、5060 Ti 和 5070 Ti，以及 Windows 上的 RTX 4060 Ti 和 5070 Ti。最后一次更新帮助和提示文字后，我们未重复显卡测试。

**Windows 桌面版 RTX 4060。** 我们未在此组合上测试完整的 `find-max-efficiency` 搜索和重启复用流程。

HiveOS 使用 Linux 版可执行文件。Linux 和 Windows 下载包内的 `MANIFEST.json` 分别记录对应可执行文件的硬件测试范围。`untested_builtin_kernels` 字段列出该版本中未经硬件测试的服务器内核。

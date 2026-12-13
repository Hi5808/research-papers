# Running Valve's SteamOS and Windows Games on a Jetson Orin Nano: an ARM64 Gaming-Stack Bring-Up

**Platform:** Seeed Studio reComputer J3011 — NVIDIA Jetson Orin Nano 8GB (module P3767-0003) on a J401 carrier, not an NVIDIA developer kit
**Software stack:** Valve SteamOS (Steam Frame branch, aarch64, 0.5.11) grafted onto NVIDIA L4T r39.2.1; gamescope 3.16.28 (patched); Proton 11.0 ARM64; FEX-2612 (Valve depot build); Chromium 159 (flatpak, aarch64)
**Date:** December 2026

## Abstract

Valve's SteamOS for ARM64 and NVIDIA's Jetson platform have never been combined in public documentation, and the folklore around both is wrong in specific, costly ways: that gamescope cannot scan out on Tegra, that running x86 Windows games on ARM64 Linux requires hand-building an emulation stack, and that a Jetson's NVDEC engine is reachable from a browser. This paper documents a complete bring-up on an Orin Nano 8GB in which Windows games are playable, measures what the resulting machine can actually do, and reports the ceiling honestly: the hardware is not the limit, x86-to-ARM translation is. It also maps three video-decode paths that do **not** exist on this silicon, so the next person does not spend a week rediscovering that.

All figures below are measured on the hardware described, not derived from specifications.

## Key Finding #1: "gamescope cannot scan out on Tegra" is false — it was DRM-master contention plus explicit sync

**The problem:** gamescope would initialize, accept clients and report flips, but nothing ever reached HDMI. The long-standing community read is that Tegra's display driver cannot support gamescope's atomic DRM path.

**Root cause — two faults, neither in the display driver:**

1. **`kwin_wayland` held DRM master on the same node and survived `SIGKILL`** as a service-managed process, so gamescope's atomic commits were rejected. Killing the compositor is not enough; its orphaned `steam` and `Xwayland` children keep `/dev/dri/card2` open and the next compositor gets `EBUSY`.
2. **Explicit sync remained enabled** because the disabling convar was being set through an environment variable gamescope does not read. The fix was a source change — `cv_drm_debug_disable_explicit_sync` defaulting true, plus gating `create_explicit_sync()` — not a runtime flag.

**Result:** confirmed scanout at DP-1 1920x1080@60Hz, 16.67 ms flips, zero `EACCES`, no board reset.

**Implication:** before accepting "this SoC can't do X" for a display stack, enumerate who holds DRM master and verify that the synchronization path you think you disabled is actually disabled. Both faults here presented identically to a driver limitation.

## Key Finding #2: Valve already ships the entire x86 stack in the ARM64 client — do not build FEX yourself

Considerable effort was wasted hand-building FEX-Emu and an x86 rootfs before discovering that Valve's **aarch64 Steam client already distributes all of it** as ordinary Steam depots:

- FEX-Emu as a Steam compatibility tool (FEX-2612)
- host **and** guest thunks, including 32-bit
- an x86_64 + i386 Mesa rootfs at `/usr/share/guestos/fex-mesa`
- Proton 11.0 (ARM64)

The working chain for a Windows title is: Steam arm64 → `SteamLinuxRuntime_4-arm64` (pressure-vessel) → Proton 11.0 ARM64 → Wine → FEX-2612 → DXVK → NVIDIA Vulkan → gamescope → HDMI.

Two non-obvious requirements:

- **`FEX_PORTABLE=1`** is mandatory for the depot build, or it tries to reach a locally installed FEXServer and fails to connect.
- Valve enables thunks **by name** (`"ThunksDB":{"GL":"1","Vulkan":"1"}`) and overlays the guest library onto the x86 library path. It does not replace rootfs symlinks, which is what a hand-rolled setup typically does.

## Key Finding #3: One sysctl silently breaks every Steam-launched game

Without `kernel.apparmor_restrict_unprivileged_userns=0`, `srt-bwrap` dies with `setting up uid map: Permission denied` and **every** game exits in the same second it launches, with no useful error surfaced in the Steam UI. User namespaces themselves are fine (`CONFIG_USER_NS=y`); the restriction is the AppArmor policy layer.

This is a single-line fix that presents as "games don't start at all" — a failure mode easily misattributed to Proton, FEX or the GPU.

## Key Finding #4: Performance is CPU-bound in translation, and the GPU is nearly idle

Measured with MangoHud at 1920x1080:

| Title | Path | Result | Limiter |
|---|---|---|---|
| Team Fortress 2 (x86-64 Linux) | FEX → DXVK | **median 45.7 fps**, avg 48.9, 1% low 16.3, 5% low 24.3 (19,071 samples) | one CPU core at ~100% in FEX translation; GPU ~14% load |
| Cuphead (Windows) | Proton 11 ARM64 → FEX → DXVK | **median 60.0 fps**, avg 60.3, 1% low 31.9, 5% low 53.9 (10,131 samples) | the game's own 60 fps vsync cap, not the hardware |
| Vampire Survivors (Windows) | same | playable, user-confirmed | — |

Across every run the GPU sat near its 306 MHz floor at low utilization while a single CPU core saturated. `jetson_clocks` changes nothing — the CPU is already at its 1728 MHz maximum. The only remaining levers are per-application FEX settings (`Multiblock:1`, `TSOEnabled:0`, the latter documented upstream as unsafe for multithreaded applications).

**The honest conclusion:** on this class of hardware, an emulated x86 title's frame rate is a measurement of translation throughput, not of the GPU. A 2007-era game landing at ~46 fps while the GPU is 86% idle is the clearest statement of that.

## Key Finding #5: Two benchmark traps that each produced a plausible, wrong number

Both of these were caught only because the result was checked against evidence inside the game, and both are easy to reproduce accidentally:

1. **A "165 fps median" result that was void.** A 420 s TF2 capture produced a stable, believable 165 fps figure across per-30s windows. The player had never entered the world — it measured the team-select camera. The corrected in-world figure is 45.7. Validity was established only by confirming the player both killed and was killed in the match log, `idle_kicks=0`, and exactly one game instance.
2. **`tf/bench.log` is cumulative across runs**, so line position is not time order, and counting `connected` lines does not detect bots (`tf_bot_add` logs no join). Bot presence must be confirmed from the kill log or `Dropped <botname>` lines. Separately, MangoHud's sample interval is not `fps_sampling_period` ms, so sample index cannot be converted to seconds.

A benchmark that cannot prove the player was in the world is not a gameplay benchmark. This is the single most transferable finding in this paper.

## Key Finding #6: Three hardware-decode paths that do not exist on T234 (negative result)

NVDEC on this SoC is real, bound, and verified working at ~211 fps of 1080p through GStreamer's `nvv4l2decoder`. It is nevertheless unreachable from any browser or CEF-based client, and all three candidate routes are closed:

- **VA-API:** `libva.so.2` is present but no VA driver exists for the nvgpu Tegra stack. `libnvcuvid` ships only in the openrm (discrete-GPU) packages.
- **V4L2 M2M:** there is no `/dev/video*` decode device. `/dev/v4l2-nvdec` exists but, per the BSP's own `99-tegra-devices.rules`, it is created as `mknod -m 666 /dev/v4l2-nvdec c 1 3` — major 1 minor 3 is `/dev/null`. It is a marker file the NVIDIA V4L2 userspace layer probes, not a character device. Searching for a driver behind it is wasted effort.
- **Vulkan Video:** the Tegra Vulkan driver (API 1.4.329) exposes no `VK_KHR_video_queue` or `VK_KHR_video_decode_*` extensions at all.

**What software decode actually costs, measured** (30 s 1080p60 H.264, full-screen in Chromium): 138–181% CPU of a 600% budget — 1.4 to 1.8 of six cores — with GPU load 17–32%, a sustained **exactly 60 fps** (frame counter 1120 at 18.667 s), and the NVDEC engine confirmed `suspended` with `runtime_active_time=0` throughout.

So the correct engineering decision is to stop pursuing hardware decode: it is impossible on this stack *and* unnecessary, because four cores remain free.

## Key Finding #7: Cloud streaming inverts the performance picture

GeForce NOW has no ARM64 Linux build — NVIDIA's own flatpak remote publishes exactly one reference, `app/com.nvidia.geforcenow/x86_64/master`, and `remote-ls --arch=aarch64` returns nothing. NVIDIA's Windows-on-Arm support is likewise the x86 client under Microsoft's Prism emulation, not a native ARM64 binary.

The GFN web client does run, in the aarch64 Chromium flatpak, but only after working around a graphics fault: the flatpak carries the Mesa GL extension only, which cannot drive Tegra, so the default path fails with `glXQueryExtensionsString returned NULL` → `Initialization of all (2) EGL display types failed` → `Exiting GPU process`. The fix is ANGLE on Vulkan against the **host** NVIDIA ICD, exposed through `--filesystem=host-os`:

```
--use-gl=angle --use-angle=vulkan
VK_ICD_FILENAMES=/run/host/usr/share/vulkan/icd.d/nvidia_icd.json
__EGL_VENDOR_LIBRARY_FILENAMES=/run/host/usr/share/glvnd/egl_vendor.d/10_nvidia.json
```

Verified rendering full-screen at 1920x1080, GPU load rising to ~34% and the clock stepping 306 → 510 MHz under load.

**Implication:** the one workload where this board performs well is the one that does not use the weak component. Streaming costs ~25% of the CPU and bypasses translation entirely, so perceived performance becomes a property of the server, not the Orin.

## Key Finding #8: Boot time — a failing vendor service dominated, and one standard fix did not apply

Cold-boot baseline: 34.2 s to `Startup finished` (6.0 s kernel + 28.2 s userspace).

**21.6 s of that was a single failing unit.** `set-bluetooth-mac-address.service` retries writing the Steam Frame's provisioned Bluetooth MAC; this board's Realtek controller answers `0x0b (Rejected)` and the unit retries for 21.5 s before giving up. Masking it (Bluetooth continues working with the controller's own MAC) took boot to **16.0 s**.

Two negative results from the same exercise, both reported because they cost real time:

- **Time-to-picture did not improve** (gamescope ~18 s, Steam UI ~26 s). The remaining wait is `firewalld` → `network-pre.target` → NetworkManager → `systemd-user-sessions` → getty, and attempts to cut that ordering failed: on this image `/etc` is an overlay, and both a hand-written `/etc/systemd/system/getty@tty1.service` fragment and a `systemctl mask` of firewalld were **ignored at boot** — after reboot systemd reported `FragmentPath=/usr/lib/systemd/system/getty@.service` with an empty `DropInPaths`, and the masked firewalld still ran. The ordering also cannot be cut from the other side, because `network.target` declares `Before=systemd-user-sessions.service`.
- **`firewalld` on this image is broken and protects nothing**, which only surfaced while investigating the above: it exits every boot with `Failed to load full stock configuration ... the firewall backend (nftables, iptables) is broken. All hope is lost.` and `nft list ruleset` is empty. An incidental but material security finding for anyone deploying this image.

## Reproduction notes and environment quirks

- `open("/dev/ttyTCU0")` **blocks** (no carrier, not `clocal`), which wedges any systemd unit using `TTYPath=` and accounts for historic "the console stopped answering" reports. Route program output via `/dev/kmsg` instead.
- A recovery-kernel boot is often `RootfsStatusSlotA=0xff` (slot marked failed), not a dirty journal; `systemctl start orin-boot-ok.service` clears it.
- Valve's `steamosctl switch-to-desktop-mode` is a **silent no-op** on a board where Game Mode is not a systemd user unit and `display-manager.service` has been removed: it stops and starts units that do not exist in those roles, returns success, and changes nothing.
- `/dev/uinput` is absent and gamescope does not deliver XTEST events, so no input can be injected. Automated benchmarking is limited to titles that can self-drive (bots, demos, attract modes).
- The Orin Nano has **no NVENC silicon**; `libnvidia-encode.so.1` and `libnvidia-opticalflow.so.1` are correctly skipped by Proton.

## Limitations

This is a single-unit study. The Steam Deck and Nintendo Switch comparisons that naturally follow from these numbers were **not** benchmarked side by side and are deliberately omitted; only the measured bottleneck (single-core translation throughput with an idle GPU) is claimed. The GeForce NOW result establishes that the client renders and uses the GPU — a full streaming session was not benchmarked, because input injection is impossible on this board. Frame-rate figures for bot matches carry genuine variance (per-third medians of 36.6 / 56.2 / 44.9 in the TF2 run); ~46 fps is the figure, and small deltas between configurations should not be read as real.

## Conclusion

A Jetson Orin Nano 8GB can run Valve's ARM64 SteamOS, scan out through gamescope, and play real Windows games through Valve's own shipped Proton 11 ARM64 and FEX depot. It is not a competitive local gaming device: emulated x86 frame rates reflect translation throughput, the GPU is largely idle while games struggle, and no tuning changes that structurally. It is a capable cloud-gaming endpoint, where the weak component is unused and software video decode costs under a third of the CPU.

The most reusable results here are the negative ones: three video-decode paths that do not exist on T234, two benchmark traps that each produced a confident wrong number, a vendor service that cost 21.6 s of every boot by failing, and an `/etc` overlay that silently discards unit-file edits across a reboot.

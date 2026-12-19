# A Dark PCIe Slot, a Fuse-Capped GPU, and a Hidden Root Port: Diagnosing Link Ceilings on an UP Xtreme i11

**Platform:** AAEON UP Xtreme i11 (UPX-TGL01) — Intel Core i5-1145GRE (Tiger Lake-UP3, 4C/8T), 30 GiB DDR4, BIOS AMI `UXTGBM14` (2021-11-05)
**Software stack:** Bazzite `bazzite-deck:stable` 45.20261207 (Fedora 45 atomic), kernel 7.3.6-ogc4.1.fc45.x86_64, NVIDIA driver 580.196.07, pciutils
**GPUs under test:** NVIDIA P104-100 (GP104, `10de:1b87`, 8 GiB) → NVIDIA GeForce RTX 3060 (GA106, `10de:2504`, 12 GiB, VBIOS 94.06.2F.00.ED, CC 8.6)
**Date:** December 2026

## Abstract

A discrete GPU in the x4 slot of an UP Xtreme i11 presented three successive
faults, each of which looked like the previous one's cause and was not. The card
did not enumerate at all; then it enumerated but negotiated only PCIe Gen2; then
Gen2 proved to be a hardware fuse limit rather than a configuration error.

The diagnostic path is the contribution. Each layer was resolved by reading the
register that actually gates the behaviour rather than the one that reports it:
`SltSta.PresDet` for enumeration, `LnkCap2`'s supported-speeds vector for
negotiation, and the writability of the XVE config shadow for whether a vendor
limit is soft or fused.

Two findings generalise beyond this board. First, **Intel hides unused PCIe root
ports**, so an empty slot is invisible in `lspci` and the only visible free port
may be an unrelated one — here a Thunderbolt 4 port that absorbed several hours
of misdirected diagnosis. Second, a GPU's advertised **`LnkCap2` supported-speeds
vector is the binding constraint on link speed**, and on the P104-100 it is
write-protected: the widely-circulated Gen2 unlock works because it clears a
`GEN2_DIS` control bit, not because capability registers are writable in general.

Replacing the P104-100 with an RTX 3060 took the link from Gen2 x4 to **Gen4 x4
(16 GT/s)** with no patch, no keeper service, and no configuration change —
confirming the host was never the limit. A residual bottleneck remains: BAR1 is
pinned at 256 MiB on a card advertising up to 16 GiB, because the 2021 BIOS
leaves the bridge's prefetchable window at 288 MiB.

## 1. Platform identification, and the hidden root port

The board exposes one physical PCIe x4 slot. With that slot empty, `lspci`
showed these bridges:

```
00:07.0 PCI bridge: Tiger Lake-LP Thunderbolt 4 PCI Express Root Port #0 [8086:9a23]
00:1c.0 PCI bridge: 500 Series Chipset On-Package PCI Express Root Port #5 [8086:a0bc]  -> NVMe
00:1c.6 PCI bridge: 500 Series Chipset On-Package PCI Express Root Port #7 [8086:a0be]  -> I225-IT
```

Both chipset ports were occupied, leaving `00:07.0` as the only candidate for the
slot. It is the wrong one. **Intel root ports with no device attached are hidden
from configuration space**, so the port backing the slot does not appear until a
card is seated. Once the GPU was installed, a fourth bridge materialised:

```
00:06.0 PCI bridge: 11th Gen Core Processor PCIe Controller [8086:9a09]
```

`00:06.0` is the real slot: ACPI path `\_SB_.PC00.PEG0`, CPU-attached, with the
card enumerating directly at `01:00.0` and no switch in between. The
authoritative check is the device's own parent chain, not the bridge list:

```
$ readlink -f /sys/bus/pci/devices/0000:01:00.0 | grep -o '0000:[0-9a-f:.]*'
0000:00:06.0
0000:01:00.0
```

The two ports differ in every respect that matters, which is why diagnosing
against the wrong one is actively misleading:

| | `00:07.0` (TB4, empty) | `00:06.0` (PEG0, the slot) |
|---|---|---|
| `LnkCap` | Speed 2.5GT/s, Width x4 | **Speed 16GT/s, Width x4** |
| `LnkCap2` | 2.5GT/s only | **2.5–16GT/s** |
| Slot power limit | 0 W | **75 W** |
| ACPI path | `\_SB_.PC00.TRP0` | `\_SB_.PC00.PEG0` |

Read from `00:07.0`, the platform looks like a Gen1 host incapable of anything.
Read from `00:06.0`, it is a Gen4 x4 slot with 75 W of slot power. Any conclusion
about host capability drawn before a card is seated is unreliable on this
silicon.

> **Documentation hazard.** Project notes described this card as sitting on a
> "Thunderbolt 3 eGPU bridge," which was true of an earlier configuration and
> false of the current one. Stale topology documentation is worse than none: it
> made the wrong root port look like the expected answer.

## 2. Layer one — the slot that enumerated nothing

Initially no NVIDIA device appeared on the bus at all; only the Intel Iris Xe
iGPU, one DRI node, and an `nvidia-smi` that could not reach a driver. The
instinct is to suspect the driver, the BIOS, or slot power. The register that
settles it is the slot status:

```
SltCap:  AttnBtn- PwrCtrl- MRL- AttnInd- PwrInd- HotPlug+ Surprise+
SltCtl:  Enable: ... PresDet+ ...
SltSta:  Status: AttnBtn- PowerFlt- MRL- CmdCplt- PresDet- Interlock-
LnkCtl:  LnkDisable-
LnkSta:  Speed 2.5GT/s, Width x0 ... DLActive- Train-
```

Three facts in combination are conclusive. `LnkDisable-` means nothing in
firmware or software is holding the port down. `PresDet-` means the slot does not
see a card. `Train-` with `Width x0` means link training was never *attempted* —
a host does not begin training until presence asserts.

**Presence detect is a physical signal**, driven by the `PRSNT1#`/`PRSNT2#` pins
shorting through the card edge. It cannot be faked in software, and it fails in a
distinctive way: a partially seated card reads exactly like an empty slot,
because those pins sit at the far end of the connector and are the first contacts
lost when the rear corner lifts. `SltCap: PwrCtrl-` additionally establishes that
this slot has no software-controllable power, so "turning the slot on" is not a
thing that can be attempted from the OS.

Reseating the card resolved it. The distinction worth retaining: **`PresDet-`
plus `LnkDisable-` is a mechanical fault, not a configuration fault**, and no
amount of BIOS or driver work addresses it. A degraded-but-present link reports
differently — a trained link at reduced width or speed, not `x0`.

## 3. Layer two — the Gen2 ceiling, and what the keeper patch actually does

With the card seated, the link came up at **Gen2 x4** on a slot advertising
Gen4. The installed `p104-gen2-driver` patch — an in-kernel keeper that
re-asserts Gen2 whenever the closed RM core knocks the link back to Gen1 — was
the natural suspect for pinning the link low. It is not the cause, and the
evidence is unambiguous:

```
$ nvidia-smi --query-gpu=pcie.link.gen.current,pcie.link.gen.gpumax,pcie.link.gen.hostmax --format=csv
2, 1, 4
```

The card's own declared maximum is **Gen1**. The link was running one generation
*above* the card's advertised ceiling, which only the keeper can accomplish. The
P104-100 boots pinned to Gen1; the patch clears `GEN2_DIS` in `PRIV_MISC_1`
(`BAR0+0x8841C`, bits 13:12) along with a short sequence of related gates, then
holds the result against the RM core's periodic rewrite of
`NV_XP_PL_LINK_CONFIG_0` (`BAR0+0x8C040`).

The patch *does* pin the bridge's target link speed to Gen2 — it writes
`PCI_EXP_LNKCTL2 = 0x2` to the upstream bridge and retrains — but this is
downstream of the card's own limit, and costs nothing while the card cannot
exceed Gen2. Distinguishing "the patch pins the link" from "the patch is why the
link is above Gen1" requires reading `gpumax`, not `current`.

## 4. Layer three — testing whether Gen2 is soft or fused

Two experiments, run live with automatic revert on failure. The keeper's own
gating makes this safer than it sounds: it re-applies only when the link reads
Gen1 (`CLS == 1`), so a successful Gen3 link would not be fought, and a collapse
to Gen1 would be caught and restored to Gen2.

**Experiment A — raise the targets only.** Set `0x8C040` SPEED[19:18]=2,
`0x8C1C0` TLS[19:16]=3, `LnkCtl2` TLS=3 on both GPU and bridge, retrain.

*Result: stayed Gen2.* Expected in hindsight. Link training negotiates to the
minimum of both ends' advertised capability, and the endpoint's supported-speeds
vector was unchanged:

```
GPU LnkCap2 = 0x6   ->  2.5G=1  5G=1  8G=0  16G=0
```

**Experiment B — unlock the capability.** Pascal shadows PCIe config space into
BAR0 at `0x88000`; with the PCIe capability at config offset `0x78`, `LnkCap2`
shadows to `0x880A4` and `LnkCap` to `0x88084`. Both were verified to mirror
config space exactly before writing:

```
0x88084 LNKCAP   = 0x00454C42    (max link speed field = 2, Gen2)
0x880A4 LNKCAP2  = 0x00000006
```

Writing `LNKCAP2 |= 0x8` (the 8 GT/s bit) and `LNKCAP` max-speed field = 3, then
targeting Gen3 and retraining:

*Result: the writes did not stick.* Config space read back `LNKCAP2 = 0x6` and
`LNKCAP = 0x00454C42`, unchanged, immediately after the write.

**Conclusion: the P104-100's Gen2 ceiling is hardware-enforced** — fuse-backed,
or behind a privilege write-enable the Gen2 sequence does not open. The
asymmetry is the lesson: `GEN2_DIS` is a *control* bit and is writable; the
capability vector is not. That the Gen2 unlock works is no evidence that a Gen3
unlock is reachable by the same method.

Neither experiment destabilised the system — no hang, no `Xid`, both reverted to
a clean Gen2 x4. This contradicts the expectation set by the upstream unlock
methodology, which warns that a bad `0x8C040` value drops the card and requires
an AC power cycle; writes that preserve the legal `bit31`/`bit29` encoding appear
to be safe to attempt.

## 5. The control: replacing the card

If the analysis is right, the host was never the constraint and a capable card
should reach Gen4 with no software involvement. Substituting an RTX 3060 (GA106)
for the P104-100, changing nothing else:

```
01:00.0 VGA compatible controller: NVIDIA GA106 [GeForce RTX 3060] [10de:2504]
01:00.1 Audio device: NVIDIA GA106 High Definition Audio Controller [10de:228e]

00:06.0  LnkCap:   Speed 16GT/s, Width x4
         LnkSta:   Speed 16GT/s, Width x4
         LnkCtl2:  Target Link Speed: 16GT/s

$ nvidia-smi --query-gpu=pcie.link.gen.current,pcie.link.gen.max,pcie.link.gen.gpumax,pcie.link.width.current --format=csv
4, 4, 4, 4
```

**Gen4 x4, immediately, with no patch.** The keeper did not participate — it is
device-gated to `10de:1b87`, and `nv_p104` symbol count in `/proc/kallsyms` is
`0`, with no "keeper armed" line in `dmesg`. The link reached its ceiling by
ordinary enumeration.

| Configuration | Negotiated | Theoretical | Limiting element |
|---|---|---|---|
| P104-100, stock driver | Gen1 x4 | ~1.0 GB/s | RM core rewrite |
| P104-100, keeper patch | Gen2 x4 | ~2.0 GB/s | card fuse (`LnkCap2 = 0x6`) |
| RTX 3060, stock driver | **Gen4 x4** | **~7.9 GB/s** | none — slot ceiling |

Width was never improvable in any configuration: Tiger Lake-UP3 exposes **4 CPU
PCIe lanes in total**, so x4 of x4 is maximal and "unlocking x16" is physically
meaningless on this platform regardless of what the card supports.

A secondary consequence matters for the appliance use case. The P104-100 is a
headless mining card whose display engine and NVENC/NVDEC blocks are fused off,
requiring every frame to be copied back across the bus for the iGPU to scan out —
which is precisely why a narrow link hurt it so much. The RTX 3060 enumerates as
a `VGA compatible controller` with an HDMI audio function, scanning out directly.
The bus-bandwidth sensitivity of the previous configuration was partly
self-inflicted by that copy-back path.

## 6. The residual bottleneck: BAR1

The link is no longer the constraint; the BAR aperture now is.

```
Capabilities: [bb0 v1] Physical Resizable BAR
  BAR 1: current size: 256MB, supported: 64MB 128MB 256MB 512MB 1GB 2GB 4GB 8GB 16GB
```

The card can expose its full 12 GiB of VRAM to the host, and is instead exposing
**256 MiB** — meaning the CPU reaches VRAM through a small window that must be
repeatedly repositioned, the classic pre-Resizable-BAR behaviour. The cause is
the bridge window, not the card:

```
00:06.0  Prefetchable memory behind bridge: 4020000000-4031ffffff [size=288M]
```

288 MiB of prefetchable space cannot host a multi-gigabyte BAR. Above-4G
decoding is demonstrably active — 64-bit BARs are being assigned at
`0x401c000000` — so the gap is specifically that the **2021-vintage BIOS
(`UXTGBM14`, 2021-11-05) does not negotiate Resizable BAR** and sizes the bridge
window to the BAR's power-on default.

The lead is actionable rather than fatal, because the kernel exposes the resize
control:

```
$ cat /sys/bus/pci/devices/0000:01:00.0/resource1_resize
0000000000007fc0
```

Linux can perform the resize itself, but only if the bridge window is enlarged
first, which requires `pci=realloc` (and possibly `pci=nocrs`) on the kernel
command line — on this atomic image, via `rpm-ostree kargs`. Whether the 2021
firmware's MMIO layout leaves room above 4G for a 12 GiB window is untested and
is the natural next experiment. On an rpm-ostree system this is cheap to attempt
and trivially revertible, since a failed karg change is one `rpm-ostree rollback`
away.

## 7. Practical guidance

1. **Never characterise a PCIe slot while it is empty on Intel platforms.**
   Unused root ports are hidden. Establish the slot's identity from a seated
   device's parent chain (`readlink -f /sys/bus/pci/devices/<dev>`), not from the
   bridge list.
2. **`PresDet-` with `LnkDisable-` and `Train-` is a mechanical fault.** Reseat
   before touching firmware or drivers. A card that is merely misconfigured
   trains at a reduced speed or width; one that is not making contact reports
   `Width x0`.
3. **`LnkCap2`'s supported-speeds vector is the binding constraint on link
   speed**, and the link negotiates to the minimum of both ends. Raising a target
   link speed on either side accomplishes nothing while the endpoint does not
   advertise support.
4. **Distinguish control bits from capability bits before attempting a vendor
   unlock.** `GEN2_DIS` is writable; `LnkCap2` is not. A working unlock at one
   generation implies nothing about the next.
5. **Read `pcie.link.gen.gpumax`, not just `.current`, before blaming a patch**
   for a low link speed. A link running above the card's declared maximum is
   being helped, not hindered.
6. **Check Resizable BAR independently of link speed.** They are separate
   bottlenecks with separate causes, and an old BIOS can leave a modern card
   crippled at 256 MiB on an otherwise fully negotiated Gen4 link.

## Reproduction

```bash
# identify the slot a card is actually in
readlink -f /sys/bus/pci/devices/0000:01:00.0 | grep -o '0000:[0-9a-f:.]*'

# slot/link state (root required for capability registers)
sudo lspci -vv -s 00:06.0 | grep -E 'LnkCap|LnkSta|LnkCtl2|SltCap|SltSta'

# the three numbers that separate host limits from card limits
nvidia-smi --query-gpu=pcie.link.gen.current,pcie.link.gen.gpumax,pcie.link.gen.hostmax,pcie.link.width.current --format=csv

# resizable BAR state and the kernel's resize control
sudo lspci -vv -s 01:00.0 | grep -A4 'Resizable BAR'
cat /sys/bus/pci/devices/0000:01:00.0/resource1_resize
sudo lspci -vv -s 00:06.0 | grep 'Prefetchable memory behind'
```

Raw measurements: [`pcie_link_measurements.csv`](pcie_link_measurements.csv)

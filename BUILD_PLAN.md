# CampusSentinel (WIDS) — Senior SOC Analyst/Dev Review + Execution Plan

## Hardware constraint — non-negotiable

**The Raspberry Pi is a mandatory project requirement.** It is the portable sensor — every architecture decision below keeps it in that role. The three-machine layout (Kali VM / Pi / Ubuntu VM) from the original project is **kept, not dropped** — see the architecture section below for why keeping it is also the right call for the mentor's scalability requirement.

## Context

`plan_1.md` (in Downloads) is a second-pass revision of the CampusSentinel build plan — it correctly pivoted the project from a generic traffic-SOC pipeline to a Wireless Intrusion Detection System (WIDS) targeting rogue-AP/evil-twin attacks on the campus captive-portal Wi-Fi. Its first draft (an earlier iteration, superseded before this session) had collapsed the SIEM onto the Pi itself; this plan reverses that and restores the original three-machine split, because it turns out to be the better answer to two things the team actually needs: hardware compatibility headroom, and mentor-required scalability.

Confirmed by filesystem search: **no project repository exists yet.** Only loose planning docs sit in `Downloads\` — `PROJECT_CONTEXT.md` (v1.1, stale traffic-SOC framing: Suricata + Wazuh + nmap/hydra/hping3/arpspoof/iodine, but its 3-machine Kali/Pi/Ubuntu-VM architecture is the right shape, just running the wrong software), `AGENT_MASTER_SPEC.md`, a Master Spec PDF, and the WIDS synopsis draft `plan_1.md` was built from.

This plan: (1) confirms the three-machine architecture and explains the scalability case for it, (2) audits `plan_1.md` for remaining gaps, (3) works through the hardware-compatibility issues this specific hardware mix creates and fixes each one, and (4) lays out a concrete Day-1 execution plan — scaffold the repo at `D:\CampusSentinel` and rewrite `PROJECT_CONTEXT.md` to match WIDS on the three-machine layout.

## Architecture — three machines, confirmed

```
   Kali VM                    Raspberry Pi                  Ubuntu VM
 (attacker,               (portable sensor)              (centralized SOC)
 private lab only)                                                                     
      │                          │                              │
      │  rogue AP,               │  Kismet (wireless IDS)       │  Wazuh manager
      │  deauth flood,           │  + capture filter            │  + indexer
      │  unauth. assoc. ─────►   │  + Python MAC-auth module    │  + dashboard
      │  (bridged network,       │                              │
      │   own adapter,           └───── alerts/events ─────────►│
      │   private lab only)         (network, when reachable;             
                                      buffered locally when field-portable)
```

- **Kali VM** — attacker, private-lab only, bridged networking, its own Wi-Fi adapter. Never touches the college network.
- **Raspberry Pi** — the portable field sensor: Kismet, the capture filter, and the Python authorization module all run here, because this is the part of the system that has to physically move around campus.
- **Ubuntu VM** — the centralized SOC: Wazuh manager, indexer, and dashboard. Stays on a laptop/desktop, not the Pi.

**Why this is the right call, not just the original call:**

1. **Hardware compatibility.** Wazuh's indexer (OpenSearch-based) is the heaviest single component in this stack. Running it on the Pi alongside Kismet's own capture load was the single biggest resource risk in the collapsed-onto-Pi version. Putting it on the x86 Ubuntu VM removes that risk entirely instead of hoping the Pi has headroom — the Pi only has to run the sensing software, which is what it's for.
2. **Scalability, directly answering the mentor's ask.** A single central Wazuh instance that ingests from one sensor today is trivially extended to ingest from N portable Pi sensors later — additional Pis at additional campus buildings, all reporting into the same dashboard. That only works if the SIEM is centralized and decoupled from any one sensor, which is exactly what the three-machine layout gives you and the collapsed-onto-Pi version didn't. State this explicitly in the report's architecture section — it's a real, defensible scalability story, not just a restored default.
3. **It's also just less new territory for a team that's learning as it goes** — install Wazuh manager/indexer/dashboard once, on ordinary x86 Ubuntu, following mainstream documentation, instead of on ARM64 where the manual has more gaps.

## Hardware-compatibility issues this stack will actually hit, and the fix for each

This is the team's real constraint: one Raspberry Pi, one Kali VM, one Ubuntu VM, and Wi-Fi hardware that has to do two incompatible jobs at once (passively sense real traffic *and* actively inject attacks in the lab). Working through the compatibility issues concretely:

1. **One Wi-Fi adapter can't do both jobs.** The Pi's adapter needs to passively monitor-mode capture (no injection required). The Kali VM's adapter needs to inject (rogue AP creation, deauth flood) — and USB Wi-Fi adapters generally can't be shared between a host Pi and a VM at the same time as a physical device. **Fix: buy two adapters, not one**, and give each machine the one suited to its job:
   - **Pi's adapter**: Atheros AR9271 — in-kernel driver, zero DKMS risk, and it doesn't need injection since the Pi only ever listens. This sidesteps the ARM64/DKMS compatibility risk entirely by simply not needing an out-of-tree driver on the Pi at all.
   - **Kali VM's adapter**: RTL8812AU (or an Alfa AWUS036-series unit built around it) — injection-capable, passed through to the VM via USB passthrough. Driver support for this chipset on x86/VM host kernels is far more mature than on a Pi's ARM64 kernel, so the exact chipset that was risky on the Pi is low-risk here.
   
   This also directly fixes finding 4 from the earlier draft (RTL8812AU DKMS-on-Pi risk) by making it moot — that chipset never touches the Pi.

2. **Time sync across three separate machines.** The correlation rule depends on Kismet (Pi) and the Python module (Pi) agreeing on event timing with Wazuh (Ubuntu VM) within a defined window. Clock drift between three physically separate machines is a real risk that wasn't a concern when everything ran on one box. **Fix**: NTP-sync all three machines (Pi, Kali VM, Ubuntu VM) from the same source before any correlation testing; verify with `timedatectl` on each before Week 4 correlation work starts, not after a rule silently fails to fire.

3. **The Pi is portable, the Ubuntu VM isn't — that's a connectivity gap during field tests.** When the sensor is out at a campus location, it has no path back to the Ubuntu VM's Wazuh manager in real time. **Fix**: the Pi buffers Kismet/Python alert output locally (flat JSON log or SQLite) while off-network, and a lightweight forwarder flushes the buffer to Wazuh once the Pi reconnects to the home/lab network after each field session. This is standard distributed-sensor design (store-and-forward) — worth stating explicitly in the architecture write-up, since it's also part of the scalability story: every additional field sensor gets the same buffer-and-sync behavior for free.

4. **Wazuh manager/agent version mismatch.** Manager (Ubuntu VM) and the forwarder/agent role on the Pi must be pinned to the same Wazuh major.minor version — a common, easy-to-hit compatibility break otherwise. **Fix**: pin the exact version in `configs/wazuh/` and document it in `PROJECT_CONTEXT.md`; upgrade both sides together, never independently, during the project.

5. **VM host resourcing.** Running the Kali VM and the Ubuntu VM (with OpenSearch-based Wazuh) simultaneously needs real RAM headroom on whatever laptop hosts them. **Fix**: confirm the host laptop has at least 16GB RAM before Week 2's Wazuh spike, or split the two VMs across two different laptops if 16GB isn't available on one machine — cheaper to catch this in Week 1 than mid-spike in Week 2.

6. **USB passthrough for the Kali VM's adapter.** Whatever hypervisor is used (VirtualBox per the original `PROJECT_CONTEXT.md`, or another) must support USB passthrough for the injection-capable adapter, and the VM's network mode must stay bridged (already correctly specified in `plan_1.md` — NAT breaks deauth/rogue-AP testing since the VM would sit on a different L2 segment than the target). Confirm passthrough works in Week 1 alongside the bridged-networking setup, since both are prerequisites for any Week 2 attack simulation.

## Audit findings from `plan_1.md` — carried forward

These six findings from reviewing `plan_1.md` still apply regardless of the architecture restoration above:

1. **MAC randomization will break the authorization module on real Wi-Fi.** iOS 14+/Android 10+ randomize the MAC per-SSID by default — "unauthorized device" flags will fire spuriously on the campus field test unless demo devices have randomization disabled for that SSID. Document this explicitly as a limitation, distinct from "MAC is spoofable" (which the plan already notes).

2. **"Capture filter restricts to management frames" needs a concrete implementation.** Trusting Kismet's own internal filtering is the same "promise not to look" problem the plan already rejected at the policy level. Structural fix: `dumpcap`/`tcpdump` with a kernel-level BPF filter (`wlan type mgt`) writing to a named pipe, with Kismet reading from that pipe as its source — not from the interface directly — so data frames never reach Kismet's process at all.

3. **Real MAC addresses collected during the campus field test are personal data.** Add a data-handling clause to the IT authorization request: hash/salt MACs at rest, restrict access to the team, define a retention window, never commit raw MAC logs to the repo.

4. ~~RTL8812AU DKMS risk on the Pi~~ — resolved by the dual-adapter fix above; the injection-capable adapter now runs on the Kali VM, not the Pi.

5. ~~Wazuh resource headroom on the Pi~~ — resolved by the restored three-machine architecture; Wazuh's indexer runs on the Ubuntu VM by design, not as a fallback.

6. **Correlation window and secrets need concrete values.** State the correlation window explicitly (default 60 seconds, config-driven, per the "never hardcode tunables" rule already in `PROJECT_CONTEXT.md`). Kismet REST API keys and Wazuh credentials live in a gitignored `.env`, never hardcoded.

## Repo scaffold — create now at `D:\CampusSentinel`

```
D:\CampusSentinel\
├── README.md                 ← project overview, points to PROJECT_CONTEXT.md and this plan
├── PROJECT_CONTEXT.md         ← REWRITTEN v2.0 for WIDS on the 3-machine architecture
├── BUILD_PLAN.md              ← this reviewed plan, folded into one reference document
├── .gitignore                 ← captures/, *.pcap, *.cap, .env, any MAC-address log exports
├── .env.example                ← Kismet API key, Wazuh credentials — placeholders only
├── docs/
├── architecture/
├── configs/
│   ├── kismet/
│   └── wazuh/
├── python/                    ← device-authorization module (Week 3)
├── dashboard/
├── diagrams/
├── captures/                  ← gitignored; .pcap/.cap and MAC logs never committed
├── reports/
├── scripts/
├── sensors/                   ← Pi-side setup/bootstrap scripts, including the local buffer/forwarder
└── tests/
```

## `PROJECT_CONTEXT.md` v2.0 — full rewrite, not a patch

The current v1.1 keeps the right architecture shape (3-machine) but the wrong software stack (Suricata, IP-based anomaly scoring, L3/L4 attack tools). Rewrite these sections, keeping the skeleton and the parts that still apply unchanged (Coding Rules, Standing Instruction, Required Deliverables, budget/deployability constraints):

- **Project summary / primary goals**: WIDS — detect unauthorized access and rogue-AP/evil-twin attacks on campus Wi-Fi via passive 802.11 management-frame analysis; no traffic decryption. State the scalability goal explicitly: architecture supports additional portable sensors reporting into one central SOC.
- **Constraints**: Pi 4/5 8GB as the portable sensor, two Wi-Fi adapters (AR9271 on the Pi, RTL8812AU/Alfa on the Kali VM), capture technically restricted to management frames.
- **Allowed technologies**: Kismet, aircrack-ng suite (Kali VM, private lab only), Wazuh, Python, hostapd/mdk4 (private-lab rogue-AP/deauth simulation) — remove Suricata, hydra, hping3, arpspoof, iodine.
- **Architecture**: the three-machine diagram above, with the store-and-forward buffering behavior stated explicitly.
- **Machine definitions**: Kali VM = attacker, private-lab only; Pi = sensor (Kismet + capture filter + Python module + local buffer); Ubuntu VM = SOC (Wazuh manager/indexer/dashboard).
- **Attack simulations**: rogue AP/SSID clone, deauthentication flood, unauthorized association — replace port-scan/brute-force/DoS/ARP-spoof/DNS-tunnel entirely.
- **Detection pipeline**: management frames → capture filter → Kismet → rogue-AP + Python MAC-authorization events → buffered on Pi → forwarded to Wazuh → correlation → alert → dashboard.
- **Anomaly/detection logic**: MAC-authorization list lookup + Kismet-rogue-AP × Python-unauthorized-MAC correlation, window stated explicitly (default 60s, config-driven).
- **Storage & retention**: rotate, don't accumulate on the SD card; hash/anonymize MAC logs at rest; note the field-test local buffer is flushed and cleared after each sync to Wazuh.

## Week-by-week

**Week 1 — Sourcing, environment, authorization, learning basics** *(today)*
- Day 1: order **two** Wi-Fi adapters (AR9271 for the Pi, RTL8812AU/Alfa for the Kali VM) plus the rest of the hardware list, from a fast-delivery source. Ask Prof. Rajat to start IT authorization (include the data-handling clause). Scaffold the repo and commit `PROJECT_CONTEXT.md` v2.0 today.
- Team ramp-up: SSH, systemd, monitor mode, Kismet quickstart.
- Flash Ubuntu Server 24.04 (ARM64) on the Pi; the Ubuntu VM (x86) runs standard Ubuntu Server, no ARM64 concerns there.
- Confirm host laptop RAM (16GB+) for running both VMs, or plan to split them across two laptops.
- Verify AR9271 monitor mode on the Pi (`airmon-ng`, `airodump-ng`) — should be immediate, no DKMS needed.
- Verify USB passthrough of the RTL8812AU/Alfa adapter into the Kali VM, and confirm the VM is bridged (not NAT).
- **Capture filter**: `dumpcap`/`tcpdump` with BPF `wlan type mgt` → named pipe → Kismet source, configured before any real-network exposure.
- NTP-sync all three machines and verify with `timedatectl`.

**Week 2 — Detection engine (private lab only) + parallel Wazuh spike**
- Module 2: Kismet install/config on the Pi; private lab with blank test-page SSID clone (no real portal content), attacks launched from the Kali VM's own adapter. Confirm rogue-AP/evil-twin, deauth flood, unauthorized association detection.
- Module 4+5, in parallel: install Wazuh manager/indexer/dashboard on the **Ubuntu VM** (standard x86 install, not a spike toward an ARM64 port — this is the real install now, not a rehearsal).

**Week 3 — Wazuh↔Pi integration + Python authorization module**
- Pin Wazuh manager (Ubuntu VM) and forwarder/agent (Pi) to the same version; document the pinned version in `configs/wazuh/`.
- Build the Pi-side local buffer (flat JSON/SQLite) for alerts generated while off-network, plus the forwarder that flushes it to Wazuh on reconnect.
- Python module against Kismet's REST API; MAC-authorization list; explicitly document MAC-randomization false positives; Kismet API key and Wazuh credentials in a gitignored `.env`.
- Wire Kismet + Python outputs into the buffer → forwarder → Wazuh path.

**Week 4 — Correlation, dashboard, field testing**
- Correlation rule on the Ubuntu VM's Wazuh manager: rogue AP (Kismet) AND unauthorized MAC association (Python) within **60 seconds (config-driven)** → critical.
- Dashboard panels: event timeline, rogue APs, unauthorized devices, severity breakdown.
- If IT authorization cleared: field test 2–3 campus locations, passive-only, capture-filter enforced, Pi buffering locally and syncing to the Ubuntu VM afterward. Carry a printed copy of the IT authorization for the person doing the field test.

**Week 5 — Testing, documentation, demo rehearsal**
- Full private-lab attack matrix end-to-end, screenshot every alert path.
- Deliverables: report, architecture diagrams (including the 3-machine + scalability diagram), testing report, slides.
- Script and rehearse a 5-minute live demo; record a screen-capture fallback video.

**Week 6 (buffer) — Submission**
- Absorb slippage, or strengthen the report's Limitations section: no automated response, MAC-based authorization spoofable and defeated by randomization, live field test may be lab-only, current build demonstrates one sensor (future work: N sensors on the same central Wazuh instance, per the scalability design already in the architecture).

## Hardware & software troubleshooting playbook

Keep this list in `docs/` and update it as real issues surface.

**Hardware**
- Adapter not entering monitor mode: `iw list` first to confirm chipset support; `airmon-ng check kill` before `airmon-ng start` (NetworkManager/wpa_supplicant reclaiming the interface is the most common cause).
- RTL8812AU passthrough to the Kali VM not appearing: confirm the hypervisor's USB controller is set to a version that supports the adapter (USB 3.0 controller in VirtualBox, if that's the chosen hypervisor) before assuming a driver issue.
- SSD not booting / corrupted mid-test on the Pi: check power headroom first (brownout signature) — re-flash only after confirming the power bank is rated meaningfully above the board's 5V/5A spec.
- USB gadget/Ethernet mode not appearing: confirm `dtoverlay=dwc2` and gadget config in `/boot/firmware/config.txt`/`cmdline.txt` before assuming a cable fault.
- Field portability: label the exact adapter/SSD/power-bank models used in Week 1 bring-up — swapping to an unlabeled "spare" mid-project reintroduces solved risks.

**Software**
- Kismet sees nothing from the named pipe: verify the `dumpcap`/`tcpdump` process is actually running and writing before assuming Kismet's source config is wrong.
- Wazuh install fails on the Ubuntu VM: confirm the exact version pinned in `configs/wazuh/` matches the install guide being followed.
- Kismet REST API calls return 401/403: confirm `.env` is loaded (log it at startup), never hardcode the key.
- Correlation rule never fires despite both conditions occurring: check the `timedatectl` sync across all three machines before assuming the rule logic is wrong.
- Buffered alerts never appear in Wazuh after a field test: confirm the forwarder actually detected reconnection and flushed — test the buffer/flush cycle in the lab (simulate offline by disconnecting Wi-Fi) before relying on it in the field.
- Dashboard panel shows no data despite alerts existing in Wazuh: check index pattern/field-name mapping between the Python module's JSON output and the panel query before assuming ingestion is broken.

## Verification

- Repo scaffold exists at `D:\CampusSentinel`, `.gitignore` covers captures + `.env` + MAC logs.
- `PROJECT_CONTEXT.md` v2.0 describes the 3-machine WIDS architecture end-to-end, no leftover Suricata/nmap/hydra/hping3/arpspoof/iodine references.
- Dual-adapter setup confirmed: AR9271 monitor-mode capture works on the Pi with no DKMS step; RTL8812AU/Alfa injects successfully from the Kali VM against the private lab.
- Capture-filter proof: Kismet's process never receives a data-frame payload (verified via the named-pipe architecture), not just that it discards one internally.
- Time sync: `timedatectl` confirms all three machines agree within the correlation window before Week 4 testing begins.
- Store-and-forward proof: alerts generated while the Pi is disconnected from the lab network appear in Wazuh after reconnect, with the local buffer cleared post-sync.
- Correlation rule: fires only when both Kismet rogue-AP and Python unauthorized-MAC-association occur within the stated 60s window, not on either alone.
- Field test (if authorized): zero data-frame capture, no false positives on real campus APs, team member's unlisted device (MAC randomization disabled for the test SSID) triggers a flag.

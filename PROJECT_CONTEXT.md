# ====================================================================
# PROJECT_CONTEXT.md
# ====================================================================

Project name:
CampusSentinel

Version:
2.0 (supersedes v1.1 — pivoted from generic traffic-SOC to Wireless
Intrusion Detection System (WIDS); see BUILD_PLAN.md for the full
audit and rationale behind this rewrite)

Project type:
Undergraduate capstone project

Team size:
4

====================================================================
PROJECT SUMMARY
====================================================================

CampusSentinel is a portable Wireless Intrusion Detection System
(WIDS) that detects unauthorized access to campus Wi-Fi, centered on
rogue-AP / evil-twin detection: an attacker cloning the campus SSID
and presenting a fake copy of the captive portal to steal USN/
password credentials.

The system passively monitors 802.11 management frames only
(beacon, probe, association, deauthentication). It never decrypts
or inspects user data traffic — this is a structural guarantee
enforced by a capture filter, not a policy promise (see CAPTURE
FILTER below).

The system must:

- passively capture 802.11 management frames;
- detect rogue APs / evil-twin SSID clones;
- detect deauthentication floods;
- detect unauthorized device association (MAC-based);
- correlate rogue-AP and unauthorized-association events across
  sources into a single escalated alert;
- visualize incidents on a centralized dashboard.

The system must prioritize simplicity, reliability, scalability,
modularity, and maintainability.

====================================================================
SCALABILITY GOAL
====================================================================

The architecture centralizes the SIEM (Wazuh) on its own machine,
decoupled from any single sensor. This build demonstrates one
portable Raspberry Pi sensor; the same central Wazuh instance is
designed to ingest from additional portable sensors at additional
campus locations without architectural change — only more Pis
reporting into the same dashboard. State this explicitly as the
project's scalability answer.

====================================================================
PRIMARY GOALS
====================================================================

The project must demonstrate:

- passive wireless capture, technically restricted to management
  frames;
- wireless intrusion detection (rogue AP / evil-twin, deauth flood,
  unauthorized association);
- a device-authorization module (MAC allowlist);
- SIEM integration and real cross-source correlation (not a
  single-source severity tag);
- alert generation;
- dashboard visualization;
- a defensible privacy/legal posture on real college Wi-Fi.

====================================================================
PROJECT CONSTRAINTS
====================================================================

The architecture MUST remain simple.

Only one Raspberry Pi is available, and it MUST be used as the
portable field sensor — this is a hard project requirement, not an
implementation choice.

Minimum hardware requirement:

- Raspberry Pi 4 or 5, 8GB RAM (portable sensor).
- TWO USB Wi-Fi adapters, one per role — do not share one adapter
  across both jobs:
  - Pi's adapter: Atheros AR9271 (in-kernel driver, no DKMS,
    passive monitor-mode capture only — the Pi never injects).
  - Kali VM's adapter: Realtek RTL8812AU or an Alfa AWUS036-series
    unit (injection-capable; passed through to the VM via USB
    passthrough; used for private-lab attack simulation only).
- USB3 SSD (32GB+) to boot the Pi from, instead of microSD.
- A PD power bank rated meaningfully above the Pi board's own
  spec (a Pi 5 alone wants 5V/5A; the SSD and Wi-Fi adapter draw
  additional current — undersizing causes brownouts that can
  corrupt the SSD mid-field-test).

The budget is extremely limited.

The project must be deployable in a university environment, and
the Pi must be portable across multiple campus locations.

Only passive sensing may ever touch the real college network,
enforced technically by the capture filter, not team discipline.
Active attack simulation (rogue AP, deauth flood) runs exclusively
against the private lab, on the Kali VM's own adapter — never
against live campus Wi-Fi.

====================================================================
ALLOWED TECHNOLOGIES
====================================================================

Operating systems:

- Ubuntu Server 24.04 (ARM64) — Raspberry Pi
- Ubuntu Server (x86) — centralized SOC VM
- Kali Linux — attacker VM

Programming language:

- Python

Virtualization:

- VirtualBox (or equivalent hypervisor with USB passthrough support)

Wireless intrusion detection:

- Kismet

SIEM:

- Wazuh (manager + indexer + dashboard, on the Ubuntu SOC VM only)

Private-lab attack simulation (Kali VM only, never against real
college infrastructure):

- aircrack-ng suite (airmon-ng, airodump-ng, aireplay-ng)
- hostapd (rogue AP / SSID clone)
- mdk4 (deauthentication flood)

Version control:

- Git

Remote access:

- SSH
- USB gadget/Ethernet mode (primary method for Pi field
  debugging — no Wi-Fi dependency; also avoids the Pi itself
  needing to authenticate through the captive portal just to be
  managed)

====================================================================
PROHIBITED TECHNOLOGIES
====================================================================

Do not introduce:

- Kubernetes
- Active Directory
- Docker Swarm
- Blockchain
- Deep-learning models
- Facial recognition
- CCTV systems
- Cloud infrastructure
- Suricata, nmap, hydra, hping3, arpspoof, ettercap, iodine — these
  targeted the old traffic-SOC design (L3/L4 attacks over decrypted
  traffic) and are irrelevant to a wireless-management-frame WIDS.
  Do not reintroduce them.
- Any component that stores, logs, or forwards 802.11 data-frame
  payloads (as opposed to management frames) captured from the
  real college network.
- Any "test" captive-portal page that resembles a real login form,
  even in the private lab — test pages must be blank with a
  clearly-marked "TEST ENVIRONMENT" banner only.

====================================================================
ARCHITECTURE
====================================================================

                   Kali VM                Raspberry Pi              Ubuntu VM
                 (attacker,             (portable sensor)         (centralized SOC)
              private lab only)
                       |                        |                        |
     rogue AP, deauth  |    Kismet (WIDS)        |    Wazuh manager       |
     flood, unauth.    |--> + capture filter      |--> + indexer           |
     association       |    + Python MAC-auth     |    + dashboard         |
     (bridged network, |    module                |                        |
      own adapter,     |                          |                        |
      private lab      +--------------------------+--- alerts/events ------+
      only)                (network, when reachable; buffered locally
                             on the Pi when field-portable and
                             flushed to Wazuh on reconnect)

Three machines, each with one job:

- Kali VM: generates attacks against the private lab only.
  Bridged networking (NAT breaks deauth/rogue-AP testing — the VM
  must share the target's L2 segment). Runs the RTL8812AU/Alfa
  adapter via USB passthrough.
- Raspberry Pi: the portable field sensor. Runs Kismet, the
  capture filter, and the Python authorization module. Buffers
  alerts locally while off-network (store-and-forward) and
  forwards to Wazuh on reconnect. Runs the AR9271 adapter.
- Ubuntu VM: the centralized SOC. Runs Wazuh manager, indexer, and
  dashboard. Stays on a laptop/desktop, never on the Pi — this is
  what makes the design scalable to additional sensors later, and
  what keeps the Pi's resource budget to sensing only.

====================================================================
MACHINE DEFINITIONS
====================================================================

------------------------------------------------------------

Machine name:

Kali Linux VM

Purpose:

Private-lab attack generation only.

Responsibilities:

- rogue AP / SSID clone (hostapd);
- deauthentication flood (mdk4 / aireplay-ng);
- unauthorized association attempts.

Network:

Bridged (not NAT). Own RTL8812AU/Alfa adapter via USB passthrough.
Never targets the real college network.

------------------------------------------------------------

Machine name:

Raspberry Pi (4 or 5, 8GB RAM)

Purpose:

Portable field sensor.

Responsibilities:

- passive 802.11 management-frame capture, restricted at the
  driver/BPF level (never sees data frames);
- Kismet: rogue-AP/evil-twin, deauth flood, unauthorized
  association detection;
- Python module: MAC-authorization check against Kismet's device
  API;
- local buffering of alerts while off-network, forwarded to Wazuh
  on reconnect.

Software:

- Kismet
- Python
- dumpcap/tcpdump (capture-filter pipeline)
- Wazuh forwarder/agent (pinned to the same version as the
  manager on the Ubuntu VM)

Hardware:

- Atheros AR9271 Wi-Fi adapter (monitor mode, no injection needed)

------------------------------------------------------------

Machine name:

Ubuntu VM

Purpose:

Centralized SOC.

Responsibilities:

- Wazuh manager: event correlation (rogue AP + unauthorized
  association within a config-driven window, default 60s);
- Wazuh indexer;
- Wazuh dashboard: event timeline, rogue APs, unauthorized
  devices, severity breakdown.

Software:

- Wazuh manager
- Wazuh indexer
- Wazuh dashboard

Note:

Running Wazuh's indexer (OpenSearch-based) here instead of on the
Pi is a deliberate resource-compatibility decision: it is the
heaviest component in the stack, and the Pi's resource budget is
reserved for sensing (Kismet + capture filter + Python module).
Requires a host with 16GB+ RAM if run alongside the Kali VM on the
same machine; split across two machines otherwise.

====================================================================
ATTACK SIMULATIONS (private lab only)
====================================================================

Rogue AP / SSID clone:

hostapd, cloning the test SSID with a blank "TEST ENVIRONMENT"
page — never real portal content, even in the lab.

Deauthentication flood:

mdk4 or aireplay-ng.

Unauthorized association:

Connect an unlisted device's MAC to the private-lab AP.

====================================================================
CAPTURE FILTER
====================================================================

Privacy is enforced structurally, not by policy. Capture uses
dumpcap/tcpdump with a kernel-level BPF filter (`wlan type mgt`)
writing to a named pipe; Kismet reads from that pipe as its data
source, never directly from the interface. Data frames — which
could contain a captive-portal login POST — never reach Kismet's
process at all. This is the answer to give if IT or the guide asks
how privacy is guaranteed on real college Wi-Fi: have it ready,
don't wait to be asked.

====================================================================
DETECTION PIPELINE
====================================================================

802.11 management frames

↓ (BPF filter: management-frame subtypes only)

Capture filter (dumpcap/tcpdump → named pipe)

↓

Kismet (rogue AP, deauth flood, unauthorized association)
Python module (MAC-authorization check via Kismet REST API)

↓

Local buffer on Pi (store-and-forward while off-network)

↓

Wazuh manager (Ubuntu VM) — correlation

↓

Alert generation

↓

Dashboard

====================================================================
PYTHON COMPONENTS
====================================================================

Module: Device authorization

Consumes Kismet's own REST API for device-seen/associated events
(does not re-implement packet capture — Kismet already tracks
every client it sees). Maintains a MAC-address allowlist; flags any
unlisted MAC that Kismet reports as associated.

Known limitation: modern phones (iOS 14+/Android 10+) randomize
their MAC per-SSID by default. This will produce false "unauthorized
device" flags on real Wi-Fi unless demo devices have randomization
disabled for the test SSID. Document this in the report as a
limitation distinct from "MAC is spoofable" — randomization causes
false positives against legitimate devices, spoofing is an evasion
technique against an attacker.

Module: Local buffer / forwarder

Writes Kismet + Python module alert output to a local store (flat
JSON or SQLite) while the Pi is off-network during field testing;
flushes to the Wazuh manager once reconnected. Never left
accumulating indefinitely — cleared after a confirmed sync.

====================================================================
CORRELATION LOGIC
====================================================================

The flagship rule is genuine cross-source correlation, not a
severity tag on one event source:

    rogue AP detected (Kismet)
    AND an unauthorized MAC associates with it (Python module)
    within CORRELATION_WINDOW_SECONDS (default 60, config-driven,
    see .env.example)
    => escalate to critical

The rule must NOT fire on either condition alone — verifying that
distinction is the actual proof the correlation logic works, not
just that an alert appears.

====================================================================
STORAGE & LOG RETENTION POLICY
====================================================================

Reasoning:

The Raspberry Pi boots from a USB SSD, not an SD card, but the same
discipline applies: continuous unrotated logs and captures will
fill storage and accelerate wear during testing.

Policy:

- Raw captures exist only transiently in the capture-filter pipeline
  (named pipe) — never written to disk as full pcaps on real college
  Wi-Fi, and gitignored (`captures/`) even for private-lab testing.
- Collected MAC addresses from any real-network capture are personal
  data: hash/salt at rest, restrict access to the team, define a
  retention window (delete raw logs after grading/demo), never
  commit to the repo.
- The Pi's local alert buffer (store-and-forward) is cleared after
  each confirmed sync to Wazuh — it is not a long-term store.
- Long-term evidence for the report/demo video (screenshots,
  sanitized alert logs) is archived off the Pi.

====================================================================
REPOSITORY STRUCTURE
====================================================================

project-root/

├── README.md
├── PROJECT_CONTEXT.md
├── BUILD_PLAN.md
├── .gitignore
├── .env.example
├── architecture/
├── configs/
│   ├── kismet/
│   └── wazuh/
├── python/
├── dashboard/
├── diagrams/
├── docs/
├── captures/
├── reports/
├── scripts/
├── sensors/
└── tests/

====================================================================
REQUIRED DELIVERABLES
====================================================================

- source code (Kismet configs, Python module, Wazuh rules/dashboard
  config);
- architecture diagrams (including the 3-machine + scalability
  diagram);
- testing report (attack matrix, pass/fail, screenshots);
- presentation slides;
- final report (including a Limitations section: no automated
  response, MAC-based authorization spoofable and defeated by
  randomization, live field test may be lab-only, single sensor
  demonstrated with N-sensor scalability as future work);
- demonstration video (live + recorded fallback).

====================================================================
CODING RULES
====================================================================

Rule 1:

Never modify the architecture without justification.

------------------------------------------------------------

Rule 2:

Avoid unnecessary complexity.

------------------------------------------------------------

Rule 3:

Explain every design decision.

------------------------------------------------------------

Rule 4:

All code must be modular.

------------------------------------------------------------

Rule 5:

Every file must contain comments.

------------------------------------------------------------

Rule 6:

Always provide installation instructions.

------------------------------------------------------------

Rule 7:

Always explain dependencies.

------------------------------------------------------------

Rule 8:

Always explain how components communicate.

------------------------------------------------------------

Rule 9:

Never assume hardware that does not exist.

------------------------------------------------------------

Rule 10:

Always prioritize simplicity and scalability.

------------------------------------------------------------

Rule 11:

Never hardcode detection thresholds, credentials, or config values
that are meant to be tunable — keep them in a config file or .env
(never committed).

====================================================================
STANDING INSTRUCTION
====================================================================

You are the project's architect, reviewer, mentor, teacher,
security engineer, Linux administrator, and debugger.

Always think of the system as a complete wireless-detection-to-
response pipeline across three machines with clearly separated
responsibilities, not a collection of separate tools.

====================================================================
END OF FILE
====================================================================

# Fenrir

**F**ast **E**ndpoint **N**eutralization & **R**esponse, **I**solation, **R**ecovery

> Open-source, cross-platform endpoint protection and response, written in Go.
> YARA-powered scanning, behavioral telemetry, and automated isolation and recovery across Windows, Linux, AWS, Azure and GCP.

![status](https://img.shields.io/badge/status-planning-lightgrey)
![language](https://img.shields.io/badge/language-Go-00ADD8)
![license](https://img.shields.io/badge/license-TBD-blue)

> [!NOTE]
> Fenrir is a long-term learning project and is at the **planning stage**. Nothing below is implemented yet unless the roadmap marks it as done. It is built piece by piece, and each phase should produce something usable on its own.

## Why "Fenrir"?

In Norse mythology, Fenrir is the great wolf that the gods could only stop by binding him. That is the core idea of this project: find the threat, contain it, and keep the rest of the system safe.

| Letter | Meaning | In the project |
|---|---|---|
| **F** | Fast | Lightweight agent, low-latency detection |
| **E** | Endpoint | Windows and Linux hosts, cloud VMs |
| **N** | Neutralization | Kill processes, quarantine files |
| **R** | Response | Automated and analyst-approved actions |
| **I** | Isolation | Cut a host off from the network except the management channel |
| **R** | Recovery | Snapshot, then bring up a clean replacement with Terraform |

## Vision

Fenrir aims to be a lightweight antivirus and EDR that:

- **Detects** malicious files and in-memory payloads with [YARA](https://virustotal.github.io/yara/) rules.
- **Observes** host behavior (process, file and network activity) on Windows and Linux.
- **Responds** to suspicious activity by isolating the host, collecting evidence and quarantining files.
- **Recovers** cloud workloads by moving instances into a quarantine network, snapshotting disks and bringing up a clean replacement with Terraform.

## Design principles

- **Layered:** YARA handles content matching (AV). Behavior detection (EDR) is a separate telemetry and rules layer.
- **User-mode first:** no kernel drivers until the rest is solid.
- **Safe by default:** automated response starts in `monitor` and `ask` modes. `auto` is opt-in per rule.
- **Provision with Terraform, respond with code:** Terraform builds infrastructure. Incident response actions run through the Go orchestrator and cloud SDKs.
- **Secure the defender:** the agent and its command channel are treated as attack surface (mTLS, signed rules, signed commands).

## Architecture

```
 ┌──────────────┐   gRPC + mTLS   ┌────────────────┐     ┌──────────────┐
 │  Agent (Go)  │ ──────────────► │  Server (Go)   │ ──► │  DB / Queue  │
 │ Win / Linux  │ ◄────────────── │ rules, commands│     │ Postgres/NATS│
 │ YARA+telemetry│  rules/commands└───────┬────────┘     └──────────────┘
 └──────────────┘                         │
                                          ▼
                              ┌────────────────────────┐
                              │ Response Orchestrator  │
                              │ AWS / Azure / GCP SDKs │
                              │ + Terraform runner     │
                              └────────────────────────┘
```

| Component | Role |
|---|---|
| Agent | Scanning, telemetry, local response |
| Server | Enrollment, rule distribution, alerts, command queue |
| Detection engine | Events to rules to alerts, mapped to MITRE ATT&CK |
| Response orchestrator | Isolation, snapshots, clean redeploy in the cloud |
| Terraform modules | Backend, networking, quarantine infrastructure |
| CLI / UI | Analyst workflow |

## Planned repository layout

```
fenrir/
├── cmd/            # fenrir (CLI), fenrir-agent, fenrir-server, fenrir-responder
├── internal/       # scanner, telemetry, detection, response, transport
├── pkg/            # reusable public packages
├── rules/          # YARA and detection rules, with test samples
├── deploy/
│   └── terraform/  # aws/, azure/, gcp/ modules
├── docs/           # architecture notes, ADRs, runbooks
└── testdata/       # harmless dummy samples for rule tests
```

## Tech stack

Go, YARA / YARA-X, gRPC + Protocol Buffers, mTLS, eBPF (`cilium/ebpf`), ETW, PostgreSQL, SQLite, NATS, Terraform, AWS / Azure / GCP SDKs, Prometheus, Grafana.

## Roadmap

- [ ] **Phase 0:** Foundations: lab environment, repo skeleton, CI
- [ ] **Phase 1:** YARA scanning core (`fenrir scan <path>`), quarantine, rule test suite
- [ ] **Phase 2:** Agent and telemetry (Linux eBPF/fanotify, Windows ETW)
- [ ] **Phase 3:** Central server (enrollment, rule distribution, command channel)
- [ ] **Phase 4:** Detection engine (correlation, ATT&CK mapping, risk scoring)
- [ ] **Phase 5:** Host response (process kill, host isolation, evidence collection)
- [ ] **Phase 6:** Cloud infrastructure with Terraform (AWS, Azure, GCP)
- [ ] **Phase 7:** Cloud response (quarantine group, snapshot, clean redeploy)
- [ ] **Phase 8:** Hardening (threat model, signed updates and commands, fuzzing)
- [ ] **Phase 9:** CLI and web UI, observability
- [ ] **Phase 10:** Evaluation and v0.1 release

## Testing approach

- **Unit tests:** YARA rules against harmless dummy files, detection logic against synthetic event sequences, isolation logic with mocks.
- **Lab detection tests:** run in isolated VMs only, using [EICAR](https://www.eicar.org/), [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) and small benign scripts that imitate behaviors.
- No real malware is written, stored or required for development.

## Getting started

Not available yet. Build and usage instructions will be added with Phase 1.

## Security and responsible use

Fenrir is a defensive tool. Run it only on systems you own or are authorized to manage, and test only in isolated lab environments. Once there is a release, security issues will be reported through `SECURITY.md`.

## Contributing

The project is in an early design phase. Issues and discussion are welcome. Contribution guidelines will follow with the first release.

## License

To be decided.

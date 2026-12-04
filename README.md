# NoWayOS Log Vault

**No way to rewrite the past.**

> Part of NoWayOS: no way to exploit what was never built in.

When an intruder gets in, the logs are the first thing they clean up. Central
log servers are general-purpose machines, with administrators, shells and
remote access, so whoever controls them controls the record. In power, water
and transport networks, that record is often what matters most after an
incident: what happened, in what order, and who did it.

Log Vault is a log appliance built on
[NoWayOS](https://github.com/NoWayOS/nowayos), the Single Purpose OS. Systems
send it their logs. It chains every entry to the one before, signs the chain
at regular intervals with its own key and the time, and keeps everything in
storage that can only be added to. It has no command to edit an entry and none
to delete one. Change a single byte of anything it holds, and the chain shows
it to anyone, on any computer, with the open verifier.

Log Vault is at the design stage. This repository is where it is being built,
and nothing here runs yet.

## The design

```text
 syslog ──▶ network ──▶ intake ──▶ chain ──▶ append-only storage
                       (parser)      │
                                     ▼
                     key: signs a checkpoint (chain head + time) ──▶ a copy kept elsewhere
```

- **Hostile input stays in one place.** Every message is parsed in an intake
  compartment that holds no key and no storage. Malformed and oversized
  messages are refused and counted. The parser is fuzzed, and its bounds are
  proved with Kani.
- **Every entry chained.** Each entry is hashed together with the chain so
  far, so changing, removing or reordering any one of them breaks every link
  after it.
- **Signed checkpoints.** At a fixed interval, a key compartment signs the
  chain's head with the time. A copy of each checkpoint goes to a second
  address, so a vault that is wiped or swapped shows too.
- **Append-only because nothing else exists.** The storage compartment offers
  the chain no rewrite and no erase. It is not a setting someone can change:
  the operation is not there.
- **Proof for anyone.** Export any range of entries with its checkpoints. The
  verifier, an open command-line tool, passes an untouched export and names
  the first entry that differs in one that is not.
- **At home behind a data diode.** On the receiving side of a one-way link,
  logs arrive and nothing in the vault can reach back.

Syslog arrives in its standard format (RFC 5424) over UDP and TCP, with TLS to
follow.

## What it is not

- **Tamper-evident, not tamper-proof.** Someone holding the device can destroy
  it or its storage. What they cannot do unseen is change an entry once its
  checkpoint has left the vault.
- **Not a SIEM.** No search, dashboards or alerting: it keeps the record, and
  your other tools read the export.
- **Not a lie detector.** Entries are what the senders said, kept unchanged. A
  sender that was already compromised can still send false entries; it cannot
  take back the true ones.

## Built on NoWayOS

Already in NoWayOS:

- an Ethernet driver and a network stack with TCP, which on the Raspberry Pi 5
  takes a DHCP lease and answers pings;
- a clock compartment that keeps wall-clock time, never earlier than the
  image's own build time;
- compartments that restart cleanly after a fault.

Coming to NoWayOS for the vault: UDP, signing inside a key compartment, the
Raspberry Pi 5's SD card driver, and storage that can only be appended to.

## First steps

1. Syslog in, in QEMU, parsed in a compartment of its own.
2. The hash chain and signed checkpoints, in a small published format.
3. Append-only storage, the export, and the verifier.
4. On a Raspberry Pi 5: a real machine's logs kept on the SD card, through a
   power cut.

## Licence

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT licence](LICENSE-MIT), at your option. Contributions are licensed the
same way.

Security problems: see NoWayOS's
[SECURITY.md](https://github.com/NoWayOS/nowayos/blob/main/SECURITY.md).

NoWayOS is sponsored by Adappt.ai.

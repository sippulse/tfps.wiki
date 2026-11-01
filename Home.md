# TFPS documentation

TFPS is an open-source **Telephony Fraud Prevention System** for Linux SIP networks. It
observes SIP directly from the wire and places condemned IPv4 sources in an XDP map, so
their following packets are dropped before they reach `sngrep`, `tcpdump`, netfilter, or
the softswitch.

> This is not the discontinued hosted TFPS product previously documented here. The current
> project is a small, self-hosted Rust application. There are no accounts, subscription
> plans, hosted REST checks, or cloud dependencies.

## What works today

The default **prevention** layer detects and enforces against:

- known scanner user-agents and scanner identities;
- injection patterns in SIP URIs;
- registration scans across many distinct extensions;
- repeated rejected digest credentials;
- authenticated-request floods when the server sends no challenges; and
- addresses from APIBAN, when configured.

The optional `--behavioural` layer looks for international revenue-share fraud from a
compromised downstream PBX: new dialling prefixes, new destination ranges, floods of
`404`/`403` answers while the attacker hunts for premium-rate numbers, and volume spikes. It
is **experimental**. It learns for 30 days by default, then reports its verdicts; with
`--enforce-behavioural` it also drops the source at XDP. The forged SIP `603` is not
implemented.

**Current release: [v0.3.1](https://github.com/sippulse/tfps/releases/tag/v0.3.1).**

## Start here

1. Follow [Installation](Installation) and begin in observe-only mode.
2. Set the deployment-specific values in [Configuration](Configuration), especially
   `ignoreip` and the dial plan.
3. Use [Operations](Operations) to verify traffic, blocks, and blind spots.
4. Read [Architecture and detection](Architecture-and-detection) to audit how packets become
   decisions.
5. Read [Limitations and FAQ](Limitations-and-FAQ) before production use.

The [project website](https://tfps.co) is the short introduction. The
[repository README](https://github.com/sippulse/tfps) is the canonical feature overview.

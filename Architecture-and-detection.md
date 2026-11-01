# Architecture and detection

TFPS sits outside the SIP transaction path. It captures IPv4 packets with `AF_PACKET`,
classifies SIP in userspace, and writes condemned addresses to an XDP map.

```text
NIC → driver → XDP ← condemned sources are dropped here
                 ↓
              skb → packet capture → netfilter → softswitch
```

A packet dropped at XDP does not reach the later libpcap tap used by `sngrep`, `tcpdump`,
and `tshark`. TFPS does not bind UDP 5060 and does not require softswitch logs.

## Prevention pipeline

The inexpensive gates run first: IPv4/UDP decoding, configured SIP port, and SIP shape.
Perimeter detectors then evaluate scanner user-agents, suspicious identities and URIs,
registration enumeration, and authentication outcomes.

A normal digest challenge is not a failure. TFPS counts a rejected credential only when a
request carrying `Authorization` or `Proxy-Authorization` receives another `401` or `407`.
Requests and responses are correlated by Via branch, with Call-ID and CSeq as fallback, and
retransmissions count once.

The detailed, code-ordered account is in
[`DETECTION.md`](https://github.com/sippulse/tfps/blob/master/DETECTION.md).

## Behavioural layer

When explicitly enabled, TFPS classifies international attempts using the source peer's dial
plan. Sequential detectors fuse four kinds of evidence:

- **dialling prefixes** the source has never used;
- **destination ranges** the source has never called;
- **call completion**: international calls that fail, weighted by how they fail; and
- **volume** relative to the source's own history.

Benign rates are learned from the deployment rather than configured as traffic thresholds.

### Number discovery (404/403)

A compromised PBX hunting for premium-rate numbers dials many invalid international numbers
and collects `404` (no such number) and `403` (refused) answers. Since v0.3.1 these weigh
roughly twice as much as other failures:

| answer | counts as evidence when |
|---|---|
| `404`, `410`, `484`, `485`, `604` | the range **or** the number is new to the source |
| `403` | the range is new to the source |
| other 4xx–6xx | the range is new to the source, at the normal weight |
| `480`, `486`, `487`, `600`, `603` (busy, no answer) | never; they also do not reset the run |
| `2xx` | never; a completed call resets the run |

Redialling one dead number does not count, so a switch that answers `404` for a missing
route does not condemn a customer retrying the same call.

### Enforcement

This layer is experimental. After the learning window, verdicts are reported as
`BLOCK (report-only, not enforced)`. With `--enforce-behavioural` (or
`"enforce_behavioural": true`) the source is written into XDP for `block_ttl` and logged as
`BLOCKED ... reason=behavioural`. Returning a forged SIP `603` is not implemented.

Read the rationale and references in
[`docs/anomaly-detection.md`](https://github.com/sippulse/tfps/blob/master/docs/anomaly-detection.md).

## Design sources

- [`SPEC.md`](https://github.com/sippulse/tfps/blob/master/SPEC.md) — architecture decisions;
- [`CONTEXT.md`](https://github.com/sippulse/tfps/blob/master/CONTEXT.md) — normative project
  vocabulary; and
- [`DETECTION.md`](https://github.com/sippulse/tfps/blob/master/DETECTION.md) — packet path,
  tests, counters, and worked examples.


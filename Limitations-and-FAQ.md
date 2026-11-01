# Limitations and FAQ

## Known limitations

| Not handled | Consequence |
|---|---|
| SIP over TLS payloads | Encrypted SIP content cannot be classified. A source condemned by IP can still be dropped. |
| SIP over TCP detection | TCP application reassembly is not implemented. Enforcement of an already-condemned source covers configured TCP SIP ports. |
| IPv6 | Capture currently handles IPv4 only. IPv6 traffic is counted and warned about. |
| SIP-level behavioural reject | Behavioural verdicts are reported, and with `--enforce-behavioural` the source is dropped at XDP; the forged SIP `603` is not implemented. |
| First 30 days | The behavioural layer learns and reports `WOULD BLOCK`; perimeter prevention stays active. |
| Low-and-slow imitation | An attacker closely matching a legitimate low-volume profile may not be distinguishable on the wire. |
| Broad international profiles | Novelty becomes less useful for peers already calling most countries. |
| Dialers behind a dead route | A legitimate dialer calling many distinct numbers while its route answers `404` to everything looks like number discovery. Exempt it with `ignoreip` or keep behavioural verdicts report-only. |

TFPS is one layer of SIP defense. It does not replace network segmentation, strong unique
credentials, outbound permissions, softswitch rate limits, billing alarms, patch management,
or an incident-response plan.

## FAQ

### Does TFPS replace fail2ban?

For the SIP attacks it recognizes, it performs the perimeter job earlier—from packets rather
than delayed or incomplete logs. Keep other fail2ban jails protecting SSH, web applications,
and services TFPS does not inspect.

### Does it block legitimate digest challenges?

No. The first unauthenticated `REGISTER → 401` exchange is normal and ignored. A failed
authentication is a credential-bearing request rejected with another `401` or `407`.

### Will it conflict with port 5060?

No. Capture uses `AF_PACKET`; TFPS does not bind the softswitch's UDP socket.

### Can I observe without blocking?

Yes. Run with `--no-enforce`. Do not use `ignoreip: ["0.0.0.0/0"]`; that configuration is
rejected so global observation cannot be mistaken for an exemption list.

### Is behavioural fraud prevention production-ready?

Not yet. It is opt-in and experimental, and it reports its verdicts by default. Enforcing
them at XDP is a second opt-in, `--enforce-behavioural`; read the `WOULD BLOCK`/`BLOCK`
lines and `tfps_ctl stats` calibration on your own traffic before turning it on. The default
perimeter prevention layer is the production feature.


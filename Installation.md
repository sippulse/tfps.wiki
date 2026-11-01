# Installation

One line, on the machine that runs your SIP service:

```sh
curl -fsSL https://tfps.co/install.sh | sh
```

It asks for `sudo` if you are not root. The installer checks the host, installs the XDP
build tools when missing, downloads the latest release (verified against its SHA-256),
compiles the XDP program against the running kernel, installs `tfps` and `tfps_ctl`, and
starts the systemd service. Run the same line again to upgrade; an existing
`/etc/tfps/config.json` is never overwritten.

TFPS does not bind a SIP port, so it can run beside a PBX, proxy, or SBC.

## Requirements

- Linux x86_64, kernel **5.15 or newer with BTF** (`/sys/kernel/btf/vmlinux` exists);
- systemd and root; and
- `clang`, `bpftool`, and the libbpf headers, which the installer adds on Debian, Ubuntu,
  and Fedora.

Tested on Debian 12, Debian 13, and Ubuntu 24.04.

## Pinning a version

```sh
curl -fsSL https://tfps.co/install.sh | TFPS_VERSION=v0.3.1 sh
```

`TFPS_VERSION` takes a tag from the
[releases page](https://github.com/sippulse/tfps/releases); the default is `latest`. For
hosts without Internet access, pass a release tarball with `TFPS_TARBALL=/path/or/url`.

## Safe first run

Add trusted carriers, gateways, and management networks to `ignoreip` (see
[Configuration](Configuration)), then observe without enforcement through a systemd drop-in:

```sh
systemctl edit tfps
```

```ini
[Service]
ExecStart=
ExecStart=/usr/local/bin/tfps --no-enforce
```

Every verdict is still printed, as `WOULD BLOCK`. Confirm that TFPS sees the intended
interface and SIP port and review its classifications, then remove the drop-in to enforce.
Keep behavioural detection off initially; it is not needed for perimeter prevention.

```sh
journalctl -u tfps -f
sudo tfps_ctl status
sudo tfps_ctl stats
```

## Building from source

```sh
git clone https://github.com/sippulse/tfps.git
cd tfps
sudo ./packaging/install.sh
```

From a checkout the installer uses already-built static binaries, or builds them first.
[`INSTALL.md`](https://github.com/sippulse/tfps/blob/master/INSTALL.md) covers every option,
air-gapped installs, and uninstalling.

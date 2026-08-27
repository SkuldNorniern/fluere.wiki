# Installation

Fluere needs a packet capture library from the system, and permission to use it.
Both are per-platform; the build itself is the same everywhere.

## Requirements

- Rust 1.85 or newer. Fluere is on the 2024 edition, so an older toolchain will
  not build it. `rustup update` if `cargo build` complains about the edition.
- A packet capture library: libpcap on Linux and macOS, Npcap on Windows.

## Building from source

The current release depends on [paccel](https://github.com/SkuldNorniern/paccel)
from git, so build from the repository rather than `cargo install`:

```sh
git clone https://github.com/SkuldNorniern/fluere.git
cd fluere
cargo build --release
```

The binary lands in `target/release/fluere`.

`cargo install fluere` installs the last release published to crates.io, which
is older than this documentation describes.

## Linux

Install libpcap and its headers:

```sh
sudo apt install libpcap-dev        # Debian, Ubuntu
sudo dnf install libpcap-devel      # Fedora, RHEL
sudo pacman -S libpcap              # Arch
```

Capturing from an interface needs privileges. Either run under `sudo`, or grant
the binary the capabilities it needs and skip sudo entirely:

```sh
sudo setcap cap_net_raw,cap_net_admin=eip target/release/fluere
```

Reading a pcap file needs no privileges at all.

Under `sudo`, Fluere reads the invoking user's config and plugin cache rather
than root's. See [Configuration](Configuration).

## macOS

libpcap ships with the system, so there is nothing to install for it.

```sh
brew tap SkuldNorniern/fluere
brew install fluere
```

The tap installs the last published release. For the current source, build as
above.

Capturing needs `sudo`, or read access to the `/dev/bpf*` devices.

## Windows

Install [Npcap](https://nmap.org/npcap/) in WinPcap-compatible mode — Fluere
links against the WinPcap-compatible API, and an Npcap installed without that
option will not be found.

Then build from source as above, or take a build from the
[Releases page](https://github.com/SkuldNorniern/fluere/releases).

Capturing needs an administrator command prompt.

## Checking it works

```sh
fluere devices
```

This lists the interfaces Fluere can see. An empty list, or a permissions
error, means the capture library or the privileges are not in place yet — see
[Troubleshooting](Troubleshooting).

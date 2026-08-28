# Troubleshooting

## Installation

### libpcap or Npcap not found

**Symptoms**: The build or the binary cannot find the capture library.

**Solution**: Install libpcap on Linux and macOS, or Npcap on Windows. Npcap
must be installed in WinPcap-compatible mode; fluere links against that API and
will not find an Npcap installed without it. See
[Installation](Installation).

## Running

### Interface not found

**Symptoms**: fluere reports that the named interface does not exist.

**Solution**: `fluere devices` lists what it can see. Note that the list itself
is empty without capture privileges, so an empty list is a permissions problem
rather than a missing interface.

### Permission denied

**Symptoms**: Opening the interface fails with a permissions error.

**Solution**: Run under `sudo` on Linux and macOS, or from an administrator
prompt on Windows. On Linux you can skip sudo entirely with
`sudo setcap cap_net_raw,cap_net_admin=eip ./fluere`. Reading a pcap file needs
no privileges at all.

## Captures

### Nothing captured

**Symptoms**: fluere runs without complaint and writes an empty CSV.

**Solution**: Check the interface is the one carrying traffic, and that
`--duration` is long enough to see any. A flow is only written once it ends or
the capture does, so a short run on a quiet link legitimately produces nothing.

### Mid-stream TCP flows are missing counters from before the capture started

**Symptoms**: A flow appears in the output CSV with `start_state=midstream`, but `packets`/`frame_octets` look low compared to what Wireshark shows for the full conversation.

**Cause**: The capture started after the connection's SYN (rotated capture, capture-filter started late, etc.), so fluere only counts packets it actually saw. These flows are opened and counted, and flagged `start_state=midstream` so they can be told apart from flows that saw the full handshake. See [Format](Format#capture-context).

**Solution**: Capture from before the connection starts if you need a complete count. If you're on a version before 0.4.0, upgrade — mid-stream TCP traffic isn't dropped anymore.

### Wrong or empty addresses on non-Ethernet captures

**Symptoms**: `0.0.0.0` source/destination addresses in the output for a pcap taken on a "any"/cooked interface or a raw-IP tunnel interface.

**Solution**: Update. Fluere reads the capture's own link type now instead of
assuming Ethernet, which covers Ethernet, Linux SLL and raw IP in both the
modern and legacy DLT numbering. If it persists, the capture probably uses a
link type fluere does not recognise; open an issue with the `capinfos` output
for the file.

### Plugins do nothing under sudo

**Symptoms**: Plugins run for `fluere convert` but not for `sudo fluere capture`,
or the log says a configured plugin was not found.

**Cause**: Older versions looked for the config under root's home when run with
`sudo`, which is not where you edited it.

**Solution**: Update. Fluere now resolves the invoking user's home from the
passwd database and reads their config and plugin cache. If it persists, run
with `-v 3` and check which path the startup log reports.

### A config change had no effect

**Symptoms**: Edits to `fluere.toml` are ignored.

**Cause**: `fluere.tav` takes precedence, and a fresh install writes one. If
both exist, the `.toml` is never read.

**Solution**: Edit the `.tav`, or delete it to fall back to the `.toml`. See
[Configuration](Configuration).

### One flow where two were expected, or the reverse

**Symptoms**: Traffic between the same pair of addresses appears split across
several records, or unrelated traffic is merged into one.

**Cause**: A flow is keyed on more than addresses and ports. Traffic on a
different VLAN, tunnel, GRE key, MPLS label, PPPoE session or IPsec SPI is a
different flow by design, because separate segments reuse the same private
ranges.

**Solution**: Check the `vlan`, `encap`, `tunnel_id` and `spi` columns — they
say what separated the records. Going the other way, a QUIC connection that
changed address stays one flow, with the new endpoints in `paths`. See
[Format](Format#what-separated-this-flow).

### Byte counts do not match Wireshark

**Symptoms**: `frame_octets` differs from what Wireshark reports for the same
conversation.

**Cause**: Fluere counts each packet's wire length, including link-layer and
tunnel framing. Wireshark columns often show an IP or payload length instead.
Truncation by a short snaplen does not reduce the count, because the wire length
is in the capture header regardless.

**Solution**: Compare against Wireshark's frame length, not the payload length.

### A capture ignored --duration

**Symptoms**: On a quiet interface, fluere ran well past the duration it was
given.

**Cause**: Before 0.8 the duration was only checked after a packet arrived and
parsed, so nothing arriving meant nothing to check it against.

**Solution**: Update. The duration is checked before each read now, and the
read waits 250 ms at a time.

### A conversion produced partial output and said it succeeded

**Symptoms**: A CSV with fewer flows than the capture holds, exit status 0.

**Cause**: Before 0.8 any read error was read as end of file, so a damaged or
truncated capture ended the conversion quietly.

**Solution**: Update. A read failure is now reported and the exit status is
non-zero. `capinfos` on the file will usually say what is wrong with it.

## If none of that helps

Run again with `-v 3`. The trace log says which linktype the capture reported,
which config file was read, and which plugin failed, which is usually enough to
tell whether the problem is fluere or the capture.

Then check the [issue tracker](https://github.com/SkuldNorniern/fluere/issues),
and open one if it is not already there. A pcap that reproduces it is worth more
than a description; `capinfos` output on the file helps too.
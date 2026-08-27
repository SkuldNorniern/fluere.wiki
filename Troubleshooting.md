# Troubleshooting

Encountering issues while using Fluere? This troubleshooting guide is here to help you diagnose and resolve common problems. Here are some potential issues and how to fix them:

## 1. Installation Issues

### Issue: libpcap/npcap not found
**Symptoms**: Error messages indicating that the libpcap (Linux/macOS) or npcap (Windows) library is not found during installation.

**Solution**: Ensure that you have installed libpcap (for Linux and macOS) or npcap (for Windows) in winpcap compatible mode. Refer to the [Installation Guide](Installation) for detailed instructions.

## 2. Runtime Issues

### Issue: Network Interface Not Found
**Symptoms**: Error messages indicating that the specified network interface cannot be found.

**Solution**: Run `fluere devices` to list all available network interfaces and ensure that you are using the correct interface name.

### Issue: Permission Denied
**Symptoms**: Error messages indicating insufficient permissions to capture packets on the network interface.

**Solution**: Run the Fluere command with elevated privileges (using `sudo` on Linux/macOS or running the command prompt as an administrator on Windows).

## 3. Capture Issues

### Issue: No Data Captured
**Symptoms**: The tool runs without errors, but no data is captured.

**Solution**: Ensure that the network interface is active and that the capture duration (`-d` or `--duration`) is set to a sufficient time to capture data. You might also want to check the network traffic to ensure there is data to capture.

### Issue: Mid-stream TCP flows are missing counters from before the capture started
**Symptoms**: A flow appears in the output CSV with `start_state=midstream`, but `packets`/`frame_octets` look low compared to what Wireshark shows for the full conversation.

**Cause**: The capture started after the connection's SYN (rotated capture, capture-filter started late, etc.), so fluere only counts packets it actually saw. These flows are opened and counted, and flagged `start_state=midstream` so they can be told apart from flows that saw the full handshake. See [Format](Format#capture-context).

**Solution**: Capture from before the connection starts if you need a complete count. If you're on a version before 0.4.0, upgrade — mid-stream TCP traffic isn't dropped anymore.

### Issue: Wrong/empty addresses on non-Ethernet captures
**Symptoms**: `0.0.0.0` source/destination addresses in the output for a pcap taken on a "any"/cooked interface or a raw-IP tunnel interface.

**Solution**: Update to the latest Fluere — linktype-aware parsing (added mid-2026) fixes this for Ethernet, Linux SLL, and raw-IP (both modern and legacy DLT numbering) captures. If it persists, the capture may use an unrecognized linktype; open an issue with `capinfos <file>` output.

### Issue: Plugins do nothing under sudo

**Symptoms**: Plugins run for `fluere convert` but not for `sudo fluere capture`,
or the log says a configured plugin was not found.

**Cause**: Older versions looked for the config under root's home when run with
`sudo`, which is not where you edited it.

**Solution**: Update. Fluere now resolves the invoking user's home from the
passwd database and reads their config and plugin cache. If it persists, run
with `-v 3` and check which path the startup log reports.

### Issue: A config change had no effect

**Symptoms**: Edits to `fluere.toml` are ignored.

**Cause**: `fluere.tav` takes precedence, and a fresh install writes one. If
both exist, the `.toml` is never read.

**Solution**: Edit the `.tav`, or delete it to fall back to the `.toml`. See
[Configuration](Configuration).

### Issue: One flow where two were expected, or the reverse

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

### Issue: Byte counts do not match Wireshark

**Symptoms**: `frame_octets` differs from what Wireshark reports for the same
conversation.

**Cause**: Fluere counts each packet's wire length, including link-layer and
tunnel framing. Wireshark columns often show an IP or payload length instead.
Truncation by a short snaplen does not reduce the count, because the wire length
is in the capture header regardless.

**Solution**: Compare against Wireshark's frame length, not the payload length.

## 4. General Troubleshooting Tips

- **Check the Command Syntax**: Ensure that you are using the correct command syntax and options. Refer to the [Usage Guide](Usage) for detailed information on command-line options and examples.

- **Consult the Documentation**: Refer to the project's README and wiki for detailed information and guidance.

- **Update to the Latest Version**: Ensure that you are using the latest version of Fluere to benefit from the latest features and bug fixes.

- **Check for Known Issues**: Review the [GitHub Issues](https://github.com/SkuldNorniern/fluere/issues) page to see if your problem is a known issue and if any solutions or workarounds have been posted.

## 5. Getting Help

If you've tried the above solutions and still can't resolve your issue, we're here to help! Please [contact us](https://github.com/SkuldNorniern/fluere/wiki#support-and-contact) with a detailed description of your problem, including any error messages you may have received.
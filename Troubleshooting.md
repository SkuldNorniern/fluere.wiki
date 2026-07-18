# Troubleshooting

Encountering issues while using Fluere? This troubleshooting guide is here to help you diagnose and resolve common problems. Here are some potential issues and how to fix them:

## 1. Installation Issues

### Issue: libpcap/npcap not found
**Symptoms**: Error messages indicating that the libpcap (Linux/macOS) or npcap (Windows) library is not found during installation.

**Solution**: Ensure that you have installed libpcap (for Linux and macOS) or npcap (for Windows) in winpcap compatible mode. Refer to the [Installation Guide](Installation) for detailed instructions.

## 2. Runtime Issues

### Issue: Network Interface Not Found
**Symptoms**: Error messages indicating that the specified network interface cannot be found.

**Solution**: Use the `-l` or `--list` command to list all available network interfaces and ensure that you are using the correct interface name.

### Issue: Permission Denied
**Symptoms**: Error messages indicating insufficient permissions to capture packets on the network interface.

**Solution**: Run the Fluere command with elevated privileges (using `sudo` on Linux/macOS or running the command prompt as an administrator on Windows).

## 3. Capture Issues

### Issue: No Data Captured
**Symptoms**: The tool runs without errors, but no data is captured.

**Solution**: Ensure that the network interface is active and that the capture duration (`-d` or `--duration`) is set to a sufficient time to capture data. You might also want to check the network traffic to ensure there is data to capture.

### Issue: TCP traffic not appearing (mid-stream captures)
**Symptoms**: Offline conversion of a pcap runs cleanly, real TCP traffic is visible in the file (e.g. in Wireshark), but no flow shows up for it in the output CSV.

**Cause**: Fluere only opens a TCP flow when it observes the connection's SYN packet. If the capture starts after the handshake already happened (rotated capture, capture-filter started late, etc.), that conversation is never counted. UDP and other protocols don't have this restriction — they open a flow on the first packet seen.

**Solution**: Capture from before the connection starts, or use a capture that includes the SYN. See [Parsing](Parsing#known-limitations) for detail.

### Issue: Wrong/empty addresses on non-Ethernet captures
**Symptoms**: `0.0.0.0` source/destination addresses in the output for a pcap taken on a "any"/cooked interface or a raw-IP tunnel interface.

**Solution**: Update to the latest Fluere — linktype-aware parsing (added mid-2026) fixes this for Ethernet, Linux SLL, and raw-IP (both modern and legacy DLT numbering) captures. If it persists, the capture may use an unrecognized linktype; open an issue with `capinfos <file>` output.

## 4. General Troubleshooting Tips

- **Check the Command Syntax**: Ensure that you are using the correct command syntax and options. Refer to the [Usage Guide](Usage) for detailed information on command-line options and examples.

- **Consult the Documentation**: Refer to the project's README and wiki for detailed information and guidance.

- **Update to the Latest Version**: Ensure that you are using the latest version of Fluere to benefit from the latest features and bug fixes.

- **Check for Known Issues**: Review the [GitHub Issues](https://github.com/SkuldNorniern/fluere/issues) page to see if your problem is a known issue and if any solutions or workarounds have been posted.

## 5. Getting Help

If you've tried the above solutions and still can't resolve your issue, we're here to help! Please [contact us](https://github.com/SkuldNorniern/fluere/wiki#support-and-contact) with a detailed description of your problem, including any error messages you may have received.
# Usage

Fluere is designed to be a versatile tool for network monitoring and analysis, offering various capture modes and command-line options to customize your experience. This section guides you through the different capture modes and the command-line options that you can utilize to tailor Fluere to your specific needs.

## Commands

Three commands describe what fluere does. How a capture is presented, whether as
a terminal UI or as raw packets written to a pcap file, is a flag on `capture`
rather than a command of its own. They all capture the same way and differ only
in what comes out.

### Capture live traffic

```sh
fluere capture -i eth0 -d 1000 -t 600000 -I 1800000 -v 1
```

With a terminal UI:

```sh
fluere capture -i eth0 --tui
```

Writing raw packets to a pcap file instead of flow records:

```sh
fluere capture -i eth0 --pcap out.pcap -d 1000
```

### Convert a pcap file

```sh
fluere convert -f input.pcap -c output
```

Without `-c`, the output is named after the capture file
(`input.pcap` → `input_converted.csv`).

### List interfaces

```sh
fluere devices
```

### Retired command names

See [Migrating from 0.7](Migrating-from-0.7) for everything else that changed.


`online`, `live`, `pcap` and `offline` still work as hidden commands and map
onto the same modes, so existing scripts keep running:

| Retired | Current |
|---|---|
| `fluere online` | `fluere capture` |
| `fluere live` | `fluere capture --tui` |
| `fluere pcap -p out.pcap` | `fluere capture --pcap out.pcap` |
| `fluere offline` | `fluere convert` |
| `-l` / `--list` | `fluere devices` |

## Command Line Options

Fluere offers a range of command-line options to customize its operation. Below is a table detailing each option along with its purpose and usage:

| Option       | Alias       | Purpose                                              | Usage Example          |
|--------------|-------------|------------------------------------------------------|------------------------|
| `--csv`      | `-c`        | Title of the exported CSV file                       | `-c output`            |
| `--file`     | `-f`        | Input pcap file (`convert` only)                     | `-f capture.pcap`      |
| `--interface`| `-i`        | Network interface to capture from                    | `-i eth0`              |
| `--duration` | `-d`        | Capture duration, in milliseconds (0: until stopped) | `-d 1000`              |
| `--timeout`  | `-t`        | Flow idle timeout, in milliseconds (0: never)        | `-t 600000`            |
| `--useMAC`   | `-M`        | Include MAC addresses in the flow key                | `-M`                   |
| `--interval` | `-I`        | Export interval, in milliseconds                     | `-I 1800000`           |
| `--snaplen`  | `-s`        | Bytes captured per packet                            | `-s 65535`             |
| `--tui`      |             | Show live flow activity in a terminal UI             | `--tui`                |
| `--pcap`     | `-p`        | Write raw packets to a pcap file instead of flows    | `-p out.pcap`          |
| `--verbose`  | `-v`        | Verbosity: 0 error, 1 warn, 2 info, 3 debug, 4 trace | `-v 1`                 |

### Examples

Here are a few examples demonstrating how to use these options effectively:

1. **Capturing with a custom duration and flow timeout**
   ```sh
   fluere capture -i eth0 -d 1000 -t 600000 -v 1
   ```

2. **Listing Available Network Interfaces**
   ```sh
   fluere devices
   ```

3. **Capturing Packets in pcap Format with Specified Interface**
   ```sh
   fluere pcap -i eth0 -d 1000
   ```

For more detailed information on each argument and additional options, refer to the project's README or use the `--help` option with the fluere command.
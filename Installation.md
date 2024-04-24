# Installation Guide

This guide provides step-by-step instructions on how to install Fluere on different operating systems. Before you begin the installation process, ensure that you have met all the prerequisites.

## Windows

### Prerequisites
- Install [`npcap`](https://nmap.org/npcap/) in `winpcap` compatible mode. You can find the installation instructions on the official [npcap website](https://nmap.org/npcap/).

### Installation Methods

1. **Using Cargo**:
   - Ensure that you have [Rust](https://www.rust-lang.org/tools/install) installed on your system.
   Open your command prompt and run the following command:
   ```sh
   cargo install fluere
   ```
   
2. **Using Setup File**:
   - Visit the [Releases page](https://github.com/SkuldNorniern/fluere/releases) on the project's GitHub repository.
   - Download the latest setup file for Windows.
   - Follow the on-screen instructions to complete the installation.

## Linux

### Prerequisites
- Install [`libpcap`](https://www.tcpdump.org/) library. You can find the installation instructions for different distributions on the official [libpcap website](https://www.tcpdump.org/).

### Installation Methods

1. **Using Cargo**:
   - Ensure that you have [Rust](https://www.rust-lang.org/tools/install) installed on your system.
   Open your terminal and run the following command:
   ```sh
   cargo install fluere
   ```

2. **Using Release Files**:
   - Visit the [Releases page](https://github.com/SkuldNorniern/fluere/releases) on the project's GitHub repository.
   - Download the latest release file compatible with your operating system and distribution.
   - Follow the installation instructions provided on the release page to complete the installation.


## MacOS

### Installation Methods

1. **Using Cargo**:
   - Ensure that you have [Rust](https://www.rust-lang.org/tools/install) installed on your system.
   Open your terminal and run the following command:
   ```sh
   cargo install fluere
   ```

2. **Using brew**:
    - Ensure that you have [homebrew](https://brew.sh/) Installed on your system. 
    ```sh
    brew tap SkuldNorniern/fluere
    brew install fluere
    ```

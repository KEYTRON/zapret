# MacOS Refactoring Guide for DPI Bypass Tool

This document describes the refactoring changes made to improve MacOS compatibility for the DPI bypass tool, ensuring it works on both x86_64 and Apple Silicon (ARM64) architectures.

## Overview

The refactoring includes:
- **DPI Bypass Compatibility**: Maintains Linux compatibility layer for DPI circumvention
- **Automatic Architecture Detection**: Detects Intel vs Apple Silicon automatically
- **Cross-Platform Support**: Works on both x86_64 and ARM64 architectures
- **Universal Binary Compilation**: Single binary for both architectures
- **Improved Build System**: Enhanced cross-compilation support
- **PF Firewall Integration**: Proper macOS firewall configuration

## DPI Bypass Specifics

### What This Tool Does
This is a **DPI (Deep Packet Inspection) circumvention tool** that:
- Bypasses HTTP/HTTPS website blocking
- Resists signature TCP/UDP protocol discovery
- Works through transparent proxy and packet modification
- Uses PF (Packet Filter) on macOS instead of iptables

### Key Components
- **tpws**: Transparent proxy for stream-level modification
- **nfqws/dvtws**: Packet-level modification (Linux/BSD)
- **epoll-shim**: Linux compatibility layer for macOS
- **PF Integration**: macOS firewall configuration

## Architecture Detection

### Automatic Detection
The system now automatically detects the MacOS architecture:
- **x86_64**: Intel-based Macs (Rosetta 2 compatible)
- **arm64**: Apple Silicon (M1, M2, etc.) - native performance

### Environment Variables
- `MACOS_TARGET`: Override the target architecture (e.g., `x86_64-apple-macos10.8`)

## Build Targets

### Single Architecture Build
```bash
# Build for current architecture
make mac

# Build for specific architecture
MACOS_TARGET="arm64-apple-macos10.8" make mac
MACOS_TARGET="x86_64-apple-macos10.8" make mac
```

### Universal Binary Build
```bash
# Build universal binary (x86_64 + ARM64)
make mac-universal
```

## New Scripts

### macos_arch_detect.sh
A utility script for MacOS architecture management:

```bash
# Detect architecture
./scripts/macos_arch_detect.sh detect

# Create architecture-specific links
./scripts/macos_arch_detect.sh links

# Build for current architecture
./scripts/macos_arch_detect.sh build

# Build universal binary
./scripts/macos_arch_detect.sh universal
```

## GitHub Actions

The CI/CD pipeline now supports both architectures:
- **macos-12**: x86_64 builds
- **macos-13**: ARM64 builds

## Binary Naming Convention

- `mac64`: x86_64 binaries (legacy)
- `mac64-arm64`: ARM64 binaries
- Universal binaries are created using `lipo` tool

## DPI Bypass Modes

### 1. Transparent Proxy (tpws)
- **Mode**: Stream-level modification
- **Traffic**: HTTP/HTTPS requests
- **Method**: TCP connection modification
- **Firewall**: PF redirection rules

### 2. Packet Modification (dvtws)
- **Mode**: Packet-level modification
- **Traffic**: All TCP/UDP packets
- **Method**: Raw socket manipulation
- **Firewall**: PF divert rules (if supported)

### 3. SOCKS Proxy
- **Mode**: Application-level proxy
- **Traffic**: Configured applications
- **Method**: SOCKS protocol
- **Firewall**: Local binding only

## Installation

### Easy Install
The installer automatically detects the architecture and configures DPI bypass:

```bash
./install_easy.sh
```

### Manual Setup
```bash
# Build for current architecture
make mac

# Configure PF firewall
sudo /opt/zapret/init.d/macos/zapret start-fw

# Start DPI bypass service
sudo /opt/zapret/init.d/macos/zapret start
```

### PF Configuration
The tool automatically configures:
- PF anchors for traffic redirection
- Host tables for domain filtering
- Redirection rules for transparent proxy

## Troubleshooting

### Architecture Mismatch
If you encounter architecture mismatch errors:

1. Check current architecture:
   ```bash
   uname -m
   ```

2. Set correct target:
   ```bash
   export MACOS_TARGET="arm64-apple-macos10.8"  # for Apple Silicon
   export MACOS_TARGET="x86_64-apple-macos10.8" # for Intel
   ```

3. Rebuild:
   ```bash
   make clean
   make mac
   ```

### DPI Bypass Issues
1. **PF Not Working**: Check PF service status
2. **Redirection Fails**: Verify PF anchors are loaded
3. **Performance Issues**: Check architecture compatibility

### Firewall Problems
```bash
# Check PF status
sudo pfctl -s info

# Check PF anchors
sudo pfctl -s anchors

# Reload PF configuration
sudo pfctl -f /etc/pf.conf
```

### Universal Binary Issues
If universal binary creation fails:

1. Ensure both architectures are available
2. Check `lipo` tool availability
3. Verify target strings are correct

## Development

### Adding New Components
When adding new components that need MacOS support:

1. Add `mac` target to Makefile
2. Add `mac-universal` target if needed
3. Use `$(MACOS_TARGET)` variable for architecture-specific builds
4. Ensure Linux compatibility through epoll-shim

### Testing DPI Bypass
Test on both architectures:
- Intel Mac: `MACOS_TARGET="x86_64-apple-macos10.8" make mac`
- Apple Silicon: `MACOS_TARGET="arm64-apple-macos10.8" make mac`
- Universal: `make mac-universal`



## Compatibility

### Supported MacOS Versions
- Minimum: macOS 10.8 (Mountain Lion)
- Recommended: macOS 11+ (Big Sur)

### Architecture Support
- ✅ x86_64 (Intel) - with Rosetta 2
- ✅ arm64 (Apple Silicon) - native
- ✅ Universal binaries

### DPI Bypass Compatibility
- ✅ HTTP/HTTPS blocking bypass
- ✅ TCP signature resistance
- ✅ Transparent proxy mode
- ✅ PF firewall integration
- ✅ epoll compatibility layer

## Performance Considerations

- **Single Architecture**: Smaller binaries, better performance
- **Universal Binaries**: Work on both architectures but larger
- **ARM64 Native**: Best performance on Apple Silicon
- **Rosetta 2**: Good compatibility on Intel Macs

## Security Notes

- **Root Required**: PF configuration requires root privileges
- **Firewall Rules**: Automatic PF rule generation
- **Network Access**: Full network access for DPI bypass
- **Process Isolation**: Proper daemon separation

## DPI Bypass Specific Commands

### Service Management
```bash
# Start DPI bypass
sudo /opt/zapret/init.d/macos/zapret start

# Stop DPI bypass
sudo /opt/zapret/init.d/macos/zapret stop

# Check status
sudo /opt/zapret/init.d/macos/zapret status

# Restart service
sudo /opt/zapret/init.d/macos/zapret restart
```

### Firewall Management
```bash
# Start firewall rules
sudo /opt/zapret/init.d/macos/zapret start-fw

# Stop firewall rules
sudo /opt/zapret/init.d/macos/zapret stop-fw

# Reload firewall tables
sudo /opt/zapret/init.d/macos/zapret reload-fw-tables
```

### Daemon Management
```bash
# Start daemons only
sudo /opt/zapret/init.d/macos/zapret start-daemons

# Stop daemons only
sudo /opt/zapret/init.d/macos/zapret stop-daemons
```

## Future Improvements

- [ ] Support for newer MacOS target versions
- [ ] Enhanced PF rule optimization
- [ ] Better epoll-shim performance
- [ ] Cross-compilation from Linux to MacOS
- [ ] Automated DPI bypass testing
- [ ] Performance benchmarking tools
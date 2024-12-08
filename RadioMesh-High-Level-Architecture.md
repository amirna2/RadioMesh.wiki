# RadioMesh Architecture Overview

## Introduction
RadioMesh is designed with a layered architecture that separates mesh networking functionality from hardware implementations. This design enables portability across different platforms while maintaining clean abstractions between components.

## System Layers

### Application Layer
The entry point for applications using RadioMesh. Applications interact with the framework through:
- `RadioMesh.h` - Main include file providing access to all components
- `DeviceBuilder` - Fluent interface for configuring and creating mesh devices
- User-defined callback functions for handling received/transmitted packets

### Framework Layer 
Provides the core abstractions and implementations for mesh devices:
- Device interfaces defining standard capabilities (IDevice, IRadio, IDisplay, etc.)
- RadioMeshDevice implementation orchestrating all components
- Support for optional capabilities (WiFi, Display, Storage) through interface abstractions

### Core Protocol Layer
Implements the mesh networking functionality:
- Packet definition and handling
- Message routing between nodes
- Route discovery and maintenance
- Packet deduplication
- Security and encryption

### Hardware Layer
Platform-specific implementations of framework interfaces:
- LoRa radio communication (SX1262 chipset)
- OLED display output 
- WiFi connectivity (ESP32)
- EEPROM storage

### Common Layer
Shared utilities and definitions used across all layers:
- Error codes and handling
- Logging infrastructure
- Configuration options
- Common data structures and utilities

## Key Design Principles

1. **Modularity**: Components are loosely coupled through interfaces
2. **Flexibility**: Optional features can be enabled/disabled as needed
3. **Extensibility**: New hardware support can be added by implementing interfaces
4. **Portability**: Core functionality is platform-independent
5. **Simplicity**: Builder pattern simplifies device configuration

## See Also
- [Device Builder Guide](https://github.com/amirna2/RadioMesh/wiki/Device-Configuration-Guide)
- [High Level System Diagram](https://github.com/amirna2/RadioMesh/wiki/RadioMesh-Architecture-Diagram#high-level-architecture-diagram)
- [Protocol Specification](link)

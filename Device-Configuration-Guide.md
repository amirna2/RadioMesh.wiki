## Overview
The `DeviceBuilder` provides a fluent interface to configure RadioMesh devices with different capabilities. This guide shows how to create and configure devices based on actual test examples.

## Basic Device Creation
```cpp
DeviceBuilder builder;
std::array<byte, RM_ID_LENGTH> device_id = {0x11, 0x11, 0x11, 0x11};

IDevice* device = builder.start()
                        .build("MyDevice", device_id, MeshDeviceType::STANDARD);
```

Passing `MeshDeviceType` is recommended — the default (`UNKNOWN`) builds a device that cannot participate in the network.

## Adding Capabilities

### Radio Configuration
```cpp
// Using preset configurations for Heltec WiFi LoRa 32 V3
const LoraRadioParams radioParams = LoraRadioPresets::HELTEC_WIFI_LORA_32_V3;

device = builder.start()
                .withLoraRadio(radioParams)
                .build("MyDevice", device_id, MeshDeviceType::STANDARD);

// Custom radio configuration
const LoraRadioParams customParams = LoraRadioParams(
    PinConfig(8, 12, 13, 14),  // ss, di1, rst, di0
    915.0,                     // frequency band MHz
    20,                        // tx power
    125.0,                     // bandwidth
    8,                         // spreading factor
    0,                         // gain
    true                       // private network
);
```

### Display Support
```cpp
// OLED display configuration
OledDisplayParams displayParams = OledDisplayParams(
    SCL_OLED,      // clock pin
    SDA_OLED,      // data pin
    RST_OLED,      // reset pin
    RM_FONT_SMALL  // font size
);

device = builder.start()
                .withOledDisplay(displayParams)
                .build("MyDevice", device_id, MeshDeviceType::STANDARD);
```

For non-OLED displays, implement `IDisplay` and pass it to `withCustomDisplay(IDisplay* display)`.

### WiFi Capabilities
```cpp
// As a client
WifiParams wifiParams = {"MyNetwork", "MyPassword"};
device = builder.start()
                .withWifi(wifiParams)
                .build("MyDevice", device_id, MeshDeviceType::STANDARD);

// As an access point
WifiAccessPointParams apParams = {
    "WarpPortal",    // SSID
    "firefly2424",   // Password
    "192.168.20.1"   // IP Address
};

device = builder.start()
                .withWifiAccessPoint(apParams)
                .build("MyDevice", device_id, MeshDeviceType::HUB);
```

### Device Portal
The device portal is a captive-portal web UI hosted on the device. It is most commonly used on hubs to expose an admin panel (e.g. to enable inclusion mode, list connected devices, push commands). Requires `withWifiAccessPoint` to be configured.

```cpp
DevicePortalParams portalParams{
    "MyHub Admin",          // title
    ADMIN_PANEL_HTML,       // index HTML (typically a string literal)
    80,                     // web port
    53,                     // DNS port
    {                       // WebSocket event handlers
        {"get_status",         handleGetStatus},
        {"set_inclusion_mode", handleSetInclusionMode},
        {"get_devices",        handleGetDevices},
    }
};

device = builder.start()
                .withWifiAccessPoint(apParams)
                .withDevicePortal(portalParams)
                .build("MyHub", hub_id, MeshDeviceType::HUB);
```

See the [Device Portal](Device-Portal) page for details.

### Message Handling
Register callbacks for received and (optionally) sent packets:

```cpp
void onPacketReceived(const RadioMeshPacket* packet, int err) {
    // Handle received packets
}

void onPacketSent(const RadioMeshPacket* packet, int err) {
    // Handle send results (delivery confirmation, errors, etc.)
}

device = builder.start()
                .withRxPacketCallback(onPacketReceived)
                .withTxPacketCallback(onPacketSent)
                .build("MyDevice", device_id, MeshDeviceType::STANDARD);
```

### Security
```cpp
std::vector<byte> key = {
    0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88,
    0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88,
    0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88,
    0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88
};

std::vector<byte> iv = {
    0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88,
    0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88
};

SecurityParams securityParams(key, iv, SecurityMethod::AES);
device = builder.start()
                .withSecureMessaging(securityParams)
                .build("MyDevice", device_id, MeshDeviceType::STANDARD);
```

When `SecurityMethod::AES` is configured, RadioMesh additionally appends a per-packet **MIC** (Message Integrity Code) for tamper detection, and the actual network key used by included devices is derived dynamically during the inclusion handshake (the key passed here is the bootstrap key used until inclusion completes). See [Device Inclusion](Device-Inclusion) for the security model.

## Complete Example
```cpp
// Full-featured device based on test_DeviceBuilder.cpp
device = builder.start()
                .withLoraRadio(radioParams)
                .withWifi(wifiParams)
                .withWifiAccessPoint(apParams)
                .withRelayEnabled(true)
                .withRxPacketCallback(onPacketReceived)
                .withSecureMessaging(securityParams)
                .withOledDisplay(displayParams)
                .build("MyDevice", device_id, MeshDeviceType::STANDARD);
```

## Device Types
- **`MeshDeviceType::STANDARD`** — Regular mesh node. Sends and receives application messages once **included** in the network. Auto-joins when a hub broadcasts `INCLUDE_OPEN`. Can optionally relay packets via `withRelayEnabled(true)`.
- **`MeshDeviceType::HUB`** — Network coordinator. Drives the inclusion protocol for new devices and manages the network key. Hubs typically also configure `withWifiAccessPoint` and `withDevicePortal` to expose an admin UI.
- **`MeshDeviceType::UNKNOWN`** — Default type before configuration. Building with this is rarely useful in production.

## Configuring for Inclusion
The `MeshDeviceType` you pass to `build()` determines a device's role in the inclusion protocol. Inclusion itself is automatic — there is no `withInclusion()` builder method — but the role decides who broadcasts versus who listens.

### Standard device (joins a network)
```cpp
device = builder.start()
                .withLoraRadio(radioParams)
                .withSecureMessaging(securityParams)
                .withRxPacketCallback(onPacketReceived)
                .build("MyDevice", device_id, MeshDeviceType::STANDARD);
```

### Hub (coordinates inclusion)
```cpp
device = builder.start()
                .withLoraRadio(radioParams)
                .withWifiAccessPoint(apParams)
                .withDevicePortal(portalParams)
                .build("MyHub", hub_id, MeshDeviceType::HUB);
```

Runtime control on the hub side is `device->enableInclusionMode(true)` to start accepting new devices, and `false` to stop. Standard devices need no runtime calls — they listen passively for inclusion broadcasts.

See the [Device Inclusion](Device-Inclusion) page for the full protocol, the security model, and persistence behavior.

## See Also
- [Device Inclusion](Device-Inclusion)
- [Device Portal](Device-Portal)
- [Examples](https://github.com/amirna2/RadioMesh/tree/main/examples)
- [API Documentation](https://amirna2.github.io/RadioMesh)

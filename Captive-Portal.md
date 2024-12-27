# Captive Portal Feature

The RadioMesh library includes a captive portal feature that allows devices to host a web interface for configuration and interaction. This guide explains how to implement and use the captive portal functionality in your RadioMesh devices.

## Overview

The captive portal provides:
- A web interface accessible through WiFi
- WebSocket-based real-time communication
- Customizable HTML content
- Event-driven message handling
- Integration with mesh network functionality

## Requirements

To use the captive portal feature, your device needs:
- ESP32 microcontroller
- WiFi capabilities enabled (`RM_NO_WIFI` not defined)
- Sufficient memory for web server operation

## Quick Start

Here's a minimal example to create a device with captive portal functionality:

```cpp
#include <RadioMesh.h>

// Portal configuration
CaptivePortalParams portalParams{
    "My Portal",                // Portal title
    SIMPLE_PORTAL_HTML,         // HTML content
    80,                        // Web port
    53,                        // DNS port
    {                          // Event handlers
        {"message", handleMessage}
    }
};

// Access point configuration
WifiAccessPointParams apParams{
    "MyPortalAP",             // SSID
    "password123",            // Password
    "192.168.20.1"           // IP Address
};

// Message handler
void handleMessage(void* client, const std::vector<byte>& data) {
    // Handle received messages
    device->getCaptivePortal()->sendToClients("status", "Message received");
}

void setup() {
    // Create device with captive portal
    device = DeviceBuilder()
        .start()
        .withWifiAccessPoint(apParams)
        .withCaptivePortal(portalParams)
        .build("PortalDevice", DEVICE_ID);

    // Start access point
    device->getWifiAccessPoint()->setup();
    device->getWifiAccessPoint()->start();
    
    // Start portal
    device->getCaptivePortal()->start();
}

void loop() {
    device->run();
}
```

## Architecture

The captive portal implementation consists of several key components:

### 1. ICaptivePortal Interface
The base interface that defines the core functionality:
- Starting/stopping the portal
- Sending messages to clients
- Managing client connections

### 2. AsyncCaptivePortal Implementation
The concrete implementation using ESPAsyncWebServer:
- DNS server for captive portal detection
- WebSocket server for real-time communication
- Async web server for serving content
- Client tracking and management

### 3. Portal Parameters
Configuration structure (`CaptivePortalParams`):
```cpp
struct CaptivePortalParams {
    std::string title;            // Portal title
    std::string indexHtml;        // HTML content
    uint16_t webPort;             // Web server port
    uint16_t dnsPort;             // DNS server port
    std::vector<PortalEventHandler> eventHandlers;  // Message handlers
};
```

## Event Handling

The portal uses an event-driven architecture for handling messages:

1. Define event handlers:
```cpp
void handleMessage(void* client, const std::vector<byte>& data) {
    // Process message
}
```

2. Register handlers in portal parameters:
```cpp
CaptivePortalParams params{
    "title",
    html_content,
    80,
    53,
    {
        {"message", handleMessage},
        {"config", handleConfig}
    }
};
```

3. Send messages to clients:
```cpp
// Send to all clients
portal->sendToClients("status", "Update message");

// Send to specific client
portal->sendToClient(clientId, "status", "Client message");
```

## Web Interface

The portal automatically injects necessary WebSocket code into your HTML content. Minimal example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Portal</title>
</head>
<body>
    <div id="status"></div>
    <input type="text" id="message">
    <button onclick="sendMessage()">Send</button>
    
    <script>
        function sendMessage() {
            const msg = document.getElementById('message').value;
            window.captivePortalWs.send(JSON.stringify({
                type: 'message',
                data: msg
            }));
        }
        
        // Listen for messages
        window.addEventListener('status', (e) => {
            document.getElementById('status').textContent = e.detail;
        });
    </script>
</body>
</html>
```

## Best Practices

1. Memory Management
   - Keep HTML content minimal
   - Limit number of concurrent clients
   - Use appropriate buffer sizes

2. Security
   - Always use password protection for the access point
   - Validate client messages
   - Consider using HTTPS if sensitive data is transmitted

3. Reliability
   - Implement reconnection handling
   - Add error handling for all operations
   - Monitor client connections

## Limitations

Current implementation has some limitations:
- Maximum of 4 simultaneous clients
- Only supports ESP32 platform
- Basic DNS implementation
- No built-in HTTPS support

## Contributing

Areas for potential improvement:
- HTTPS support
- Advanced client management
- More sophisticated DNS handling
- Additional event types
- Better error handling
- Extended security features

Please submit pull requests with improvements or create issues for feature requests.

## Troubleshooting

Common issues and solutions:

1. Portal not accessible
   - Check WiFi AP configuration
   - Verify ports are not blocked
   - Ensure sufficient memory

2. WebSocket disconnections
   - Implement reconnection logic
   - Check network stability
   - Monitor memory usage

3. Message handling issues
   - Validate message format
   - Check handler registration
   - Monitor serial output for errors

## Mesh Network Integration

The captive portal can be integrated with the RadioMesh network to display messages and data received from other mesh devices. This creates a bridge between the wireless mesh network and the web interface.

### Forwarding Mesh Messages to Portal

1. Set up a packet received callback:
```cpp
void RxCallback(const RadioMeshPacket* packet, int err) {
    if (err != RM_E_NONE || packet == nullptr) {
        return;
    }

    // Forward mesh packet data to portal clients
    if (device && device->getCaptivePortal()) {
        // Convert packet data to string or keep as binary
        device->getCaptivePortal()->sendToClients("mesh_message", 
                                                packet->packetData);
    }
}

// Register callback during device setup
device = DeviceBuilder()
    .start()
    .withRxPacketCallback(RxCallback)
    .withWifiAccessPoint(apParams)
    .withCaptivePortal(portalParams)
    .build("PortalDevice", DEVICE_ID);
```

2. Handle messages in web interface:
```html
<div id="mesh-messages"></div>

<script>
    // Listen for mesh messages
    window.addEventListener('mesh_message', (e) => {
        const msgDiv = document.createElement('div');
        msgDiv.textContent = `Mesh Message: ${e.detail}`;
        document.getElementById('mesh-messages').appendChild(msgDiv);
    });
</script>
```

### Portal to Mesh Communication

You can also send messages from the portal to the mesh network:

1. Create a portal event handler:
```cpp
void handleMeshSend(void* client, const std::vector<byte>& data) {
    // Send data to mesh network
    device->sendData(MessageTopic::CMD, data);
    
    // Optionally confirm to sender
    auto wsClient = static_cast<AsyncWebSocketClient*>(client);
    device->getCaptivePortal()->sendToClient(
        wsClient->id(), 
        "status", 
        "Message sent to mesh network"
    );
}
```

2. Add the handler to portal parameters:
```cpp
CaptivePortalParams portalParams{
    "title",
    html_content,
    80,
    53,
    {
        {"mesh_send", handleMeshSend}
    }
};
```

3. Send from web interface:
```javascript
function sendToMesh(message) {
    window.captivePortalWs.send(JSON.stringify({
        type: 'mesh_send',
        data: message
    }));
}
```

### Best Practices for Mesh Integration

1. Message Filtering
   - Consider which mesh messages should be forwarded to portal
   - Filter sensitive or internal protocol messages
   - Handle different message types appropriately

2. Data Formatting
   - Convert binary data to appropriate format for web display
   - Consider using JSON for structured data
   - Handle message encoding/decoding properly

3. Error Handling
   - Validate mesh messages before forwarding
   - Handle network disconnections gracefully
   - Provide feedback for failed operations

4. Performance
   - Consider buffering frequent mesh messages
   - Implement rate limiting if needed
   - Monitor memory usage with frequent messages

## API Reference

See the `ICaptivePortal.h` header for complete API documentation. Key methods:

```cpp
class ICaptivePortal {
    virtual int start() = 0;
    virtual int stop() = 0;
    virtual int sendToClients(const std::string& type, 
                            const std::vector<byte>& data) = 0;
    virtual int sendToClient(uint32_t clientId,
                           const std::string& type,
                           const std::string& data) = 0;
    virtual bool isRunning() = 0;
    virtual size_t getClientCount() = 0;
};
```
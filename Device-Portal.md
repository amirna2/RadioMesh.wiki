# RadioMesh Device Portal

The RadioMesh Device Portal enables devices to serve a web interface for configuration and real-time interaction over WebSocket connections. It provides DNS handling for portal detection and structured message passing between clients and the device.


Below is an example for managing device inclusion from the hub. When the device inclusion mode is enable, other devices can join the mesh network.

<img width="864" alt="DevicePortal" src="https://github.com/user-attachments/assets/9884279a-15a8-4740-acde-a4ff66b444ff" />


## Key Features

- DNS-based captive portal capture
- Built-in WebSocket server 
- Event-driven message handling
- Customizable HTML interface
- Real-time communication support
- Support for binary data and custom message formats
- Up to 4 concurrent client connections
- Automatic WebSocket code injection
- Built-in client connection management

## Message System

### Server-Side Messages

The `PortalMessage` interface defines how messages are sent to WebSocket clients:

```cpp
class PortalMessage {
    virtual std::string serialize() const = 0;  // Returns message content
    virtual std::string getType() const = 0;    // Returns message type identifier
};
```

Messages are automatically formatted when sent:
```json
{
    "type": "[message.getType()]",
    "data": "[message.serialize()]"
}
```

Example implementation:
```cpp
class StatusMessage : public PortalMessage {
    std::string msg;
public:
    StatusMessage(const std::string& message) : msg(message) {}
    std::string getType() const override { return "status"; }
    std::string serialize() const override { return msg; }
};
```

### Client-Side Messages

The portal can handle both binary data and structured messages. The current implementation processes incoming messages as strings, but is designed to support binary data:

```cpp
void handleClientMessage(AsyncWebSocketClient* client, uint8_t* data, size_t len) {
    // Raw byte data received
    std::vector<byte> dataVec(data, data + len);
    
    // Pass to registered handler
    handler.callback(client, dataVec);
}
```

### Event Handling System

Events are registered using `PortalEventHandler`:

```cpp
struct PortalEventHandler {
    std::string event;           // Event type to handle
    PortalEventCallback callback; // void(void*, const std::vector<byte>&)
};

// Configuration example from chat implementation
DevicePortalParams portalParams{
    "RadioMesh Chat",
    CHAT_PORTAL_HTML,
    80,   // Web port
    53,   // DNS port
    {
        {"chat_message", handleSendMessage}, 
        {"join", handleJoinEvent},
        {"leave", handleLeaveEvent}
    }
};
```

## Portal HTML Integration

The portal automatically injects WebSocket handling code into provided HTML. Key client-side features:

```javascript
// Available WebSocket event types
window.addEventListener('WebSocket.open', () => {});  // Connection opened
window.addEventListener('WebSocket.close', () => {}); // Connection closed
window.addEventListener('WebSocket.error', () => {}); // Connection error

// Sending data (format depends on server handler)
window.devicePortalWs.send(message_data);

// Message receiving
window.addEventListener('message_type', (e) => {
    // e.detail contains message data
});
```

## Configuration

```cpp
// Access Point Configuration
WifiAccessPointParams apParams{
    .ssid = "PortalAP",        
    .password = "password123",  
    .ipAddress = "192.168.20.1"
};

// Portal Configuration
DevicePortalParams portalParams{
    .title = "Portal Title",
    .indexHtml = PORTAL_HTML,   // Your HTML content
    .webPort = 80,              // Web server port
    .dnsPort = 53,              // DNS server port
    .eventHandlers = handlers   // Vector of PortalEventHandler
};
```

## Core Interface

```cpp
class IDevicePortal {
    virtual int start() = 0;
    virtual int stop() = 0;
    virtual int sendToClient(uint32_t clientId, const PortalMessage& message) = 0;
    virtual int sendToClients(const PortalMessage& message) = 0;
    virtual bool isRunning() = 0;
    virtual size_t getClientCount() = 0;
};
```

## WebSocket Events

The AsyncWebSocket implementation handles these events:
- WS_EVT_CONNECT - New client connection
- WS_EVT_DISCONNECT - Client disconnection  
- WS_EVT_DATA - Received message data
- WS_EVT_ERROR - Connection error
- WS_EVT_PONG - Keep-alive response

These are managed internally to:
- Track client connections
- Route messages to handlers
- Maintain client state
- Handle connection timeouts

## Limitations

- Maximum 4 concurrent WebSocket clients
- ESP32 platform only
- Basic DNS implementation
- No built-in HTTPS support
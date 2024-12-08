# RadioMesh PlatformIO Configuration Guide

## Overview
RadioMesh uses PlatformIO as its build system, with a modular configuration structure split across multiple files for better organization and reuse. The configuration files are organized in a hierarchical manner, with common settings inherited through PlatformIO's `extends` mechanism.

## Configuration Structure
```
platformio.ini           # Main project configuration
pio-config/
  ├── common.ini        # Base settings for all targets
  ├── common-test.ini   # Common test configurations
  ├── esp32-base.ini    # ESP32 platform settings
  └── cubecell-base.ini # CubeCell platform settings
```

## Configuration Inheritance
The project uses PlatformIO's inheritance system to build configurations. For example, here's how the `heltec_wifi_lora_32_V3` target is constructed:

```
common.ini             # Base configuration
    ↓
esp32-base.ini        # ESP32 platform specifics
    ↓
platformio.ini        # Final target configuration
```

## Common Base Configuration
`common.ini` defines the foundational settings used by all targets:

```ini
[common]
monitor_speed = 115200
lib_deps =
    RadioLib@7.1.0
    # ... other common libraries
build_flags =
    -std=gnu++17
    -I ./include
    -I ./src
```

This includes:
- Common library dependencies
- Compiler flags
- Include paths
- RadioLib optimizations

## Platform-Specific Configurations

### ESP32 Base Configuration
`esp32-base.ini` adds ESP32-specific settings:

```ini
[esp32_base]
extends = common
platform = espressif32
framework = arduino
lib_deps =
    ${common.lib_deps}
    # ESP32-specific libraries
```

### Example Target Configuration
In `platformio.ini`, targets are defined using the platform base:

```ini
[env:heltec_wifi_lora_32_V3]
extends = esp32_base
board = heltec_wifi_lora_32_V3
lib_ldf_mode = chain+
lib_deps =
    ${esp32_base.lib_deps}
```

## Building a Target
To build for a specific target like the Heltec WiFi LoRa 32 V3:

```bash
pio run -e heltec_wifi_lora_32_V3
```

Or use the RadioMesh `builder` tool located in the `./tools` folder
```bash
./tools/builder.py build -t heltec_wifi_lora_32_V3  --clean --deploy
```
The `--clean` will perform a clean re-build of the library and `--deploy` will upload the binary to your device


Or set it as default in `platformio.ini`:
```ini
[platformio]
default_envs = heltec_wifi_lora_32_V3
```
You can then use the VSCode PlatformIO IDE to build, test, deploy your changes.

## Test Configurations
For unit testing, additional settings are provided in common-test.ini:

```ini
[common_test]
extends = common
test_framework = unity
build_flags =
    ${common.build_flags}
    -DUNIT_TEST
```

## Further Reading
- [PlatformIO Configuration Documentation](https://docs.platformio.org/en/latest/projectconf/index.html)
- [ESP32 Platform Documentation](https://docs.platformio.org/en/latest/platforms/espressif32.html)

This configuration structure allows for:
- Reusable common settings
- Platform-specific customization
- Easy addition of new targets
- Organized test configurations
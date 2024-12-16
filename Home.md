# Wiki

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)
6. [FAQs](#faqs)
7. [Contributing](#contributing)
8. [Contact](#contact)

---

### Introduction

Welcome to the **Modbus Manager** Wiki for the **Sungrow SH-RT Hybrid Inverter**. This Wiki provides comprehensive guidance on installing, configuring, and using the integration within **Home Assistant**.

### Installation

#### Requirements

- **Home Assistant** version >= 2023.10
- **Python** 3.8 or higher
- Network access to the Sungrow Inverter

#### Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/TCzerny/modbus_manager.git
   ```

2. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Add Integration:**
   - Navigate to `Settings` > `Integrations` in your Home Assistant.
   - Click on `Add Integration` and search for `Modbus Manager`.
   - Follow the setup instructions.

4. Restart Home Assistant

   After installation and configuration, restart Home Assistant to apply the changes:

   In Home Assistant UI:
      Settings > System > Restart

### Configuration

   - name: Enter the name of the device you like to add (this name will be used as a prefix for all entity_IDs

#### Device Definitions

Device Definitions
Proper device definitions are crucial for the Modbus Manager to interface correctly with the Sungrow SH-RT Hybrid Inverter. This section details the device-specific configurations and how to define them.
device_info.yaml
The device_info.yaml file contains metadata about the device, such as its name, manufacturer, and model. This information is used by Home Assistant to identify and manage the device.
Example Configuration

device_info:
  name: "Sungrow SH-RT Hybrid Inverter"
  manufacturer: "Sungrow"
  model: "SH-RT"
  sw_version: "1.0.23"
  hw_version: "A1"
  identifiers:
    - modbus_manager: "sungrow_shrt"
  connections:
    - type: ip
      identifier: "192.168.1.100"

Parameters
   name: The display name of the device.
   manufacturer: The manufacturer of the device.
   model: The model number or name.
   sw_version: Software version of the device.
   hw_version: Hardware version of the device.
   identifiers: Unique identifiers for the device.
   connections: Connection details, such as IP address.
   Customizing Device Information
      Ensure that the device_info.yaml accurately reflects your specific inverter's details. This helps in maintaining clarity, 
      especially when managing multiple devices.
   Adding More Metadata
      You can add additional metadata fields as required:

***

device_info:
  name: "Sungrow SH-RT Hybrid Inverter"
  manufacturer: "Sungrow"
  model: "SH-RT"
  sw_version: "1.0.23"
  hw_version: "A1"
  serial_number: "123456789"
  firmware_version: "v2.3.4"
  identifiers:
    - modbus_manager: "sungrow_shrt"
  connections:
    - type: ip
      identifier: "192.168.1.100"

Best Practices
Consistency: Maintain consistent naming conventions across devices.
Uniqueness: Ensure that each device has unique identifiers to prevent conflicts.
Documentation: Keep track of device metadata for future reference and troubleshooting.

### Usage

After installation and configuration, the defined sensors and registers will appear in your Home Assistant interface. You can use these to monitor various aspects of your inverter and manage energy flows.

### Troubleshooting

#### Common Issues

- **Cannot Connect to Inverter:**
  - Verify network connectivity.
  - Ensure the host IP and port are correctly configured.
  
- **Sensors Not Displaying Values:**
  - Confirm register addresses are correct.
  - Check if the inverter is responding to queries.

#### Check Logs

Review the Home Assistant logs for any error messages related to the Modbus integration:
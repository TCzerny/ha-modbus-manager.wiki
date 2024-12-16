# Wiki

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)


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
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

### Configuration

#### `sungrow_shrt.yaml`

This file configures the registers and sensors for the Sungrow SH-RT Hybrid Inverter.

**Example Configuration:**

`yaml
# Import common entities
include:
   common_entities.yaml
registers:
   read:
   # System Status & Control
      { name: "device_type_code", address: 5000, type: "uint16" }
   # ... additional registers ...
   write:
   # System Control
      { name: "system_time_year", address: 5300, type: "uint16", min: 2000, max: 2099 }
   # ... additional write registers ...`
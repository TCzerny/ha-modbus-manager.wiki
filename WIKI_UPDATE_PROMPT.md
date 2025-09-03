# GitHub Wiki Update Prompt

## 🎯 Objective
Update the GitHub Wiki pages for the HA-Modbus-Manager project to reflect the latest features and improvements from version 0.5.0.

## 📋 Key Updates Needed

### 🆕 New Features to Document

#### 1. **Internationalization & UI Improvements**
- German and English translations for all ConfigFlow fields
- Dynamic field descriptions loaded from JSON translation files
- Asynchronous translation loading to avoid blocking event loop
- Improved SunSpec Standard ConfigFlow field descriptions
- Better user experience with localized interface

#### 2. **Enhanced Dynamic Configuration**
- Automatic sensor filtering based on device parameters
- Phase filtering (1/3 phases) with automatic exclusion
- MPPT filtering (1-3 trackers) with intelligent detection
- Battery filtering with comprehensive keyword detection
- Firmware version compatibility with sensor replacements
- Connection type filtering (LAN/WINET register availability)

#### 3. **Complete Float Conversion Support**
- IEEE 754 32-bit (float32) floating-point conversion
- IEEE 754 64-bit (float64) floating-point conversion
- Automatic count=2 assignment for float32 data types
- Byte order handling for different endianness
- Error handling for invalid float values

#### 4. **Services & Diagnostics**
- `modbus_manager_optimize_registers` service for register optimization
- `modbus_manager_get_performance` service for performance metrics
- `modbus_manager_reset_performance` service for metrics reset
- Comprehensive diagnostics panel via Home Assistant UI
- Performance monitoring with success rates and operation tracking
- Register optimization statistics and batch reading analysis

### 📚 Pages to Update

#### **Home Page (Main Wiki)**
- Update feature list to include internationalization
- Add float conversion capabilities
- Update status to "Production Ready"
- Add services and diagnostics section

#### **Installation Guide**
- Update installation steps for new features
- Add troubleshooting section for translation issues
- Include performance optimization tips

#### **Configuration Guide**
- Add dynamic configuration section
- Document float data type support
- Add services configuration
- Include internationalization settings

#### **Device Templates**
- Update Sungrow SHx Dynamic template documentation
- Add SunSpec Standard Config improvements
- Document new field descriptions
- Include connection type differences (LAN vs WINET)

#### **Troubleshooting**
- Add common issues with translations
- Include float conversion troubleshooting
- Add performance monitoring tips
- Document dynamic configuration issues

### 🔧 Technical Details to Include

#### **Translation System**
```yaml
# Example of new translation structure
config:
  step:
    device_config:
      data:
        phases: "Anzahl Phasen (1 oder 3)"
        mppt_count: "Anzahl MPPT-Tracker"
        battery_enabled: "Batterie-Unterstützung aktiviert"
        firmware_version: "Firmware-Version"
        connection_type: "Verbindungstyp"
```

#### **Dynamic Configuration Example**
```yaml
# Sungrow SHx Dynamic Configuration
prefix: "sungrow_inverter"
phases: 3                    # 1 or 3 phases
mppt_count: 2                # 1-3 MPPT trackers
battery_enabled: true        # Battery support
firmware_version: "SAPPHIRE-H_03011.95.01"
connection_type: "LAN"       # LAN or WINET
```

#### **Float Data Types**
```yaml
# Example float sensor configuration
- name: "Battery Current"
  unique_id: "battery_current"
  address: 5000
  data_type: "float32"      # 32-bit IEEE 754
  count: 2                   # Auto-assigned
  scale: 0.1
  precision: 2
```

#### **Services Usage**
```yaml
# Example service calls
service: modbus_manager_optimize_registers
data:
  device_id: "your_device_id"

service: modbus_manager_get_performance
data:
  device_id: "your_device_id"
```

### 🎨 Content Style Guidelines

#### **Language**
- Use clear, concise English
- Include German translations where appropriate
- Use technical but accessible language
- Include code examples and screenshots

#### **Structure**
- Use consistent headings and formatting
- Include table of contents for long pages
- Use bullet points and numbered lists
- Include "Quick Start" sections

#### **Examples**
- Provide real-world configuration examples
- Include troubleshooting scenarios
- Show before/after comparisons
- Include performance metrics examples

### 📝 Specific Page Updates

#### **1. Home Page Updates**
- [ ] Add "Internationalization" to feature list
- [ ] Update status to "Production Ready"
- [ ] Add float conversion capabilities
- [ ] Include services and diagnostics
- [ ] Update supported devices list

#### **2. Installation Guide Updates**
- [ ] Add translation system explanation
- [ ] Include dynamic configuration setup
- [ ] Add performance optimization section
- [ ] Update troubleshooting guide

#### **3. Configuration Guide Updates**
- [ ] Add dynamic configuration section
- [ ] Document float data types
- [ ] Include services configuration
- [ ] Add internationalization settings

#### **4. Device Templates Updates**
- [ ] Update Sungrow SHx Dynamic documentation
- [ ] Add SunSpec Standard Config improvements
- [ ] Document new field descriptions
- [ ] Include connection type differences

#### **5. Troubleshooting Updates**
- [ ] Add translation-related issues
- [ ] Include float conversion problems
- [ ] Add performance monitoring tips
- [ ] Document dynamic configuration issues

### 🚀 Implementation Steps

1. **Clone the Wiki Repository**
   ```bash
   git clone https://github.com/TCzerny/ha-modbus-manager.wiki.git
   cd ha-modbus-manager.wiki
   ```

2. **Update Each Page**
   - Edit existing pages with new content
   - Add new pages for new features
   - Update navigation and links

3. **Test Changes**
   - Review all pages for consistency
   - Check all links work correctly
   - Verify formatting is correct

4. **Commit and Push**
   ```bash
   git add .
   git commit -m "Update wiki for v0.5.0: Add internationalization, float conversion, and services"
   git push origin main
   ```

### 📊 Success Metrics

- [ ] All new features documented
- [ ] Clear examples provided
- [ ] Troubleshooting guides updated
- [ ] Navigation improved
- [ ] Links working correctly
- [ ] Content is up-to-date with code

## 🎯 Final Notes

- Focus on user experience improvements
- Highlight the production-ready status
- Emphasize the internationalization features
- Include practical examples
- Make troubleshooting easy to follow
- Keep content current with latest releases

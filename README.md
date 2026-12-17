# BorderRouter — Your home. Your rules.

**A complete, local-first smart-home platform on two tiny microcontrollers and a cloud connection.**

Connect your lights, switches, sensors and household equipment. Create your own dashboards, automate your home in natural language and control it from anywhere — without a dedicated home automation server or a collection of manufacturer-specific hubs.

BorderRouter combines the simplicity of a small smart-home gateway with the flexibility of a programmable automation platform. Your home runs locally, the cloud extends your reach, and AI helps you make the system your own.

[**Download firmware and releases**](https://github.com/valfrid/borderrouter-releases/releases)

> **Product vision:** This introduction describes the complete target product in present tense. BorderRouter is currently distributed as an engineering preview; individual capabilities, device profiles and interoperability milestones are delivered and validated progressively. Consult the release notes for what is available in a particular build.

## One home. One system.

- **Local first:** Control your home and run automations even when the internet is unavailable.
- **Small by design:** An ESP32-S3 is the complete standalone Wi-Fi and Bluetooth gateway. Add an ESP32-C6 for Thread.
- **Three complementary networks:** Your existing Wi-Fi, distributed Bluetooth coverage and a self-extending Thread mesh bring devices throughout the home into one system.
- **One app, anywhere:** The same installable web app provides local and remote control, dashboards and administration.
- **AI-native:** Describe what you want in everyday language. AI can configure devices, build dashboards and create local automations through MCP.
- **Open to new devices:** Native protocol support and downloadable device profiles extend the platform without requiring a new firmware build for every device.
- **Easy to maintain:** Browser-based USB setup, authenticated remote administration and signed over-the-air firmware updates.

## Three cornerstones

| Asset | Role |
| --- | --- |
| **ESP32-S3 — the brain** | Owns the home configuration, device registry, Wi-Fi and Bluetooth communication, dashboard definitions, persistent state and local automation engine. Runs independently of the cloud. |
| **ESP32-C6 — the Thread radio** | An optional 802.15.4 radio coprocessor that brings Thread devices into the same local home system. The S3 hosts the Matter controller and Thread border-router services. |
| **Cloudflare Worker — the remote gateway** | Provides authenticated remote access, web app delivery, AI/MCP services, release distribution coordination and integrations with other applications. It extends the S3 rather than replacing it as the local authority. |

```mermaid
flowchart TD
    Phone["Phone / tablet / wall dashboard"]
    AI["AI assistant · MCP"]
    Portal["Optional family portal"]
    W["Cloudflare Worker · remote access"]
    S["ESP32-S3 · local intelligence"]
    C["ESP32-C6 · optional Thread radio"]
    Wi["Existing Wi-Fi network"]
    Bt["Bluetooth · direct + distributed proxies"]
    Th["Thread mesh · Matter devices"]
    Phone <-->|Internet| W
    Phone <-->|Direct LAN| S
    AI <--> W
    Portal <--> W
    W <--> S
    S <--> Wi
    S <--> Bt
    S <--> C
    C <--> Th
```

The reference hardware is the Seeed Studio XIAO ESP32-S3 Plus N16R8 (16 MB flash, 8 MB PSRAM) and the optional XIAO ESP32-C6. Start with one S3 and add Thread when needed. There is no mandatory PC, Raspberry Pi, NAS or Home Assistant installation.

## Three networks for whole-home coverage

The aim is reliable coverage throughout the house, not a powerful central radio that must reach every device on its own.

| Network | Technology and coverage |
| --- | --- |
| **Wi-Fi / IP** | Uses the home's existing wireless LAN, including existing mesh Wi-Fi or access points. The S3 reaches compatible local IP devices through that network. Local discovery and device APIs, including Shelly RPC and supported Matter over Wi-Fi, provide direct control. |
| **Bluetooth Low Energy** | The S3 receives BLE advertisements, including BTHome, and communicates with supported active BLE devices through GATT. Distributed Bluetooth receivers extend coverage into other rooms or buildings connected to the LAN. Compatible Shelly receivers forward advertisements; dedicated ESP32 Bluetooth proxies also support active connections to compatible devices. |
| **Thread / Matter** | The optional C6 connects the home LAN to a low-power IPv6 Thread mesh. Powered Thread router-capable devices and optional dedicated extenders relay traffic; battery-powered end devices can sleep. Matter provides the common application protocol and secure device commissioning over Thread or Wi-Fi. |

All three networks converge into the same device, entity, action and event model. An automation can therefore use a Bluetooth temperature sensor, switch a Wi-Fi relay and adjust a Matter light without knowing how each device communicates.

Wi-Fi coverage is provided by the existing network; Bluetooth proxies extend reception rather than forming a Bluetooth mesh. Thread forms its own mesh. Actual coverage depends on placement, building construction, radio conditions and the installed devices.

## Devices without unnecessary manufacturer hubs

BorderRouter talks directly to supported devices on their native transports. The common capability model makes measurements, controls and button events available to dashboards, automations and AI regardless of manufacturer.

| Product family | Typical capabilities |
| --- | --- |
| **Shelly Wi-Fi switches, plugs and relays** | On/off, confirmed relay state, power and energy where the device exposes them; compatible Gen2+ units can also act as BLE advertisement receivers. |
| **Xiaomi BLE temperature sensors and BTHome devices** | Temperature, humidity, battery, contact, motion and other supported advertised measurements or events. |
| **Shelly BLU buttons and wall switches** | Single, double, triple and long presses, with individual button identities on supported multi-button models. |
| **Fresh Intellivent SKY** | Local Bluetooth fan control and supported operating functions through a downloadable device driver. |
| **Matter-capable IKEA devices** | Direct commissioning and supported lights, plugs, sensors, buttons and other standard Matter capabilities. |
| **Matter-capable Philips Hue lighting** | Direct control of compatible native Matter lights, including dimming, white temperature and colour where supported. |
| **Other compatible Matter, Wi-Fi and BLE products** | Standard capabilities or downloadable profiles for supported device-specific functions. |

No Hue Bridge, IKEA DIRIGERA or vendor cloud is required for devices supported directly. Compatibility is determined by the exact model, protocol, firmware and supported profile, not simply the brand. Older Zigbee-only products are outside the baseline; Zigbee is not supplied by the Thread radio. The release-specific compatibility list and physical acceptance results govern actual support.

### A platform that grows with your devices

A versioned device-driver framework supports built-in drivers and independently distributed, signed device plugins. Plugins use bounded local Wi-Fi and Bluetooth APIs and a common entity model; Matter continues to use the native protocol stack with compatibility profiles where needed.

Adding a new product using an existing transport does not necessarily require new core firmware. AI can help investigate a device protocol, author a profile, validate it and prepare an installation for administrator approval. New native protocols or core API changes may still require firmware updates.

## Your home, at home or away

Open BorderRouter on a phone, tablet, computer or wall-mounted touchscreen. Install it as a Progressive Web App (PWA) without a dedicated app-store application.

- **At home:** Connect directly to the S3 over your local network. Local controls, dashboards and automations do not need a round trip through the cloud.
- **Away from home:** Connect securely through the Worker to access the same home configuration and controls without exposing the S3 directly to the public internet.
- **Internet outage:** The S3 keeps executing installed local rules and controlling reachable local devices. A provisioned local app remains usable; remote access, AI and cloud-dependent services are unavailable until connectivity returns.

Home, Auto and Devices provide a consistent interface, with administration and installation under Settings. Controls respond immediately to user input while distinguishing a requested state from actual device confirmation. Devices and automations remain under the gateway's authority.

## Dashboards that fit your life

Create Smart Cards for rooms, functions or activities rather than individual protocols. Combine switches, sensor readings, power, energy, temperature, humidity, timers, schedules and virtual controls into personal dashboards.

A thermostat card is a complete control panel, with actual temperature, target-temperature slider, operating mode and on/off control. A timer card displays the remaining time and provides start, pause and reset. The same dashboard definitions work locally, remotely and when shared with an integrated family portal.

## Local intelligence — with or without AI

Automations are persistent, bounded Lua scripts running on the S3. AI is an authoring and configuration partner, not the runtime that keeps the lights or heating working.

Reusable Smart Components provide standard building blocks: thermostats, humidistats, timers, schedules, sunrise/sunset, weather, presence, energy and virtual switches or values. They expose typed parameters, actions and events, with corresponding dashboard controls where appropriate.

Bind a thermostat to a temperature sensor and an approved heating relay; set a target, hysteresis and minimum switching intervals. The local component handles control and stale-sensor faults. Heating still requires appropriate independent physical safety protection.

Use calculated sunrise and sunset for local lighting schedules, or location-based weather data for outdoor conditions. Cloud-fetched weather is cached and explicitly marked stale when it cannot be refreshed. External data and notifications are not prerequisites for normal local automation.

## AI that understands your home

BorderRouter exposes an authenticated Model Context Protocol (MCP) interface to compatible AI assistants. AI works with real device capabilities, names, live values, dashboard definitions and automation tools rather than relying on guessed device addresses or generic instructions.

**Ask in ordinary language:**

| What you ask | What BorderRouter and AI do |
| --- | --- |
| “Find my new temperature sensors and show me their readings.” | Discover available devices and inspect their values, battery information and availability. |
| “Call this sensor Veranda-temp and put it on my Temperature dashboard.” | Update the device name and dashboard configuration. |
| “Notify me when the kitchen temperature drops below 20 °C.” | Create and validate a local Lua rule with a threshold trigger and notification action. |
| “Make a thermostat for the veranda using its temperature sensor and heater relay.” | Configure a reusable thermostat, bind compatible devices and create a dashboard with actual and target temperature. |
| “When I double-press the wall button, turn off the downstairs lights.” | Map a supported button event to the selected lighting actions across different transports. |
| “Turn on the outdoor lights 30 minutes before sunset.” | Create a local scheduled automation based on the configured home's location. |
| “Why did the heating not switch on?” | Inspect available sensor freshness, device state, rule configuration and execution diagnostics. |
| “Help me add support for this Bluetooth fan.” | Use the device SDK to help prepare a bounded, testable device plugin for review and installation. |

AI-created configuration and automation changes use authenticated, validated operations and appropriate administrator approval. Installed rules execute locally without an AI subscription, internet connection or recurring AI request. Remote notifications and external services require their respective connections.

## Standalone or part of a larger home platform

BorderRouter works as an independent product and also as the smart-home subsystem of an application such as Nerén Portal. Both deployments use the same firmware, device model, dashboard definitions and automation engine.

A versioned application bridge shares selected, permission-controlled virtual states, events and actions in both directions. For example, a family portal's “Kiosk open” state can turn on a shop light; a doorbell event can request that the portal show a front-door camera card. Camera media belongs to the external application, not the microcontroller.

Dashboards authored in BorderRouter can be reused on family wall displays and personal apps with shared authorization. A standalone local app remains available for home control during an internet outage. The integrated deployment can expose Portal and BorderRouter AI tools through one MCP endpoint.

## Installation and maintenance

1. Connect the S3 by USB and use the browser-based installer to install and provision it.
2. Connect it to your Wi-Fi and enroll it with the Worker for optional remote access. Attach and enable the C6 if Thread is required.
3. Discover, adopt and name your devices. Create dashboards and automations directly or with AI assistance.
4. Maintain the installation with signed, versioned OTA updates, verified manifests, boot health checks and A/B firmware recovery on supported targets. Device profiles can be updated independently of core firmware where compatible.

Local configuration is persistent. Updates are validated before activation, with recovery designed into the firmware lifecycle. Exact installation procedures and update support depend on hardware target and release.

## Releases and engineering status

This public repository distributes firmware binaries, manifests and checksums; source code is maintained separately.

- [Browse releases and release notes](https://github.com/valfrid/borderrouter-releases/releases)
- Select the exact image for your board and installation method.
- USB flash images and signed OTA application images are not interchangeable. Never install a raw application binary as an OTA update.

**Engineering preview — not a production release.** This product overview intentionally describes the agreed end-state, not a claim that every feature above has passed hardware acceptance. In particular, Matter/Thread commissioning and mixed-vendor interoperability, distributed Bluetooth proxies, downloadable plugins, the full Smart Components catalog and Portal integration require release-specific verification. Production security, resource limits, browser compatibility, offline operation and household access must be validated before production use.

**BorderRouter: local intelligence, whole-home connectivity, and AI-assisted simplicity.**

# BorderRouter — Home Gateway

**Your home. Your rules. Your local network.**

A compact, local-first smart-home gateway built around an ESP32-S3. BorderRouter brings devices, automation and personal dashboards together in one system, with optional cloud access and an AI-friendly interface — without requiring a separate Home Assistant server.

[**Download releases**](https://github.com/valfrid/borderrouter-releases/releases) · [Current DEV release: v0.1.26](https://github.com/valfrid/borderrouter-releases/releases/tag/v0.1.26-bringup-69c011a3fa3f)

## What makes it different?

| | Key takeaway |
| --- | --- |
| 🏠 **Local first** | The gateway owns device configuration, rooms, Smart Cards and installed local rules. Home control is designed to work even when the internet is down. |
| 🔌 **One compact device** | Wi-Fi, Bluetooth, persistent configuration and local logic run on an ESP32-S3. No dedicated PC or Raspberry Pi is required. |
| 📱 **One app, two paths** | An installable web app (PWA) provides Cloud and direct Local access, with automatic connection selection and explicit manual choice. |
| 🤖 **AI-native configuration** | An authenticated Model Context Protocol (MCP) interface lets compatible AI assistants discover devices, configure names and rooms, create dashboards and help author automations in natural language. |
| 🧩 **Smart Cards** | Create personal dashboards from real device capabilities: temperature, humidity, power, energy and other readings. Cards are declarative, not custom web code. |
| ⚙️ **Local automation** | A bounded Lua runtime evaluates approved rules on the gateway. AI helps with authoring; it is not required for normal rule execution. |
| 🔄 **Easy maintenance** | Browser-based USB setup, signed DEV S3 over-the-air updates, boot validation and A/B firmware recovery. |

## Small hardware, modular architecture

```mermaid
flowchart TD
    PWA["Home Gateway PWA"]
    MCP["AI assistant / MCP"]
    Cloud["Cloudflare Worker · remote access"]
    S3["ESP32-S3 · local authority"]
    WiFi["Shelly Wi-Fi devices"]
    BLE["BTHome BLE sensors"]
    C6["Optional ESP32-C6 · Thread roadmap"]
    PWA --> Cloud
    MCP --> Cloud
    Cloud <--> S3
    PWA <-->|Direct local connection| S3
    S3 <--> WiFi
    BLE --> S3
    S3 -.-> C6
```

**Reference hardware:** Seeed Studio XIAO ESP32-S3 Plus N16R8 (16 MB flash, 8 MB PSRAM). The S3 is sufficient for the standalone Wi-Fi/BLE gateway. An optional XIAO ESP32-C6 is the reference radio module for future Thread/Matter integration.

## Where the project stands

| Available in the DEV implementation | Next steps |
| --- | --- |
| Shelly Gen2 discovery, readings and adopted switch control | Matter/Thread commissioning and interoperability |
| Native BTHome temperature/humidity and other supported measurements | Downloadable BLE device profiles and active Bluetooth proxies |
| S3-owned device registry, Smart Cards and initial temperature-triggered notification rules | Expanded local automation and reusable actions |
| Cloud PWA, MCP, encrypted LAN connection and household/admin roles | Broader browser, offline-control and multi-user acceptance testing |
| Web USB installer and signed S3 DEV OTA pipeline | Production security review, provisioning and release hardening |

BorderRouter is a standalone product. Future **Nerén Portal** integration will share home dashboards with family apps and wall screens without making home control dependent on the Portal.

## Get started

This repository distributes public firmware binaries; source code is maintained separately. Visit [Releases](https://github.com/valfrid/borderrouter-releases/releases) for versioned images, manifests and checksums.

> **Engineering preview — not a production release.** v0.1.26 has passed the automated signed S3 OTA and hardware self-test pipeline on the DEV gateway. Real-world encrypted LAN control, browser compatibility, household access and production security still need further validation. Use the exact matching board image. USB flash images and signed OTA application images are not interchangeable. Never install a raw application binary as an OTA update.

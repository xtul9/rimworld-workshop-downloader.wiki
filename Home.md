# Rimworld Workshop Downloader

Desktop application for managing Rimworld mods from Steam Workshop. Built with Tauri on the backend, React on the frontend.

## Overview

Rimworld Workshop Downloader is a powerful desktop application that helps you manage your Rimworld mods from Steam Workshop. It provides an intuitive interface for downloading, updating, and organizing your mods with advanced features like parallel downloads, automatic backups, and smart mod management.

## Quick Links

- **[Installation](Installation)** - Get started with the application
- **[Development](Development)** - Set up development environment
- **[Architecture](Architecture)** - Technical architecture and API
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[License](License)** - License information

## Requirements

### Development
- Node.js (version 18 or newer)
- npm
- Rust and Cargo (latest stable version)
- System dependencies for Tauri

See [Installation](Installation) for detailed setup instructions.

## Getting Started

1. **Install the application** - See [Installation](Installation) guide
2. **Learn about features** - Check out [Features](Features) page
3. **Start developing** - Follow [Development](Development) guide

## Important Notes

- **SteamCMD is automatically downloaded and bundled** during the build process - users don't need to install it
- The Rust backend is compiled directly into the Tauri application
- **No separate backend process** - everything runs in a single application
- Settings are persisted using Tauri's plugin-store
- First run experience: Settings tab opens by default on first launch

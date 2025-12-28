This guide covers different installation methods for Rimworld Workshop Downloader.

## Using Nix (Recommended for Nix users)

If you have Nix installed, you can use the provided flake:

### Development environment

```bash
nix develop
# Then run: npm run tauri dev (from frontend directory)
```

### Build the application

```bash
nix build
# Built packages will be in result/share/rimworld-workshop-downloader/
```

### Install system-wide

```bash
nix profile install github:xtul9/rimworld-workshop-downloader
```

The flake automatically provides:
- Rust toolchain (stable)
- Node.js 20
- All system dependencies for Tauri (webkit2gtk, openssl, etc.)
- Development shell with all tools configured

## Manual Installation

### 1. Clone the repository

```bash
git clone https://github.com/xtul9/rimworld-workshop-downloader
cd rimworld-workshop-downloader
```

### 2. Install frontend dependencies

```bash
cd frontend
npm install
```

## System Dependencies

### Fedora / RHEL / CentOS

```bash
sudo dnf install -y \
    glib2-devel \
    webkit2gtk4.1-devel \
    openssl-devel \
    curl \
    wget \
    file \
    libxdo-devel \
    libappindicator-gtk3-devel \
    librsvg2-devel \
    pkg-config \
    wayland-devel \
    wayland-protocols-devel \
    libxkbcommon-devel
```

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install -y \
    libwebkit2gtk-4.1-dev \
    build-essential \
    curl \
    wget \
    file \
    libxdo-dev \
    libssl-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev \
    pkg-config \
    libwayland-dev \
    wayland-protocols \
    libxkbcommon-dev
```

### Arch Linux

```bash
sudo pacman -S \
    webkit2gtk \
    base-devel \
    curl \
    wget \
    openssl \
    libxdo \
    libappindicator \
    librsvg \
    pkg-config \
    wayland \
    wayland-protocols \
    libxkbcommon
```

## Rust Installation

If you don't have Rust installed:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

After installation, you may need to run:

```bash
source $HOME/.cargo/env
```

Or add it to your `~/.bashrc` or `~/.zshrc`:

```bash
echo 'source $HOME/.cargo/env' >> ~/.bashrc
```

## Building from Source

### Option 1: Use the build script (recommended)

```bash
./build.sh
```

### Option 2: Manual build

1. Download SteamCMD:
```bash
cd scripts
cargo build --release --bin download_steamcmd
./target/release/download_steamcmd
cd ..
```

2. Build the Tauri application:
```bash
cd frontend
npm run build
npm run tauri build
```

The built application will be in `backend/target/release/bundle/`:
- **Linux**: `.deb` or `.rpm` (depending on your system)
- **Windows**: `.msi` or `.exe`
- **macOS**: `.dmg` or `.app`

## Running the Application

### Development Mode

To run the Tauri application in development mode:

```bash
cd frontend
npm run tauri dev
```

Or use the helper script:

```bash
./run-dev.sh
```

## Next Steps

- Set up [Development](Development) environment
- Check [Troubleshooting](Troubleshooting) if you encounter issues


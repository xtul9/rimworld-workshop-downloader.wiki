# Troubleshooting

Common issues and their solutions.

## Rust Compilation Error: Missing glib-2.0

**Problem**: Build fails with errors about missing glib-2.0 or other system libraries.

**Solution**: Install system dependencies according to the instructions in [Installation](Installation) for your Linux distribution.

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

## Wayland Error: Error 71 (Protocol error)

**Problem**: Application crashes or fails to start with Wayland protocol error.

**Solution**: The project natively supports Wayland. If you encounter a Wayland protocol error:

1. Make sure you have installed all Wayland dependencies (see installation section above)
2. Check if you're using a Wayland session:
   ```bash
   echo $XDG_SESSION_TYPE
   ```
   Should return `wayland`

3. The `run-dev.sh` script automatically sets `WEBKIT_DISABLE_DMABUF_RENDERER=1` for Wayland sessions, which fixes a known WebKit issue (see [issue #10702](https://github.com/tauri-apps/tauri/issues/10702))

4. If running the application manually, use:
   ```bash
   WEBKIT_DISABLE_DMABUF_RENDERER=1 npm run tauri dev
   ```

5. If the problem persists, check the application logs in the terminal

## Window Closes Immediately After Opening

**Problem**: Application window opens and immediately closes.

**Solutions**:

- Check logs in the terminal - they may contain error information
- Make sure Rust dependencies are installed correctly
- Check if SteamCMD is available in `bin/steamcmd/`
- Verify all system dependencies are installed (see above)

## Cargo Not Found

**Problem**: `cargo` command is not found.

**Solution**: 

Run:
```bash
source $HOME/.cargo/env
```

Or add it to your `~/.bashrc` or `~/.zshrc`:
```bash
echo 'source $HOME/.cargo/env' >> ~/.bashrc
```

Then reload your shell or run:
```bash
source ~/.bashrc
```

## npm Command Not Found

**Problem**: `npm` command is not found.

**Solution**: Install Node.js and npm. On most Linux distributions:

### Fedora / RHEL / CentOS

```bash
sudo dnf install nodejs npm
```

### Debian / Ubuntu

```bash
sudo apt install nodejs npm
```

### Arch Linux

```bash
sudo pacman -S nodejs npm
```

Or use a version manager like [nvm](https://github.com/nvm-sh/nvm).

## Build Fails with SteamCMD Errors

**Problem**: Build process fails when downloading or using SteamCMD.

**Solution**:

1. Make sure you have internet connection
2. Check if SteamCMD download script is working:
   ```bash
   cd scripts
   cargo build --release --bin download_steamcmd
   ./target/release/download_steamcmd
   ```

3. Verify SteamCMD is in `bin/steamcmd/` directory
4. Check file permissions on SteamCMD binary:
   ```bash
   chmod +x bin/steamcmd/steamcmd
   ```

## Application Runs But Mods Don't Download

**Problem**: Application starts but mod downloads fail.

**Solutions**:

- Check if SteamCMD is properly bundled (should be in `bin/steamcmd/`)
- Verify mods path is correct in Settings
- Check SteamCMD logs for errors
- Ensure you have write permissions to the mods directory
- Verify internet connection

## Performance Issues

**Problem**: Application is slow or unresponsive.

**Solutions**:

- Check if you have many mods (thousands) - the virtualized list should handle this, but very large lists may be slower
- Ensure system has enough RAM
- Check if other applications are using resources
- Try restarting the application

## Still Having Issues?

If you're still experiencing problems:

1. Check the application logs in the terminal
2. Review the [Architecture](Architecture) documentation
3. Check GitHub issues: `https://github.com/xtul9/rimworld-workshop-downloader/issues`
4. Create a new issue with:
   - Your operating system and version
   - Error messages from terminal
   - Steps to reproduce the issue

## See Also

- [Installation](Installation) - Setup instructions
- [Development](Development) - Development setup
- [Architecture](Architecture) - Technical details


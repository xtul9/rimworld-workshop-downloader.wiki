# Development

This guide covers setting up a development environment and contributing to Rimworld Workshop Downloader.

## Prerequisites

- Node.js (version 18 or newer)
- npm
- Rust and Cargo (latest stable version)
- System dependencies for Tauri (see [Installation](Installation))

## Development Setup

### 1. Clone the repository

```bash
git clone <repo-url>
cd rimworld-workshop-downloader
```

### 2. Install dependencies

```bash
cd frontend
npm install
```

### 3. Run in development mode

```bash
cd frontend
npm run tauri dev
```

Or use the helper script from the project root:

```bash
./run-dev.sh
```

## Project Structure

```
rimworld-workshop-downloader/
├── frontend/                        # React frontend
│   ├── components/                  # React components
│   ├── contexts/                    # React contexts
│   ├── utils/                       # Utilities
│   ├── main.tsx                     # React entry point
│   └── package.json                 # Frontend dependencies
├── backend/                         # Rust (Tauri) backend
│   ├── src/
│   │   ├── main.rs                  # Tauri entry point
│   │   ├── lib.rs                   # Tauri library
│   │   ├── commands.rs              # Tauri commands (API)
│   │   └── backend/                 # Rust backend modules
│   ├── Cargo.toml                   # Rust dependencies
│   └── tauri.conf.json              # Tauri configuration
├── scripts/                         # Build scripts
│   └── src/
│       └── main.rs                  # SteamCMD downloader (Rust)
└── bin/                             # Binary dependencies
    └── steamcmd/                    # SteamCMD binaries
```

## Adding New Tauri Commands

1. Add a new function in `backend/src/commands.rs` with `#[tauri::command]` attribute:

```rust
#[tauri::command]
pub async fn my_new_command(param: String) -> Result<String, String> {
    // Your implementation
    Ok("result".to_string())
}
```

2. Register the command in `backend/src/lib.rs` in the `invoke_handler`:

```rust
.invoke_handler(tauri::generate_handler![
    // ... existing commands ...
    commands::my_new_command,
])
```

3. Call the command from the frontend using `invoke()` from `@tauri-apps/api/core`:

```typescript
import { invoke } from '@tauri-apps/api/core';

const result = await invoke<string>('my_new_command', { param: 'value' });
```

## Adding New React Features

1. Edit components in `frontend/components/`
2. Use React contexts in `frontend/contexts/` for global state management
3. Use `invoke()` from `@tauri-apps/api/core` to call Rust backend commands
4. For Tauri-specific features, use `@tauri-apps/api` or Tauri plugins

## Key Technologies

- **Frontend**: React 19, TypeScript, Tauri 2
- **Backend**: Rust (compiled into Tauri application)
- **Steam Integration**: SteamCMD for downloading mods
- **State Management**: React Context API
- **UI**: Custom CSS with dark/light mode support
- **List Virtualization**: react-window for performance
- **File System Watching**: notify crate for efficient file system event monitoring
- **Parallel Processing**: tokio for async/await and parallel task execution

## Building for Production

See [Installation](Installation) for build instructions.

## Version Management

To update the version number across all files, use the provided script:

```bash
./bump-version.sh 0.5.0
```

This updates:
- `backend/tauri.conf.json`
- `backend/Cargo.toml`
- `frontend/package.json`
- `package.json`
- `flake.nix`
- `backend/Cargo.lock`

## CI/CD and Releases

### Automated Builds

The project includes GitHub Actions workflows that automatically build the application for all platforms (Linux, Windows, macOS) when:
- Code is pushed to the `master` branch
- A tag starting with `v` is created (e.g., `v0.1.0`)
- The workflow is manually triggered from the Actions tab

### Creating a Release

1. **Update the version** using the script:
   ```bash
   ./bump-version.sh 0.1.0
   ```

2. **Commit and push** the changes:
   ```bash
   git add .
   git commit -m "Bump version to 0.1.0"
   git push origin master
   ```

3. **Create and push a tag**:
   ```bash
   git tag v0.1.0
   git push origin v0.1.0
   ```

4. **GitHub Actions will automatically**:
   - Build the application for Linux, Windows, and macOS
   - Create a GitHub Release with all binaries attached
   - The release will be available at: `https://github.com/xtul9/rimworld-workshop-downloader/releases`

### Build Artifacts

The workflow produces the following packages:
- **Linux**: `.deb` (Debian/Ubuntu) and `.rpm` (Fedora/RHEL) packages
- **Windows**: `.msi` installer
- **macOS**: `.dmg` disk image

All artifacts are automatically attached to the GitHub Release.

## See Also

- [Installation](Installation) - Setup instructions
- [Architecture](Architecture) - Technical architecture
- [Troubleshooting](Troubleshooting) - Common issues


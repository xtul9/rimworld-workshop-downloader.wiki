# Architecture

This document describes the technical architecture of Rimworld Workshop Downloader.

## Overview

Rimworld Workshop Downloader is built using Tauri, which combines a Rust backend with a React frontend. The application runs as a single process with no separate backend server.

## Communication Between Components

- **Frontend (React)** communicates with **Backend (Rust)** via Tauri commands (`invoke()`)
- **Real-time Updates**: Backend emits Tauri events for download/update progress
- All backend logic runs in the same process as the Tauri application
- No HTTP server or separate process required

## Performance Optimizations

### Parallel Mod Downloads

- Uses up to 4 parallel SteamCMD instances for faster downloads
- Size-based load balancing distributes mods by file size across instances
- Automatic instance count calculation based on number of mods

### File System Watching

- Uses native file system events (inotify/kqueue/ReadDirectoryChangesW) instead of polling
- Instant detection when mods are downloaded
- Lower CPU usage compared to polling

### Parallel Processing

- **Parallel API Queries**: Batch queries to Steam API with parallel processing
- **Parallel Mod Updates**: Multiple mods can be updated simultaneously after download
- Uses tokio for async/await and parallel task execution

## Tauri Commands (API)

The application uses Tauri commands instead of HTTP endpoints. All commands are defined in `backend/src/commands.rs`.

### Mod Query Commands

- `query_mods(modsPath, ignoredMods)` - Query mods folder for outdated mods
- `list_installed_mods(modsPath)` - List all installed mods (fast, local data only)
- `update_mod_details(mods)` - Fetch detailed Steam API information for mods

### Mod Update Commands

- `update_mods(mods, backupDirectory)` - Update selected mods (with optional backup)
  - Uses parallel SteamCMD instances for faster downloads
  - Emits real-time events: `mod-downloaded`, `mod-updated`

### Backup Commands

- `check_backup(modPath, backupDirectory)` - Check if backup exists for a mod
- `check_backups(mods, backupDirectory)` - Batch check backups for multiple mods
- `restore_backup(modPath, backupDirectory)` - Restore mod from backup
- `restore_backups(mods, backupDirectory)` - Batch restore backups for multiple mods

### Mod Management Commands

- `ignore_update(mods)` - Ignore specific update (creates .ignoredupdate file)
- `undo_ignore_update(mods)` - Undo ignored update
- `check_ignored_updates(mods)` - Check which mods have ignored updates

### Steam Workshop Commands

- `get_file_details(modId)` - Get mod details from Steam Workshop
- `get_file_details_batch(modIds)` - Batch get mod details
- `is_collection(modId)` - Check if file is a collection
- `is_collection_batch(modIds)` - Batch check if files are collections
- `get_collection_details(collectionId)` - Get collection details
- `get_collection_details_batch(collectionIds)` - Batch get collection details
- `download_mod(modId, modsPath)` - Download mod from Steam Workshop

## Tauri Events

The application emits real-time events for download/update progress:

### mod-downloaded

Emitted when a mod is downloaded by SteamCMD.

**Payload:**
```typescript
{
  modId: string
}
```

### mod-updated

Emitted when a mod is successfully updated or fails.

**Payload:**
```typescript
{
  modId: string,
  success: boolean,
  error?: string
}
```

## Backend Modules

### mod_query.rs

Handles querying mods for updates. Scans the mods directory and compares installed versions with Steam Workshop.

### mod_updater.rs

Manages the update process for mods, including backup creation and restoration.

### downloader.rs

Handles downloading mods via SteamCMD. Manages parallel SteamCMD instances and load balancing.

### steam_api.rs

Steam API client for fetching mod information from Steam Workshop. Includes caching and rate limiting.

### cache.rs

API response caching to reduce Steam API calls and improve performance.

### rate_limiter.rs

Rate limiting for API calls to prevent hitting Steam API limits.

## Frontend Architecture

### Components

- `QueryTab.tsx` - Query & Update tab
- `DownloadTab.tsx` - Download mods tab
- `SettingsTab.tsx` - Settings tab
- `ModList.tsx` - Virtualized mod list
- `ContextMenu.tsx` - Global context menu
- `RestoreBackupModal.tsx` - Backup restore modal

### Contexts

- `SettingsContext.tsx` - Application settings
- `ModsContext.tsx` - Mods state management
- `ModsPathContext.tsx` - Mods path management
- `ModalContext.tsx` - Global modal management
- `ContextMenuContext.tsx` - Global context menu

### Utilities

- `settingsStorage.ts` - Settings persistence using Tauri plugin-store
- `api.ts` - API client wrapper for Tauri invoke

## State Management

The application uses React Context API for state management:
- Global settings are managed in `SettingsContext`
- Mods state is managed in `ModsContext`
- UI state (modals, context menus) is managed in respective contexts

## Data Flow

1. User interacts with UI component
2. Component calls Tauri command via `invoke()`
3. Rust backend processes the command
4. Backend emits events for real-time updates
5. Frontend listens to events and updates UI

## See Also

- [Development](Development) - Development setup


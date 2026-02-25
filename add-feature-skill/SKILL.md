---
name: add-feature-skill
description: >
  Guide for adding new features to ProcessBeacon. Covers architecture,
  extension points, patterns, and build process.
---

## Overview

ProcessBeacon is a macOS menu bar app that monitors running user processes via timer-based `/bin/ps` polling, with watch/notify support for tracking when specific processes complete.

## Architecture

ProcessBeacon is a single-file SwiftUI menu bar app (`ProcessBeacon.swift`, ~632 lines). The `@main` struct `ProcessBeaconApp` owns a `@State ProcessScanner` instance as the single source of truth. The scanner polls `/bin/ps` every 5 seconds, parses the output, and exposes filtered/sorted process lists. The popup UI renders inside a `MenuBarExtra(.window)` scene.

State flows one way: `ProcessScanner` holds all mutable state (`processes`, `watchedPids`, `completedProcesses`, `filterText`), views read from it via `@Bindable`, and user actions call scanner methods that mutate state and trigger SwiftUI updates through `@Observable`.

## Key Types

- **`ProcessInfo`** (struct, Identifiable, Equatable) -- Represents a single user process. Fields: `id` (PID), `name`, `fullCommand`, `parentPid`, `cpuPercent`, `elapsedSeconds`, `isWatched`. Computed properties: `elapsedFormatted`, `shortName`, `category`.
- **`ProcessCategory`** (enum, CaseIterable, 7 cases: `build`, `test`, `node`, `runtime`, `infra`, `devtool`, `other`) -- Categorizes processes by command string matching. Each case provides an `icon` (SF Symbol name) and `color`.
- **`ProcessScanner`** (@Observable class) -- Core scanner. Runs `/bin/ps -eo pid,ppid,etime,pcpu,command`, parses output, filters system processes via `shouldFilter()`, tracks watched PIDs, sends `UserNotifications` when watched processes disappear. Exposes `filteredProcesses` for search.
- **`PopupView`** (View) -- Main popup with header, watched section, completed section, search bar, process list, and footer. Takes `@Bindable var scanner: ProcessScanner`.
- **`ProcessRow`** (View) -- Renders a single process with category icon, name, PID, elapsed time, CPU badge, hover-to-reveal full command, and watch toggle button.

## How to Add a Feature

1. **Add model fields** -- If your feature needs new data, add properties to `ProcessInfo` or create a new struct. Update the initializer in `scan()` where `ProcessInfo` instances are created.
2. **Extend the scanner** -- Add state properties to `ProcessScanner` (they will automatically be observable). Add methods for any new logic. If you need new data from `ps`, modify the `arguments` array and `parsePsLine()`.
3. **Add UI** -- Create a new view or add a section to `PopupView`. Follow the existing pattern: a section label with `HStack` + SF Symbol + uppercase text, then a `ForEach` over the relevant data.
4. **Wire into PopupView** -- Insert your new section in the `VStack(spacing: 0)` body of `PopupView`, between appropriate `Divider()` calls.
5. **Rebuild** -- Run `bash build.sh` to compile and package.

## Extension Points

- **New ProcessCategory cases** -- Add a case to the enum, add matching logic in `ProcessInfo.category` (the computed property uses command string matching), and provide `icon`/`color` values.
- **New popup sections** -- Follow the pattern of `watchedSection` or `completedSection`: a `VStack` with a section header and a `ForEach` over filtered scanner data.
- **Extend scan() parsing** -- Modify the `ps` arguments to include additional columns (e.g., `rss` for memory), update `PsEntry` and `parsePsLine()`, and propagate new fields to `ProcessInfo`.
- **Notification customization** -- Modify `sendNotification()` in `ProcessScanner` to change notification content, add categories, or add action buttons via `UNNotificationAction`.
- **New filter modes** -- Extend `filteredProcesses` or add additional computed properties on `ProcessScanner` for different filtering/sorting strategies.
- **Process actions** -- Follow the watch/unwatch pattern: add a `Set` or `Dictionary` for state, a toggle method, and a button in `ProcessRow`.

## Conventions

- **Naming**: Types use PascalCase, properties use camelCase. Category enum cases are lowercase.
- **SF Symbols**: All icons use SF Symbols (e.g., `"hammer.fill"`, `"eye.fill"`, `"antenna.radiowaves.left.and.right"`). Use filled variants for active/selected states.
- **@Observable**: `ProcessScanner` is the single `@Observable` class. Views receive it via `@Bindable` (for two-way binding) or as a plain property (read-only). No `@Published` -- the `@Observable` macro handles change tracking.
- **Hover pattern**: `ProcessRow` uses `@State private var isHovered = false` with `.onHover { isHovered = $0 }` to reveal details (full command) and adjust button opacity on hover.
- **System process filtering**: The `shouldFilter()` method contains a hardcoded list of system process substrings. Add new entries to exclude unwanted processes from the list.
- **Menu bar label**: The `menuBarText` computed property on `ProcessScanner` controls what appears in the menu bar. Keep it minimal (currently shows watched count).

## Build & Test

Run `bash build.sh` from the repo root. This invokes `swiftc -parse-as-library -O` to compile `ProcessBeacon.swift` into a macOS app bundle with `LSUIElement=true` (no Dock icon). The output is `ProcessBeacon.app`. No Xcode project is needed. Requires macOS 14.0+.

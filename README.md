# Clipaste Spec

## 1. Overview

**Clipaste** is a keyboard-first clipboard history app built for desktop users who frequently move text, screenshots, images, and rich text between applications.

The product is inspired by the convenience of **Windows Win+V**, but designed as a more polished, full-featured cross-platform utility with strong support for developer workflows, browser workflows, screenshot reuse, and rich text handling.

Clipaste should feel:

- fast
- lightweight
- reliable
- keyboard-driven
- local-first
- privacy-aware

---

## 2. Product Goal

Enable users to quickly recover, search, preview, and reuse previously copied or cut clipboard content across apps using a simple global shortcut.

Clipaste should remove friction from workflows such as:

- taking screenshots and reusing them later
- copying text between browsers, editors, terminals, and SSH sessions
- moving formatted content between apps
- recovering clipboard content that would otherwise be lost
- keeping frequently used snippets pinned and ready

---

## 3. Core Use Cases

### 3.1 Screenshot reuse

A user takes a screenshot, then later wants to paste that screenshot into another app without taking it again.

### 3.2 Text movement across apps

A user copies text from:

- a browser
- a code editor
- a terminal
- an SSH session
- a documentation tool
- chat/email apps

They later want to retrieve and paste that text again.

### 3.3 Rich text preservation

A user copies formatted content and wants formatting preserved where possible, while still allowing a plain-text fallback when pasting into terminals or editors.

### 3.4 Quick recall with shortcut

A user presses a global shortcut, sees recent clipboard history instantly, searches or navigates with the keyboard, and pastes the selected item.

### 3.5 Snippet reuse

A user pins or favorites frequently used text snippets, commands, links, or images for repeated use.

---

## 4. Target Users

### Primary users

- developers
- designers
- researchers
- writers
- support staff
- power users
- office/productivity users

### Strong-fit workflows

- browser ↔ editor
- editor ↔ terminal
- terminal ↔ SSH
- docs ↔ chat/email
- screenshot ↔ collaboration tools

---

## 5. Product Scope

## In scope

- clipboard history
- image/screenshot support
- text support
- rich text support
- global shortcut access
- search
- pinning/favorites
- paste / copy again actions
- launch at login
- local persistence
- privacy controls
- cross-platform desktop releases

## Out of scope for v1

- cloud sync
- team sharing
- OCR
- AI categorization
- mobile support
- snippet expansion/macros
- browser extensions
- encrypted cross-device sync

---

## 6. Platform Targets

Clipaste will be shipped as a desktop app for:

- macOS
- Windows
- Linux

Releases will be published through **GitHub Releases**.

### Packaging goals

- macOS: signed app bundle and installer/distributable format
- Windows: installer/distributable format
- Linux: AppImage and at least one package format such as `.deb`

---

## 7. Core Features

## 7.1 Clipboard history

Clipaste must store a rolling history of clipboard items.

Supported item types:

- plain text
- rich text / formatted text
- HTML
- images
- screenshots
- links / URLs
- file references or paths if feasible in v1

Each captured item should include:

- unique ID
- type
- preview
- timestamp
- source app if available
- pin/favorite state

---

## 7.2 Global shortcut

Clipaste must be accessible through a user-configurable global shortcut.

Default behavior:

- opens the Clipaste popup instantly
- focuses search input automatically
- shows recent clipboard history

The shortcut must be:

- fast
- consistent
- user-configurable in settings

---

## 7.3 Search and filtering

Users must be able to search clipboard history immediately after opening Clipaste.

Search should support:

- plain text matching
- recent-first results
- pinned items visibility
- filtering by item type in later versions

---

## 7.4 Screenshot and image support

Clipaste must support screenshots and copied images.

Requirements:

- capture image clipboard items
- generate lightweight previews/thumbnails
- display thumbnails in the popup list
- allow recopy/paste of images
- persist image metadata and image file reference

---

## 7.5 Rich text support

Clipaste must preserve rich text formats where possible.

Requirements:

- store formatted clipboard representations when available
- allow paste with formatting into compatible apps
- provide a plain-text fallback option

Supported formats may include:

- HTML
- RTF
- plain text fallback

---

## 7.6 Pinned items and favorites

Users must be able to:

- pin important items
- mark items as favorites
- keep pinned items from being deleted by history limits

Pinned items should be easy to surface and search.

---

## 7.7 Recopy and paste actions

For each history item, Clipaste should support:

- copy again to clipboard
- paste into the current active app
- paste as plain text
- pin/unpin
- delete from history

---

## 7.8 Launch at login

Clipaste should support automatic startup when the user logs in.

This is required because a clipboard utility is expected to be always available.

---

## 7.9 Menu bar / tray presence

Clipaste should run primarily as a background utility with a lightweight presence in:

- macOS menu bar
- Windows system tray
- Linux tray where supported

The app should not require a large always-open window.

---

## 7.10 History management

Users must be able to:

- clear all history
- delete single items
- set history size limit
- exclude pinned items from cleanup

---

## 8. Privacy and Security

Clipboard apps can capture sensitive content. Privacy controls are mandatory.

## 8.1 Excluded apps

Users should be able to exclude apps from clipboard capture, such as:

- password managers
- banking apps
- private terminals
- sensitive work apps

## 8.2 Pause capture

Users should be able to temporarily pause clipboard monitoring.

## 8.3 Clear history

Users should be able to wipe history quickly.

## 8.4 Sensitive data handling

Clipaste should avoid unnecessary exposure of captured content by:

- storing data locally only
- minimizing background processing
- never requiring cloud sync in v1

## 8.5 Local-first design

All captured clipboard history should remain on-device in v1.

---

## 9. UX Requirements

## 9.1 Popup behavior

When the shortcut is pressed:

- Clipaste opens instantly
- recent items appear at the top
- search is focused automatically
- the UI is usable entirely with keyboard

## 9.2 Keyboard-first interactions

Required keyboard support:

- arrow keys to navigate
- Enter to paste selected item
- shortcut to copy selected item again
- shortcut to paste as plain text
- Esc to close
- search by typing immediately

## 9.3 Item previews

### Text items

Show:

- first 1–3 lines
- source app if available
- timestamp

### Image items

Show:

- thumbnail
- image dimensions if practical
- timestamp

### Rich text items

Show:

- simplified preview
- indication that formatting exists

## 9.4 Performance expectations

Clipaste should feel:

- instant on shortcut invocation
- fast when searching
- stable with large history sets

---

## 10. Functional Requirements

## 10.1 Clipboard capture

The app must detect clipboard changes and ingest supported content types.

Requirements:

- monitor clipboard changes continuously while running
- avoid duplicate history entries when possible
- normalize data into internal item types
- persist history items locally

## 10.2 Clipboard item model

Each clipboard item should support:

- `id`
- `kind`
- `source_app`
- `created_at`
- `updated_at`
- `is_pinned`
- `is_favorite`
- `hash`
- `preview_text`
- `plain_text`
- `rich_text`
- `html`
- `image_path`
- `mime_type`
- `metadata_json`

## 10.3 History ordering

Clipboard history should default to:

- most recent first

## 10.4 Deduplication

The app should support deduplication rules such as:

- exact duplicate text copied repeatedly
- identical images copied repeatedly

Deduplication should be configurable later if needed.

## 10.5 Persistence

Clipboard history must survive app restarts.

## 10.6 Settings

Required settings:

- launch at login
- global shortcut
- history limit
- theme
- excluded apps
- paste as plain text behavior
- image retention rules if needed

---

## 11. Non-Functional Requirements

## 11.1 Performance

- popup should open quickly
- history browsing should remain smooth
- search should be near-instant for normal history sizes

## 11.2 Reliability

- clipboard capture should work consistently
- the app should not corrupt history
- startup behavior should be predictable

## 11.3 Resource usage

- low memory footprint
- low CPU usage while idle
- efficient thumbnail storage

## 11.4 Portability

The codebase should support desktop builds for:

- macOS
- Windows
- Linux

## 11.5 Maintainability

The app should be structured in a way that supports:

- feature growth
- platform-specific adapters
- testable Rust logic
- clean frontend/backend boundaries

---

## 12. Technical Architecture

## 12.1 Stack

### Desktop framework

- Tauri 2

### Frontend

- Vite
- React
- TypeScript
- Tailwind CSS
- daisyUI

### Backend/core

- Rust

### Storage

- SQLite for clipboard history
- lightweight settings storage for preferences

### Distribution

- GitHub Actions
- GitHub Releases

---

## 12.2 High-level architecture

### Frontend responsibilities

- popup UI
- search and filtering
- previews
- settings screen
- keyboard interactions
- tray/menu interactions where routed through Tauri

### Rust core responsibilities

- clipboard monitoring
- clipboard item normalization
- persistence
- shortcut registration
- paste/copy commands
- platform-specific integrations

### Storage responsibilities

- clipboard history table(s)
- pinned/favorite state
- metadata
- settings

---

## 13. Data Model

## 13.1 Clipboard item entity

```ts
type ClipboardItemKind = "text" | "html" | "rtf" | "image" | "file" | "url";

interface ClipboardItem {
  id: string;
  kind: ClipboardItemKind;
  sourceApp?: string;
  createdAt: string;
  isPinned: boolean;
  isFavorite: boolean;
  hash?: string;
  previewText?: string;
  plainText?: string;
  html?: string;
  rtf?: string;
  imagePath?: string;
  mimeType?: string;
  metadata?: Record<string, unknown>;
}
```

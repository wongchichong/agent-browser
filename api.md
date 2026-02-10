# agent-browser Programmatic API Reference

This document provides a comprehensive reference for the programmatic API of `agent-browser`. It is intended for developers who want to integrate `agent-browser` into their own Node.js applications.

---

## Table of Contents
- [BrowserManager](#browsermanager)
- [IOSManager](#iosmanager)
- [Command Execution](#command-execution)
- [Error Handling](#error-handling)
- [Daemon Management](#daemon-management)
- [Accessibility Snapshots](#accessibility-snapshots)
- [Protocol & Utility Functions](#protocol--utility-functions)
- [Core Types](#core-types)

---

## BrowserManager

The `BrowserManager` class (from `src/browser.ts`) is the primary interface for controlling desktop browsers (Chromium, Firefox, WebKit) using Playwright.

### Usage Example
```typescript
import { BrowserManager } from 'agent-browser';

const browser = new BrowserManager();
await browser.launch({ headless: true });

const page = browser.getPage();
await page.goto('https://example.com');

const snapshot = await browser.getSnapshot();
console.log('Page Snapshot:', snapshot.tree);

await browser.close();
```

### Public Methods

#### `launch(options: LaunchCommand): Promise<void>`
Launches a browser instance or connects to an existing one via CDP or a cloud provider.
- **Example:** `await browser.launch({ browser: 'chromium', headless: false });`

#### `close(): Promise<void>`
Closes the browser instance and all open pages/contexts.
- **Example:** `await browser.close();`

#### `isLaunched(): boolean`
Checks if the browser is currently running.
- **Example:** `if (browser.isLaunched()) { ... }`

#### `getPage(): Page`
Returns the currently active Playwright `Page` object.
- **Example:** `const page = browser.getPage();`

#### `getPages(): Page[]`
Returns all open Playwright `Page` objects.

#### `getActiveIndex(): number`
Returns the index of the currently active page.

#### `newTab(url?: string): Promise<{ index: number; total: number }>`
Opens a new tab. If `url` is provided, it navigates to it.
- **Example:** `await browser.newTab('https://google.com');`

#### `switchTo(index: number): Promise<{ index: number; url: string; title: string }>`
Switches focus to the tab at the specified index.
- **Example:** `await browser.switchTo(1);`

---

## Command Execution

The `executeCommand` function (from `src/actions.ts`) allows you to run JSON-based commands against a `BrowserManager` instance. This is used by the daemon and CLI but can also be used programmatically.

### Usage Example
```typescript
import { BrowserManager, executeCommand } from 'agent-browser';

const browser = new BrowserManager();
await browser.launch({ headless: true });

const response = await executeCommand({
  id: 'cmd-1',
  action: 'navigate',
  url: 'https://example.com'
}, browser);

console.log('Response:', response);
```

### Command Chaining
You can chain a command with a tab switch by providing `subaction` and `subargs`.
```typescript
await executeCommand({
  id: 'cmd-2',
  action: 'tab_switch',
  index: 0,
  subaction: 'snapshot',
  subargs: { interactive: true }
}, browser);
```

#### `closeTab(index?: number): Promise<{ closed: number; remaining: number }>`
Closes a specific tab or the active one.

#### `getSnapshot(options?: SnapshotOptions): Promise<EnhancedSnapshot>`
Generates an accessibility tree with interactive element refs.
- **Example:** `const snapshot = await browser.getSnapshot({ interactive: true });`

#### `getLocator(selectorOrRef: string): Locator`
Returns a Playwright `Locator` for a CSS selector or a ref (e.g., `@e1`).
- **Example:** `await browser.getLocator('@e1').click();`

#### `evaluate<T>(script: string, ...args: unknown[]): Promise<T>`
Executes JavaScript in the page context.
- **Example:** `const title = await browser.evaluate('document.title');`

#### `startRecording(outputPath: string, url?: string): Promise<void>`
Starts recording the browser session to a `.webm` file.
- **Example:** `await browser.startRecording('session.webm');`

#### `stopRecording(): Promise<{ path: string; frames: number; error?: string }>`
Stops the recording.

### Advanced Interaction

#### `startScreencast(callback: (frame: ScreencastFrame) => void, options?: ScreencastOptions): Promise<void>`
Starts streaming base64 viewport frames via CDP.
```typescript
await browser.startScreencast((frame) => {
  console.log('Received frame:', frame.metadata.timestamp);
});
```

#### `injectMouseEvent(params: MouseEventParams): Promise<void>`
Injects a raw mouse event (move, click, wheel) via CDP.

#### `injectKeyboardEvent(params: KeyboardEventParams): Promise<void>`
Injects a raw keyboard event via CDP.

---

## IOSManager

The `IOSManager` class (from `src/ios-manager.ts`) provides a 1:1 API parity for controlling iOS Simulators and real devices via Appium.

### Usage Example
```typescript
import { IOSManager } from 'agent-browser';

const ios = new IOSManager();
await ios.launch({ device: 'iPhone 15' });

await ios.navigate('https://example.com');
const title = await ios.getTitle();

await ios.tap('@e1'); // Tap by ref
await ios.close();
```

### Public Methods

#### `launch(options?: { device?: string; udid?: string }): Promise<void>`
Launches the iOS simulator/device and Safari.

#### `navigate(url: string): Promise<{ url: string; title: string }>`
Navigates Safari to the specified URL.

#### `getSnapshot(options?: { interactive?: boolean }): Promise<IOSEnhancedSnapshot>`
Generates a mobile-friendly accessibility snapshot.

#### `tap(selector: string): Promise<void>`
Performs a tap on the element. Supports refs.

#### `swipe(direction: 'up' | 'down' | 'left' | 'right', options?: { distance?: number }): Promise<void>`
Performs a swipe gesture.

---
---

## Error Handling

#### `toAIFriendlyError(error: unknown, selector: string): Error`
Converts raw Playwright errors into readable, actionable messages for AI agents.
- **Example:**
```typescript
try {
  await locator.click();
} catch (err) {
  throw toAIFriendlyError(err, '@e1');
}
// Returns: "Element @e1 not found or not visible. Run 'snapshot' to see current page elements."
```

---

## Daemon Management

The `src/daemon.ts` module manages the background process that keeps the browser instance alive between CLI commands.

### Public Functions

#### `startDaemon(options?: { streamPort?: number; provider?: string }): Promise<void>`
Starts the daemon server.
- **Example:** `await startDaemon({ streamPort: 9223 });`

#### `isDaemonRunning(session?: string): boolean`
Checks if a daemon is running for the given session.

#### `getConnectionInfo(session?: string): { type: 'unix', path: string } | { type: 'tcp', port: number }`
Gets the connection info for the daemon's socket or port.

---

## Accessibility Snapshots

The `src/snapshot.ts` module contains the logic for generating AI-friendly accessibility trees.

#### `getEnhancedSnapshot(page: Page, options?: SnapshotOptions): Promise<EnhancedSnapshot>`
Generates a snapshot with deterministic `refs` (e.g., `@e1`, `@e2`).

### `SnapshotOptions`
- `interactive`: boolean - Include only interactive elements.
- `cursor`: boolean - Include elements with `cursor: pointer`.
- `compact`: boolean - Remove empty structural elements.
- `maxDepth`: number - Limit the tree depth.

---

## Protocol & Utility Functions

The `src/protocol.ts` module handles command parsing and response serialization.

#### `parseCommand(input: string): ParseResult`
Validates a JSON string against the command schema.
- **Example:** `const result = parseCommand('{"action": "navigate", "url": "..."}');`

#### `serializeResponse(response: Response): string`
Converts a response object to a JSON string.

---

## Core Types

### `Command`
The base type for all actions.
```typescript
interface Command {
  id: string;
  action: string;
  // ... other action-specific fields
}
```

### `Response<T>`
The standard response format.
```typescript
type Response<T = any> = {
  id: string;
  success: true;
  data: T;
} | {
  id: string;
  success: false;
  error: string;
}
```

### `EnhancedSnapshot`
```typescript
interface EnhancedSnapshot {
  tree: string;      // Formatted tree string for AI consumption
  refs: RefMap;      // Mapping of refs (e.g., 'e1') to element metadata
}
```

# BSL_Webview

**BSL_Webview** is a native web view library for the **Bonezegei Scripting Language (BSL)**. It opens a native window that renders HTML pages, loads local or remote URLs, and runs until the window is closed. It supports Windows and Linux.

## Table of Contents

- [Installation](#installation)
- [Getting Started](#getting-started)
- [Examples](#examples)
- [API Reference](#api-reference)
- [Optimization Levels](#optimization-levels)
- [Platform Notes](#platform-notes)
- [License and Author](#license-and-author)

## Installation

Install the library through the BSL Package Manager:

```bash
bzg install webview
```

Alternatively, load the library directly in a `.bzg` script:

```javascript
include("lib/webview.bzg");
```

Windows and Linux native libraries are available in the project distribution:

- Windows: `bsl_webview.dll`
- Linux: `bsl_webview.so`

## Getting Started

Create a webview object, load a page, and run the window. `run()` blocks until the window is closed.

```javascript
include("lib/webview.bzg");

var wb = webview(800, 600, "My App", 0, 2);

wb.html("index.html");
wb.run();
```

`html()` loads a local file relative to the current working directory. `url()` loads a web address.

## Examples

### Load a Local HTML File

```javascript
include("lib/webview.bzg");

var wb = webview(1024, 768, "Dashboard");

wb.html("index.html");
wb.run();
```

### Load a Website

```javascript
include("lib/webview.bzg");

var wb = webview(1280, 720, "Website");

wb.url("https://bonezegei.com");
wb.run();
```

### Fullscreen Window

```javascript
include("lib/webview.bzg");

var wb = webview(1920, 1080, "Kiosk", 1);

wb.html("index.html");
wb.run();
```

On Windows, fullscreen mode removes the title bar and borders and covers the monitor that contains the window.

### Close the Window from Code

`close()` terminates the message loop, so `run()` returns. It only has an effect while `run()` is active, so call it from a native callback or another thread, not before `run()`.

## API Reference

### Constructor

| Function | Return Value | Description |
| :--- | :--- | :--- |
| `webview(width, height, title, fullscreen, optimizeLevel)` | `object` | Creates a webview window object. All parameters are optional. |

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `width` | `number` | `800` | Window width in pixels. |
| `height` | `number` | `600` | Window height in pixels. |
| `title` | `string` | `"Webview Window"` | Window title. |
| `fullscreen` | `number` | `0` | `1` opens the window in fullscreen mode, `0` opens a normal window. |
| `optimizeLevel` | `number` | `2` | Linux rendering and WebKit optimization level. See [Optimization Levels](#optimization-levels). |

### Methods

| Method | Return Value | Description |
| :--- | :--- | :--- |
| `wb.url(address)` | `1` or `0` | Navigates the window to a URL. Returns `0` if the object is invalid. |
| `wb.html(fileName)` | `1` or `0` | Loads a local HTML file from the current working directory. Returns `0` if the object is invalid. |
| `wb.run()` | `1` or `0` | Shows the window and blocks until it is closed. The webview is destroyed afterward, so do not call other methods on the object after `run()` returns. Returns `0` if the object is invalid. |
| `wb.close()` | `1` or `0` | Terminates the message loop so `run()` returns. Returns `0` if the object is invalid. |
| `wb.optimize(level)` | `1` | Reserved for compatibility. Optimizations are applied when the object is created. |

## Optimization Levels

The `optimizeLevel` parameter applies to Linux only. On Windows it has no effect.

| Level | Behavior |
| :--- | :--- |
| `0` | No environment or WebKit tuning. Default WebKit and GTK behavior is used. |
| `1` | Enables GPU, JIT, and WebKit performance settings. The GDK backend is not changed. |
| `2` | Same as `1`, and forces the X11 (XWayland) GDK backend to improve VNC throughput. This is the default. |

## Platform Notes

### Windows

- Uses the Microsoft Edge WebView2 runtime. It must be installed on the machine.
- Fullscreen mode is borderless and fills the monitor that contains the window.
- The window is DPI aware, so it renders sharply on scaled displays.

### Linux

- Requires GTK 3 and WebKit2GTK.
- Applies the performance settings described in [Optimization Levels](#optimization-levels) when the level is greater than `0`.
- Fullscreen mode sets the window size to `width` x `height` and does not change the window decorations.

## License and Author

- **Author:** Jofel Batutay ([Bonezegei](https://github.com/bonezegei))
- **Website:** [bonezegei.com](https://bonezegei.com)

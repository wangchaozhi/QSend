<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="QSend Logo" />

# QSend

**A fast, lightweight Native C++ desktop HTTP API workbench — local collections, environments, and Postman import/export.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/QSend?color=007aff&label=Release)](https://github.com/wangchaozhi/QSend/releases)
[![Build, test and release](https://github.com/wangchaozhi/QSend/actions/workflows/ci-release.yml/badge.svg)](https://github.com/wangchaozhi/QSend/actions/workflows/ci-release.yml)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/QSend?style=flat&color=f59e0b)](https://github.com/wangchaozhi/QSend/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/QSend/releases/latest)

</div>

---

QSend is a Native C++17 desktop HTTP API debugging workbench built with Qt Widgets, Qt Network, and CMake for everyday Postman-style request testing.

This is an extensible MVP currently focused on HTTP requests, response inspection, local collections, and environment management.

**[Development Roadmap](ROADMAP.md)**: Outlines the phased plan from the initial release toward a multi-request workbench, Postman v2.1/v3.0 migration, scripting & automation, API specs, multi-protocol support, and team collaboration. Planned items do not represent currently implemented features.

![QSend Desktop UI](docs/images/qsend-preview.png)

CI builds, 18 functional tests, and deployed package verification pass on Windows x64, macOS Universal, and Linux x64, with additional live public HTTPS verification on Windows. See [TEST_REPORT.md](TEST_REPORT.md).

## Download & Run

Download the package for your platform from [GitHub Releases](https://github.com/wangchaozhi/QSend/releases):
- **Windows x64**: extract and run `QSend.exe`
- **macOS Universal**: open and run `QSend.app`
- **Linux x64**: extract and run `./run-qsend.sh`

Keep all bundled runtime files in the package directory; no separate Qt installation is required.

Pushing a `vX.Y.Z` tag matching the CMake version triggers cross-platform builds, tests, deployment checks, and automatic release publishing. See [docs/RELEASING.md](docs/RELEASING.md) for architecture, dependencies, signing notes, and verification steps.

For an offline demo, run `python scripts/run-demo-server.py` from the source directory and import `examples/local-demo.postman_collection.json` in QSend to test local `GET`, JSON `POST`, `404`, and request cancellation. The demo server binds only to `127.0.0.1:8765` (stop with `Ctrl+C`). Python is only used for this optional demo server; QSend itself is a native C++ application.

## Features

- Common HTTP methods and custom methods; toggleable query parameters and request headers.
- Four body modes: None, JSON, plain text, and `application/x-www-form-urlencoded`.
- Bearer Token, Basic Auth, and `{{variable}}` environment variable substitution.
- Asynchronous requests, configurable timeout, request cancellation, and optional same-origin redirect following (up to 10 hops).
- Status code, elapsed time, response size, response headers, raw response, and formatted JSON viewer.
- Locally saved request collections, request history, multiple environments, and Postman v2.1 Collection JSON import/export.
- Copy as cURL, copy response, and save response to file.

Responses are capped at **10 MiB**; larger responses stop cleanly with a clear truncation notice. HTTP 4xx/5xx response bodies remain inspectable. Automatic redirects are restricted to same-origin (matching scheme, host, and port); cross-origin redirects are blocked with a notice.

## Building from Source

Requires CMake 3.21+, a C++17 compiler, and Qt 6.5+ (**Widgets** and **Network** modules; **Qt Test** if building tests). On Windows, your Qt kit must match your compiler (e.g., MSVC 2022 x64 with `msvc2022_64`).

Open `CMakeLists.txt` in Qt Creator and select a matching Qt 6 Kit to build and run.

On Windows, you can also use the helper script (auto-detects MSVC, CMake, and Ninja):

```powershell
.\scripts\build-windows.ps1 -QtPath C:\Qt\6.8.3\msvc2022_64 -DeployDir .\dist
```

Or build from the command line using `CMAKE_PREFIX_PATH`:

```sh
cmake -S . -B build -DCMAKE_PREFIX_PATH="<Qt install dir>/<version>/<toolchain>" -DBUILD_TESTING=ON
cmake --build build --config Release --parallel
ctest --test-dir build -C Release --output-on-failure
```

You can also pass `-DQt6_DIR="<Qt install dir>/<version>/<toolchain>/lib/cmake/Qt6"` instead of `CMAKE_PREFIX_PATH`.

For single-config generators on Linux/macOS, add `-DCMAKE_BUILD_TYPE=Release`. Full Windows example in **x64 Native Tools Command Prompt for VS 2022**:

```bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_PREFIX_PATH="C:/Qt/6.8.3/msvc2022_64" -DBUILD_TESTING=ON
cmake --build build --config Release --parallel
set "PATH=C:\Qt\6.8.3\msvc2022_64\bin;%PATH%"
ctest --test-dir build -C Release --output-on-failure
build\Release\QSend.exe
```

Single-config generators (Ninja / Makefile) output `build/QSend` (`build/QSend.exe` on Windows, `build/QSend.app` on macOS). Use `-DBUILD_TESTING=OFF` to build only the application.

To bundle Windows runtime dependencies into a standalone folder:

```bat
mkdir dist
copy build\Release\QSend.exe dist\QSend.exe
C:\Qt\6.8.3\msvc2022_64\bin\windeployqt.exe --release dist\QSend.exe
```

## Usage

1. Create a new request and enter a name, HTTP method, and full `http://` or `https://` URL.
2. Add key-value rows in **Params** / **Headers**; uncheck rows to keep them without sending.
3. Choose a body mode in **Body** and authentication in **Auth**, then send the request.
4. Save requests to reopen from the left collection tree, or restore previous runs from **History**.

Environment variables use double braces. With `baseUrl = http://localhost:8080` and `token = your-token` active:

```text
URL:   {{baseUrl}}/api/users
Token: {{token}}
```

Variables work in URLs, params, headers, bodies, and auth fields; referencing an undefined variable triggers an error before sending. Disabled variables, params, and headers are excluded.

Form bodies take **one `key=value` pair per line** and are automatically UTF-8 URL-encoded (spaces as `+`). The first `=` splits key and value; empty values and duplicate keys are supported. Do not pre-encode the entire body as `a=1&b=2`:

```text
name=张三
message=hello world&more
empty=
tag=one
tag=two
```

The **Params** table also accepts raw text and handles URL encoding automatically while preserving existing query parameters in the URL bar.

cURL export uses **POSIX shell** quoting (suitable for Bash / zsh / Git Bash; not guaranteed for Windows CMD / PowerShell), includes resolved auth values, and intentionally omits `-L` due to differing cross-origin redirect rules.

## Data & Compatibility Scope

Collections, history, environments, and saved auth settings are stored as **unencrypted local JSON** in `workspace.json` under `QStandardPaths::AppDataLocation` (on Windows: `%APPDATA%\QSend\QSend\workspace.json`). History stores request configuration and execution summaries, not response bodies. Writes are atomic and corrupted files are reported cleanly.

Specify a custom workspace via `QSend.exe --workspace path/to/workspace.json`. Shortcuts: `Ctrl+Enter` send, `Ctrl+S` save, `Ctrl+N` new. The preview pane displays up to the first 1 MiB; saving writes all received data (up to 10 MiB).

Postman import supports nested folders (flattened as `Folder / Request`), query params, headers, raw JSON/text, urlencoded forms, and Bearer/Basic auth. Exports use Postman Collection v2.1 format with extra QSend metadata fields for timeout and redirect settings.

Not currently included: WebSocket, gRPC, JavaScript pre-request scripts/assertions, cloud sync, OAuth flows, multipart file uploads, certificate management, or automatic cookie jar management. QSend sends one request at a time and does not claim full Postman parity.

## Code Structure

```text
src/
  main.cpp                  Application entry point
  core/
    models.*                Request, response, workspace models & variable substitution
    requestengine.*         Request assembly, async networking, cancel/timeout, cURL export
    workspacestore.*        JSON persistence & Postman Collection import/export
  ui/
    mainwindow.*            Main window, request editor, response viewer
    keyvaluetable.*         Toggleable key-value table
    jsonhighlighter.*       JSON syntax highlighter
    theme.h                 UI styling
tests/
  core_tests.cpp            Local HTTP peer & persistence tests
  ui_tests.cpp              UI workflow tests
```

Core network tests run against a local `QTcpServer` with no external network dependencies, verifying JSON payloads, URL encoding, auth, form encoding, HTTP error responses, timeouts, cancellation, redirects, truncation, persistence, and collection round-trips.

## License

QSend source code is licensed under the [MIT License](LICENSE). Qt and third-party components remain subject to their respective licenses.

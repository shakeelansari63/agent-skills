---
name: wails
description: >
  Expert skill for building native desktop applications in Go with Wails v3. Use whenever a Go
  desktop app, webview app, or GUI is being built, reviewed, or debugged — any mention of Wails v3,
  wails3, application.New, services, frontend bindings, or a frontend talking to a Go backend via
  Wails v3.
---

# Wails v3: Native Desktop Apps in Go

Wails v3 builds native desktop applications with a Go backend and a web frontend rendered in the platform webview (WebKit on macOS/Linux, WebView2 on Windows). The Go backend and embedded frontend assets ship in a single native binary.

## Lean Project Structure

Keep the repository focused on source and app metadata. Do not copy the entire Wails template build scaffold into the repository.

```text
myapp/
├── main.go
├── go.mod
├── go.sum
├── Taskfile.yaml
├── build/
│   ├── appicon.png              # packaging icon source (committed)
│   └── config.yml               # app metadata + dev mode config (committed)
├── internal/
│   ├── models/                  # shared JSON-tagged types
│   └── ...                      # domain packages, repositories, tests
├── frontend/
│   ├── dist/                    # built assets (gitignored; .gitkeep tracked)
│   ├── bindings/                # generated TS bindings (gitignored)
│   ├── public/                  # static assets (logo, favicon)
│   ├── src/
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   └── vite.config.ts
└── .github/
    └── workflows/               # CI and release workflows
```

Rules for a lean setup:

- **Commit only `build/appicon.png` and `build/config.yml` under `build/`.**
- Do **not** commit copied Wails template platform folders or build task files (`build/darwin/`, `build/linux/`, `build/windows/`, `build/ios/`, `build/docker/`, `build/Taskfile.yml`, platform `Taskfile.yml` files). They are generated from `build/config.yml` by Wails CLI commands/tasks and should be gitignored.
- Keep platform packaging assets generated:
  - `wails3 generate icons` creates `build/windows/icon.ico` and `build/darwin/icons.icns` from `build/appicon.png`.
  - `wails3 update build-assets` creates/updates platform metadata such as `Info.plist`, `info.json`, manifests, desktop files and packaging configs.
  - `wails3 generate syso`, `wails3 generate .desktop`, and `wails3 generate appimage` generate Windows resources, Linux desktop entries, and Linux AppImages.
- Keep a **standalone root `Taskfile.yaml`** (or `Taskfile.yml`) for orchestration: install frontend dependencies, generate bindings, build frontend, generate icons/metadata, build the Go binary, package, run, test, vet, clean. You do not need Wails' generated `build/Taskfile.yml` include graph just to build and package.
- Track `frontend/dist/.gitkeep` and ignore `frontend/dist/*` (except `.gitkeep`). `//go:embed all:frontend/dist` fails when the directory has no files, so a clean checkout must still contain a placeholder. With Vite `emptyOutDir: true`, restore `.gitkeep` after builds (for example with a small `closeBundle` plugin) or preserve it via the build script.
- Ignore generated output: `frontend/bindings/`, `frontend/dist/*`, `bin/`, `dist/`, `.task/`, `*.syso`, and `build/{darwin,ios,linux,windows}/`.

## Wails v3 Core Architecture

### Canonical `main.go`

```go
package main

import (
	"embed"
	"log"

	"github.com/wailsapp/wails/v3/pkg/application"
)

//go:embed all:frontend/dist
var assets embed.FS

//go:embed build/appicon.png
var appIcon []byte

var version = "dev"

func main() {
	app := application.New(application.Options{
		Name:        "myapp",
		Description: "Example desktop application",
		Icon:        appIcon,
		Services: []application.Service{
			application.NewService(NewGreetService()),
		},
		Assets: application.AssetOptions{
			Handler: application.AssetFileServerFS(assets),
		},
		Mac: application.MacOptions{
			ApplicationShouldTerminateAfterLastWindowClosed: true,
		},
	})

	app.Window.NewWithOptions(application.WebviewWindowOptions{
		Title:  "myapp",
		Width:  1024,
		Height: 768,
		URL:    "/",
		Linux: application.LinuxWindow{
			Icon: appIcon,
		},
	})

	if err := app.Run(); err != nil {
		log.Fatal(err)
	}
}
```

- Use the v3 manager API: `app.Window.NewWithOptions(...)`, `app.Event.On(...)`, `app.Menu.New()`, `app.SystemTray.New()`.
- Wails v3 separates application creation, window creation, and execution (`app.Run()`).
- Embed the built frontend with `//go:embed all:frontend/dist` and serve it with `application.AssetFileServerFS`.
- Embed `build/appicon.png` for the runtime/window icon. If the UI also displays a logo, copy the same image to `frontend/public/` and keep both files in sync.

### Services: The v3 Binding Model

Services replace older global bindings. A service is a plain Go struct whose exported methods are exposed to the frontend:

```go
type GreetService struct {
	app *application.App
	mu  sync.RWMutex
}

func NewGreetService(app *application.App) *GreetService {
	return &GreetService{app: app}
}

// Optional lifecycle hooks.
func (s *GreetService) ServiceStartup(ctx context.Context, options application.ServiceOptions) error {
	return nil
}

func (s *GreetService) ServiceShutdown() error {
	return nil
}

func (s *GreetService) Greet(name string) (string, error) {
	if name == "" {
		return "", errors.New("name is required")
	}
	return "Hello, " + name, nil
}
```

Guidelines:

- **Singletons**: Services are shared across all application windows. Protect mutable state with `sync.Mutex`/`sync.RWMutex`.
- **Dependencies**: Inject dependencies through normal Go constructors, then register with `application.NewService(...)`.
- **Thin adapter rule**: Keep services light. Put reusable business logic in Wails-free `internal/...` packages so it remains testable as pure Go. Database access and repositories should also live outside bound service methods.
- **Signatures**: Exported methods become Promises on the frontend. Methods that produce data can return `(value, error)`; validation and mutation methods may return `error`. Always return errors instead of swallowing them or panicking.
- **Models**: Keep binding inputs/outputs in exported structs with consistent JSON tags. Use pointer fields when values are nullable, and normalize nullable Go slices/maps in a small frontend adapter if the UI expects arrays/objects.
- **Lifecycle hooks**: Optionally implement `ServiceStartup(ctx context.Context, options application.ServiceOptions) error` and `ServiceShutdown() error`. Services shut down in reverse registration order.

### Bindings, Events, and Windows

- **Generated bindings**: Run `wails3 generate bindings -ts -i -clean=true` to write TypeScript bindings into `frontend/bindings/`. Run it whenever Go service methods or bound models change, before building the frontend and in CI. It can also be wired into the dev workflow or task dependencies.
- **Runtime-only calls**: Small frontends may skip generated bindings and call services directly through the Wails runtime (`Call.ByName("module/path.Service.Method", ...args)`). Prefer generated bindings for larger apps where typed models are useful.
- **Events**: Go to JS uses `app.Event.Emit("name", data)`; JS to Go uses `app.Event.On("name", handler)`. Use typed event registration (`application.RegisterEvent`) when compile-time-safe event payloads are needed.
- **Window hooks**: Intercept lifecycle events cleanly, e.g. `window.RegisterHook(events.Common.WindowClosing, func(e *application.WindowEvent) { ... })`.
- **Multi-window**: Create, manage, and close independent `WebviewWindow` instances at runtime via `app.Window`.

## Lean Configuration and Tasks

### Minimal `build/config.yml`

```yaml
version: '3'

info:
  companyName: Example
  productName: myapp
  productIdentifier: com.example.myapp
  description: Example desktop application
  copyright: (c) 2026 Example
  comments: Example desktop application
  version: v0.1.0

dev_mode:
  root_path: .
  log_level: warn
  debounce: 800
  ignore:
    dir:
      - .git
      - node_modules
      - frontend
      - bin
      - build
    file:
      - .DS_Store
      - .gitignore
      - .gitkeep
    watched_extension:
      - "*.go"
    git_ignore: true
  executes:
    - cmd: wails3 generate bindings -ts -i -clean=true
      type: once
    - cmd: npm --prefix frontend install
      type: once
    - cmd: npm --prefix frontend run dev -- --port 9245 --strictPort
      type: background
    - cmd: go mod tidy
      type: blocking
    - cmd: go build -buildvcs=false -o bin/myapp .
      type: blocking
    - cmd: ./bin/myapp
      type: primary
```

- Keep `dev_mode.executes` self-contained with direct commands (npm, `go mod tidy`, `go build`, run the binary, generate bindings once). This avoids depending on generated platform task files.
- Reference the config with `wails3 dev -config ./build/config.yml`.

### Standalone root `Taskfile.yaml`

A concise root task file can cover the full workflow without generated task includes:

```yaml
version: '3'

vars:
  APP_NAME: myapp
  APP_DISPLAY_NAME: My App
  BIN_DIR: bin
  BIN_NAME: '{{.APP_NAME}}{{if eq OS "windows"}}.exe{{end}}'
  APP_VERSION:
    sh: 'grep "version: v" build/config.yml | cut -d: -f2 | sed "s/ //g; s/^v//"'

tasks:
  install:
    desc: Install frontend dependencies
    dir: frontend
    cmds:
      - npm install

  generate:bindings:
    desc: Generate TypeScript bindings
    cmds:
      - wails3 generate bindings -ts -i -clean=true

  frontend:
    desc: Build the frontend
    dir: frontend
    deps: [install, generate:bindings]
    cmds:
      - npm run build

  icons:
    desc: Generate platform icon assets
    dir: build
    cmds:
      - mkdir -p windows darwin
      - wails3 generate icons -input appicon.png -windowsfilename windows/icon.ico -macfilename darwin/icons.icns

  metadata:
    desc: Generate platform packaging metadata
    cmds:
      - wails3 update build-assets -name "{{.APP_DISPLAY_NAME}}" -binaryname "{{.APP_NAME}}" -config build/config.yml -dir build -productversion "{{.APP_VERSION}}" -silent

  build:
    desc: Build the production application
    deps: [frontend, icons, metadata]
    cmds:
      - go build -trimpath -buildvcs=false -tags production -ldflags="-w -s -X main.version={{.APP_VERSION}}" -o {{.BIN_DIR}}/{{.BIN_NAME}} .

  dev:
    desc: Run in development mode
    cmds:
      - wails3 dev -config ./build/config.yml

  test:
    cmds:
      - go test ./...

  vet:
    cmds:
      - go vet ./...
```

Platform notes:

- **Windows**: Before `go build`, run `wails3 generate syso -arch <arch> -icon build/windows/icon.ico -manifest build/windows/wails.exe.manifest -info build/windows/info.json -out wails_windows_<arch>.syso` and remove the `.syso` afterward. Add `-H windowsgui` to the Windows linker flags.
- **Linux**: Generate a desktop file with `wails3 generate .desktop`, then package with `wails3 generate appimage -binary bin/myapp -icon build/linux/myapp.png -desktopfile build/linux/myapp.desktop -outputdir bin -builddir build/linux/appimage/build`.
- **macOS**: Assemble `My App.app/Contents/{MacOS,Resources}` with the binary, `build/darwin/Info.plist`, and `build/darwin/icons.icns`, then ad-hoc sign with `codesign --force --deep --sign -`.
- **Packaging safety**: Treat paths and names in task commands as untrusted if they can come from user input; keep app metadata static in `build/config.yml`.

## Release Workflows

- Use a tag-triggered matrix workflow with one self-contained job per target (Linux, Windows, macOS Intel/Apple Silicon).
- Each job installs platform dependencies and Wails CLI, sets up Go/Node, runs `npm ci`, generates bindings before `npm run build`, runs Go tests, and generates icons/metadata before building its artifact.
- Upload final binaries/installers/archives and checksums directly to the GitHub Release from the job that built them. Do not pass build outputs through workflow artifacts; see the repository's `github-actions` skill.
- Keep `build/{darwin,ios,linux,windows}/` ignored so CI-generated platform assets never get committed.

## Best Practices

- **Input validation**: Treat the frontend as untrusted input. Validate parameters in bound service methods and avoid constructing file system paths or shell commands from raw frontend strings.
- **Error handling**: Return errors from bound methods; Wails maps them to rejected JavaScript Promises with the error message.
- **Goroutines & UI responsiveness**: Run long-running work asynchronously and report progress through events rather than blocking the bound method promise or the UI thread.
- **Security & secrets**: Never expose credentials or secret keys in embedded frontend assets; all sensitive operations belong on the Go backend.
- **Keep build output lean**: Commit only source, metadata, and placeholders. Generated bindings, compiled binaries, `frontend/dist`, `.task`, `.syso` files, and generated platform build directories belong in `.gitignore`.

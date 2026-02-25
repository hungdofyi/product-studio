# Phase 1: Project Scaffolding

## Context Links
- [Plan overview](plan.md)
- [Tauri v2 APIs](../reports/researcher-260225-2304-tauri-v2-apis.md)
- [Cap.so architecture](../reports/researcher-260225-2314-cap-codebase-analysis.md)

## Overview
- **Priority:** Critical
- **Status:** Pending
- **Effort:** 1 week
- **Description:** Initialize Tauri v2 + React + Remotion project with proper structure, build tooling, and dev workflow.

## Key Insights
- Tauri v2 uses `npm create tauri-app@latest` for scaffolding
- Cap.so pattern: monorepo with `src-tauri/` (Rust) and `src/` (React)
- Remotion requires separate setup — it's a React library, not a Tauri plugin
- FFmpeg bundled as Tauri sidecar binary (no system dependency)
- Export strategy: investigate `@remotion/renderer` API in WebView first, fallback to bundled Node.js
- Remotion free tier — individual/personal project license
- Follow design guidelines in `docs/design-guidelines.md` for all UI work

<!-- Red Team: Walking Skeleton — 2026-02-25 -->
> **Walking Skeleton (Critical):** Phase 1 MUST validate the entire record→preview→export pipeline end-to-end before any feature work begins. Record 5 seconds of screen → display in Remotion Player → export via Remotion CLI to MP4. Ugly, no effects, no timeline. This proves the pipeline works and catches integration failures early (especially Remotion CLI + Chromium from Tauri, WebKit compatibility).

## Requirements

### Functional
- Tauri v2 app launches on dev machine
- React frontend renders in WebView
- Remotion Player component renders test composition
- Rust backend responds to IPC commands
- Hot-reload works for both frontend and Rust

### Non-functional
- Build time <30s for dev iteration
- Bundle structure supports cross-platform

## Architecture

### Project Structure
```
product-video-maker/
├── src-tauri/                    # Rust backend
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   ├── capabilities/             # Tauri v2 permissions
│   └── src/
│       ├── main.rs               # App entry, plugin registration
│       ├── lib.rs                 # Module declarations
│       ├── commands/              # Tauri command handlers
│       │   ├── mod.rs
│       │   └── health.rs          # Health check command
│       └── utils/
│           └── mod.rs
├── src/                          # React frontend
│   ├── main.tsx                  # React entry
│   ├── App.tsx                   # Root component
│   ├── components/               # UI components
│   │   └── remotion-preview.tsx  # Test Remotion Player
│   ├── compositions/             # Remotion video compositions
│   │   └── test-composition.tsx  # Hello world composition
│   ├── hooks/                    # Custom React hooks
│   │   └── use-tauri-command.ts  # IPC wrapper hook
│   ├── stores/                   # Zustand stores
│   └── types/                    # TypeScript types
│       └── tauri-commands.ts     # IPC type definitions
├── public/
├── index.html
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── vite.config.ts
├── remotion.config.ts            # Remotion config (for CLI rendering)
└── .gitignore
```

### Key Dependencies

**Frontend (package.json):**
```json
{
  "dependencies": {
    "react": "^19",
    "react-dom": "^19",
    "@tauri-apps/api": "^2",
    "@tauri-apps/plugin-shell": "^2",
    "@tauri-apps/plugin-fs": "^2",
    "@tauri-apps/plugin-dialog": "^2",
    "@tauri-apps/plugin-process": "^2",
    "remotion": "^4",
    "@remotion/player": "^4",
    "@remotion/cli": "^4",
    "@remotion/renderer": "^4",
    "zustand": "^5",
    "tailwindcss": "^4.2",
    "@base-ui-components/react": "^1",
    "class-variance-authority": "^0.7",
    "clsx": "^2",
    "tailwind-merge": "^2"
  }
}
```

> **Note:** Using shadcn/ui patterns but with **Base UI** (from MUI) as headless primitive layer instead of Radix UI. Base UI provides unstyled, accessible components (Dialog, Menu, Slider, Tabs, etc.) that we style with TailwindCSS 4.2.
```

**Backend (Cargo.toml):**
```toml
[dependencies]
tauri = { version = "2", features = [] }
tauri-plugin-shell = "2"
tauri-plugin-fs = "2"
tauri-plugin-dialog = "2"
tauri-plugin-process = "2"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tokio = { version = "1", features = ["full"] }
uuid = { version = "1", features = ["v4", "serde"] }
```

## Implementation Steps

1. **Create Tauri v2 app**
   ```bash
   npm create tauri-app@latest product-video-maker -- \
     --template react-ts --manager npm
   ```

2. **Install Tauri plugins** (shell, fs, dialog, process)
   - Add to Cargo.toml and register in main.rs
   - Configure capabilities/permissions in `capabilities/` dir
   <!-- Red Team: Tauri Capability Scoping — 2026-02-25 -->
   - **Scope `tauri-plugin-fs`** to project dir, app_data_dir, and temp dir ONLY
   - **Scope `tauri-plugin-shell`** to allow-list: `ffmpeg`, `node`, `npx` with specific argument patterns
   - **Add Content Security Policy (CSP)** headers to Tauri WebView to prevent XSS

3. **Setup TailwindCSS v4.2** with Vite (v4.2 has improved build performance)

4. **Setup shadcn/ui patterns with Base UI**
   - Install `@base-ui-components/react` (headless primitives)
   - Install utility libs: `clsx`, `tailwind-merge`, `class-variance-authority`
   - Create `src/lib/utils.ts` with `cn()` helper (clsx + tailwind-merge)
   - Create `src/components/ui/` directory for styled Base UI components
   <!-- Red Team: Premature UI Components — 2026-02-25 -->
   - **Do NOT build generic components yet.** Only install Base UI + create `cn()` utility. Build specific components as needed in later phases.

4. **Install Remotion packages**
   - `remotion`, `@remotion/player`, `@remotion/cli`, `@remotion/renderer`
   - Create `remotion.config.ts` for CLI rendering config

5. **Create test Remotion composition**
   - Simple "Hello World" with `interpolate()` animation
   - Embed in `<Player>` component on main page

6. **Create Rust health check command**
   ```rust
   #[tauri::command]
   async fn health_check() -> Result<String, String> {
       Ok("ok".to_string())
   }
   ```

7. **Create React IPC hook**
   ```typescript
   const useTauriCommand = <T>(cmd: string) => {
     return async (args?: Record<string, unknown>): Promise<T> => {
       return invoke(cmd, args);
     };
   };
   ```

8. **Install Zustand** for state management

9. **Setup Vitest + React Testing Library**
   - `npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom`
   - Configure `vitest.config.ts` (extends vite config, jsdom environment)
   - Create sample test for health check hook
   - Verify `npm run test` works

10. **Setup Playwright for E2E**
    - `npm install -D @playwright/test`
    - Configure `playwright.config.ts` (launch Tauri app via `npm run tauri dev`)
    - Create smoke test: app launches, main page renders

9. **Verify dev workflow**
   - `npm run tauri dev` launches app
   - Frontend hot-reload works
   - Rust changes trigger rebuild
   - Remotion Player renders test composition

<!-- Red Team: Walking Skeleton Validation — 2026-02-25 -->
10. **Walking Skeleton — End-to-End Pipeline Validation**
    - Record 5 seconds of screen via basic `scrap` capture → save raw frames → pipe to FFmpeg → MP4
    - Display the MP4 in Remotion `<Player>` component
    - Export via `npx remotion render` CLI → produce output MP4
    - Validate: Remotion Player works in WebKit (macOS), Remotion CLI spawns from Tauri, Node.js detection works
    - **This step MUST pass before any feature work in Phases 2-7 begins**

11. **Setup .gitignore** for Tauri artifacts, node_modules, target/

## Todo List
- [ ] Create Tauri v2 + React + TS project
- [ ] Install and configure Tauri plugins (shell, fs, dialog, process)
- [ ] Scope Tauri capabilities: fs to project/app dirs, shell to ffmpeg/node allow-list, add CSP
- [ ] Setup TailwindCSS v4.2
- [ ] Install Base UI + create cn() utility (do NOT build generic components yet)
- [ ] Install Remotion packages and create config
- [ ] Create test Remotion composition with animation
- [ ] Embed Remotion Player in main page
- [ ] Create Rust health check command + React IPC hook
- [ ] Install Zustand
- [ ] Setup Vitest + React Testing Library with sample test
- [ ] Setup Playwright with smoke E2E test
- [ ] Verify full dev workflow (hot-reload, IPC, Remotion preview, tests pass)
- [ ] **Walking Skeleton: record 5s → preview in Player → export via Remotion CLI → valid MP4**
- [ ] Setup .gitignore

## Success Criteria
- `npm run tauri dev` launches app without errors
- Remotion Player shows animated test composition in WebView
- `invoke('health_check')` returns "ok" from Rust
- TailwindCSS styles render correctly
- Hot-reload works for both frontend and backend changes
- **Walking skeleton passes: record→preview→export pipeline works end-to-end on macOS**

## Risk Assessment
- **Remotion + Vite compatibility**: Remotion may need specific Vite config. Check docs.
- **Tauri v2 plugin registration**: v2 changed plugin API from v1. Use official docs.
- **WebView rendering**: Test Remotion Player works in WebKit (macOS/Linux) not just WebView2 (Windows).

## Next Steps
After this phase: Phase 2 (Screen Recording) and Phase 3 (Remotion Composition) can start in parallel.

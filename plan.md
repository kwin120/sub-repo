# Plan: Integrate Python Test Engine with Vue/Electron

## TL;DR 

Bundle the Python test engine with the Electron app by adding a small CLI wrapper around `TestEngine` that exposes two subcommands (`list` and `run`) which emit/consume JSON. Expose IPC handlers in the Electron main process that call the bundled engine executable (via `execFile`), add a small preload API to the renderer, and replace `gui.py` with a modern Vue component that renders test metadata, parameter forms and runs tests. Package the engine as a standalone executable (PyInstaller) and include it in the Electron build so Python is distributed with the app.

---

## Steps

### 0. Fix existing codebase issues before starting *(new)*

Before any integration work, address known bugs in the current Python codebase:

- **Rename `tests/user_acount.py` → `tests/user_account.py`** (typo). Update `user_account_meta.py` to reflect the corrected `"script"` path. Failure to do this will cause the user_account test to silently fail when the metadata and file are out of sync.
- **Add `engine/__init__.py`** (empty file). The `engine/` directory must be a proper Python package because `engine.py` uses a relative import (`from .loader import load_tests`). Without this file, running the CLI as `python -m engine.cli` will fail with an import error.
- **Fix `loader.py` to use absolute paths.** The current implementation calls `os.listdir("tests")` using a relative CWD path, which breaks when the working directory is not the repository root (i.e., in packaged mode). Change to resolve relative to `__file__`:

  ```python
  # engine/loader.py
  from pathlib import Path

  def load_tests(test_dir=None):
      if test_dir is None:
          test_dir = Path(__file__).parent.parent / "tests"
      test_dir = Path(test_dir)
      registry = {}
      for file in test_dir.iterdir():
          if file.name.endswith("_meta.py"):
              ...
  ```

- **Fix script path resolution in `engine.py`.** `_run_shell` passes the `"script"` value from metadata (e.g., `"tests/power_state.py"`) directly to `subprocess.run`. This relative path breaks in packaged mode. Resolve the script path to absolute at load time in `loader.py`, or resolve it in `_run_shell` relative to the repository root (also derivable from `__file__`).

---

### 1. Create CLI wrapper (`engine/cli.py`) — *depends on Step 0*

Implement two subcommands that communicate purely via JSON on stdout. The CLI must be invoked as a **module** (`python -m engine.cli`) to correctly resolve the relative imports in `engine.py`. Never invoke it as a direct script path.

**Subcommand: `list`**

Prints a JSON array of test metadata objects, one per registered test. Exit 0 on success, exit 1 on fatal error (e.g., tests directory not found).

```bash
python -m engine.cli list
# Output: [{"name": "power_state", "params": [...], ...}, ...]
```

**Subcommand: `run`**

Accepts a test name and a JSON-encoded params object. Passes them to `TestEngine.run()` and prints the structured result.

```bash
python -m engine.cli run --name power_state --params '{"bmc":"192.168.1.1","username":"root","password":"0penBmc"}'
# Output: {"status": "pass", "stdout": "{\"PowerState\": \"On\"}", "stderr": ""}
```

> **Note on unknown tests:** `TestEngine.run()` already returns `{"status": "fail", "msg": "unknown test"}` for unrecognized names — the CLI should propagate this as stdout with exit code 1.

Additional requirements:
- All output (including errors) must be valid JSON. Never print plain text to stdout.
- Use `sys.stderr` for internal debug logging only; the Electron main process reads stdout exclusively.
- Keep the CLI free of GUI or Electron concerns; reuse `TestEngine` internals without modification.

---

### 2. Add Python dependency manifest (`engine/requirements.txt`)

Pin all third-party dependencies used by the engine and test scripts. Based on the current codebase:

```
requests>=2.31.0
urllib3>=2.0.0
```

Include minimal instructions (in a `README.md` or inline comment) for creating a virtualenv and installing deps:

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -r engine/requirements.txt
```

---

### 3. Build a standalone executable for the engine CLI (Windows target)

Use PyInstaller to produce `engine_cli.exe` so the packaged app does not require a system Python install.

```bash
pyinstaller --onefile --name engine_cli engine/cli.py
```

Output path: `engine/dist/engine_cli.exe`. This artifact will be bundled with Electron.

Additional notes:
- The `tests/` directory (containing `*_meta.py` files and test scripts) must also be bundled. Use `--add-data "tests;tests"` in the PyInstaller command so the directory is included inside the executable's extraction folder.
- Verify the packaged binary by running `engine_cli.exe list` in isolation on a clean Windows machine (no Python installed).

---

### 4. Add IPC handlers in the Electron main process (`my-vue-app/electron-main/index.ts`) — *depends on Step 3*

Implement two IPC handlers using `ipcMain.handle` (promise-based, preferred over `ipcMain.on`).

**Binary path resolution** (dev vs packaged):

```typescript
const engineBin = app.isPackaged
  ? path.join(process.resourcesPath, 'engine_cli.exe')
  : null; // dev mode: fall back to Python (see Step 7)
```

**`engine-list-tests` handler:**

```typescript
ipcMain.handle('engine-list-tests', async () => {
  const output = await runEngine(['list']);
  return JSON.parse(output);
});
```

**`engine-run-test` handler:**

```typescript
ipcMain.handle('engine-run-test', async (event, payload: { name: string; params: Record<string, string> }) => {
  const output = await runEngine(['run', '--name', payload.name, '--params', JSON.stringify(payload.params)]);
  return JSON.parse(output);
});
```

**`execFile` wrapper with timeout:**

Use `execFile` (not `exec` or `spawn`) for simpler argument handling and to avoid shell injection. Set a timeout of at least **30 seconds** to accommodate subprocess startup time plus test network latency (the existing test scripts use `timeout=10` internally, so the outer timeout must be larger):

```typescript
function runEngine(args: string[]): Promise<string> {
  return new Promise((resolve, reject) => {
    execFile(binaryPath, args, { timeout: 30000, maxBuffer: 1024 * 1024 }, (err, stdout, stderr) => {
      if (err) reject(new Error(stderr || err.message));
      else resolve(stdout);
    });
  });
}
```

> **Windows dev-mode note:** When running via `python -m engine.cli` in dev mode (no exe), `execFile` cannot invoke Python modules directly. Use `spawn('python', ['-m', 'engine.cli', ...args], { shell: true, cwd: repoRoot })` in dev mode, or use `execFile` with the full Python interpreter path. See Step 7.

---

### 5. Expose a safe renderer API via preload (`my-vue-app/electron-preload/index.ts`) — *depends on Step 4*

```typescript
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('engineApi', {
  listTests: () => ipcRenderer.invoke('engine-list-tests'),
  runTest: (payload: { name: string; params: Record<string, string> }) =>
    ipcRenderer.invoke('engine-run-test', payload),
});
```

- Require `contextIsolation: true` in `BrowserWindow` webPreferences.
- Keep the exposed surface minimal — do not expose raw `ipcRenderer` to the renderer.

---

### 6. Replace `gui.py` with a modern Vue UI

Add `my-vue-app/src/components/TestRunner.vue` (new file). On mount, call `window.engineApi.listTests()` to fetch test metadata and render the UI dynamically.

**Per-test card layout:**
- Enable/disable toggle (mirrors the checkbox in `gui.py`).
- Parameter form with input types derived from metadata:
  - `type: "string"` → `<input type="text">` (use `type="password"` for fields named `password` or `Password`).
  - `type: "enum"` → `<select>` populated from `options` array.
- Default values pre-filled from metadata `"default"` field.

**Conditional field visibility:**
The `user_account` test has fields (`UserName`, `Password`, `RoleId`) that are only meaningful for certain `action` values (e.g., `new` requires all three; `get` requires none). Add per-test field visibility logic: when `action` changes, show/hide irrelevant fields. This mirrors the validation already present in `user_account.py` and prevents confusing UX.

**Result display:**
Since `TestEngine` returns structured `{ status, stdout, stderr }`, render each field distinctly — do not use a plain `str()` dump as in the current `gui.py`:
- `status`: pass/fail badge (green/red).
- `stdout`: monospace code block.
- `stderr`: monospace code block, highlighted in red/amber if non-empty.

Update `my-vue-app/src/App.vue` to include `TestRunner` and apply overall layout/styling.

---

### 7. Wire dev-mode fallback so developers can run Python directly

When `app.isPackaged` is false and `engine_cli.exe` is absent, the main process should fall back to invoking the CLI via the system Python interpreter:

```typescript
const binaryPath = app.isPackaged
  ? path.join(process.resourcesPath, 'engine_cli.exe')
  : 'python'; // or full venv path

const args = app.isPackaged
  ? ['list']
  : ['-m', 'engine.cli', 'list'];
```

Use `spawn` with `shell: true` and set `cwd` to the repository root so that `python -m engine.cli` resolves the package correctly. Document this in the repo `README.md`:

```bash
# Dev setup
python -m venv .venv
.venv\Scripts\activate
pip install -r engine/requirements.txt

# Verify CLI works before starting Electron
python -m engine.cli list
```

---

### 8. Package the engine executable with Electron

Add `extraResources` to the Electron builder configuration in `my-vue-app/package.json`:

```json
"build": {
  "extraResources": [
    {
      "from": "../engine/dist/engine_cli.exe",
      "to": "engine_cli.exe"
    }
  ],
  "asarUnpack": ["engine_cli.exe"]
}
```

The `asarUnpack` entry is required — executables inside an asar archive cannot be run directly by the OS. This ensures `engine_cli.exe` lands in `resources/` outside the asar and is executable at runtime.

---

### 9. Add build automation

Add the following scripts to `my-vue-app/package.json`:

```json
"scripts": {
  "build:engine": "cd .. && pyinstaller --onefile --name engine_cli --add-data \"tests;tests\" engine/cli.py",
  "build:app": "npm run build:engine && electron-builder",
  "dev": "vite"
}
```

Also add a `Makefile` at the repository root for convenience:

```makefile
engine:
	pyinstaller --onefile --name engine_cli --add-data "tests;tests" engine/cli.py

app: engine
	cd my-vue-app && npm run build

dev:
	cd my-vue-app && npm run dev
```

Document the full build sequence in `README.md`.

---

### 10. Test and verify

**CLI unit checks (dev machine):**
- `python -m engine.cli list` → valid JSON array with both `power_state` and `user_account` entries.
- `python -m engine.cli run --name power_state --params '{"bmc":"192.168.37.26","username":"root","password":"0penBmc"}'` → `{"status": "pass", "stdout": "{\"PowerState\": \"On\"}", "stderr": ""}`.
- `python -m engine.cli run --name unknown_test --params '{}'` → `{"status": "fail", "msg": "unknown test"}` with exit code 1.

**Electron dev flow:**
- Start the Electron app in dev mode; confirm TestRunner loads and displays both tests with correct param fields and defaults pre-filled.
- Run `power_state` test; confirm the result panel shows status badge, stdout, and stderr correctly.
- Change `action` on `user_account` to `new`; confirm conditional fields appear; change to `get` and confirm they are hidden.

**Packaged app:**
- Build `engine_cli.exe`; install the Electron app on a clean Windows machine (no Python); verify TestRunner can list and run tests.

**Edge cases:**
- Confirm a 30-second timeout produces a user-facing error message in the Vue UI, not a crash.
- Confirm empty or invalid `--params` JSON causes a graceful error (printed as JSON to stdout, shown in UI).
- Confirm `stderr` output from a failing test is surfaced in the result panel.

---

### 11. Optional enhancements (phase 2)

- Stream live logs via a persistent subprocess or WebSocket for long-running tests.
- Use a persistent Python server (FastAPI + uvicorn) if test orchestration becomes more complex.
- Add a test history/log panel so past run results can be reviewed without re-running.

---

## Relevant files

| File | Status | Notes |
|------|--------|-------|
| `engine/__init__.py` | **new** | Required to make `engine/` a package for relative imports |
| `engine/engine.py` | existing | Reuse `TestEngine`; fix script path resolution |
| `engine/loader.py` | **modify** | Fix `test_dir` to use absolute path from `__file__` |
| `engine/cli.py` | **new** | CLI wrapper (list/run JSON I/O) |
| `engine/requirements.txt` | **new** | Pin `requests`, `urllib3` |
| `engine/dist/engine_cli.exe` | generated | PyInstaller output; bundle with Electron |
| `tests/power_state.py` | existing | No changes needed |
| `tests/power_state_meta.py` | existing | No changes needed |
| `tests/user_account.py` | **rename** | Renamed from `user_acount.py` (fix typo) |
| `tests/user_account_meta.py` | **modify** | Update `"script"` path after rename |
| `my-vue-app/electron-main/index.ts` | **modify** | IPC handlers, binary path resolution, dev fallback |
| `my-vue-app/electron-preload/index.ts` | **modify** | Expose `engineApi` via `contextBridge` |
| `my-vue-app/src/components/TestRunner.vue` | **new** | Modern UI replacing `gui.py` |
| `my-vue-app/src/App.vue` | **modify** | Include TestRunner, apply layout |
| `my-vue-app/package.json` | **modify** | `extraResources`, `asarUnpack`, npm scripts |

---

## Decisions

- **Integration method:** subprocess/execFile + JSON-over-stdout CLI. Rationale: minimal dependencies, simple packaging, clear separation between Node/Electron and Python logic.
- **Module invocation:** always run as `python -m engine.cli` (never as a direct script path) to correctly resolve relative imports in `engine.py`.
- **Packaging:** PyInstaller standalone binary bundled in Electron `resources/` (outside asar). Ships Python behavior without requiring a system Python install.
- **Renderer API:** minimal `engineApi` surface exposed via `contextBridge`; promise-based IPC with `ipcRenderer.invoke` / `ipcMain.handle`.

---

## Further considerations

1. **Security:** enable `contextIsolation: true`. Keep `engineApi` minimal. Validate all inputs in the Python CLI. Do not construct shell commands from raw user input.

2. **Password exposure:** currently, passwords are passed as CLI arguments (`-p`), which makes them visible in process listings (`ps aux`, Task Manager). For a future hardening step, consider passing sensitive parameters via **stdin JSON** rather than argv, especially for the `user_account` test which handles user credentials.

3. **Long-running tests:** subprocess-with-timeout is sufficient for current tests. If tests become interactive or long-running, consider a persistent background process or WebSocket for streaming output.

4. **Cross-platform:** this plan targets Windows. macOS/Linux packaging requires additional steps (code signing, different binary formats, path separators in `--add-data`).

---

*Revised from original integration-plan-generator output.*

# 2. Lottery12KH — Admin Panel

- **Local URL**: `http://127.0.0.1:5174/`
- **Backend Dependency**: Connects to `1-lottery12kh-game-page` backend at `http://127.0.0.1:3001/` (proxied automatically in local dev via `vite.config.ts`).
- **Node.js Required**: Node.js `>= 20.0.0` (LTS 20 or 22 recommended).

## Quick Start in VS Code (Windows PowerShell)

1. Make sure **Project 1 (`1-lottery12kh-game-page`)** is already running on `http://127.0.0.1:3001/`.
2. Open this folder (`2-lottery12kh-admin-panel`) in a separate VS Code window/terminal.
3. Install dependencies once:
   ```powershell
   npm.cmd install
   ```
4. Start the Admin Panel:
   ```powershell
   npm.cmd run dev
   ```
5. Open `http://127.0.0.1:5174/` in your browser and log in with your administrator account.

*(In Git Bash / Command Prompt / macOS / Linux, use `npm install` and `npm run dev`.)*

## Production Build & Cloudflare Pages

```powershell
npm.cmd run lint    # TypeScript type-check
npm.cmd run build   # Production build into dist/
```

See `CLOUDFLARE_DEPLOYMENT.md` for Cloudflare Pages environment variables (`VITE_API_BASE_URL`, `VITE_WS_URL`).

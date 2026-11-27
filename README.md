# EAMS Attendance MVP

React/Vite employee attendance app with a **static station QR**, Telegram Login Widget, FastAPI API, and JSON-file demo storage.

## Local development

1. Copy `.env.example` to `.env` in the frontend project and configure `VITE_API_URL`.
2. In `backend`, install `requirements.txt` and start the API:

   ```powershell
   cd backend
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   uvicorn app.main:app --reload --env-file ../.env
   ```

3. From the project root, install and start the frontend:

   ```powershell
   npm install
   npm run dev
   ```

4. Configure Telegram as described below. There is no demo ID or mock login path.

## Vercel deployment

Yes. Vercel supports FastAPI as a Python deployment; this repository has a Vercel entrypoint at `backend/index.py`. Deploy the frontend and API as two Vercel projects so the Vite site stays static and FastAPI handles API requests:

1. Keep the existing frontend at `https://b-smart-attendance.vercel.app`.
2. Create another Vercel project from the same repository, set its **Root Directory** to `backend`, and name it `b-smart-attendance-api` if that Vercel project name is available. Vercel detects FastAPI from `index.py` and installs `backend/requirements.txt`. Its API URL will be `https://b-smart-attendance-api.vercel.app` (use the actual URL Vercel assigns if different).
3. Set these API project environment variables:

   ```text
   APP_ENV=production
   TELEGRAM_BOT_TOKEN=<BotFather bot token>
   TELEGRAM_BOT_USERNAME=<bot username without @>
   QR_SIGNING_SECRET=<long random secret; keep stable so printed QR codes remain valid>
   PUBLIC_API_URL=https://b-smart-attendance-api.vercel.app
   PUBLIC_WEB_URL=https://b-smart-attendance.vercel.app
   FRONTEND_ORIGINS=https://b-smart-attendance.vercel.app
   ```

4. In BotFather, configure the Telegram login website domain to `b-smart-attendance.vercel.app`. Set `VITE_API_URL=https://b-smart-attendance-api.vercel.app` in the frontend Vercel project's environment and redeploy the frontend.
5. Set the employee's real Telegram account ID in `backend/data/employees.json` and deploy the updated API. The seed account is intentionally unlinked; sign-in uses Telegram's verified identity and never asks the employee to type an ID.
6. Check `https://b-smart-attendance-api.vercel.app/health` returns `{"status":"ok",...}`. The Telegram widget callback is then served at `https://b-smart-attendance-api.vercel.app/api/v1/auth/telegram/widget`; it no longer uses localhost.

Station display pages are `https://<frontend-domain>/?display=OMR-TK-MAIN`, `...?display=OMR-BK-MAIN`, and `...?display=OMR-CK-MAIN`. Each station emits the same signed QR on every load. It does not rotate or expire. Attendance still requires a verified employee session and a successful server-side geofence check.

**Vercel storage limitation:** Vercel Functions have a read-only deployment filesystem and only temporary writable `/tmp` storage. On Vercel this app uses `/tmp/eams-data`, so JSON records and remembered sessions can disappear on a cold start and are not shared reliably across function instances. This is suitable only for a short demonstration; use a persistent server or durable storage before relying on attendance records. [Vercel Python runtime docs](https://vercel.com/docs/functions/runtimes/python)

## Data

Local seed data is in `backend/data/`. JSON writes use temporary files plus `os.replace`, with process-local locking. The Vercel `/tmp` fallback is ephemeral. The geofence is seeded at a Phnom Penh demo location with a 100 m radius; update coordinates before field use. Static QR signatures depend on `QR_SIGNING_SECRET`; changing it invalidates all printed codes.

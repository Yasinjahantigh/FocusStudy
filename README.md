# FocusStudy

A Windows desktop application for focused study sessions, real-time app & browser tracking, AI-assisted distraction detection, ambient audio, and productivity analytics.

> [🇮🇷 مستندات فارسی](#مستندات-فارسی)

---

## Key Features

- **Study Timer** — Pomodoro, custom duration, and stopwatch modes with completion chimes and a floating always-on-top **Mini Widget**.
- **Real-time App & Tab Tracker** — Native Win32 foreground window detection (via Koffi FFI) with a 4-way classifier (`productive`, `distracting`, `neutral`, `idle`).
- **Smart AI Environment Audit & Live Review** — Evaluates unknown apps and video platforms (`youtube.com`, `aparat.com`) by **window/video title + study subject** so educational lectures pass while distractions are locked.
- **Focus Lock & AI Exceptions** — Blocks distracting apps during active sessions and lets you request a temporary AI-reviewed exception with full transparency (`Gemini` vs local fallback).
- **Weekly Planner** — Organize study blocks with subjects, task checklists, and per-block allowed tools.
- **Analytics Dashboard** — Daily, weekly, and monthly focus scores, study streaks, app usage breakdown, subject distribution, and JSON/CSV export.
- **Ambient Audio** — Procedural brown noise + local music folder player with shuffle/repeat.
- **Scratchpad** — Quick distraction-thought capture with tags via global shortcut (`Ctrl+Alt+S`).
- **Bilingual UI (i18n)** — Full English and Persian (RTL) support.
- **Browser Bridge (Optional)** — Chrome/Edge MV3 extension reporting only the active tab's **title and hostname** for accurate tab-level tracking.

---

## Downloads

Grab the latest installer from the [Releases](../../releases) page:

| Artifact | Description |
|----------|-------------|
| `FocusStudy Setup x.y.z.exe` | Windows NSIS installer (x64) |
| `FocusStudy-BrowserBridge-vx.y.z.zip` | Optional Chrome/Edge extension (load unpacked) |

> **Note:** The installer is not code-signed yet, so Windows SmartScreen may show an "Unknown publisher" prompt.

---

## AI Configuration

All AI features (pre-session audit, live video/app review, and lock exceptions) are optional and use your own API key:

1. Create a free API key in **Google AI Studio**: <https://aistudio.google.com/apikey>
2. Open **FocusStudy → Settings** and paste your key. Defaults work out of the box:
   - **Base URL:** `https://generativelanguage.googleapis.com/v1beta`
   - **Model:** `gemini-3.5-flash-lite`
3. Optionally enable **AI Web Search** for identifying obscure apps/websites.

Any OpenAI-compatible endpoint (Ollama, LM Studio, vLLM, etc.) is also supported — just change the Base URL and model name. Keys are encrypted with the Windows OS keychain (`safeStorage`) when available.

---

## Browser Bridge (Optional)

Without the extension, Windows only exposes the browser window title. The Browser Bridge extension sends **only the active tab title and hostname** (never full URLs, page content, cookies, or credentials) to FocusStudy's local native host:

1. Install and launch FocusStudy.
2. Unzip `FocusStudy-BrowserBridge-vx.y.z.zip`, open `chrome://extensions` or `edge://extensions`, enable **Developer mode**, and click **Load unpacked**.
3. Click the FocusStudy extension icon and copy its **Extension ID**.
4. In FocusStudy: **Settings → Browser Bridge** → paste the ID → **Save**.
5. **Restart the browser**, then click **Test connection** in the extension popup.

See [browser-extension/README.md](browser-extension/README.md) for troubleshooting.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Space` | Start / pause timer (when Timer tab is focused) |
| `R` | Reset timer (with confirmation) |
| `Ctrl+Alt+S` | Open Scratchpad (global) |

---

## Development

```bash
# Install dependencies
npm ci

# Type-check
npm run typecheck

# Run unit tests (node:test)
npm test

# Start dev mode (Electron + Vite HMR)
npm run dev

# Build and run locally without packaging
npm run build
npx electron .
```

### Packaging for Release

```bash
# Build NSIS installer into release/
npm run package

# Package browser extension zip into release/
npm run ext:zip
```

See [RELEASE.md](RELEASE.md) and [CHANGELOG.md](CHANGELOG.md).

---

## Architecture

```
src/
├── main/               # Electron main process
│   ├── index.ts        # App entry, native-host bridge mode, local-media:// protocol
│   ├── ipc/            # Typed IPC handlers
│   ├── services/       # TimerEngine, AppTracker, RulesEngine, AIEvaluator,
│   │                   # InterventionController, nativeHost, webSearch
│   ├── native/         # Win32 FFI bindings via Koffi (GetForegroundWindow, EnumWindows)
│   └── db/             # JSON persistence + Windows DPAPI/safeStorage key encryption
├── renderer/           # React 18 + Tailwind CSS frontend
│   ├── components/     # Timer, Tracker, Planner, Analytics, Audio, Settings, Scratchpad
│   ├── i18n/           # English & Persian (RTL) locales
│   └── services/       # SoundEngine (Web Audio brown noise & chimes)
├── shared/             # Pure domain logic (classification, scoring, streak, aggregation, bridge)
└── preload/            # Context bridge (contextIsolation: true, nodeIntegration: false)
browser-extension/      # Chrome/Edge MV3 native-messaging extension
build/                  # electron-builder hooks, bridge relay, icons
tests/                  # Unit tests (node:test)
```

### Security & Privacy

- Renderer processes run with `contextIsolation: true` and `nodeIntegration: false`; all IPC goes through a strict preload allowlist.
- `local-media://` only streams files inside the user-configured music folder (path traversal blocked) with HTTP Range support.
- API keys are encrypted via Electron `safeStorage` (Windows DPAPI) when available.
- Browser Bridge only transmits tab titles and hostnames locally.

---

## License

MIT — see [LICENSE](LICENSE).

---

# مستندات فارسی

## FocusStudy چیست؟

FocusStudy یک اپلیکیشن دسکتاپ ویندوز برای مطالعه متمرکز است: تایمر پومودورو، ردیابی لحظه‌ای برنامه‌ها و تب‌های مرورگر، قفل تمرکز با بررسی هوش مصنوعی، برنامه‌ریز هفتگی، داشبورد تحلیل و آمار، صدای پس‌زمینه و رابط کاربری کامل فارسی (راست‌به‌چپ).

## امکانات اصلی

- **تایمر مطالعه** — پومودورو، مدت سفارشی و زمان‌سنج به همراه ویجت شناور (**Mini Widget**) روی صفحه.
- **ردیاب لحظه‌ای برنامه‌ها** — تشخیص پنجره فعال ویندوز و دسته‌بندی هوشمند (مفید / حواس‌پرت‌کننده / خنثی / بیکار).
- **تشخیص هوشمند با AI** — بررسی برنامه‌های ناشناخته و پلتفرم‌های ویدیویی (`youtube.com`، `aparat.com`) بر اساس **عنوان ویدیو و موضوع درس**؛ یعنی ویدیوی آموزشی مجاز می‌ماند و محتوای سرگرمی قفل می‌شود.
- **قفل تمرکز و درخواست استثنا** — مسدودسازی برنامه‌های مزاحم حین پارت مطالعه و امکان درخواست دسترسی موقت از هوش مصنوعی (همراه با نمایش شفاف اینکه تصمیم از AI بوده یا تشخیص محلی).
- **برنامه هفتگی** — تعریف پارت‌های مطالعاتی با موضوع، چک‌لیست کارها و ابزارهای مجاز هر پارت.
- **داشبورد تحلیل** — امتیاز تمرکز روزانه/هفتگی/ماهانه، زنجیره روزهای مطالعه، نمودار مصرف برنامه‌ها و خروجی JSON و CSV.
- **صدای محیط** — نویز قهوه‌ای + پخش‌کننده پوشه موسیقی محلی.
- **دفترچه افکار مزاحم** — ثبت سریع فکرهای مزاحم با کلید میانبر سراسری (`Ctrl+Alt+S`).
- **پل مرورگر (اختیاری)** — افزونه کروم/اج برای ارسال **فقط عنوان تب و نام دامنه** جهت تشخیص دقیق تب فعال.

## دانلود

آخرین نسخه را از بخش [Releases](../../releases) دریافت کنید:

- `FocusStudy Setup x.y.z.exe` — نصب‌کننده ویندوز (x64)
- `FocusStudy-BrowserBridge-vx.y.z.zip` — افزونه مرورگر (اختیاری)

> برنامه هنوز امضای دیجیتال ندارد؛ ممکن است ویندوز هنگام نصب پیام «ناشر ناشناس» نمایش دهد.

## تنظیم هوش مصنوعی

قابلیت‌های AI اختیاری هستند و فقط به یک کلید API نیاز دارند:

1. یک کلید رایگان از **Google AI Studio** بسازید: <https://aistudio.google.com/apikey>
2. در **FocusStudy ← تنظیمات** کلید را وارد کنید. مقادیر پیش‌فرض آماده هستند:
   - **آدرس Base URL:** `https://generativelanguage.googleapis.com/v1beta`
   - **مدل:** `gemini-3.5-flash-lite`
3. در صورت نیاز **جستجوی وب AI** را نیز فعال کنید.

هر endpoint سازگار با OpenAI (مثل Ollama و LM Studio) هم پشتیبانی می‌شود. کلید API با رمزنگاری ویندوز ذخیره می‌شود.

## پل مرورگر (اختیاری)

افزونه مرورگر، تب واقعی فعال را (فقط **عنوان تب و دامنه**، بدون URL کامل یا کوکی) به FocusStudy گزارش می‌دهد:

1. FocusStudy را نصب و اجرا کنید.
2. فایل `FocusStudy-BrowserBridge-vx.y.z.zip` را اکسترکت کنید و در `chrome://extensions` یا `edge://extensions` با فعال بودن **Developer mode** گزینه **Load unpacked** را بزنید.
3. روی آیکون افزونه کلیک و **Extension ID** را کپی کنید.
4. در FocusStudy بخش **تنظیمات ← Browser Bridge** شناسه را وارد و ذخیره کنید.
5. **مرورگر را کامل ببندید و دوباره باز کنید** و در افزونه دکمه **تست اتصال** را بزنید.

## توسعه و بیلد

```bash
npm ci              # نصب وابستگی‌ها
npm run typecheck   # بررسی تایپ‌های TypeScript
npm test            # اجرای تست‌ها (node:test)
npm run dev         # اجرای محیط توسعه (Electron + Vite)
npm run build       # بیلد نسخه تولید
npx electron .      # اجرای مستقیم برنامه بعد از بیلد
npm run package     # ساخت نصب‌کننده ویندوز در پوشه release/
```

## لایسنس

MIT — [LICENSE](LICENSE)

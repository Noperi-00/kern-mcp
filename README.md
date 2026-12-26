# Kern MCP

[🇮🇷 فارسی](#kern-mcp) · [🇬🇧 English](#kern-mcp-english)

**Gemini را به کامپیوتر خودتان وصل کنید.**

> نسخه آزمایشی است و فعلاً فقط با Gemini تست شده؛ اتصال ChatGPT و Claude در برنامه هست ولی هنوز تست نهایی نشده.

Kern MCP یک برنامه کوچک است که روی دستگاه شما اجرا می‌شود و به دستیار هوش مصنوعی‌تان اجازه می‌دهد، با اجازه خودتان، فایل‌ها را ببیند، دستور اجرا کند و کارهای واقعی روی همان دستگاه انجام دهد. همه‌چیز روی دستگاه خودتان می‌ماند؛ شما تعیین می‌کنید چه چیزی مجاز است.

## دانلود

از بخش [Releases](../../releases/latest) نسخه دستگاه‌تان را بگیرید:

| دستگاه | فایل |
|---|---|
| ویندوز ۶۴ بیتی | `Kern_Setup_win_x64.exe` |
| ویندوز ۳۲ بیتی | `Kern_Setup_win_x86.exe` |
| مک | `Kern_macOS_Universal.tar.gz` |
| لینوکس و سرور | `Kern_Linux_Universal.tar.gz` |

ویندوز برنامه بومی خودش را دارد. مک و لینوکس نسخه وب دارند و سرور فقط وب است و با کد ترمینال نصب می‌شود.

## نصب

**ویندوز:** نصب‌کننده را اجرا کنید و قدم‌ها را بروید. اگر قبلاً Kern داشته‌اید، تنظیمات و لایسنستان سر جایش می‌ماند.

**مک و لینوکس:**

```bash
tar -xzf Kern_*_Universal.tar.gz
cd kern-mcp
bash install.sh
```

**سرور:**

```bash
bash install.sh --server
kern-mcp --server
```

## وصل شدن

برنامه را باز کنید، سرور و تونل را روشن کنید، بعد از صفحه «اتصال» آدرس و شناسه‌ها را کپی کنید. راهنمای قدم‌به‌قدم Gemini و ChatGPT و Claude و Cursor داخل خود برنامه هست.

## خرید و لایسنس

خرید از ربات تلگرام انجام می‌شود و پرداخت فقط داخل پیوی ربات است:

**[@KernMcpBot](https://t.me/KernMcpBot)**

سه روز آزمایشی رایگان هم دارد. پشتیبانی: [@Noperi_00](https://t.me/Noperi_00)

## امنیت، به زبان ساده

- بدون لایسنس معتبر سرور شروع نمی‌شود.
- هر اتصال با ورود امن و رمز مدیر خودتان است.
- شما تعیین می‌کنید هر ابزار چه اجازه‌ای داشته باشد: آزاد، با اجازه شما، یا ممنوع.
- رمزها رمزنگاری‌شده روی دستگاه خودتان ذخیره می‌شوند و در لاگ‌ها نشان داده نمی‌شوند.
- به‌روزرسانی‌ها از همین مخزن گرفته و قبل از نصب بررسی می‌شوند.

## English

Kern MCP connects Gemini, ChatGPT and Claude to your own computer, with your permission. Download the latest build for Windows, macOS, Linux or server from [Releases](../../releases/latest). Buy a license or start a free 3-day trial in the Telegram bot: [@KernMcpBot](https://t.me/KernMcpBot). Payment happens only inside the bot's private chat.

---

ساخته شده توسط [Noperi](https://github.com/Noperi-00)

---

# Kern MCP (English)

**Connect Gemini to your own computer.**

> Beta version. So far it has only been tested with Gemini; ChatGPT and Claude connection guides are included in the app but not fully tested yet.

Kern MCP is a small app that runs on your device and lets your AI assistant, with your permission, see files, run commands and do real work on that device. Everything stays on your device, and you decide what is allowed.

## Download

Get the build for your device from [Releases](../../releases/latest):

| Device | File |
|---|---|
| Windows 64-bit | `Kern_Setup_win_x64.exe` |
| Windows 32-bit | `Kern_Setup_win_x86.exe` |
| macOS | `Kern_macOS_Universal.tar.gz` |
| Linux and server | `Kern_Linux_Universal.tar.gz` |

Windows has its own native app. macOS and Linux use the web version, and server mode is web-only, installed from the terminal.

## Install

**Windows:** run the installer and follow the steps. If you already have Kern, your settings and license stay in place.

**macOS and Linux:**

```bash
tar -xzf Kern_*_Universal.tar.gz
cd kern-mcp
bash install.sh
```

**Server:**

```bash
bash install.sh --server
kern-mcp --server
```

## Connect

Open the app, start the server and tunnel, then copy the address and credentials from the Connection page. Step-by-step guides for Gemini, ChatGPT, Claude and Cursor are inside the app.

## Buy and license

Purchase happens in the Telegram bot, and payment is only inside the bot's private chat:

**[@KernMcpBot](https://t.me/KernMcpBot)**

A free 3-day trial is available. Support: [@Noperi_00](https://t.me/Noperi_00)

## Security, in plain words

- The server does not start without a valid license.
- Every connection uses secure sign-in with your own admin password.
- You decide what each tool may do: allowed, ask you first, or blocked.
- Secrets are stored encrypted on your device and never shown in logs.
- Updates come from this repository and are verified before installing.

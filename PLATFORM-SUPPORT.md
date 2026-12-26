# Platform Support — สถานะพอร์ต Linux/macOS · อัปเดต 2026-12-26

> **จุดยืน (owner, 2026-07-27):** กลับข้าง — จาก "บันทึกไว้เฉยๆ" เป็น **"ทำจริง เดสก์ท็อปก่อน"** เป้าหมาย v0.7.0
> Decision section: [ARCHITECTURE.md §48](docs/internal/ARCHITECTURE.md) · จุดยืนเดิม "Windows first, ไม่ไล่ตาม" อยู่ที่ §29 ถูก §48 แทนแล้ว
>
> **เอกสารนี้คือจุดตั้งต้นสำหรับคนที่มาต่องานนี้** อ่านจบแล้วรู้ว่าอยู่ตรงไหน ทำอะไรต่อ และห้ามทำอะไร

## สรุป

- **Linux เสร็จถึงเฟส 4** — แท็บ browser ตั้งแต่ v1.11.32 (21 พ.ย. 2026) และมีแอปให้ดาวน์โหลด
  (`.deb` + tar.gz) ตั้งแต่ v1.11.41 (27 พ.ย. 2026) · **macOS เปิดใช้จริงครั้งแรก 26 ธ.ค. 2026**
  (ใน VM) พร้อมแท็บ browser (เฟส 3b) และ `.dmg` universal — ยังไม่เคยรันบน Mac เครื่องจริงหรือ Apple silicon,
  ยังไม่มี Developer ID และยังไม่อยู่ใน release (ดู §macOS)
  > แก้ถ้อยคำ 15 ส.ค. 2026: บรรทัดนี้เคยเขียนว่า "เทสต์ผ่านครบทั้งสาม OS" ซึ่งขัดกับ
  > ย่อหน้าถัดๆ ไปในหน้าเดียวกันที่ระบุเทสต์แดงค้างอยู่ **คอมไพล์ได้** กับ **ผ่าน** ไม่ใช่
  > เรื่องเดียวกัน และหน้านี้ยืนยันอย่างแรกได้ ไม่ใช่อย่างหลัง
- ใช้ได้บน Linux: chat, sessions, MCP, skills, files, tools, review, เทอร์มินัล และ**แท็บ browser** ·
  ของที่ยังเป็น Windows อย่างเดียว (computer use, อ่านออกเสียง, อัดประชุม ฯลฯ) อยู่ท้าย §เฟส 4
- **macOS รันจริงแล้วใน CI (อัปเดต 7 ส.ค. 2026)** — job `unix (macos-latest)` รันสวีททั้งชุด
  ไม่ใช่แค่ type-check อีกต่อไป และ**มันเจอของจริงสองอย่างที่ Windows กับ Linux ไม่เจอ**:
  `TestCloseKillsBackgroundedGrandchild` (หมดเวลาที่ 5 วิ — วิธีฆ่าลูกหลานของโพรเซสบน
  macOS ไม่เหมือนกัน) และ `TestImageOCRSkillMissingBinaryGivesActionableError` (ใช้เวลา
  13–20 วิ) ทั้งคู่แดงต่อเนื่องมาตั้งแต่อย่างน้อย 4 ส.ค. **ยังไม่มีใครแก้ เพราะวินิจฉัยจาก
  เครื่อง Windows ได้แค่เดา** — ต้องมีคนที่มี Mac จริงมารับ นี่คือรายการแรกของงานพอร์ต macOS
  ไม่ใช่ 3b
  > **แก้ 18 ก.ย. 2026:** job `unix` ถูกถอดออกจาก [ci.yml](.github/workflows/ci.yml) แล้ว
  > (owner's call) บรรทัดข้างบนจึงเป็นหลักฐานจากรอบเดือน ส.ค. 2026 ไม่ใช่สิ่งที่ CI ตรวจให้
  > ทุกวันนี้อีกแล้ว ผลที่ตามมาคือ **ไม่มีที่ไหนรัน `-race` อีกเลย** (verify.sh ข้าม stage
  > `race` เพราะเครื่องเจ้าของไม่มี C compiler) และ **ไม่มีที่ไหนคอมไพล์หรือเทสต์ไฟล์ `!windows`**
  > เหลือเพียง cross-build ของ engine บน Windows ใน ci.yml ซึ่งคอมไพล์อย่างเดียว ไม่รันเทสต์
  >
  > **แก้ 24 ธ.ค. 2026:** ci.yml มี job `linux` แล้วตั้งแต่ 20 พ.ย. (vet, เทสต์, `-race`, บิลด์) และ job `darwin`
  > ตั้งแต่ 14 ธ.ค. (vet กับบิลด์ ไม่รันเทสต์) **แต่ทั้งสอง job ยังไม่เคยรันจบ** เพราะตัวแปร `CI_ON_PUSH` เป็น `off`
  > ตั้งแต่ 10 ต.ค. ทุก push จึงขึ้น skipped · ด่านที่รันจริงคือ [gate.yml](.github/workflows/gate.yml) ซึ่งเป็น Windows
  > อย่างเดียว · หลักฐานฝั่ง Linux จึงมาจาก `scripts/linux/test-in-docker.sh` ที่รันมือ ส่วน macOS ยังไม่มีผลใหม่
  > หลังเดือน ส.ค. · เทสต์แดงสองตัวข้างบน เหลือ `TestCloseKillsBackgroundedGrandchild`
  > (`internal/engine/terminal_unix_test.go`) อีกตัวไม่มีในโค้ดแล้ว

## ตารางสถานะ

| ส่วน | Windows | Linux | macOS |
|:---|:---|:---|:---|
| `internal/` (engine, tools, providers) | ✅ ใช้จริง | ✅ **เทสต์ + race ผ่านบนเคอร์เนลจริง** | ✅ รันเทสต์บน macOS 26 แล้ว (ดู §macOS) |
| `cmd/aetox` (CLI) + `internal/tui` (จอเต็ม) | ✅ ใช้จริง · จอเต็มทดสอบผ่าน ConPTY และตัวจำลองเทอร์มินัล | ✅ **เทสต์ + race ผ่าน** (จอเต็มยังไม่เคยรันบนเครื่องจริง) | ✅ เทสต์ผ่านบน macOS 26 · จอเต็มลองบน pty จริงแล้ว (26 ธ.ค. 2026) |
| `desktop/` ทั้งแพ็กเกจ | ✅ ใช้จริง | ✅ **`go test ./...` + `-race` ผ่าน** | 🟡 เปิดใช้จริงใน VM (macOS 26, x86_64) · ยังไม่เคยรันบนเครื่องจริง |
| `desktop/` แท็บ browser | ✅ ใช้จริง | ✅ **ใช้จริงบน WebKitGTK (เฟส 3a, 21 พ.ย. 2026)** — ข้อจำกัดอยู่ใน §เฟส 3a | ✅ `WKWebView` (เฟส 3b, 26 ธ.ค. 2026) |
| binary ภายนอก (tesseract, ffmpeg) | ✅ | ✅ มีข้อความติดตั้งแยก OS อยู่แล้ว | ✅ tesseract auto-install ผ่าน brew · ffmpeg มีแค่ข้อความบอกวิธีติดตั้ง |

> **ระวังการอ่านตาราง (แก้ 7 ส.ค. 2026):** ✅ ของ Linux = *รันจริงบนเคอร์เนล Linux แล้วผ่าน* ·
> ✅ ของ macOS = *รันบน macOS 26.7 (x86_64) ใน VM แล้วผ่าน* ไม่ใช่เครื่องจริง และไม่ใช่ Apple silicon ·
> VM ของ macOS บนเครื่องที่ไม่ใช่ Apple ผิดสัญญาอนุญาตของ Apple จึงใช้ยืนยันงานพัฒนาได้ แต่ก่อนปล่อยจริงต้องตรวจซ้ำบน Mac จริงหรือ CI

## เฟส

| # | งาน | สถานะ |
|:--|:---|:---|
| **0** | CI matrix — job `unix` (ubuntu + macos), Linux เพิ่ม `-race` | ✅ **เสร็จ** · job นี้ถูกถอด 18 ก.ย. 2026 แทนด้วย job `linux` (20 พ.ย.) และ `darwin` (14 ธ.ค.) ซึ่งยังไม่เคยรันจบ ดู §สรุป |
| **1** | `terminal.go` (ตอนนี้อยู่ใน `internal/engine/`) → `ptySession` + `terminal_windows.go` / `terminal_unix.go` (`creack/pty` v1.1.24) | ✅ **เสร็จ** |
| **2** | `browser.go` → `hostBackend`/`tabView` + `browser_windows.go` + `browser_other.go` (stub) | ✅ **เสร็จ** |
| 3a | `browser_linux.go` — WebKitGTK widget ใน `GtkOverlay`/`GtkFixed` | ✅ **เสร็จ 21 พ.ย. 2026** (ดู §เฟส 3a ด้านล่าง) |
| 3b | `browser_darwin.go` — `WKWebView` เป็น subview ของ Wails `NSView` | ✅ **เสร็จ 26 ธ.ค. 2026** (ดู §macOS) |
| 4 | packaging (`.deb`/`.rpm`/tar.gz + `.app`/`.dmg`) + `bench.sh` | 🟡 **Linux `.deb` + tar.gz เสร็จ 26 พ.ย. 2026** (ดู §เฟส 4) · macOS: `scripts/mac/build.sh` ให้ `.dmg` universal แล้ว (26 ธ.ค. 2026) ยังไม่เซ็นและไม่อยู่ใน release · `.rpm`, `bench.sh` ยังไม่เริ่ม |

### เฟส 4 (Linux) — แพ็ก, อัปเดตตัวเอง, ความลับ, process ลูก · 26 พ.ย. 2026

`bash scripts/linux/build.sh` บิลด์แอป + engine ใน Docker แล้วแพ็กสองแบบไว้ที่ `dist/linux/`
และ `scripts/release-local.ps1` เรียกมันผ่าน WSL ทุกรอบ release (เช็ค Docker ก่อนเริ่มบิลด์อะไร)
ทั้งสองไฟล์อยู่ใน `checksums.txt` ที่เซ็นแล้ว และ `cmd/relcheck` จะไม่ปล่อย release ที่ไม่มี tarball

| ไฟล์ | อยู่ที่ไหนบนเครื่อง | อัปเดต |
|:--|:--|:--|
| `aetox_<version>_amd64.deb` | `/opt/aetox/` + เมนู (`/usr/share/applications/aetox.desktop`) · `Depends: libwebkit2gtk-4.1-0, libgtk-3-0t64 \| libgtk-3-0` | การ์ดพาไปหน้า Releases (root เป็นเจ้าของ ไม่มี apt repo) |
| `aetox-linux-amd64-portable.tar.gz` | โฟลเดอร์ `aetox/` ที่ผู้ใช้แตกไว้ มีไฟล์ `.aetox-portable` | กดปุ่มเดียว: ดาวน์โหลด → ตรวจลายเซ็น + hash → rename สลับ app กับ engine → relaunch ผ่าน `/bin/sh` ที่รอ pid เดิมตาย |

ไฟล์ประกอบอยู่ที่ [desktop/build/linux/](desktop/build/linux/README.md) · ชื่อ tarball ถูกจับทั้งชื่อ ไม่ใช่ suffix
เพราะแอป Windows ที่อยู่ในมือคนแล้วหาไฟล์ด้วย `-portable.zip` (`internal/update` `LinuxPortableName`)

**ความลับที่พัก:** `internal/atrest/secret_keyring.go` เก็บ key สุ่ม 256 บิตหนึ่งตัวไว้ใน Secret Service
(GNOME Keyring / KWallet / KeePassXC) แล้วซีลไฟล์ด้วย AES-256-GCM (`keyring:v1:` + base64)
เครื่องที่ไม่มี keyring (server, SSH) เขียน plaintext 0600 เหมือนเดิม · `AETOX_KEYRING=off` ปิดได้ ·
ไม่เคยเรียก `dbus-launch` เอง · **ข้อแลกที่ต้องรู้:** ไฟล์ที่ซีลใน desktop session เปิดจาก session
ที่ไม่มี keyring ไม่ได้ จะอ่านเป็น "ยังไม่มี credentials" เหมือน DPAPI blob ที่ย้ายไปอีก account

**process ลูกตายตามแอป:** `proc.HideConsole` (ที่ทุก spawn site เรียกอยู่แล้ว) ใส่ `Pdeathsig=SIGKILL`
บน Linux · `proc.Breakaway` ถอดออกแล้วให้ `Setsid` (waiter ของ update, model server ของผู้ใช้) ·
ครอบคลุมลูกตรงเท่านั้น หลานถูกส่งต่อให้ init — process group ของ `KillOnCancel` ยังเก็บตอน cancel/shutdown

**bug ของ Linux ที่เจอระหว่างทาง:** (1) ทุกที่ที่ตัด `file:///` ทิ้งทั้งก้อนทำให้ path Linux กลายเป็น relative
(`/tmp/x` → `tmp/x`) — deck note, agent pages, การ์ดไฟล์ที่ส่งมอบ ตอนนี้ผ่าน `engine.FileURLPath` ตัวเดียว ·
(2) `SetViewZoom` มีแค่ใน `_windows.go` บิลด์ Linux จึงพังที่ `npm run build` ตั้งแต่ 23 พ.ย. — ตอนนั้นเพิ่ม stub ที่ตอบ 1
ตอนนี้ zoom จริงแล้วใน `desktop/webview_zoom_linux.go` (ดูตารางรอบพิสูจน์ข้างล่าง)

### รอบพิสูจน์ 26 พ.ย. 2026 — ติดตั้งจริง เปิดจริง และเทสต์ทั้ง repo บน Linux

| เช็ค | ผล | ตรวจซ้ำด้วย |
|:--|:--|:--|
| `apt install ./aetox_*.deb` บน Ubuntu 22.04 / 24.04 / 26.04, Debian 12 / 13 | ✅ ทั้ง 5 — Depends ครบจาก archive ของ distro, `desktop-file-validate` ผ่าน, ไม่มี lib หาย, ถอนออกสะอาด | `bash scripts/linux/install-test.sh` |
| glibc ที่ต้องใช้ | สูงสุด `GLIBC_2.34` → ประกาศ `libc6 (>= 2.34)` ใน Depends (เครื่องเก่ากว่านี้ apt บอกตั้งแต่ตอนติดตั้ง ไม่ใช่พังตอนเปิด) | `objdump -T dist/linux/aetox` |
| เปิดแอปที่ติดตั้งจาก `.deb` บน X11 และ Wayland (WSLg) | ✅ หน้าต่างขึ้น engine ขึ้นข้างแอป · `WM_CLASS = "aetox"` ตรง `StartupWMClass` | `bash scripts/linux/gui-smoke.sh` (`GDK_BACKEND=wayland` สำหรับ Wayland) |
| ภาษาจีน/ไทย | ✅ ทั้งเครื่องที่มีและ**ไม่มี** CJK font — คำจีนที่แอปเขียนเองบน UI ไทย/อังกฤษ (`你好`, `简体中文`) ใช้ Noto Sans SC ที่ bundle มา (`[lang|="zh"]` ใน `style.css`) · `.deb` แนะนำ `fonts-noto-cjk`, `fonts-noto-color-emoji`, `fonts-thai-tlwg` ไว้สำหรับข้อความที่ผู้ใช้/โมเดลเขียน | gui-smoke + เลือก 中文 |
| self-update ของ tarball ครบวงจร | ✅ ถาม feed → ดาวน์โหลด → ตรวจลายเซ็น + hash → swap app/engine → process เดิมจบ → `/bin/sh` เปิดตัวใหม่ | `TestLinuxPortableUpdateEndToEnd` |
| แท็บ browser (WebKitGTK) | ✅ โหลด/อ่าน DOM/snapshot/PDF · zoom 1.5 ดัน `devicePixelRatio` 1→1.5 จริง | `TestLinuxBrowserHostLive` |
| ความลับที่พัก | ✅ หลาย process สร้าง key พร้อมกันได้ key เดียว (เดิม app กับ engine ตอนเปิดครั้งแรกอาจได้คนละ key → credentials อ่านไม่ออกถาวร) | `TestLiveSecretServiceRaceEndsWithOneKey` |
| notification ตอนงานเสร็จ | ✅ ใหม่บน Linux: `org.freedesktop.Notifications` (GNOME/KDE/XFCE/dunst/mako) แทนที่อันเดิม กดแล้วเปิดแชตนั้น · urgency hint แทน flash taskbar | `TestLinuxAttentionToastReachesTheDesktopAndItsPressOpensTheChat` |
| zoom หน้าแอป (Ctrl +/−/0, Ctrl+wheel) | ✅ ใหม่บน Linux: page zoom ของ WebKitWebView ใน `webview-box` | `webview_zoom_linux.go` |
| `go test ./...` บนเคอร์เนล Linux | ✅ ทุกแพ็กเกจที่เขียวบน Windows ก็เขียวบน Linux · ที่ยังแดงคือแดงบน Windows ด้วย (ของเดิมบน main ไม่ใช่เรื่อง Linux) | `bash scripts/linux/test-in-docker.sh -timeout 30m ./...` |

**bug ที่รอบนี้ขุดเจอ (แก้แล้ว):** (1) ด่าน shell ไม่ขยาย `~` บน Linux — `cat ~/.ssh/id_rsa`, `timeout 60 cat ~/…`,
`sudo … cat ~/…` ผ่านด่านเพราะถูกอ่านเป็นโฟลเดอร์ชื่อ `~` ในโปรเจกต์ (`proc` native `HostPath`) · (2) คำสั่งที่ `ssh` ส่งไปรัน
บนเครื่องปลายทาง (`ssh prod "cd /srv/app && git pull"`) ถูกตรวจเป็น path ในเครื่องเรา → deploy ผ่าน ssh ไม่ได้เลยบน Linux
ตอนนี้ path แบบ `/…` ในคำสั่งปลายทางเป็นของปลายทาง ยกเว้น credential store ของเครื่องเรา, `~` และ redirect (`<`, `>`) ที่ยังเป็น local ·
(3) key ของ ssh ที่เขียนเป็น absolute path ถูกปฏิเสธเพราะ line scan นับเป็น "guess" ซ้ำ · (4) ค่า env สั้นๆ ที่ชื่อมี KEY
(`AETOX_KEYRING_LIVE=1`) ทำให้ทุก "1" ในผลลัพธ์ของ CLI agent กลายเป็น `[redacted]` · (5) ชื่อโฟลเดอร์ต่างตัวพิมพ์ถูกถือเป็นโฟลเดอร์เดียว
(`config`, `journal`, `assetlib`) · (6) zip entry ที่มี `\` แตกเป็นคนละต้นไม้แล้วแต่ OS — ปฏิเสธทุก OS แล้ว ·
(7) ชื่อไฟล์ที่ส่งไปมือถือ/โปรไฟล์ตัดที่ `/` อย่างเดียว — ตัดทั้งสองแบบแล้ว · (8) `.desktop` มีสอง main category → เมนูโชว์สองที่ ·
(9) หน้า sign-in ไม่มีลิงก์ให้กดเองถ้าเปิด browser ไม่ได้ — มี "เปิดหน้านั้นอีกครั้ง" + "คัดลอกลิงก์" แล้ว

**ยังเป็นของ Windows อย่างเดียว (บอกผู้ใช้ตรงๆ ไม่ใช่เงียบ):** computer use, อ่านออกเสียง, อัดประชุม, หน้าต่างที่สอง,
ตัว companion ที่ออกไปนอกหน้าต่าง, รายการไฟล์จาก clipboard · ยังไม่เคยเห็นด้วยตาบน GNOME/KDE จริง (ทดสอบบน WSLg ทั้ง X11 และ Wayland)

ตรวจเอง: `bash scripts/linux/test-in-docker.sh` — รันเทสต์บนเคอร์เนล Linux พร้อม gnome-keyring จริงใน D-Bus session ส่วนตัว

### macOS — เฟส 3b, แพ็ก และสิ่งที่แอปต้องรู้เมื่ออยู่บน Mac · 26 ธ.ค. 2026

`bash scripts/mac/build.sh` บน Mac (ต้องมี Command Line Tools, Go, Node) ให้ `dist/mac/aetox_<version>_darwin_universal.dmg`
(Intel + Apple silicon, macOS 12 ขึ้นไปตามที่ Go 1.26 กำหนด) ไม่มี `MAC_SIGN_IDENTITY` = เซ็นแบบ ad hoc เครื่องอื่นยังต้องอนุญาตเอง

| ส่วน | บน macOS |
|:--|:--|
| แท็บ browser | `WKWebView` วางทับ webview ของแอป · คุกกี้แยกจากแอป · ดาวน์โหลดลง Downloads · กดลิงก์ด้วย ⌘ เปิดแท็บใหม่ · หน้าโหลดไม่ขึ้นบอกเหตุผล · screenshot, PDF, อัปโหลด, จำลองมือถือ, dark/light ครบเท่า Linux |
| ปุ่มแดง / ⌘Q | ปุ่มแดงซ่อนแอป (คลิก Dock กลับมา) · ⌘Q ออกจริง — Mac ไม่มีถาดของแอป (`window_close_darwin.go`) |
| คีย์ลัด | ทุกคีย์ที่เขียนว่า Ctrl คือ ⌘ รวมถึงข้อความในหน้าจอ · ถอย/ไปหน้าเป็น ⌘[ ⌘] (`lib/macKeys.ts`) |
| PATH | แอปที่เปิดจาก Finder ได้ PATH ของ launchd เท่านั้น จึงถาม login shell ก่อนเปิดเอนจิน (`proc.PrepareAppEnv`) |
| git ที่ยังไม่ติดตั้ง | ตั้ง `DEVELOPER_DIR` ไว้ ไม่ให้ macOS เด้งหน้าต่างติดตั้ง Command Line Tools ทุกครั้งที่แอปเรียก git |
| ความลับที่พัก | key อยู่ใน login Keychain ผ่าน `/usr/bin/security` แอป เอนจิน และ CLI ใช้ตัวเดียวกัน |
| แจ้งเตือน | UNUserNotificationCenter ผ่าน Wails + ไอคอนเด้งที่ Dock |
| iCloud | ไฟล์ที่ยังไม่ได้ดาวน์โหลด (`SF_DATALESS`) ถูกข้ามเหมือน OneDrive บน Windows |
| อ่านออกเสียง | AudioQueue + เสียงของเครื่องจาก `/usr/bin/say` (Kanya สำหรับไทย) เป็น engine `macos` แทน `windows` (`speech_out_darwin.go`, `internal/tts/macos.go`) |
| Clipboard | วางไฟล์และรูปผ่าน NSPasteboard · ไอคอนของไฟล์ที่ Finder แนบมาไม่นับเป็นรูป (`clipboard_darwin.go`) |
| Computer use | Accessibility (AXUIElement) + CGEvent + ScreenCaptureKit ถ่ายทีละหน้าต่าง · ด่านรู้จักชื่อโปรแกรมของ Mac: เทอร์มินัล, เบราว์เซอร์, Keychain, หน้าต่างถามรหัสผ่าน (`computer_*_darwin.go`, `computer_mac_*.go`) |
| อัดประชุม | ไมค์ผ่าน AVCaptureSession · เสียงเครื่องและภาพผ่าน ScreenCaptureKit (เสียงเครื่องต้อง macOS 13, ภาพต้อง 12.3) · อัดภาพต้องมี FFmpeg จาก Homebrew (`meeting_*_darwin.go`) |
| หุ่นนอกแอป | NSPanel ที่ไม่แย่ง focus คลิกทะลุพื้นที่ใส ใช้ตัววาดชุดเดียวกับ Windows (`companion_darwin.go`) |
| ถามจากหน้าจอ | ⌃⌥Q (ปุ่ม Control กับ Option จริง ไม่ใช่ ⌘) (`screen_ask_darwin.go`) |
| เปิดตอนเข้าเครื่อง | LaunchAgent ใน `~/Library/LaunchAgents` · แอปที่เปิดจาก .dmg หรือที่ Gatekeeper ย้ายที่ให้ ไม่ถูกจด (`launchagent.go`) |
| หน้าต่างที่สอง | WKWebView หนึ่งหน้าต่าง สะพานเดียวกับ Windows (`secondwindow_darwin.go`) — ยังไม่มีปุ่มเปิดบนทุก OS |
| อัปเดตตัวเอง | สลับทั้ง `.app` ในขั้นเดียวจาก `aetox-darwin-universal.tar.gz` เมื่ออยู่ใน Applications ที่เขียนได้ (`internal/update/apply_bundle.go`) |
| เรนเดอร์ฉากวิดีโอ | กดติดตั้งในหน้างานวิดีโอ: `npm ci` จาก lockfile ที่ฝังมา (HyperFrames 0.8.20 จาก npm, `--ignore-scripts`) ลง data root + chrome-headless-shell 152.0.7977.30 (ตรวจ SHA-256) · ต้องมี Node.js 22+ (`brew install node`) และ `brew install ffmpeg-full` เอง · ถ้ายังไม่ได้ติดตั้งตัวเบราว์เซอร์ ใช้ Chrome/Edge/Brave/Chromium ที่มีอยู่ · ยกเลิกแล้วปิดทั้งต้นไม้ process (`internal/capability/npm.go`, `video_proc_other.go`) |
| ปิดเครื่อง / log out | แอปตอบ macOS ว่า "รอ" แล้วปิดจริง · Wails ตอบ "ไม่" เสมอ ซึ่งยกเลิกการปิดเครื่อง (`quit_darwin.go`) |

**bug ที่เจอเมื่อรันจริงครั้งแรก (แก้แล้ว):** (1) `ExecJS` ของ Wails v2.17.1 ปล่อย string ซ้ำเมื่อถูกเรียกจาก main thread —
แอปตายทุกครั้งที่เปิดแท็บ browser จึงส่ง event จาก thread อื่น (`events_darwin.go`) · (2) `pkill` ของ macOS ไม่มี `-s` ปิดแท็บเทอร์มินัลแล้ว
`npm run dev &` ยังยึดพอร์ต — ที่มาของ `TestCloseKillsBackgroundedGrandchild` ที่แดงตั้งแต่ ส.ค. (`terminal_session_darwin.go`) ·
(3) เทอร์มินัลไม่มี `TERM` เปิด top/vim ไม่ได้ (เป็นบน Linux ที่เปิดจากเมนูด้วย) · (4) `/var`, `/tmp` เป็น link ไป `/private` ทำให้ `artifact.Place`
ปฏิเสธ path ที่ตัวเองเพิ่งตอบ · (5) `Info.plist` ไม่อนุญาตหน้าเว็บ http:// และไม่มีข้อความขอใช้ไมค์ · (6) `scripts/mac/build.sh` ไม่เคยรันจบ:
ลำดับ argument ของ `lipo`, ชื่อ `.app` · (7) หุ่นที่ยืนเฉยๆ กิน CPU เกือบทั้ง core บน WebKit (`lib/mascot/beat.ts`)

**แก้บน Linux ไปพร้อมกัน เพราะเป็นโค้ดชุดเดียว (`browser_webkit.go`):** อ่านหน้าที่ CSP ห้าม `eval` ได้แล้ว (เช่น GitHub) และ `eval` ของเอเจนรอ promise จริง

**ตัวเรนเดอร์บน Mac ต่างจาก Windows หนึ่งข้อ:** Windows ได้ตัว fork ของเรา ส่วน Mac ได้ตัวทางการจาก npm (รุ่นเดียวกัน) จึงยังถาม
Google Fonts ทุกครั้งที่เรนเดอร์ฉากที่ใช้ฟอนต์จากเว็บ · โค้ดชุดเดียวกันเสนอการติดตั้งบน Linux ด้วย (arm64 ไม่มี headless shell ใช้ Chromium
ของเครื่อง) ยังไม่ได้เรนเดอร์จริงบน Linux

**สิทธิ์ที่ macOS ถาม:** Microphone (พูด, โทร, อัดประชุม) · Accessibility (computer use) · Screen Recording (ภาพหน้าต่าง, เสียงเครื่อง, ถามจากหน้าจอ
— เปิดสิทธิ์แล้วต้องเปิดแอปใหม่) macOS ผูกสิทธิ์กับลายเซ็น แอปที่เซ็นแบบ ad hoc จึงถูกถามใหม่ทุกครั้งที่เปลี่ยนรุ่น จนกว่าจะเซ็นด้วย Developer ID

**ข้อควรรู้เมื่อเขียนโค้ดบน Mac:** กล่องเลือกไฟล์ของ macOS ไม่มีเมนูสลับ filter และ `*.*` ทำให้ไฟล์ที่ไม่ได้ระบุชื่อเลือกไม่ได้ ใช้ `openFilters` เสมอ ·
เทียบ path ต้อง resolve ทั้งสองฝั่ง · ข้อความที่เอ่ยถึง Windows ใส่คำของ Mac ที่ `lib/macWords.ts`

ตรวจเอง: `go test -tags aetoxlivetest -run TestMacBrowser -v ./desktop` บน Mac ที่ล็อกอินอยู่

### เฟส 3a — สิ่งที่ทำเสร็จ และสิ่งที่มันยังไม่เท่า Windows

`desktop/browser_linux.go` + `desktop/browser_gtk_linux.c/.h` ทำ `hostBackend`/`tabView`
ครบ 12 เมธอดบน WebKitGTK: แทรก `GtkOverlay`+`GtkFixed` ครอบ `webview-box` ของ Wails
(หน้าต่างลอยใช้ไม่ได้ — Wayland ให้แอปเลือกตำแหน่ง toplevel ไม่ได้), bridge ชุดเดียวกับ
WebView2 (`window.webkit.messageHandlers.aetox`), snapshot ผ่าน
`webkit_web_view_get_snapshot`, PDF ผ่าน GTK print backend ("Print to File"), zoom,
Inspector, detach เป็นหน้าต่างของตัวเอง, และ callbacks ครบตาม `tabCallbacks`

`callEngine` ตอบทุกเมธอดที่ระบบเรียกจริง โดยแปลงเป็นของ WebKit เอง (ไม่ใช่ CDP):

| เมธอด | ของ WebKit ที่รองรับ |
|:--|:--|
| `Runtime.evaluate` | `webkit_web_view_evaluate_javascript` + envelope ที่ประกอบเป็นรูป CDP |
| `Browser.getVersion` | UA จริงของแท็บ + ชื่อผลิตภัณฑ์ของโฮสต์ |
| `Emulation.setUserAgentOverride` | `WebKitSettings` ของแท็บนั้น (`webkit_web_view_set_settings`) |
| `Emulation.setDeviceMetricsOverride` / `setTouchEmulationEnabled` | user script ต่อแท็บ: `devicePixelRatio`, `maxTouchPoints`, `ontouchstart`, meta viewport |
| `DOM.enable` / `DOM.setFileInputFiles` | handle ที่ envelope แจกให้ DOM node + `DataTransfer` ที่ยัดไบต์จริง (เพดาน 32 MiB) |
| `Input.insertText` / `dispatchKeyEvent` / `dispatchMouseEvent` | event ในหน้า (`setRangeText`, `execCommand`, `KeyboardEvent`, `MouseEvent`) |
| `Page.getLayoutMetrics` / `Page.captureScreenshot` | วัดจาก layout ของหน้า + snapshot `VISIBLE`/`FULL_DOCUMENT` แล้ว crop ตาม clip |
| `Page.printToPDF` | GTK print backend ("Print to File") |

permission ได้คำตอบเท่า Windows ด้วยกลไกของโฮสต์เอง: WebKitGTK ไม่ส่ง flag user-initiated
มาให้ จึงฟัง `button-press-event`/`key-press-event` บน webview (คลิก/คีย์ที่ compositor
ส่งถึงแท็บจริง) และนับว่าภายใน 5 วินาทีคือ "ผู้ใช้กด" — สคริปต์แตะคิวอีเวนต์ของ GDK ไม่ได้
จึงปลอมไม่ได้

สิ่งที่ยังไม่เท่า: event จาก `Input.*` เป็น event ของหน้า ไม่ใช่ของเอนจิน (`isTrusted=false`)
หน้าที่ยึด `isTrusted` จึงยังต้องใช้ทาง JS ของ `browser_keys.go` — ตรงนี้ WebView2 ดีกว่า ·
`setShape` วาดขอบโค้ง/ติ่งด้วย cairo แทนการตัดหน้าต่าง (สีเป็นพื้นของแอป ไม่ใช่การเจาะจริง) ·
`sendBehind` ไม่มีความหมายใน overlay (แท็บถูกจอดนอกหน้าต่างแทน) · และ z-order บน GNOME/KDE
จริงยังต้องดูด้วยตาเหมือนเดิม

ที่ **ดีกว่า Windows**: การถ่ายภาพ/พิมพ์ PDF ของแท็บที่ไม่ถูกเห็นทำงานได้โดยไม่ต้องมีหน้าต่างลอย
นอกจอ — Windows ต้องสร้าง popup ที่ -32000 เพราะ child window เป็นได้อย่างเดียวระหว่าง
"วาดอยู่" กับ "ไม่มีใครเห็น" (browser_windows.go openTab) ส่วนที่นี่ web process วาดภาพเอง
ไม่สนใจว่าวิดเจ็ตอยู่ตรงไหน · และแคปทั้งหน้าได้จาก `SNAPSHOT_REGION_FULL_DOCUMENT` ครั้งเดียว

หลักฐาน: `desktop/browser_linux_live_test.go` (แท็ก `aetoxlivetest` +
`AETOX_LINUX_BROWSER_LIVE=1`) รันบนจอ WSLg ผ่าน Docker — โหลดหน้า, อ่านข้อความด้วย
`Runtime.evaluate`, snapshot 10,311 ไบต์, PDF 738,801 ไบต์, และเมธอดที่ไม่รองรับถูกปฏิเสธ
พร้อมชื่อ; `go vet -tags webkit2_41 ./desktop/` ผ่าน และ `scripts/linux/build.sh` บิลด์แอปได้
(80.7 MB, 3m46s)

แก้หลังจากนั้นใน v1.11.88 (18 ธ.ค. 2026): เปิดแท็บแล้วหน้าต่างทั้งแอปค้างบน WebKitGTK 2.52 + NVIDIA/X11
(รายงานจากเครื่อง Zorin OS 18.2) — แท็บใช้ hardware-acceleration-policy NEVER เหมือน webview ของแอป และมี
`WebKitWebContext` ของตัวเอง · รอบเดียวกันแก้ `postMessage` จากหน้าเว็บที่ไม่เคยถึง Go บน Linux

## แผนที่ไฟล์ — ไฟล์ไหนของ OS ไหน

กฎ: **แยกไฟล์ก็ต่อเมื่อ type หรือ import ต่างกัน** ถ้าต่างแค่ชื่อคำสั่งที่จะรัน ใช้ `switch runtime.GOOS` ในไฟล์เดิม (เช่น `desktop/screen_doors.go` ที่เลือก `explorer`/`open`/`xdg-open`) และ**ไม่แยกโฟลเดอร์** เพราะ Go นับ 1 โฟลเดอร์ = 1 package ส่วน `App` ต้องอยู่ใน `package main` เดียว ไม่งั้น Wails generate `App.d.ts` ออกมาคนละชุด แล้ว `BrowserPane.svelte` พังตอน `vite build` (§48 Decision 2)

| ไฟล์ | build tag | Win | Linux | mac | มีอะไร |
|:---|:---|:-:|:-:|:-:|:---|
| `internal/engine/terminal.go` | — | ✅ | ✅ | ✅ | `ptySession`, `Terminal*` ของเอนจิน, ลูปอ่าน (ไฟล์อื่นในตารางอยู่ใน `desktop/`) |
| `internal/engine/terminal_windows.go` | ชื่อไฟล์ | ✅ | | | ConPTY + รายชื่อเชลล์ของ Windows |
| `internal/engine/terminal_unix.go` | `//go:build unix` | | ✅ | ✅ | `creack/pty` + `$SHELL` + กวาด session (`terminal_session_*.go` ต่อ OS) |
| `browser.go` | — | ✅ | ✅ | ✅ | `tabView`/`hostBackend`/`tabCallbacks`, JS builders, `sameOrigin`, `onMessage`, `navCompleted`, `App.Browser*` |
| `browser_windows.go` | ชื่อไฟล์ | ✅ | | | Win32 + WebView2 (`win32Host`/`win32Tab`) |
| `browser_other.go` | `//go:build !windows && !linux && !darwin` | | | | stub ของ OS ที่ยังไม่มี host |
| `browser_webkit.go` | `//go:build linux \|\| darwin` | | ✅ | ✅ | ส่วนที่ WebKit สองตัวใช้ร่วมกัน: ตอบ `callEngine` ผ่าน `webkitSurface` |
| `browser_linux.go`, `browser_gtk_linux.c`/`.h` | ชื่อไฟล์ | | ✅ | | WebKitGTK (เฟส 3a) |
| `browser_darwin.go`, `browser_cocoa_darwin.m`/`.h` | ชื่อไฟล์ | | | ✅ | WKWebView (เฟส 3b) + คำสั่งหน้าต่างของ AppKit |
| `computer_tool.go`, `computer_guard.go`, `computer_refs.go`, `computer_errors.go` | — | ✅ | ✅ | ✅ | pack, ด่าน, ตาราง ref, คำศัพท์ของความล้มเหลว — ไม่มี Win32 เลย |
| `computer_reach_windows.go`, `computer_act_windows.go`, `uia_windows.go`, `computer_overlay_windows.go` | ชื่อไฟล์ | ✅ | | | UI Automation ผ่าน COM ที่เขียน binding เอง + SendInput + PrintWindow + หน้าต่างแสงครอบจอ |
| `computer_reach_darwin.go`, `computer_act_darwin.go`, `computer_overlay_darwin.go`, `computer_cocoa_darwin.m`/`.h`, `computer_mac_*.go` | ชื่อไฟล์ (`computer_mac_*` ไม่มี tag) | | | ✅ | Accessibility + CGEvent + ScreenCaptureKit · ส่วนที่เป็นกฎและพิกัดเป็น Go ล้วน ทดสอบได้ทุกเครื่อง |
| `computer_reach_other.go`, `computer_act_other.go`, `computer_overlay_other.go`, `computer_outbox_other.go`, `computer_icon_other.go` | `//go:build !windows && !darwin` | | ⏳ | | ปฏิเสธอย่างชัดเจน ไม่ใช่ no-op เงียบ — no-op ที่คืนลิสต์ว่างคือการบอกโมเดลว่าเครื่องนี้ไม่มีหน้าต่าง ซึ่งเป็นคำโกหกที่มันจะเอาไปทำต่อ |

`_unix.go` ต้องเขียน `//go:build unix` เอง เพราะ Go ไม่ถือว่า `_unix` เป็นคำลงท้ายพิเศษเหมือน `_windows`/`_linux`/`_darwin` — ใช้ `unix` แทน `!windows` (แบบที่ `internal/proc` ใช้) เพราะตรงกับชื่อไฟล์และไม่ลากไป js/wasm กับ plan9 ที่ `creack/pty` ไม่รองรับ

**การพอร์ต `computer` ไม่ใช่การพอร์ตไฟล์** UI Automation เป็น API ของ Windows และของที่เทียบเท่าบน macOS กับ Linux เป็นคนละตัวที่มี permission model ของตัวเอง (macOS ต้องได้ Accessibility กับ Screen Recording ในการตั้งค่าระบบก่อนถึงจะทำอะไรได้เลย) ครึ่งที่ไม่มี Win32 — pack, ด่าน, ตาราง ref, การจำแนกความล้มเหลว — คอมไพล์และทดสอบได้ทุกแพลตฟอร์มอยู่แล้ว งานที่เหลือจึงเป็นการเขียน `reach*` กับ `overlay` ของ OS นั้น ไม่ใช่การรื้อ ดู [docs/internal/architecture/computer-use-2026-09-07.md](docs/internal/architecture/computer-use-2026-09-07.md) §5

## เพิ่ม browser host ของ OS ใหม่ — ต้อง implement แค่ 2 interface

อยู่ใน `desktop/browser.go` ทั้งคู่ ที่เหลือทั้งไฟล์ใช้ร่วมกันหมด **ไม่ต้องแตะ** · เฟส 3a และ 3b ทำด้วยทางนี้แล้ว ดู `browser_linux.go`, `browser_darwin.go` เป็นตัวอย่าง

```go
type hostBackend interface {
    start() error                  // ตั้ง UI thread / message pump ของแพลตฟอร์ม, idempotent
    do(fn func())                  // รัน fn บน thread ที่เป็นเจ้าของ webview
    openTab(id, url string, x, y, w, h int, cb tabCallbacks) tabView
}

type tabView interface {
    navigate(url string)
    eval(js string)
    setBounds(x, y, w, h int)
    setVisible(visible bool)       // true = แสดง + ยกขึ้นบนสุด
    detach(title string, w, h int) // แยกแท็บเป็นหน้าต่างของตัวเอง
    setShape(radius, notchW, notchH, notchY, edge int) // กรอบมือถือ ทำไม่ได้ให้อยู่เฉย
    setZoom(factor float64)
    openDevTools()
    destroy()
    capture() <-chan shotResult    // PNG ของหน้าที่เห็น
    callEngine(method, paramsJSON string) <-chan engineReply
    sendBehind()                   // ใช้ตอน export เด็ค
}
```

แล้วให้ `newHostBackend() hostBackend` ในไฟล์ของ OS นั้นคืนตัวจริง (ตัด GOOS นั้นออกจาก build tag ของ `browser_other.go` ด้วย)

**ห้ามพลาดสามข้อนี้:**

1. **`do()` ต้อง async เสมอ** — `g_idle_add` / `dispatch_async` **ห้าม `dispatch_sync`** เพราะ `browserSnapshot` เรียก `do()` แล้วบล็อกรอ channel 5 วินาที ถ้า sync และถูกเรียกจาก main thread = **deadlock ที่ path ซึ่ง AI ใช้อ่านหน้าเว็บ** unit test จับไม่ได้ (§48 Decision 3)
2. **`bridgePost` มีอยู่แล้วใน `browser_webkit.go`** = `window.webkit.messageHandlers.aetox.postMessage` ถูกต้องสำหรับ WebKit ทั้งสองตัว ชื่อ handler ต้องตรงกับที่ลงทะเบียนกับ `WebKitUserContentManager` / `WKUserContentController`
3. **ยึด 5 กฎท้าย [docs/internal/architecture/native-browser-embedding-2026-07-24.md](docs/internal/architecture/native-browser-embedding-2026-07-24.md)** — เขียนจากรอบดีบักจริงที่ได้ failure catalog 7 ข้อ ไม่ใช่ทฤษฎี โดยเฉพาะกฎข้อ 1 (ห้ามหาหน้าต่างตัวเองจาก global)

Linux ต้องใช้ `-tags webkit2_41` — Ubuntu 24.04 ไม่มี `libwebkit2gtk-4.0-dev` แล้ว (วัดแล้ว)

## วิธีตรวจซ้ำเอง

เครื่อง dev เป็น Windows และไม่มี C compiler → **พิสูจน์อะไรของ Linux/mac บนเครื่องตรงๆ ไม่ได้** ที่ใช้อยู่จริงคือ Docker ใน WSL (ต้องเปิด Docker ก่อน) รันจากรากรีโปในเชลล์ของ WSL:

```bash
# ทั้งชุดบนเคอร์เนล Linux จริง — ไม่ใส่ argument = proc, update, atrest, desktop
bash scripts/linux/test-in-docker.sh -timeout 30m ./...

# race detector — เช็คที่ verify.sh skip มาตลอดเพราะเครื่อง dev ไม่มี C compiler
bash scripts/linux/test-in-docker.sh -race -timeout 30m ./...

# macOS จาก Windows ตรวจได้แค่ type-check และไม่ครอบชั้น AppKit ของ Wails (เป็น cgo)
GOOS=darwin GOARCH=arm64 go vet ./cmd/...
```

ชั้น AppKit คอมไพล์ได้เฉพาะบน Mac หรือ job `darwin` ใน ci.yml (สั่งมือด้วย workflow_dispatch)

## ผลวัดจริง (2026-07-27)

| เช็ค | ผล |
|:---|:---|
| Windows `go test ./...` | ✅ 24 แพ็กเกจ |
| **Linux `go test ./...`** | ✅ **24 แพ็กเกจ รวม `desktop`** |
| **Linux `go test -race ./...`** | ✅ **24 แพ็กเกจ ไม่มี data race รวม `desktop`** |
| `GOOS=darwin go vet ./...` | ✅ สะอาด |
| `TestShellSkillCancelKillsGrandchild` | ✅ `tree_other.go` (`Setpgid` + `kill(-pgid)`) พิสูจน์กับ process หลานจริง |
| `TestCloseKillsBackgroundedGrandchild` | ✅ การกวาด session ของเทอร์มินัลพิสูจน์กับ process ที่ถูก detach จริง |
| `libwebkit2gtk-4.0-dev` บน Ubuntu 24.04 | ❌ ไม่มีแล้ว เหลือ 4.1 |

## สิ่งที่พอร์ตนี้ขุดเจอ — บั๊กที่ Windows ปิดบังไว้

1. **`kill(-pgid)` ไม่พอสำหรับเชลล์ interactive** — เชลล์โยนงาน background ไป process group ใหม่เสมอ (bash และ dash, เปิด/ปิด job control) แต่ยังอยู่ session เดิม `npm run dev &` เลยรอดจากการปิดแท็บและยึดพอร์ตไว้ แก้ด้วยการกวาดทั้ง session **ตรวจแล้วว่าไม่ลามไป `proc.KillOnCancel`** เพราะ `sh -c` ไม่มี tty จึงไม่มี job control (§48 Decision 5)
2. **เทสต์ที่แยก config dir ด้วย `APPDATA`/`LOCALAPPDATA` ไม่ได้แยกอะไรเลยนอก Windows** — 9 เทสต์ไปอ่านเขียน `~/.config/aetox` ตัวจริง แก้ด้วย `isolateUserDirs(t)` ต่อแพ็กเกจ (§48 Decision 6)
3. **`TestProjectKeyStableAndDistinct` ผ่านมาตลอดด้วยเหตุผลที่ผิด** — เช็ค `filepath.Base` กับ `C:\projects\app` ที่ hardcode ซึ่งนอก Windows เป็นชื่อเดียวไม่มีตัวคั่น
4. **`win32Host.start()` ที่ล้มเหลวทำให้ทั้งระบบค้าง** — ทิ้ง `started=true` ไว้โดยไม่ปิด `ready` และ `browserHostLazy` เรียก `start()` ทุก binding แก้แล้ว

## สิ่งที่ยังไม่รู้ และรู้ได้ทางเดียว

1. **macOS บนเครื่องจริงและ Apple silicon** — ที่ยืนยันแล้วคือ VM x86_64 ความเร็วและ RAM บนเครื่องจริงยังไม่ได้วัด · เดิมบันทึกไว้ว่าเฟส 3b จะ iterate ช้าที่สุด (แก้ 1 บรรทัด = รอ CI 1 รอบ ไม่เห็นหน้าจอ) นี่คือเหตุผลที่ทำ Linux ให้จบก่อน
2. **z-order / compositing บน WM จริง** — Docker/WSLg/xvfb บอกได้แค่ "รันได้ วาดออก" บอกไม่ได้ว่าบน GNOME/KDE/tiling WM หน้าต่างลูกอยู่ถูกชั้น ซึ่งเป็นหัวใจทั้งหมดของงาน **ต้องมี Linux desktop จริงหรือ VM**
3. **`proc.KillTreeOnExit` เป็น no-op นอก Windows** — ไม่มี Job Object · บน Linux ลูกตรงทุกตัวได้ `Pdeathsig` แทนแล้ว (26 พ.ย. 2026, §เฟส 4) ที่เหลือคือหลานตอนแอปถูก force-kill
4. **`WebviewUserDataPath` มีเฉพาะ `options.Windows`** — กฎ §14 บังคับกับ webview ของตัวแอปไม่ได้นอก Windows แต่**แท็บ browser ยังบังคับได้ทุก OS** เพราะเป็นโค้ดที่เราคุมเอง (`WebKitWebsiteDataManager`/`WKWebsiteDataStore` รับ path ตรงๆ)
5. **Wails ไม่เปิด native window handle** (ตรวจซ้ำกับ v2.17.1 ที่ใช้อยู่ 24 ธ.ค. 2026) — ไม่มี `NativeWindowHandle`/`GetNativeHandle` ในโมดูลเลย กฎข้อ 1 ของ blueprint จึงทำตามไม่ได้ถ้าไม่ patch Wails เป็น fork ใน `third_party/` (§48 ท้ายสุด) · เฟส 3a เลี่ยงได้โดยหา widget ชื่อ `webview-box` ของ Wails จากรายการหน้าต่างของ GTK (`browser_gtk_linux.c`) ส่วน macOS ยังไม่มีคำตอบ

## การจัดจำหน่าย — ตัวเลขที่ต้องปกป้อง

[BENCHMARK.md](docs/reports/BENCHMARK.md) §4 วัด Aetox v1.11.103 เมื่อ 23 ธ.ค. 2026 ได้ **136.1 MiB** (สองไฟล์ตั้งแต่ 1.6.0) ตัวคูณพื้นที่ของเครื่องมือในตารางเป็น 1–21 เท่าเมื่อปัดเป็นจำนวนเต็ม (v1.11.104 ที่ออก 24 ธ.ค. เป็น 140.7 MiB ดูหมายเหตุใต้ตารางนั้น) คู่แข่งเป็นข้อมูลเดิม 27 ก.ค. 2026 ด้วยเหตุผลว่า *ใช้ webview ที่ OS มีอยู่แล้ว ไม่ได้แบก Chromium มาเอง* — เหตุผลนั้นยังจริงบน macOS เสมอ แต่**บน Linux ขึ้นกับวิธีแพ็ก**:

| แบบ | ขนาด | สรุป |
|:---|:---|:---|
| `.deb`/`.rpm`/tar.gz ประกาศ `Depends: libwebkit2gtk-4.1-0` | ~50 MB | ✅ **เลือกอันนี้** |
| AppImage บรรจุ WebKitGTK มาด้วย | ~150 MB+ | ❌ ลบจุดขายหลักทิ้ง |
| Flatpak | ~40 MB | ❌ sandbox ตีกับตัวตนของสินค้า (รัน shell/git/MCP ทั้งเครื่อง) |

ขนาดในตารางเป็นค่าประมาณตอนเลือกวิธีแพ็ก · ไฟล์โหลดจริงของ v1.11.104: `.deb` 40.9 MiB · tar.gz 53.2 MiB

macOS มีค่าใช้จ่ายที่ไม่ใช่โค้ด: แอปไม่เซ็นชื่อโดน Gatekeeper บล็อก ถ้าจะให้เนียนต้องมี Apple Developer Program **$99/ปี** — ตัดสินใจได้ตั้งแต่ตอนนี้

`bench.ps1` เป็น PowerShell ล้วน → เฟส 4 ต้องมี `bench.sh` ไม่งั้นตัวเลข Linux/mac ขึ้น README ไม่ได้ตามกติกาข้อเดียวของ BENCHMARK.md

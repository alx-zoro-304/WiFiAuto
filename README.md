# WiFi Auto

**By Mostafa Mohamed (ALX-ZORO)** · https://github.com/alx-zoro-304

**WiFi Auto** is a free, open-source Python desktop tool that finds open (passwordless) WiFi networks near you, connects to the one you pick, scans the devices on it, and then works through the scanned devices' MAC addresses until your internet connection passes a live test. Everything runs from a single Python file: no external tools, no drivers to install.

**Download and full docs:** https://alx-zoro-304.github.io/WiFiAuto/

**Standalone app (no Python needed):** download `WiFiAuto-Windows.exe` or `WiFiAuto-Linux` from [GitHub Releases](https://github.com/alx-zoro-304/WiFiAuto/releases/latest) and run it - nothing to install.

## Features

- Scans for open WiFi networks and connects with one click (Windows and Linux)
- Deep network scan: sweeps the whole subnet in repeated rounds to catch slow devices
- Automatic MAC mode: tries the scanned devices' MAC addresses one by one until the internet test (ping) passes, then keeps the working one
- Standalone MAC Changer Pro tool (Python script and a ready Windows .exe)
- Built-in auto-update: the app checks for a new version on startup and asks before installing
- Dark themed tkinter GUI, English and Arabic interface
- Self-contained: pure-Python pings and inline system commands, nothing else to install beyond Python 3

## Requirements

- Python 3 with tkinter (included with most Python installs)
- Windows: run as Administrator. Linux: run with sudo (uses NetworkManager `nmcli` and `ip`)
- `requests` only if you want the optional online checks: `pip install requests`

## Quick start

1. Download the latest package from the [project page](https://alx-zoro-304.github.io/WiFiAuto/) or clone this repo.
2. Windows: double-click `tool/start.bat`. Linux: run `tool-linux/start_wifi_auto.sh`.
3. Pick an open network, press Start, and let it find a working connection.

## Repo layout

```
index.html + src/ + public/   # the landing page (Vite + Tailwind), auto-published with GitHub Pages
tool/                         # Windows package: wifi_auto_gui.py, mac_changer_pro.py, updater.py, start scripts, .exe
tool-linux/                   # Linux package: same tools with .sh launchers and .desktop icons
version.json                  # what the app's auto-update reads to know a new version exists
scripts/                      # build and sync scripts
```

## Legal note

WiFi Auto is made for networks you own or are allowed to use. Using it on networks without permission may be against the law where you live. You are responsible for how you use it.

---

## WiFi Auto (بالعربي)

**WiFi Auto** أداة بايثون مجانية ومفتوحة المصدر للكمبيوتر: بتدور على شبكات الواي فاي المفتوحة (من غير باسورد) اللي حواليك، بتتصل بالشبكة اللي تختارها، بتفحص الأجهزة اللي عليها، وبعدين بتجرب عناوين MAC بتاعة الأجهزة دي واحد ورا التاني لحد ما النت يشتغل فعلاً. كل حاجة شغالة من ملف بايثون واحد: من غير برامج خارجية ولا تعريفات.

**التحميل والشرح الكامل:** https://alx-zoro-304.github.io/WiFiAuto/

### المميزات

- بحث عن الشبكات المفتوحة واتصال بضغطة واحدة (ويندوز ولينكس)
- فحص عميق للشبكة: بيمسح كل العناوين في جولات متكررة عشان يلتقط الأجهزة البطيئة
- وضع MAC تلقائي: بيجرب عناوين الأجهزة المكتشفة بالترتيب لحد ما اختبار النت (ping) ينجح
- أداة MAC Changer Pro مستقلة (سكربت بايثون + نسخة exe جاهزة للويندوز)
- تحديث تلقائي مدمج: البرنامج بيفحص وجود نسخة جديدة عند التشغيل ويسألك قبل التثبيت
- واجهة داكنة أنيقة بـ tkinter، بالعربي والإنجليزي
- البرنامج كامل بذاته: ping نصي بالكامل داخل بايثون

### المتطلبات

- Python 3 مع tkinter (موجود مع أغلب نسخ بايثون)
- ويندوز: شغل كمسؤول (Administrator). لينكس: شغل بصلاحيات root (sudo)
- مكتبة `requests` اختيارية للفحص الأونلاين: `pip install requests`

### التشغيل

**نسخة جاهزة من غير بايثون:** حمّل `WiFiAuto-Windows.exe` أو `WiFiAuto-Linux` من [صفحة الإصدارات](https://github.com/alx-zoro-304/WiFiAuto/releases/latest) وشغّلها على طول - مش محتاج تثبت أي حاجة.

1. حمل أحدث نسخة من [صفحة المشروع](https://alx-zoro-304.github.io/WiFiAuto/) أو اعمل clone للريبو.
2. ويندوز: انقر نقراً مزدوجاً على `tool/start.bat`. لينكس: شغل `tool-linux/start_wifi_auto.sh`.
3. اختر شبكة مفتوحة واضغط Start وسيبه يكمل.

### ملاحظة قانونية

الأداة معمولة للشبكات اللي تملكها أو مسموح لك باستخدامها. استخدامها على شبكات من غير إذن ممكن يكون مخالف للقانون عندك، وأنت المسؤول عن طريقة استخدامك.

## License

MIT - see [LICENSE](LICENSE).

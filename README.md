<img width="2048" height="2048" alt="SCPRO" src="https://github.com/user-attachments/assets/9669a38d-0e84-422e-93c3-3e156c6cddc8" />
<div align="center">
  <img src="SCPRO.jpeg" alt="SCPRO" width="210" />
  <h1>SCPRO</h1>
  <p><strong>Android Screen Mirroring, File Management &amp; Hardware Control Center for Windows</strong></p>

  ![Version](https://img.shields.io/badge/Version-1.0-7c3aed?style=for-the-badge)
  ![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
  ![Scrcpy](https://img.shields.io/badge/Scrcpy-Bundled-00a8b5?style=for-the-badge&logo=android&logoColor=white)
  ![Developer](https://img.shields.io/badge/BARBAROS-SOFTWARE-111827?style=for-the-badge)

  <br />
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#quality-presets">Presets</a> ·
  <a href="#installation">Download</a> ·
  <a href="#türkçe">Türkçe</a>
</div>

---

## <img src="https://api.iconify.design/lucide/layers.svg?color=%23a78bfa" width="20" height="20" align="absmiddle" /> Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><img src="https://api.iconify.design/lucide/monitor-smartphone.svg?color=%2338bdf8" width="16" height="16" align="absmiddle" /> Hybrid Desktop &amp; Web Engine</h4>
      Runs as a standalone Windows desktop app and local web server (<code>127.0.0.1:5050</code>) with real-time sync.
    </td>
    <td width="50%" valign="top">
      <h4><img src="https://api.iconify.design/lucide/wifi.svg?color=%2338bdf8" width="16" height="16" align="absmiddle" /> Wireless ADB &amp; QR Pairing</h4>
      One-click USB-to-Wi-Fi (<code>tcpip 5555</code>), saved device memory, and Android 11+ QR / 6-digit pairing.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><img src="https://api.iconify.design/lucide/folder-open.svg?color=%2338bdf8" width="16" height="16" align="absmiddle" /> Built-in ADB File Manager</h4>
      Drag-and-drop file/folder uploads, batch ZIP downloads, image/text preview, and one-click APK install.
    </td>
    <td width="50%" valign="top">
      <h4><img src="https://api.iconify.design/lucide/gamepad-2.svg?color=%2338bdf8" width="16" height="16" align="absmiddle" /> App Manager &amp; Remote</h4>
      Auto-launch APKs, launch/force-stop/uninstall apps, hardware remote keys, and live Logcat.
    </td>
  </tr>
</table>

---

## <img src="https://api.iconify.design/lucide/cpu.svg?color=%23a78bfa" width="20" height="20" align="absmiddle" /> Architecture

```mermaid
flowchart LR
  A["Android Device (USB / Wi-Fi)"] <-->|"ADB + Scrcpy Stream"| B["SCPRO Core (Bundled)"]
  B <--> C["Desktop Window"]
  B <--> D["Local Web (127.0.0.1:5050)"]
```

---

## <img src="https://api.iconify.design/lucide/sliders.svg?color=%23a78bfa" width="20" height="20" align="absmiddle" /> Quality Presets

| Preset | Resolution | Bitrate | FPS | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Low** | 800p | 2 Mbps | 30 | Minimum latency |
| **Medium** | 1024p | 4 Mbps | 60 | Balanced daily use |
| **HD Clarity** | 1440p | 8 Mbps | 60 | Sharp display |
| **Maximum** | 2160p | 16 Mbps | 60 | 4K quality |
| **Game Mode** | 1080p | 8 Mbps | 90 | High refresh rate |
| **MTK / GM G501 Fix** | — | — | — | Software AVC encoder fallback |

---

## <img src="https://api.iconify.design/lucide/download.svg?color=%23a78bfa" width="20" height="20" align="absmiddle" /> Installation

1. Download **`SCPRO_Setup.exe`** (installer) or **`SCPRO.exe`** (portable single-file) from this repository or **Releases**.
2. Enable **Developer Options > USB Debugging** on your Android device.
3. Connect via USB (or Wi-Fi) and launch **SCPRO**.

---

## Türkçe

**SCPRO**, Android cihazlarınızı USB ve Wi-Fi üzerinden kontrol etmenizi sağlayan, `scrcpy` ve `adb` araçlarını tek bir `.exe` içinde barındıran Windows kontrol merkezidir.

### <img src="https://api.iconify.design/lucide/layers.svg?color=%23a78bfa" width="18" height="18" align="absmiddle" /> Özellikler

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><img src="https://api.iconify.design/lucide/monitor-smartphone.svg?color=%2338bdf8" width="16" height="16" align="absmiddle" /> Hibrit Masaüstü &amp; Web Motoru</h4>
      Tek başına çalışan Windows masaüstü uygulaması ve yerel web sunucusu (<code>127.0.0.1:5050</code>) ile gerçek zamanlı senkronizasyon.
    </td>
    <td width="50%" valign="top">
      <h4><img src="https://api.iconify.design/lucide/wifi.svg?color=%2338bdf8" width="16" height="16" align="absmiddle" /> Kablosuz ADB &amp; QR Eşleme</h4>
      Tek tıkla USB'den Wi-Fi'a (<code>tcpip 5555</code>) geçiş, kayıtlı cihaz hafızası ve Android 11+ QR / 6 haneli eşleme.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><img src="https://api.iconify.design/lucide/folder-open.svg?color=%2338bdf8" width="16" height="16" align="absmiddle" /> Gömülü ADB Dosya Yöneticisi</h4>
      Sürükle-bırak dosya/klasör yükleme, toplu ZIP indirme, resim/metin önizleme ve tek tıkla APK kurulumu.
    </td>
    <td width="50%" valign="top">
      <h4><img src="https://api.iconify.design/lucide/gamepad-2.svg?color=%2338bdf8" width="16" height="16" align="absmiddle" /> Uygulama Yöneticisi &amp; Kumanda</h4>
      Kurulum sonrası otomatik APK başlatma, uygulama durdurma/kaldırma, donanım tuşları ve canlı Logcat.
    </td>
  </tr>
</table>

### <img src="https://api.iconify.design/lucide/cpu.svg?color=%23a78bfa" width="18" height="18" align="absmiddle" /> Mimari

```mermaid
flowchart LR
  A["Android Cihaz (USB / Wi-Fi)"] <-->|"ADB + Scrcpy Akışı"| B["SCPRO Çekirdek (Gömülü)"]
  B <--> C["Masaüstü Penceresi"]
  B <--> D["Yerel Web (127.0.0.1:5050)"]
```

### <img src="https://api.iconify.design/lucide/sliders.svg?color=%23a78bfa" width="18" height="18" align="absmiddle" /> Kalite Profilleri

| Profil | Çözünürlük | Bitrate | FPS | Notlar |
| :--- | :--- | :--- | :--- | :--- |
| **Düşük** | 800p | 2 Mbps | 30 | En düşük gecikme |
| **Orta** | 1024p | 4 Mbps | 60 | Dengeli günlük kullanım |
| **HD Netlik** | 1440p | 8 Mbps | 60 | Yüksek netlik |
| **Maximum** | 2160p | 16 Mbps | 60 | 4K görüntü kalitesi |
| **Oyun Modu** | 1080p | 8 Mbps | 90 | Yüksek kare hızı |
| **MTK / GM G501 Fix** | — | — | — | Yazılımsal AVC kodlayıcı profili |

### <img src="https://api.iconify.design/lucide/download.svg?color=%23a78bfa" width="18" height="18" align="absmiddle" /> Kurulum
1. **`SCPRO_Setup.exe`** (kurulum sihirbazı) veya **`SCPRO.exe`** (kurulumsuz tek dosya) sürümünü indirin.
2. Android cihazınızda **Geliştirici Seçenekleri > USB Hata Ayıklama** ayarını açın.
3. Cihazı bağlayıp **SCPRO**'yu çalıştırın.

---

<div align="center">
  <a href="https://www.barbarossdemo.epizy.com">barbarossdemo.epizy.com</a> ·
  <a href="https://github.com/BARBAROS-SOFTWARE/SCPRO">GitHub</a>
</div>

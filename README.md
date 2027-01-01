# liglin-linux
Lightweight Arch-based Linux Workstation &amp; System Rescue Live ISO with XFCE 4.20, Clonezilla, TestDisk, and full accessibility support (espeakup &amp; brltty). Built by AGSoft.
# LigLin Linux Workstation & Rescue (v1.0)
Trailer in/Fragman:https://www.youtube.com/watch?v=Rf2_XBiiWgc
> **"Evde İş İstasyonu, Acilde Kurtarma, Herkese Engelsiz Teknoloji — Engel, Engel Değil!"**  
> **"Workstation at Home, Rescue in Emergencies, Barrier-Free Tech for Everyone — Disability Is Not a Barrier!"**

**LigLin Linux Workstation & Rescue**, **AGSoft** tarafından geliştirilen; günlük ev ve iş istasyonu kullanımını (**Workstation**), kapsamlı sistem kurtarma araçlarını (**System Rescue**) ve tam erişilebilirlik desteğini (**Accessibility**) tek bir hızlı Live ISO içinde birleştiren Arch Linux tabanlı bir işletim sistemidir.

---

## 🇹🇷 Türkçe Tanıtım

LigLin, tek bir USB bellek ile hem günlük bilgisayar ihtiyaçlarınızı karşılamak hem de acil durumlarda sistem onarımı yapabilmek için **tam paket** olarak hazırlanmıştır:

* **🏠 Günlük Ev ve İş İstasyonu (Workstation):** Hafif **XFCE 4.20** masaüstü, **Firefox** tarayıcı, **PipeWire** ses altyapısı, **NetworkManager** (Wi-Fi/Ethernet/VPN) ve tam `linux-firmware` sürücü desteğiyle USB'den başlattığınız anda kullanıma hazırdır.
* **🛠️ Hepsi-Bir-Arada Kurtarma Seti (System Rescue):** Ayrı bir kurtarma ISO'su indirmenize gerek kalmadan **Clonezilla**, **TestDisk**, **ddrescue**, **FSArchiver**, **Parted**, **GPart**, **LVM2** ve **cryptsetup (LUKS)** araçlarıyla disk klonlama, veri kurtarma ve sistem onarımı yapabilirsiniz.
* **♿ Engelsiz Kullanım (Accessibility):** Görme engelli kullanıcıların da sistemi kutudan çıktığı andan itibaren bağımsızca kullanabilmesi için `espeakup`, `espeak-ng` ve `brltty` paketleri eksiksiz olarak dahil edilmiştir.
* **⚡ Çift Modlu Açılış (GUI & CLI):** Önyükleme menüsünden doğrudan grafik masaüstüne (**Workstation GUI**) veya düşük kaynak tüketen kurtarma terminaline (**Rescue CLI**) geçiş yapabilirsiniz.

---

## 🇬🇧 English Overview

**LigLin Linux Workstation & Rescue**, developed by **AGSoft**, is an Arch-based Live ISO built as a complete, out-of-the-box solution combining everyday home/workstation computing, system recovery tools, and full accessibility support:

* **🏠 Everyday Home & Workstation Use:** Ready to use right from boot with the lightweight **XFCE 4.20** desktop, **Firefox**, **PipeWire** audio, **NetworkManager** (Wi-Fi/Ethernet/VPN), and complete `linux-firmware` hardware support.
* **🛠️ All-in-One System Rescue:** No need for separate rescue media—includes **Clonezilla**, **TestDisk**, **ddrescue**, **FSArchiver**, **Parted**, **GPart**, **LVM2**, and **cryptsetup (LUKS)** for disk cloning and data recovery.
* **♿ Barrier-Free Accessibility:** Ships with full `espeakup`, `espeak-ng`, and `brltty` integration so visually impaired users can operate the system independently from the moment it boots.
* **⚡ Dual-Mode Boot (GUI & CLI):** Choose between the full graphical desktop (**Workstation GUI**) or a lightweight terminal environment (**Rescue CLI**) directly from the boot menu.

---

## 📊 Saf Arch ISO vs. LigLin Linux

| Özellik / Feature | Saf Arch Linux ISO | LigLin Linux (v1.0) |
| :--- | :--- | :--- |
| **Kullanım Alanı / Purpose** | Yalnızca kurulum / Install only | **Ev/İş Masaüstü + Sistem Kurtarma + Engelsiz Erişim** |
| **Arayüz / Interface** | Sadece terminal (TTY) | **XFCE 4.20 GUI** + **Rescue CLI** |
| **Hazır Uygulamalar / Apps** | Yok / None | **Firefox**, **Clonezilla**, **TestDisk**, **ddrescue**, **PipeWire** |
| **Boyut / Size** | ~1.2 GB | **1.8 GB** (Tüm araçlar tek ISO'da / Full power in 1 ISO) |

---

## 💻 Sistem Gereksinimleri / System Requirements
* **Mimari / Architecture:** x86_64 (UEFI & Legacy BIOS)
* **RAM:** Min. 1 GB (CLI) / 2 GB+ (XFCE Desktop)
* **Boyut / Size:** 1.8 GB Live ISO (4 GB+ USB Bellek / USB Drive)

## 📥 İndirme / Download
En güncel Live ISO kalıbını sağ taraftaki **[Releases](../../releases)** bölümünden indirebilirsiniz.  
Download the latest Live ISO from the **[Releases](../../releases)** section on the right.

---
---

## 🙏 Teşekkür ve Saygı Notu / Acknowledgments

**🇹🇷 Türkçe:** Bu projenin temelini oluşturan açık kaynaklı **Arch Linux** ve **`archiso`** altyapısına duyduğumuz saygıdan ötürü, sistemin bazı önyükleme ve arayüz bileşenlerinde orijinal **Arch Linux** logosu ve referans yazıları bilinçli olarak korunmuştur.

**🇬🇧 English:** Out of respect for the open-source **Arch Linux** and **`archiso`** ecosystem that powers this project, the original **Arch Linux** logo and reference texts have been intentionally preserved in certain boot and system components.

**Geliştirici / Developer:** AGSoft | **Lisans / License:** GNU General Public License v3.0 (GPL-3.0)

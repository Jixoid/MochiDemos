# Mochi Demos

**Mochi Oyun Motoru** (Vulkan 1.3 PBR render katmanı, Baryon fizik motoru, CPAL 3D ses sistemi ve yerel derlenen **QW** script dili) ile geliştirilmiş resmi örnek demolar.

Diğer diller: [en](README.md)

---

## Demolar

### 1. `corridor_loop/` — **Corridor Loop**

![Corridor Loop](images/CorridorLoop.png)
*Corridor Loop — Clustered Forward PBR ışıklandırma, TAA ve atmosferik anomali döngüsü.*

Loş ışıklı, çok odalı eski bir evde geçen birinci şahıs psikolojik anomali-döngü demosu.
- **Öne Çıkan Motor Özellikleri:** Clustered Forward PBR ışıklandırma, Cascaded Shadow Maps, dinamik titreyen ışıklar, TAA kenar yumuşatma, 3D ortam/efekt sesleri ve QW ile yazılmış 16 anomalili döngü mantığı.
- **Kontroller:**
  - `WASD` — Hareket (`Shift` ile koşma)
  - `Fare` — Bakış (`Tab` / `Esc` ile imleç kilidini aç/kapa)
  - `F` — El fenerini aç/kapa
  - `R` — Konumu sıfırla
- **Amaç:** Evi dolaş ve anomalileri tespit et. Her şey normalse uzak kapıdan devam et; bir anomali fark edersen giriş kapısına geri dön. Kaçmak için 8. kata ulaş.
- **Varlıklar:** %100 CC0 1.0 Kamu Malı ([corridor_loop/CREDITS.md](corridor_loop/CREDITS.md)).

---

### 2. `overdrive_arena/` — **Overdrive Arena**

![Overdrive Arena](images/OverdriveArena.png)
*Overdrive Arena — 20×20 şekil değiştiren neon arena, GPU iskelet animasyonu, CCD balistik mermiler ve 2D HUD.*

**20×20 şekil değiştiren neon ızgara** (400 kinematik sütun) üzerinde geçen yüksek tempolu movement FPS ve sonsuz dalga arenası.
- **Öne Çıkan Motor Özellikleri:** Kinematik kapsül çarpışma ve kayma kontrolcüsü (`sweep_capsule`), CCD yüksek hızlı balistik mermiler (`use_ccd`), GPU iskelet skinning ve animasyon oynatıcı, 2D HUD katmanı (nişangâh, can, stamina, stil sayacı, dalga paneli), hitstop, zaman ölçekleme ve 3D konumsal ses.
- **Kontroller:**
  - `WASD` — Hareket ve Air Strafe
  - `Space` — Zıplama / Duvar Zıplaması (3 kez) / Slam Storage Zıplaması
  - `Shift` — Dash (dokunulmazlık penceresi ile)
  - `Ctrl` / `C` — Kayma (yerde) / Yere Çakılma (havada)
  - `1` / `2` / `3` / `Q` / `Tekerlek` — Silah değiştirme (Revolver / Shotgun / Tam Otomatik SMG)
  - `Sol Tık` — Ana Atış | `Sağ Tık` — Alternatif Atış (Seken Para / Core Eject / Overheat Seri Atış)
  - `F` — Düşman mermilerini parry'le / Shotgun saçmasını güçlendir
- **Varlıklar:** %100 CC0 1.0 Kamu Malı ve özgün prosedürel varlıklar ([overdrive_arena/CREDITS.md](overdrive_arena/CREDITS.md)).

---

## Başlangıç

**Mochi** motor reposundan çalıştırmak için:

```bash
# Corridor Loop'u çalıştır
cargo run -p mochi_cli -- debug MochiDemos/yolu/corridor_loop

# Overdrive Arena'yı çalıştır
cargo run -p mochi_cli -- debug MochiDemos/yolu/overdrive_arena
```

Veya bağımsız `.mpak` arşivi olarak paketleyip çalıştırmak için:

```bash
cargo run -p mochi_cli -- pack MochiDemos/yolu/overdrive_arena -o overdrive_arena.mpak
cargo run -p mochi_cli -- run overdrive_arena.mpak
```

---

## Lisans

Kullanılan tüm üçüncü parti 3D modeller, dokular ve ses varlıkları **CC0 1.0 Universal (Kamu Malı)** altında lisanslanmıştır — ayrıntılı kaynakça için her demonun `CREDITS.md` dosyasına bakın.

Telif Hakkı (c) 2025-2026 Kadir Aydın.

---

## QAOS

Açık kaynak topluluğu tarafından ❤️ ile geliştirildi.

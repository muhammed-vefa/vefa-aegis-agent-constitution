---
name: codebase-mapping
description: Her projede 'MIMARI.md' dosyasını merkez alan; dosyaları, fonksiyonları, veri akışını ve birbirini tetikleyen bağımlılıkları (domino/blast-radius etkisini) haritalandırarak token tüketimini %80 azaltan akıllı kod haritası yeteneği.
---

# Kod Tabanı Mimari Haritası & Akıllı Bellek (codebase-mapping)

Bu yetenek, ajanın her görevde düzinelerce dosyayı baştan sona okuyup token yakmasını engeller. Projenin kalbine yerleştirilen **`MIMARI.md`** belgesi üzerinden ilişkileri ve domino etkisini saniyeler içinde çözer.

## 1. Altın Çalışma Algoritması (Her Görevde İlk Adım)
1. **Harita Kontrolü:** Çalışmaya başlamadan önce proje kök dizininde `MIMARI.md` var mı kontrol et.
   - **VARSA:** Tüm dosyaları okumayı durdur. Sadece `MIMARI.md` dosyasını oku. Hangi dosyanın kimi çağırdığını, hangi tablonun kime bağlı olduğunu doğrudan haritadan anla (Büyük token tasarrufu).
   - **YOKSA:** Projedeki ana modülleri tara, aşağıdaki standart şablona göre hafif (maksimum 150-200 satır) bir `MIMARI.md` oluştur ve köke kaydet.
2. **Etki Alanı (Blast-Radius) Analizi:** Kod değiştirmeden önce haritadaki **"Bağımlılık & Domino Etkisi"** tablosuna bak. Değiştirilecek fonksiyonun başka hangi dosyalarda patlama yapacağını önceden gör.
3. **Senkronizasyon (İş Bitimi):** Görev tamamlandığında yeni eklenen endpoint, fonksiyon veya tablo varsa `MIMARI.md` dosyasını tek bir satırla güncelle.

## 2. Standart `MIMARI.md` Şablonu

```markdown
# 🗺️ Proje Mimari & İlişki Haritası (MIMARI.md)

### 1. 📂 Modül & Dizin Hiyerarşisi
- `src/core/`: [Çekirdek mantık, motor ve servisler]
- `src/database/`: [Veritabanı bağlantısı ve modeller]
- `src/api/`: [Uç noktalar ve controller katmanı]
- `src/ui/`: [Arayüz bileşenleri ve şablonlar]

### 2. ⚡ Kritik Veri & Çağrı Akışı
- `Giriş (Request)` -> `api/auth.php` -> `core/session.php` -> `database/users.db`
- `Cihaz Ekleme` -> `api/device.php` -> `models/Device.php` -> `events/AuditLog.php`

### 3. 💥 Bağımlılık & Domino Etkisi Matrisi (Kritik!)
| Değiştirilen Modül / Dosya | Doğrudan Etkilenen Komşular (Blast Radius) | Dikkat Edilecek Kural |
| :--- | :--- | :--- |
| `database/schema.sql` | `models/*.php`, `frontend/api.js` | Şema değişirse frontend modeli güncellenmeli |
| `core/auth.py` | Tüm API endpointleri, session çerezleri | Yetki atlama (IDOR) riski |
| `modules/network.sh` | Systemd servisleri, cron görevleri | Root yetkisi ve port çakışması |

### 4. 🔒 Kilitli ve Dokunulmaz Kurallar
- DB motoru, portlar ve çalışma parametreleri buraya yazılır.
```

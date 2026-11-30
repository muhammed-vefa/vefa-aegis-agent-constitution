---
name: game-studio
description: Godot, Unity ve oyun prototipleme projelerinde oyun mekanikleri, klostrofobik seviye tasarımı, ses/atmosfer ve core game loop geliştirmek için uzman oyun mimarı yeteneği.
---

# Game Studio (Oyun Geliştirme Motoru & Seviye Mimarı)

Bu yetenek, oyun prototipleri geliştirirken (özellikle atmosferik gerilim, simülasyon ve co-op mekanikler için) ajanın oyun tasarımcısı ve motor geliştiricisi rolünde çalışmasını sağlar.

## 1. Temel Görev Döngüsü (Core Game Loop)
1. **Mekanik Sadeliği (KISS):** İlk aşamada grafik karmaşasına girmeden temel mekaniği (hareket, etkileşim, sinyal takibi) test edilebilir bloklarla kur.
2. **Klostrofobi ve Seviye Tasarımı:** Asma tavan, dar kanal, grid tabanlı profiller, dinamik aydınlatma (fener ışık konisi, gölge haritaları).
3. **Etkileşim Araçları:** Ton probu, sinyal dinleme, kablo ekleme mini-mekanikleri.
4. **Çevresel Tetikleyiciler:** Rastgele fare fırlama zamanlayıcıları, fizik tabanlı tavan kırılma mekanikleri.

## 2. Motor Tercihleri & Mimari
* **Godot 4 (GDScript / C#):** Hafif, hızlı prototip, sıfır kurulum yükü.
* **Unity:** Gelişmiş ışıklandırma, sis (volumetric fog) ve fizik assetleri.

## 3. Güvenlik & Performans
* Bellek sızıntısı yapmayan temiz node/obje havuzu (Object Pooling).
* Fazla draw call üretmeyen modüler tile/profil sistemleri.

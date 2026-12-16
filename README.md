# Vefa Aegis Agent Constitution (v5.0)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Compatibility](https://img.shields.io/badge/Compatibility-Antigravity%20%7C%20Claude%20Code%20%7C%20Cursor%20%7C%20Gemini-green.svg)](#)
[![Version](https://img.shields.io/badge/Version-5.0.0-orange.svg)](#)

Google Antigravity, Claude Code, Cursor ve Codex gibi kodlama ajanlarını belirli bir mühendislik disiplini, güvenlik kuralı ve düşük token tüketimi altında çalıştırmak için hazırlanmış açık kaynaklı kural ve yetenek seti.

## Neden bu yapı?

Uzun kodlama oturumlarında AI ajanları genellikle aynı dört hataya düşer:
1. Sohbet uzadıkça baştaki kuralları unuturlar (bağlam çürümesi) ve aynı kodu tekrar tekrar yazarlar.
2. Küçük bir değişiklik istendiğinde ilgisiz dosyalara veya veritabanı şemasına dokunurlar.
3. Parametresiz SQL sorguları, açıkta kalan anahtarlar veya boş hata yakalama blokları bırakırlar.
4. İş bitiminde proje dizininde geçici test dosyaları unuturlar.

Bu depo, her oturumda otomatik yüklenen bir çekirdek anayasa (`rules/AGENTS.md`) ve göreve göre çağrılan uzmanlık yetenekleriyle (`skills/`) bu sorunları sınırlar.

## Temel kurallar

`rules/AGENTS.md` içinde yer alan başlıca çalışma kuralları:

- **Kapsam kilidi:** Yalnızca talep edilen hedefe müdahale edilir; onay olmadan diğer modüllere geçilmez.
- **SQL ve güvenlik sınırı:** Çiğ SQL yasaktır; ORM veya parametrik bağlayıcılar (`?`, `%s`) zorunludur. Release paketleri tersine mühendislik ve bütçe koruma (BLA) kurallarına göre sertleştirilir.
- **Arayüz kilidi:** Kullanıcı istemedikçe CSS, yerleşim ve bileşen görünümü değiştirilmez.
- **Harita önceliği (`MIMARI.md`):** Projede kod okuma maliyeti yerine kökteki `MIMARI.md` haritası ve etki tablosu esas alınır.
- **Sıfır atık:** Analiz veya test için oluşturulan geçici dosyalar görev bitiminde silinir.
- **Kısa çıktı:** Gereksiz açıklama yerine `### 🛡️ [BAŞ MİMAR]` şablonu ve Türkçe canlı adım listesiyle minimum token kullanılır.

## Uzmanlık yetenekleri (Skills)

| Rol | Dizin | Kapsam |
| :--- | :--- | :--- |
| Baş Mimar | `skills/bas-mimar/` | Savunmacı güvenlik, duru kod ve kısa çıktı standardı |
| Kod Haritası | `skills/codebase-mapping/` | `MIMARI.md` ile modül ilişkileri ve etki alanı takibi |
| Hafıza & Devir | `skills/hafiza-yonetimi/` | `devir` / `handoff` komutuyla 6 maddelik özet ve temiz oturum |
| Güvenlik Mühendisi | `skills/security-engineer/` | OWASP 2025, 30+ AI zafiyeti, Anti-AI (BLA) kalkanı ve 12 araçlı `CEPHANELIK.md` kataloğu |
| Ağ Mimarı | `skills/network-architect/` | VLAN segmentasyonu, firewall kuralları ve VPN tünelleme |
| DevOps Mühendisi | `skills/devops-automator/` | Docker, Linux systemd servisleri ve Nginx ters vekil |
| Veritabanı Yöneticisi | `skills/database-administrator/` | İndeksleme, `EXPLAIN ANALYZE`, N+1 önleme ve migration |
| Kalite Güvence (QA) | `skills/qa-automation-engineer/` | Birim, entegrasyon ve E2E test otomasyonu |
| Arayüz Tasarımcısı | `skills/ui-designer/` | Minimalist, yüksek kontrastlı ve ergonomik panel tasarımı |
| Kod İnceleme | `skills/code-reviewer/` | Bellek sızıntısı, performans ve regresyon denetimi |
| Görev Yönetimi | `skills/gorev-yonetimi/` | Alt görev ayrıştırma ve kritik adım onay kapıları |
| Oyun Stüdyosu | `skills/game-studio/` | Godot & Unity mekanik ve seviye prototipleme |
| Humanizer | `skills/humanizer/` | Düz yazılardaki yapay zeka kalıplarını temizleme (TR/EN) |

*(Ayrıca `skills/` altında hata ayıklama, TDD, git worktree ve kanıtlı doğrulama için 17 adet çekirdek mühendislik yeteneği bulunur.)*

## Kurulum

### Google Antigravity
```bash
git clone https://github.com/muhammed-vefa/vefa-aegis-agent-constitution.git ~/.gemini/config/plugins/vefa-anayasa
```

### Claude Code
```bash
ln -s ~/.gemini/config/plugins/vefa-anayasa/rules/AGENTS.md ~/.claude/CLAUDE.md
```

### Cursor
```bash
ln -s ~/.gemini/config/plugins/vefa-anayasa/rules/AGENTS.md .cursorrules
```

## Lisans

Bu proje [MIT](LICENSE) lisansı altındadır.

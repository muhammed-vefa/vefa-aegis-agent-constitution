# 🛡️ Vefa Anayasa (v5.0) — Universal AI Agent Framework

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Compatibility](https://img.shields.io/badge/Compatibility-Antigravity%20%7C%20Claude%20Code%20%7C%20Cursor%20%7C%20Gemini-green.svg)](#)
[![Version](https://img.shields.io/badge/Version-5.0.0-orange.svg)](#)

> **Muhammed Vefa Arabacı** tarafından geliştirilmiş, yapay zeka kodlama ajanlarını (Google Antigravity, Claude Code, Cursor, Codex) kurumsal disiplin, beyaz şapkalı siber güvenlik, duru mimari ve sıfır atık prensipleriyle yöneten açık kaynaklı evrensel işletim çerçevesi.

---

## 🌟 Neden Vefa Anayasa?

Geleneksel AI ajanları genelde şu 4 büyük sorundan muzdariptir:
1. **Bağlam Çürümesi & Token İsrafı (Context Rot):** Uzun sohbetlerde geçmişi unutup aynı şeyleri tekrar yazarlar.
2. **Kapsam Aşımı (Scope Creep):** "Buton rengini değiştir" dersiniz; gider veritabanı şemasını bozar.
3. **Güvensiz Kod (Vulnerabilities):** Parametresiz SQL sorguları, hardcoded şifreler ve yutulan sessiz hatalar bırakırlar.
4. **Çöp Kalıntısı (Messy Desk):** Proje kök dizininde unutulmuş onlarca test ve analiz dosyası açarlar.

**Vefa Anayasa v5.0**, bu sorunları çekirdek anayasa kuralları (`AGENTS.md`) ve kurumsal departman uzmanlıkları (`skills/`) ile kökten çözer.

---

## 🏛️ 1. Evrensel Çalışma Protokolü (Core Constitution)

Tüm ajan etkileşimlerinde tavizsiz uygulanan 5 katmanlı güvenlik kalkanı:

* 🔒 **Kapsam Kilidi (Scope Lock):** Yalnızca talep edilen hedef çözülür; izinsiz yan modüllere dokunulamaz.
* 🛡️ **Sıfır Güven & SQL Kalkanı:** Asla çıplak SQL yazılamaz (`?`, `%s` parametrik zorunludur).
* 🚫 **UI / CSS Tasarım Kilidi:** Kullanıcı onayı olmadan tasarım, renk ve layout değiştirilemez.
* 🧹 **Sıfır Atık (Clean Desk):** Test ve analiz amacıyla açılan her geçici dosya iş bitiminde derhal imha edilir (0 bayt iz).
* ⚡ **Ultra-Kompakt Çıktı Standardı:** Gereksiz laf kalabalığı yasaktır; doğrudan `### 🛡️ [BAŞ MİMAR]` formatında minimum token harcanır.

---

## 🏢 2. Kurumsal Uzmanlık Departmanları (Expert Skills)

Projenin içinde bir yazılım şirketinin ve sistem operasyon merkezinin tüm kilit rolleri hazır yetenekler olarak yer alır:

| Rol | Skill Dizini | Görev & Yetkinlik Alanı |
| :--- | :--- | :--- |
| **Baş Mimar** | `skills/bas-mimar/` | Savunmacı güvenlik, berrak mimari ve ultra-kompakt çıktı standardı. |
| **Güvenlik Mühendisi** | `skills/security-engineer/` | OWASP Top 10, SQLi, XSS, IDOR ve sızma testi (pentest) taraması. |
| **Ağ Mimarı** | `skills/network-architect/` | VLAN segmentasyonu, firewall matrisi, WireGuard/Tailscale güvenliği. |
| **DevOps Mühendisi** | `skills/devops-automator/` | Docker, K8s, Linux systemd servisleri ve Nginx ters vekil yönetimi. |
| **Veritabanı Yöneticisi** | `skills/database-administrator/` | İndeksleme, `EXPLAIN ANALYZE`, N+1 sorgu optimizasyonu ve migration. |
| **Kalite Güvence (QA)** | `skills/qa-automation-engineer/` | Sınır değer analizleri, Unit/E2E testleri (PHPUnit, Pytest, Playwright). |
| **Arayüz Tasarımcısı** | `skills/ui-designer/` | Apple/Vercel estetiğinde minimalist ve ergonomik arayüz tasarımı. |
| **Kod İnceleme (Lead)** | `skills/code-reviewer/` | Mimari temizlik, bellek sızıntısı ve yan etki (blast radius) denetimi. |
| **Hafıza Yöneticisi** | `skills/hafiza-yonetimi/` | Ruflo (AgentDB) mantığıyla oturumlar arası hafıza koruması. |
| **Görev Orkestrasyonu**| `skills/gorev-yonetimi/` | Paperclip mantığıyla onay kapıları ve alt görev ayrıştırma. |
| **Oyun Stüdyosu** | `skills/game-studio/` | Godot & Unity klostrofobik seviye tasarımı ve oyun mekanikleri. |

---

## 🚀 3. Kurulum ve Kullanım

### Google Antigravity ile Kullanım
Eklentiyi yerel eklenti dizinine kopyalamanız yeterlidir:
```bash
git clone https://github.com/muhammed-vefa/vefa-anayasa.git ~/.gemini/config/plugins/vefa-anayasa
```

### Claude Code ile Kullanım
Kuralları doğrudan global Claude talimatlarına bağlayabilirsiniz:
```bash
ln -s ~/.gemini/config/plugins/vefa-anayasa/rules/AGENTS.md ~/.claude/CLAUDE.md
```

### Cursor ile Kullanım
Projenizin kök dizinine kuralı sembolik bağlayın:
```bash
ln -s ~/.gemini/config/plugins/vefa-anayasa/rules/AGENTS.md .cursorrules
```

---

## 📄 Lisans

Bu proje [MIT](LICENSE) lisansı altında sunulmaktadır. Özgürce çatallayabilir, geliştirebilir ve projelerinizde kullanabilirsiniz.

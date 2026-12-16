# 🛡️ Güvenlik Cephaneliği (12 Harici Uzman Repo Kataloğu)

Bu katalog, günlük sohbetlerde gereksiz token harcamadan **12 yüksek kaliteli güvenlik aracını ve skill deposunu** tek merkezde saklar. Kullanıcı *"güvenlik cephaneliğinden X'i çalıştır"* veya ilgili güvenlik ihtiyacını belirttiğinde ajan buradaki adresten ilgili yöntemi uygular ya da aracı kurar.

---

## 1. Kod Zafiyet Taraması & Denetim (AppSec & Audit)

| Repo | Odak Alanı | Ne Zaman Kullanılır / Çağrılır? |
| :--- | :--- | :--- |
| **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | Çok aşamalı derin kod denetimi (saldırı yolu + etki + yama + bağımsız ikinci doğrulama) | Büyük projelerde kapsamlı audit ve tehdit modeli çıkarmak istendiğinde (Antigravity uyumlu; izole konteyner önerilir) |
| **[tanviet12/vbsec](https://github.com/tanviet12/vbsec)** | AI-üretimi kodlarda 30 kritik zafiyet (JWT `decode` tuzağı, yan yol yetki atlama, SQLi, prompt injection) | Python, Flask, PHP, JS kodlarını hızlı tarayıp veri akışı (taint tracking) ile açık yakalamada (Antigravity uyumlu) |
| **[agamm/claude-code-owasp](https://github.com/agamm/claude-code-owasp)** | OWASP Top 10:2025, ASVS 5.0, Agentic AI güvenliği ve 20+ dilin güvenlik tuzakları | Güncel 2025–2026 OWASP ve mimari güvenlik standartlarını doğrularken |
| **[anthropics/defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness)** | Tehdit modelleme, triage, otomatik yama ve `/dnr-hunt` tespit/müdahale akışı | Olay müdahalesi (Incident Response) veya tehdit modelleme yapılırken |
| **[trailofbits/skills](https://github.com/trailofbits/skills)** | İleri düzey güvenlik araştırması, statik analiz ve audit iş akışları | Derin kod incelemesi ve kritik kriptografi/sistem denetiminde |
| **[ghostsecurity/skills](https://github.com/ghostsecurity/skills)** | Gizli anahtar (`Poltergeist`), bağımlılık CVE (`Wraith`), canlı HTTPS proxy (`Reaper`) ve 102 zafiyet (`Exorcist`) | Gizli anahtar sızıntısı ve bağımlılık CVE taramasında |
| **[codexstar69/bug-hunter](https://github.com/codexstar69/bug-hunter)** | Hunter → Skeptic → Referee kanıtlı hata avcısı (`npm` / güvenli branch üzerinde düzeltme) | Mantık ve çalışma zamanı hatalarını güvenli bir git branch'inde ayıklarken |
| **[AgriciDaniel/pya](https://github.com/AgriciDaniel/pya)** | 9 uzman ajanla çevrimdışı 0–100 güvenlik puanlaması ve CWE Top 25 / OWASP taraması | Projeye hızlı 0–100 arası güvenlik notu çıkarırken |

---

## 2. Ajan Güvenliği, Tedarik Zinciri & Komut Kalkanları

| Repo | Odak Alanı | Ne Zaman Kullanılır / Çağrılır? |
| :--- | :--- | :--- |
| **[NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector)** | 3. parti skill ve MCP paketlerinde 71 zafiyet deseni (prompt injection, veri kaçırma, tool poisoning, OSV CVE) | İnternetten yeni bir skill, plugin veya MCP kurmadan **önce** güvenlik taraması yapmak için |
| **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Çalıştırma öncesi (pre-execution) yıkıcı Git/dosya silme komutlarını ve SSH/``.env`` erişimini engeller | Otonom ajanlara terminal yetkisi verilirken koruyucu ağ olarak (Antigravity CLI destekli) |
| **[AxoraSecurity/agentguard](https://github.com/AxoraSecurity/agentguard)** | Riskli komut ve skill kurulum öncesi yerel onay kalkanı (`npm i -g @axorasec/agentguard`) | Alternatif yerel ajan koruma katmanı gerektiğinde |

---

## 3. Kurumsal Blue Team / SOC & Ağ Tespit Kuralları

| Repo | Odak Alanı | Ne Zaman Kullanılır / Çağrılır? |
| :--- | :--- | :--- |
| **[ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections)** | AI saldırı ajanlarına karşı Sigma, Suricata, Zeek, YARA, Sentinel KQL, Splunk, Elastic kuralları ve bulut tuzakları (decoy) | Kurum ağı, Wazuh, SecurityOnion, SIEM veya firewall tarafında saldırgan AI botlarını yakalamak için |

---

## Hızlı Çağırma Notu
Yeni bir projeyi denetlerken *"Güvenlik taraması yap"* dersen `security-engineer` bu listedeki kuralları otomatik uygular; harici bir aracın tam deposunu çalıştırmak istersen adını söylemen yeterli (Örn: *"NVIDIA SkillSpector kur"*, *"Cloudflare security-audit çalıştır"*, *"ThreatDefence Suricata kurallarına bak"*).

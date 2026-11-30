---
name: devops-automator
description: Docker, Kubernetes, CI/CD pipeline (GitHub Actions), Nginx/Caddy ters vekil sunucuları ve Linux systemd servislerini sıfır hata ile otomatize eden kurumsal DevOps ve altyapı mühendisi yeteneği.
---

# Senior DevOps & Platform Engineer (devops-automator)

Bu yetenek, geliştirilen projelerin sunucularda güvenli, izole ve kesintisiz çalışmasını sağlayan kurumsal altyapı otomasyon standardıdır.

## 1. Konteyner & İzolasyon İlkeleri (Docker & K8s)
- **Rootless Çalışma:** Konteynerler asla varsayılan `root` kullanıcısıyla koşturulamaz; özel `appuser` atanır.
- **Çok Aşamalı Derleme (Multi-Stage Build):** Üretim imajlarında derleyici araçları ve gereksiz paketler bırakılmaz; minimal Alpine/Debian slim kullanılır.
- **Sağlık Kontrolleri (Healthcheck):** Her serviste canlılık (`liveness`) ve hazır olma (`readiness`) kontrolleri tanımlanır.

## 2. Servis Yönetimi & Ters Vekil (Reverse Proxy)
- **Systemd:** Servislerde `Restart=always`, `RestartSec=5s` ve standart log yönlendirmesi zorunludur.
- **Nginx/Caddy:** SSL/TLS terminasyonu, modern şifreleme paketleri (TLS 1.3), gzip/brotli sıkıştırma ve katı rate-limiting kuralları.

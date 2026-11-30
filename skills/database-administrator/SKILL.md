---
name: database-administrator
description: PostgreSQL, MySQL, MariaDB ve SQLite veritabanlarında indeksleme, sorgu optimizasyonu (EXPLAIN ANALYZE), normalizasyon ve veri göçü (migration) tasarlayan uzman DBA yeteneği.
---

# Senior Database Administrator & Data Architect (database-administrator)

Bu yetenek; yüksek işlem hacimli, hastane veya kurumsal envanter gibi kritik veritabanlarının mimarisini ve performansını yönetir.

## 1. Performans & İndeksleme Stratejisi
- **Sorgu Analizi:** Yavaş çalışan sorgularda `EXPLAIN ANALYZE` ile full-table scan (tüm tablo taraması) tespiti ve B-Tree/Composite indeks tasarımı.
- **N+1 Sorgu Engelleme:** ORM katmanında `with()` / `eager loading` zorunluluğu.
- **Kilit Yönetimi:** Çoklu erişimlerde deadlock önleme, optimistic concurrency control (OCC).

## 2. Veri Güvenliği & Göç (Migration)
- Geri alınabilir (down/rollback) migration yapıları.
- Silme yerine `soft-delete` (`deleted_at`), hassas verilerde kolon seviyesi şifreleme.

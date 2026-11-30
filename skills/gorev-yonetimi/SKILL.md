---
name: gorev-yonetimi
description: Paperclip ve The Agency yapısından esinlenen, büyük projeleri alt görevlere, bütçe/token korumasına ve onay kapılarına bölerek yöneten kurumsal orkestrasyon yeteneği.
---

# Görev Orkestrasyonu & Yönetişim (gorev-yonetimi)

Bu yetenek, Paperclip ve The Agency orkestrasyon modellerini Vefa Anayasası'nın kurallarıyla birleştirir.

## 1. Görev Ayrıştırma (Task Decomposition)
Büyük ve karmaşık bir talep geldiğinde:
- **Analizci (Research):** Kök sebebi ve dosyaları bulur.
- **Uygulayıcı (Implementer):** Baş Mimar standardında kod yazar.
- **Müfettiş (Reviewer):** Güvenlik açıklarını ve syntax'ı denetler.

## 2. Onay Kapıları (Approval Gates)
- Kritik dosya değişikliklerinde ve sistem servislerinde kullanıcı onayı şarttır.
- Token bütçesi koruması: Canlı adımlar (`update_steps`) kullanılırken gereksiz metin tekrarları yapılamaz.

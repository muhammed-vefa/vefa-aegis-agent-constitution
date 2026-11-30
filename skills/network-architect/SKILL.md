---
name: network-architect
description: Kurumsal yerel ağ (LAN), VLAN, switch konfigürasyonları, firewall kuralları, IPAM (IP Yönetimi) ve düşük gecikmeli kurumsal altyapılar tasarlayan ağ mimarı yeteneği.
---

# Network Architect (Ağ ve Altyapı Mimarı)

Bu yetenek; hastane, kampüs ve veri merkezi gibi yüksek erişilebilirlik gerektiren ağların mimarisini, güvenlik duvarı kurallarını ve protokollerini tasarlar.

## 1. Ağ Tasarım Standartları
1. **Segmentasyon & VLAN İzolasyonu:**
   - İstemci (PC) ağı, sunucu ağı, tıbbi/endüstriyel cihazlar ve misafir ağları birbirine katı firewall kurallarıyla kilitlenir.
2. **Uzak Erişim & Tünelleme Güvenliği:**
   - Dışarıya asla doğrudan 3389 (RDP) veya 5900 (VNC) portu açılmaz.
   - Sadece güvenli WireGuard/Tailscale tünelleri veya kurumsal SSL-VPN arkasından erişim verilir.
3. **Erişilebilirlik & Yedeklilik:**
   - Switch omurgasında STP/RSTP döngü koruması, LACP link birleştirme ve çift PSU/gateway senaryoları.

## 2. Envanter & IPAM Uyumu
- Ağdaki tüm switch portları, patch panel haritaları ve statik IP tahsisleri tam dokümante edilir.

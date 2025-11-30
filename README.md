# 🛡️ Mini SOC Panel (IDS + Log Correlation)

**Amaç:** Port scan ve brute-force gibi ağ/auth saldırılarını tespit edip alarmları gerçek zamanlı panelde göstermek.  
**Backend:** SQLite ile kalıcı alert storage.  
**Odak:** Defensive security (Blue Team / SOC showcase), etik kullanım.

## Mimari Akış
`Attack simulated → Alert generated → Correlated by IP → Stored in DB → Shown on Dashboard`

## Özellikler
- Gerçek zamanlı Alarm Akışı
- Kaynak IP ve Kategori Filtreleme
- Timeline Grafiği
- Kalıcı Storage (alerts.db)

*(Demo görüntüleri aşağıda)*

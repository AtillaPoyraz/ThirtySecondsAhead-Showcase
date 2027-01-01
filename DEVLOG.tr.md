# Geliştirme günlüğü · 30 Seconds Ahead

[Proje tanıtımı](README.tr.md) · [English](DEVLOG.md)

## 1 Ocak 2027 — Animasyonlu etkileşim ve senkronize dünya durumu

2027'nin ilk geliştirme push'u, mevcut oynanış prototipini temel kapı etkileşiminin ötesine taşıyor.

- Güvenlik kapısının ayrı görsel kontrol yapısı animasyonla geliştirildi ve ortak oyun durumuyla etkileşimi güncellendi.
- Dünya durumu koordinasyonu ve ilgili görsel senkronizasyon bileşenleri iyileştirildi.
- Yeni bir atmosferik karakter ve materyal prototipi geliştirme ortamına entegre edildi.
- Bağlantılı Blueprint varlıklarıyla birlikte prototip haritası güncellendi.
- Önceki çevresel güç kontrolü, izleme arayüzleri ve modüler etkileşim bileşenleri üzerine inşa edildi.

**Mühendislik odağı:** Etkileşimli bir nesne değiştiğinde mantıksal durumu ve görsel geri bildirimi tutarlı tutmak. Kapı, çevresel kontrol ve sunum sorumluluklarını birbirinden ayırmak.

**Doğrulama:** Son private kaynak commit'i ve değiştirilen Blueprint/harita varlıkları incelendi. Commit uygulama ilerlemesini gösterir, kapsamlı çalışma zamanı regresyonunun tamamlandığını kanıtlamaz. Bu dokümantasyon güncellemesinde ikili Blueprint grafikleri bağımsız olarak çalıştırılmadı.

**Sonraki adımlar:** Tekrarlanan etkileşimleri, animasyon durumunu ve senkronize görselleri farklı oynanış koşullarında doğrulamak; test yerleşimini nihai seviye tasarımıyla değiştirmeden önce atmosfer ve performans üzerinde çalışmaya devam etmek. Hikâye ayrıntıları ve özgün bulmaca çözümleri paylaşılmaz.

## 29 Aralık 2026 — İlk oynanış prototipinin geliştirilmesi

Unreal Engine 5 üzerinde geliştirme devam ediyor. İlk aşamada görsel cilaya veya nihai seviye yerleşimine geçmeden önce güvenilir bir oynanış temeli kurmaya odaklanılıyor.

Yakın dönemde seviye prototipleme, kamera hizalaması, aydınlatma düzenlemeleri, temel dünya durumu yönetimi ve test edilmiş bir etkileşim prototipi üzerinde çalışıldı. İteratif oynanış testleri ve sürüm kontrolü her değişikliği doğrulanabilir tutmaya yardımcı oluyor.

### Prototip kilometre taşları

| Kilometre taşı | Durum |
| --- | --- |
| Unreal Engine proje kurulumu ve ikili varlıklar için Git LFS dâhil sürüm kontrolü | Kuruldu |
| Test ortamı, kamera hizalaması ve aydınlatma düzenlemeleri | İlk düzenleme tamamlandı |
| Dünya durumu koordinasyonunun temeli | Prototip uygulandı |
| Temel kapı etkileşimi | Geliştirme ortamında test edildi |

Sonraki kilometre taşı: bu sistemleri uçtan uca oynanabilir bir test akışında birleştirmek ve etkileşim geri bildirimlerini iyileştirmek. Bunlar prototip ilerlemeleridir; tamamlanmış seviye veya yayın hazırlığı anlamına gelmez.

**Mühendislik dersi:** Etkileşim ve durum tutarlılığı sorunları erkenden çözülmeli. Görsel cila, güvenilmez mantığı gizlemek yerine tekrarlanabilir ve test edilebilir davranışın üzerine kurulmalı.

**Sonraki adımlar:** Prototipi genişletmek, oyuncu geri bildirimini ve atmosferi iyileştirmek, bir bütün oluşturan oynanabilir akışta etkileşimleri doğrulamak.

Bu spoiler içermeyen günlük, oyunun ayırt edici mekaniklerini, hikâyesini, özel varlıklarını, seviye yerleşimini veya çıkış taahhütlerini açıklamaz.

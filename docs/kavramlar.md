# Kavramlar

## ADR
- Önemli bir teknik kararın kısa yazılı kaydı ne seçildi, neden seçildi.
- Geri dönüşü zor kararlarda, büyük kararlarda kullanılır.
- Örnek: Seyahat yöntemi seçerken karar verdikten sonra dipnot düşmek gibi: Otobüs tercih ettim, çünkü ucuz. Uçak tercih etmedim, çünkü bütçeyi aşıyordu.
## WP (İş Paketi)
- Büyük projeyi, kendi amacı ve çıktısı olan küçük parçalara bölmek.
- Her WP'nin amaç, çıktı, tahmini süre, bağımlılık, "bitti" ölçütü olmalı.
- Örnek: Yapman gereken büyük bir görev var iş dağılımı için parçalara ayırmak gibi.
## README, CHANGELOG, CONTRIBUTING, LICENSE
- README: Projenin vitrini. Bu ne, nasıl kurulur, nasıl çalışır.
- CHANGELOG: Sürümler arasında ne değiştiğinin listesi.
- CONTRIBUTING: Projeye katkı vermek isteyen biri hangi kurallara uymalı.
- LICENSE: Başkaları kodu hangi şartlarla kullanabilir.
- Örnek: Bir oyun kutusunda README kutunun arkasındaki "oyun ne, nasıl oynanır" yazısı. CHANGELOG "2. baskıda kurallar şöyle değişti" notu. CONTRIBUTING "kendi kart eklemek istersen şu kurallara uy" bölümü. LICENSE "oyunu çoğaltıp satamazsın" gibi izin şartı.
## Baseline ve MVP
- Baseline: Karşılaştırma için referans alınan temel sürüm.
- MVP: Asıl işi yapan en küçük çalışan sürüm.
- Örnek: MVP:En ufak çalışabilen bir oyun versiyonu süslü hiçbir şey yok.
## Dokümantasyon türleri
- Kullanıcı belgesi: Ürünü kullananlara, nasıl kullanılır.
- Teknik belge: Geliştiricilere, sistem nasıl çalışıyor.
- Karar kaydı (ADR): Neden böyle yaptık.
- Rapor: Ne yaptık, ne ölçtük, nerede takıldık.
## Git: dal, commit, pull request, kod incelemesi
- Dal (branch): Ana kodu bozmadan yan yolda çalışma alanı.
- Commit: Değişikliklerin bir mesajla kaydedildiği anlık görüntü.
- Pull Request (PR): "Dalımdaki değişiklikleri ana dala eklemek istiyorum" talebi.
- Kod incelemesi: Başka biri (mentor) PR'ı okur, yorum yapar, onaylar veya düzeltme ister.
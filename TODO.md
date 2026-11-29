# Yapılacaklar — OfflineForms

Bu liste senin yol haritan. Maddeleri sırayla tamamla; her bitirdiğin maddeyi aynı PR içinde `[x]` olarak işaretle. Bir maddeyi anlamadıysan önce araştır, sonra mentoruna sor.

> **Kural:** Bu listede "araştır" yazan yerlerde kimse sana cevabı hazır vermeyecek. Kaynakları bul, oku ve kendi cümlelerinle yaz. Kopyala-yapıştır kabul edilmez.

## 1. Öğren ve yaz

Aşağıdaki kavramları araştır ve `docs/kavramlar.md` dosyasında **kendi cümlelerinle**, her birine bir örnek vererek açıkla.

- [ ] **ADR** (Architecture Decision Record) nedir, neden yazılır, ne zaman yazılır?
- [ ] **WP** (Work Package / iş paketi) nedir? Bir proje iş paketlerine nasıl bölünür?
- [ ] **README, CHANGELOG, CONTRIBUTING, LICENSE** dosyaları ne işe yarar?
- [ ] **Baseline** ve **MVP** ne demek?
- [ ] Bir projede hangi dokümantasyon türleri olur? (kullanıcı belgesi, teknik belge, karar kaydı, rapor...)
- [ ] Git'te **dal (branch), commit, pull request ve kod incelemesi** nasıl çalışır?

Okuman gereken Project Lab belgeleri:

- [ ] [Project Lab README](https://github.com/ieeetechops/project-lab/blob/main/README.md)
- [ ] [Yaşam döngüsü ve kapılar](https://github.com/ieeetechops/project-lab/blob/main/docs/lifecycle.md)
- [ ] [Proje deposu standartları](https://github.com/ieeetechops/project-lab/blob/main/docs/project-standards.md)
- [ ] [Çalışma ritmi](https://github.com/ieeetechops/project-lab/blob/main/docs/cadence.md)
- [ ] [Lisans ve sahiplik](https://github.com/ieeetechops/project-lab/blob/main/docs/ip-and-licensing.md)
- [ ] [Katalog sayfası: OfflineForms](https://github.com/ieeetechops/project-lab/blob/main/catalog/projects/01-offlineforms.md)

## 2. Depoyu kur

Depo şu an boş. [Proje deposu standartlarına](https://github.com/ieeetechops/project-lab/blob/main/docs/project-standards.md) bakarak iskeleti kendin oluştur.

- [ ] Lisans seç ve `LICENSE` dosyasını ekle. Hangi lisansı neden seçtiğini PR açıklamasına yaz.
- [ ] Kullanacağın dile uygun bir `.gitignore` ekle.
- [ ] `CHANGELOG.md` ve kısa bir `CONTRIBUTING.md` yaz.
- [ ] `docs/` klasör yapısını standarttaki gibi oluştur (`adr/`, `reports/` dahil).
- [ ] README'yi [proje README şablonuna](https://github.com/ieeetechops/project-lab/blob/main/templates/project-readme.md) göre güncelle ve kendini Ekip tablosuna ekle.

## 3. Öneri (K0)

- [ ] [Project Brief](https://github.com/ieeetechops/project-lab/blob/main/templates/project-brief.md) şablonunu doldur.
- [ ] Etkinlik kayıt / check-in masasında çalışmış 2–3 kişiyle konuş: bağlantı kesilince ne yaşanıyor? Notlarını (isim vermeden) brief'e ekle.
- [ ] Projeyi **iş paketlerine (WP)** böl ve `docs/work-packages.md` dosyasına yaz. Her iş paketi için: amaç, çıktı, tahmini süre, neye bağımlı olduğu ve "bitti" sayılma ölçütü.
- [ ] Brief ile [proje önerisi issue'su](https://github.com/ieeetechops/project-lab/issues/new?template=project-proposal.yml) aç.

## 4. Keşif (K1 · Hafta 1–3)

- [ ] `docs/problem.md` — problem, etkilenen kullanıcılar, kapsam dışı kalanlar. "Sayfa kapanınca da çalışsın" ile "sayfa açıkken bağlantı kopunca çalışsın" farkını netleştir.
- [ ] `docs/related-work.md` — mevcut çözümler (Workbox, Automerge, Yjs, local-first yaklaşımı) ve senin farkın.
- [ ] Service Worker, IndexedDB ve Automerge ile birer küçük deneme yap; öğrendiklerini kısa notlarla `docs/` altına yaz.
- [ ] **ADR-001:** Teknoloji seçimi (IndexedDB için idb mi Dexie mi? CRDT için Automerge mi Yjs mi?) ve reddettiğin alternatifler.
- [ ] Klasik çevrimiçi bir form + basit Node.js API yaz (baseline, sürüm A).
- [ ] Playwright ile bağlantıyı keserek form gönder ve kaybolan kayıtları say. Bu senin **baseline ölçümün.**
- [ ] En az bir otomatik test ve her PR'da çalışan bir CI iş akışı (`.github/workflows/`).

## 5. Geliştirme (K2 · Hafta 4–8)

Bu aşamanın ayrıntılı görevlerini Keşif sonunda iş paketlerine göre **kendin** yazacaksın. Başlangıç noktası:

- [ ] Sürüm B: offline kaydeden, bağlantı gelince gönderen form + "son yazan kazanır" (**MVP**)
- [ ] Aynı formun iki kez gönderilmesinin iki kayıt oluşturmaması (idempotent gönderim)
- [ ] Ortak kullanılan cihazda (kayıt masası tableti) tarayıcıda kalan verinin silinme politikası için bir ADR
- [ ] Çakışma senaryoları ve sürüm C (CRDT)
- [ ] Hafta 8: [ara değerlendirme](https://github.com/ieeetechops/project-lab/blob/main/templates/midterm-review.md)

## Her hafta

- [ ] Cuma 23:59'a kadar `docs/reports/hafta-NN.md` ([şablon](https://github.com/ieeetechops/project-lab/blob/main/templates/weekly-report.md))
- [ ] Haftalık mentor görüşmesindeki kararları rapora ekle

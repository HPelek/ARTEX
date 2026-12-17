# APREX — ARTEX İnceleme Notları

- **İncelenen proje:** [HPelek/ARTEX](https://github.com/HPelek/ARTEX)
- **İlk inceleme:** 16 Aralık 2026
- **Belgeleme:** 17 Aralık 2026
- **İncelenen dal:** `main`
- **İncelenen commit:** [`f2723d4`](https://github.com/HPelek/ARTEX/commit/f2723d43a27d422cf73dfbbd9941fa08025d8bd3)
- **Yöntem:** Kaynak kod, dokümantasyon, Docker yapılandırması ve GitHub metadata'sının statik incelemesi.
- **Doğrulama sınırı:** Uygulama kurulmadı; derleme, test paketi, canlı pentest veya saldırı simülasyonu çalıştırılmadı. Bu belge kapsamlı bir güvenlik denetimi ya da performans ölçümü değildir.

## 1. Genel değerlendirme

ARTEX; LLM tabanlı planlama, araç çalıştırma, bulgu kaydı ve kanıt yönetimini bir araya getiren, kullanıcının kendi altyapısında çalıştırabildiği bir penetrasyon testi platformudur. Özellikle web uygulamalarında gerçek HTTP trafiğini bulgularla ilişkilendirmesi ve test ilerlemesini açık bir veri modeliyle izlemesi dikkat çekiyor.

İncelemedeki temel değerlendirme: ARTEX, PelekAI açısından kanıt yönetimi, ajan koordinasyonu ve görev izolasyonu için yararlı bir mimari referanstır. Bu değerlendirme, iki ürünün tespit başarısının karşılaştırıldığı anlamına gelmez; karşılaştırmalı benchmark yapılmadı.

Kaynak: [README](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/README.md).

## 2. Teknoloji ve mimari

| Bileşen | İncelenen yapı |
| --- | --- |
| Backend | Go; modülün istediği Go sürümü 1.26.11 |
| Arayüz | Next.js 16 / React 19 |
| Kalıcı veri | PostgreSQL |
| Ajan çalışma katmanı | Norma; Go modülündeki replace kaydı BaaRai/Norma'ya yönleniyor |
| Dağıtım | Panel, runner, PostgreSQL ve görev başına worker/egress proxy container'ları |
| Rapor çıktıları | Markdown, JSON, CSV ve kanıt içeren arşivler |

Kaynaklar: [go.mod](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/go.mod), [web/package.json](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/web/package.json), [docker-compose.yml](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/docker-compose.yml), [rapor kodu](https://github.com/HPelek/ARTEX/tree/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/report).

### İki ilişkili grafik

**Varlık grafiği**, domain, IP, servis, uygulama ve endpoint gibi hedef varlıklarını tutar. **Keşif grafiği**, hedefleri, iş kalemlerini, gözlemleri ve bulguları görev bazında tutar. Bağlantılar, testin hangi varlığa dokunduğunu ve hangi sonuca hangi adımla ulaşıldığını izlemeyi sağlar.

Bu grafikler için ayrı bir graph database zorunlu değildir; mimari bunları PostgreSQL tablolarında tutar.

### Çalışma akışı

1. Operatör görev, hedef ve kapsamı tanımlar.
2. Planlayıcı, mevcut gözlemler ve kapsama göre iş kalemleri üretir.
3. İşçi ajan bir iş kalemini alır, araçları çalıştırır ve gözlemleri kaydeder.
4. Yeni bilgiler planlayıcıyı yeniden uyandırır.
5. Bulgular, varlıklar ve uygun kanıtlar ilişkilendirilir; hedef tamamlama akışı bunları değerlendirir.

Kaynaklar: [mimari](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/docs/ARCHITECTURE.md), [planlayıcı](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/agent/planner.go), [işçi](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/agent/worker.go), [motor](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/server/engine.go).

## 3. Güçlü yönler

### 3.1. Bulgu ile gerçek trafiği ilişkilendirme

Kayıt proxy'si üzerinden yakalanan istek/yanıtlar, bulgulara baseline, proof, verification veya supporting rolüyle bağlanabilir. Böylece bulgunun yalnızca model açıklamasından ibaret kalmaması amaçlanır.

Kanıt anlık görüntülerinin özgün trafik temizliğinden bağımsız tutulması, daha sonra raporu veya bulguyu tekrar incelemek için yararlıdır.

### 3.2. Kanıt ve rapor sürümleme

Kanıt bağları, sıralama veya açıklamalar değiştiğinde kanıt sürümü ilerler. Eski sürüme dayanarak yazılmış raporun güncellenmesi gerektiği gösterilebilir; rapor yazımı sırasında sürüm uyuşmazlığı reddedilebilir.

Bu yaklaşım, raporun gerçekten hangi kanıt kümesini anlattığını görünür kılar.

### 3.3. Dışa aktarılan kanıtın bütünlüğü

Kanıt arşivlerinde manifest, istek/yanıt ve gövde dosyaları bulunur. Bağımsız doğrulayıcı, dosyaların kayıtlı hash ve uzunluklarla uyumunu denetleyebilir. Güvenilir, ayrı bir kanaldan sağlanan arşiv hash'i verilirse bütün arşiv de karşılaştırılabilir.

**Sınır:** Dosya bütünlüğünün doğrulanması; zafiyetin varlığını, yakalamanın gerçekliğini, kanıtların eksiksizliğini veya hedefin güncel durumunu tek başına doğrulamaz.

Kaynak: [trafik ve kanıt sistemi](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/docs/vulnerability-traffic-evidence.md).

### 3.4. Yeniden doğrulama akışı

Ayrı bir retest rolü, mevcut bulgunun tekrar üretilebilirliğini değerlendirebilir. Sandbox zorunlu modunda retest için de ayrı worker, proxy ve çalışma dizini oluşturulur.

Başarısız retest sonucu yorumlanırken hedefe erişim reddi, eksik araç veya çalışmayan runner gibi altyapı nedenleri de incelenmelidir.

Kaynak: [sandbox](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/docs/SANDBOX.md).

### 3.5. Görev izolasyonu ve ağ çıkış politikası

Varsayılan Compose düzeninde `ARTEX_SANDBOX=required` kullanılır. Worker'lar yetkisiz kullanıcı, salt okunur kök dosya sistemi ve kısıtlı kaynaklarla çalışır. Ağ erişimi görev proxy'sinin kapsam kurallarına bağlıdır. Runner kullanılamadığında yerel panel üzerinde çalıştırmaya sessizce geçilmemesi olumlu bir tasarım kararıdır.

Kaynaklar: [Compose](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/docker-compose.yml), [worker imajı](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/Dockerfile.worker), [sandbox](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/docs/SANDBOX.md).

## 4. Kullanım açısından sınırlamalar ve ayarlar

### 4.1. Varsayılan worker, ham paket tabanlı LAN tarayıcısına eşdeğer değil

Worker PATH'indeki `nmap`, proxy üzerinden TCP CONNECT yapan özel bir uygulamadır. Belgelenen sınırlar:

- Ham SYN, UDP, ICMP ve ARP tabanlı keşif desteklenmez.
- Servis sürümü tespiti (`-sV`), varsayılan scriptler (`-sC`), NSE scriptleri ve işletim sistemi tespiti desteklenmez.
- Kapalı port, politika reddi veya ulaşılamayan hedef gibi başarısız bağlantılar birbirinden güvenilir biçimde ayrılamadığından sonuçlar belirsiz olarak ele alınır.
- Çalıştırma başına bağlantı sayısı, eşzamanlılık ve süre sınırları vardır.
- Worker içindeki özgün `/usr/bin/nmap` sonuçları, varsayılan ağ düzeninde hedef hakkında kesin kanıt sayılmamalıdır.

Bu nedenle L2 köprü, ARP keşfi veya daha kapsamlı ağ servis analizi gerektiren bir kullanımda ek mimari çalışma gerekir. Ağ tarama yetenekleri, varsayılan worker'ın gerçekten çalıştırabildiği araç ve protokoller üzerinden ölçülmelidir.

Kaynak: [sandbox araç sınırları](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/docs/SANDBOX.md).

### 4.2. Otomatik trafik eşleştirme varsayılan olarak kapalı

`Agent Auto Traffic Binding` ayarı kapalıyken bulgular kaydedilebilir ve elle kanıt bağlanabilir; ancak otomatik bağlama akışı etkin değildir. Trafik kaydı ve kanıt bağlama ayrı ayarlardır.

İncelenen araç açıklamaları, HTTP hedeflerinin kanıtla kapatılması açısından bu ayrımın önemli olduğunu gösterir. Non-HTTP hedefler için gözlemlenmiş araç çıktısı gibi başka kanıt yolları vardır.

Kaynaklar: [kanıt ayarları](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/docs/vulnerability-traffic-evidence.md), [bulgu iş akışı](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/agent/finding_workflow.go).

### 4.3. Bütçe ve trafik hızlandırma/yavaşlatma ayarları ayrıca yapılmalı

Compose açıklamalarında görev ve iş kalemi token/tur bütçelerinin boş veya sıfır olduğunda sınırsız olduğu belirtiliyor. Trafik hızını düzenleyen noise profili de varsayılan olarak kapalıdır.

Kontrollü bir değerlendirmede bütçe, eşzamanlı işçi sayısı ve trafik hızı açıkça belirlenmelidir.

Kaynak: [Compose ayarları](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/docker-compose.yml).

### 4.4. Turbo modu onay davranışını değiştiriyor

İncelenen son commit, görev bazlı Turbo modunu ekliyor. Mod varsayılan olarak kapalıdır; açıldığında uygun hedef ve komut onaylarını operatörü beklemeden kabul edebilir.

Dokümana göre kapsam/engelleme kuralları ve sandbox egress kontrolleri korunur; bazı ret kuralı ve kalıcı değişiklik onayları insan beklemeye devam eder. Bu davranış statik olarak incelendi, canlı doğrulanmadı.

Kaynaklar: [README](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/README.md), [incelenen commit](https://github.com/HPelek/ARTEX/commit/f2723d43a27d422cf73dfbbd9941fa08025d8bd3).

### 4.5. Müşteri raporu tasarımı ayrı bir ürün gereksinimi

İncelenen rapor katmanı Markdown/JSON/CSV ve kanıt arşivlerine odaklanır. Örnek tasarıma birebir uyan DOCX/PDF, sayfa düzeni, içindekiler doğruluğu ve kurumsal rapor şablonu gereksinimleri ayrıca değerlendirilmelidir.

Kaynaklar: [report.go](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/report/report.go), [quality.go](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/report/quality.go).

## 5. Fork, bakım ve doğrulama durumu

- Depo, `BaaRai/ARTEX` projesinin fork'udur; proje açıklaması topluluk devamı olduğunu belirtir.
- İncelenen commit'in tarihi 10 Aralık 2026'dır.
- 16 Aralık 2026'daki GitHub karşılaştırmasında HPelek fork'u upstream `main` dalından **595 commit geride**, **0 commit ileride** görünüyordu. Bu tarihsel bir gözlemdir; güncel durumu temsil ettiği varsayılmamalıdır.
- Lisans metadata'sı AGPL-3.0 olarak görünüyordu.
- Go derleme, vet, race testleri, PostgreSQL test altyapısı, frontend kontrolleri ve bağımlılık denetimi içeren CI yapılandırması mevcut.
- 16 Aralık 2026'daki kontrolde HPelek fork'u için Actions çalıştırma listesi boştu. Bu nedenle bu fork'un CI kontrollerinden geçtiği doğrulanmadı.
- Statik dosya ağacında 699 adet `*_test.go` dosyası bulundu. Bu, test sayısı, kapsam oranı veya testlerin başarılı olduğu anlamına gelmez.
- Benchmark araçları mevcut; bu inceleme sırasında çalıştırılmadı. Araçların varlığı, belirli bir tespit başarısının kanıtı değildir.

Kaynaklar: [CI](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/.github/workflows/ci.yml), [benchmark yöntemi](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/scripts/benchmark/README.md), [lisans](https://github.com/HPelek/ARTEX/blob/f2723d43a27d422cf73dfbbd9941fa08025d8bd3/LICENSE), [karşılaştırma — değişken sonuç](https://github.com/HPelek/ARTEX/compare/BaaRai:main...HPelek:main), [Actions — değişken görünüm](https://github.com/HPelek/ARTEX/actions).

## 6. PelekAI için değerlendirilebilecek fikirler

Aşağıdakiler uygulama yapılmış olduğu iddiası değil, tasarım önerileridir:

| Öncelik | Fikir | Değerlendirme ölçütü |
| --- | --- | --- |
| 1 | Bulgu–kanıt sürümleme | Kanıt değiştiğinde eski rapor açıkça işaretleniyor mu? |
| 2 | Varlık ve keşif kayıtlarının ayrılması | Bir varlık için denenmiş ve denenmemiş testler kaynaklarıyla görülebiliyor mu? |
| 3 | Görev başına çalışma ortamı | Görevler birbirlerinin çalışma dizinlerine ve platform sırlarına erişemiyor mu? |
| 4 | Yapılandırılmış retest | Altyapı hatası, tekrar üretilememe ve doğrulanmış düzeltme ayrılıyor mu? |
| 5 | Açık bütçeler ve kapsam sınırları | Süre, token, eşzamanlılık ve hedef sınırları gerçekten uygulanıyor mu? |
| 6 | Taşınabilir kanıt arşivi | Alıcı, kanıt bütünlüğünü uygulamaya bağlanmadan doğrulayabiliyor mu? |

Aktarım kararı öncesinde aynı kontrollü hedefler ve aynı değerlendirme ölçütleriyle karşılaştırmalı test yapılmalıdır. Yalnız özellik listesi veya test dosyası sayısından ürün üstünlüğü sonucu çıkarılmamalıdır.

## 7. Açık doğrulama işleri

1. İzole bir laboratuvarda incelenen commit'i veya bilinçli seçilmiş bir sürümü kurmak.
2. CI kontrollerini uygun test veritabanıyla çalıştırmak ve atlanan testleri kaydetmek.
3. Trafik kaydı → bulgu → kanıt bağı → rapor → retest akışını uçtan uca doğrulamak.
4. Kapsam dışı erişim reddi, görev iptali ve worker temizliği davranışını denemek.
5. İhtiyaç duyulan web/LAN protokollerini gerçek worker imajında ayrı ayrı ölçmek.
6. Benchmark'ı model, bütçe, hedef sürümü ve tekrar sayısı sabitlenerek çalıştırmak.
7. Upstream ile farkı tekrar hesaplayıp güncelleme ve bakım planını belirlemek.

Bu belgeye dayanarak canlı kurulum, hedef taraması veya kod değişikliği yapılmadı.

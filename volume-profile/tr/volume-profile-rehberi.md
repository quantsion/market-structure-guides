# Volume Profile (Hacim Profili) ve Müzayede Piyasası Teorisi: İleri Düzey Trader Eğitim Rehberi

> **Yayınlayan:** [Quantsion](https://quantsion.com/tr/) · **Platform:** [Quantsion Terminal](https://quantsion.com/tr/terminal.html)

## Giriş: Volume Profile Nedir ve Neden Geleneksel İndikatörlerden Farklıdır?

Geleneksel teknik analiz araçları ve standart hacim çubukları, piyasada belirli bir zaman diliminde ne kadar işlem yapıldığını gösterir; ancak kurumsal sermayenin hangi fiyat seviyelerinde pozisyon biriktirdiğini veya hangi seviyeleri reddettiğini göstermez. **Volume Profile (Hacim Profili)**, işlem hacmini zaman ekseni yerine doğrudan fiyat ekseni üzerine yatay bir histogram olarak yerleştiren yapısal bir piyasa analiz yöntemidir.

Bu yöntemin temelinde **Müzayede Piyasası Teorisi (Auction Market Theory — AMT)** yatar. Finansal piyasalar özünde sürekli işleyen iki yönlü bir müzayededir:

* **Fiyat fırsatı duyurur:** Alıcı bulmak için aşağı, satıcı bulmak için yukarı hareket eder.
* **Zaman fırsatı düzenler:** Fiyatın belirli bir seviyede ne kadar uzun süre kaldığı, o seviyenin adil değer olarak kabul edilip edilmediğini belirler.
* **Hacim müzayedenin başarısını ölçer:** Bir fiyat seviyesindeki yüksek hacim gerçek iki yönlü kurumsal katılımı gösterirken, düşük hacim fiyatın o bölgeden hızla geçtiğini ve piyasanın o fiyatı adil bulmadığını kanıtlar.

**Temel Paradigma Değişimi:** Volume Profile doğrudan mekanik bir al-sat sinyali ya da klasik bir destek-direnç çizgisi değildir. Piyasadaki müzayedenin nerede uzlaştığını, nerede reddedildiğini ve likiditenin nerede yoğunlaştığını gösteren yapısal bir kanıt haritasıdır.

---

## Bölüm 1: Temel Kavramlar ve Profilin Anatomik Bileşenleri

![Volume Profile Anatomisi](../../assets/volume-profile-anatomy.svg)

### 1. Temel Seviyeler

* **POC (Point of Control — Kontrol Noktası):** Seçilen zaman aralığında en yüksek işlem hacminin gerçekleştiği tekil fiyat seviyesidir. Piyasanın ağırlık merkezidir. Yatay (dengeli) piyasalarda fiyat bir mıknatıs gibi POC seviyesine dönme eğilimindedir. POC otomatik bir giriş veya kâr alma noktası değil, en yüksek likidite uzlaşmasının yaşandığı referans noktasıdır.
* **Value Area (VA — Değer Alanı):** Seçilen periyottaki toplam işlem hacminin yaklaşık yüzde 70'inin (istatistiksel olarak bir standart sapmanın) gerçekleştiği fiyat aralığıdır. Piyasa katılımcılarının büyük çoğunluğunun ticareti adil bulduğu bölgeyi temsil eder.
* **VAH (Value Area High — Değer Alanı Üst Sınırı):** Değer alanının en üst fiyat seviyesidir. Otomatik bir satış (short) noktası değil, piyasanın daha yüksek fiyatları kabul edip etmeyeceğinin test edildiği karar eşiğidir.
* **VAL (Value Area Low — Değer Alanı Alt Sınırı):** Değer alanının en alt fiyat seviyesidir. Otomatik bir alış (long) noktası değil, piyasanın daha düşük fiyatları kabul edip etmeyeceğinin test edildiği karar eşiğidir.

### 2. Hacim Düğümleri (Nodes)

* **HVN (High Volume Node — Yüksek Hacim Düğümü):** Profil üzerinde dışa doğru şişkinlik oluşturan, alıcı ve satıcıların yoğun şekilde el değiştirdiği yüksek hacimli bölgelerdir. Kurumsal oyuncuların pozisyon inşa ettiği veya dağıttığı alanlardır. Fiyat HVN bölgelerine geri döndüğünde iki yönlü yoğun ilgi nedeniyle momentum yavaşlar ve fiyat yataylaşma (konsolidasyon) eğilimi gösterir.
* **LVN (Low Volume Node — Düşük Hacim Düğümü):** İki HVN arasında kalan, profil üzerinde içe doğru çukur oluşturan ve çok az işlemin gerçekleştiği ince bölgelerdir. Piyasanın hızlı geçtiği ve uzlaşma sağlamadığı alanlardır. LVN bölgeleri fiyat için birer hız koridoru (otoban) görevi görür; fiyat bir LVN bölgesine girdiğinde genellikle hızla bir sonraki HVN bölgesine doğru ilerler.

### 3. İleri Düzey Profil Yapıları (Modern Order Flow Perspektifi)

* **nPOC (Naked / Virgin POC):** Geçmiş seanslarda oluşmuş ancak sonraki seanslarda fiyat tarafından henüz hiç ziyaret edilmemiş kontrol noktalarıdır. Piyasa hafızasında açık kalmış likidite hedefleri olarak çalışırlar ve fiyat bu seviyelere ilk kez ulaştığında güçlü tepkiler üretirler.
* **Single Prints (Tekil Baskılar):** Tek yönlü agresif emir akışının fiyatı hızla sürüklemesiyle oluşan, hacmin minimum düzeyde kaldığı dengesizlik koridorlarıdır. Fiyat bu bölgelere geri döndüğünde genellikle boşluğun başlangıç noktasından sert tepki verir.
* **Tamamlanmış ve Tamamlanmamış Müzayede (Finished vs. Unfinished Auction):** Bir trend hareketinin ucunda hacim kademeli olarak azalarak sönümleniyorsa (taper), müzayede doğal şekilde tamamlanmış ve fiyat reddedilmiş demektir. Buna karşılık fiyat zirvesinde veya dibinde keskin bir HVN (Poor High veya Poor Low) oluşmuşsa, o seviyede hâlâ bekleyen likidite vardır ve piyasanın ilerleyen saatlerde veya günlerde o ucu tekrar test etme olasılığı yüksektir.
* **Profil Şekilleri (P, b, D ve B Profilleri):**
  * **D Şekilli Profil:** POC merkezdedir, hacim simetrik dağılmıştır. Piyasanın dengede olduğunu ve yön arayışının sürdüğünü gösterir.
  * **P Şekilli Profil:** Hacim profilin üst kısmında kümelenir, alt kısmı incedir. Genellikle açığa satışların kapanması (short covering) veya güçlü alım dalgası sonrası fiyatın yukarıda yeni değer inşa ettiğini gösterir.
  * **b Şekilli Profil:** Hacim profilin alt kısmında kümelenir, üst kısmı incedir. Uzun pozisyonların tasfiyesi (long liquidation) veya agresif satış dalgası sonrası fiyatın aşağıda yeni değer oluşturduğunu gösterir.
  * **B Şekilli Profil:** Aynı periyot içinde iki ayrı HVN ve ortada belirgin bir LVN bulunur. Piyasanın bir değer alanından kopup başka bir fiyat bölgesinde yeni bir değer alanı kurduğu güçlü trend günlerini ifade eder.

![Volume Profile Şekilleri: D, P, b ve B](../../assets/volume-profile-shapes.svg)
*D (denge), P (üstte yeni değer), b (altta yeni değer) ve B (çift dağılım / değer göçü) profil yapıları.*

---

## Bölüm 2: Profil Pencereleri ve Çok Günlü Zaman Hiyerarşisi

Profesyonel bir trader tek bir günün profiline bakarak karar vermez; büyük haftalık yapıdan gün içi karar noktasına doğru çok katmanlı bir profil hiyerarşisi kullanır:

| Profil Penceresi | Kapsamı | Temel Kullanım Amacı |
| :--- | :--- | :--- |
| **7 Günlük Bileşik Profil** | Son 7 kapanmış gün + bugün (canlı) | Haftalık ana kurumsal maliyet bölgelerini, büyük HVN destek/dirençlerini ve geniş LVN boşluklarını görmek. |
| **2 Günlük Bileşik Profil** | Dün + bugün (canlı) | Dünkü değer alanıyla bugünkü canlı hacmi tek yapıda kıyaslayarak değerin sabit mi kaldığını yoksa yön mü değiştirdiğini okumak. |
| **Seans İçi (Session / RTH) Profil** | Tek bir işlem günü (ör. UTC 00:00–24:00 veya ABD RTH) | Gün içi adil değeri, alış/satış hacim dengesini, anlık VAH/VAL/POC sınırlarını ve gün içi rotasyon alanını izlemek. |
| **Gelişen (Developing) Profil** | Seans ilerledikçe anlık güncellenen POC ve VA | Gün içinde değer alanının yukarı mı aşağı mı kaydığını (trend mi yoksa yatay gün mü oluştuğunu) canlı takip etmek. |

### 2 Günlük ve 7 Günlük Bileşik Profiller Ne Anlama Gelir, Ne Fayda Sağlar?

![7 Günlük ve 2 Günlük Bileşik Volume Profile](../../assets/volume-profile-7d-composite.svg)
*Son 7 günün günlük profilleri, 2 günlük pencere (dün + bugün) ve bugünün canlı hacim payının 7 günlük bileşik profil içindeki yeri.*

Tek günlük seans profili yalnızca bugün ne olduğunu gösterir; ancak bir seviyenin gerçekten önemli olup olmadığını anlamak için **bugünü önceki günlerle kıyaslamak** gerekir:

* **2 Günlük Profil (Dün + Bugün) Ne İşe Yarar?**
  Dünün kapanmış profilini bugünün canlı akışıyla tek bir birleşik yapıda gösterir ve günlük sütunlarla yan yana kıyaslama imkânı verir. Trader şu soruya saniyeler içinde net cevap bulur: **“Bugün dünün değer alanının içinde mi sıkışıyoruz, yoksa yeni bir değer alanı mı kuruyoruz?”**
  * İki günün değer alanları üst üste biniyorsa piyasa dengededir ve uçlardan merkeze (POC’ye) dönüş beklentisi öne çıkar.
  * Bugünün canlı hacmi dünün VAH’ının üstünde veya VAL’inin altında yeni bir küme oluşturuyorsa, değer göçü (trend başlangıcı) görünür hâle gelir.
* **7 Günlük Profil (Son 7 Kapanmış Gün + Bugün) Ne İşe Yarar?**
  Tek günlük oynaklık ve gürültüyü temizleyerek son bir haftanın gerçek kurumsal hacim haritasını çıkarır. Bugünün canlı hacim payı önceki 7 günün toplamından ayrı göründüğü için trader, bugünkü hareketin haftalık dengeye geri dönüş mü yoksa haftalık ana HVN’den kopuş mu olduğunu net biçimde ayırır.
  * Gün içi güçlü görünen bir yükseliş, 7 günlük profilde büyük bir HVN direncine dayanıyorsa kırılım tuzağı riski erken fark edilir.
  * Fiyat 7 günlük profilin ince bir LVN boşluğuna girdiğinde, hareketin bir sonraki haftalık HVN’ye kadar hızlanabileceği önceden öngörülür.

---

## Bölüm 3: Piyasa Dinamikleri — Kabul (Acceptance) ve Reddedilme (Rejection)

Volume Profile analizinde en kritik beceri, fiyatın önemli bir yapısal seviyeye (örneğin VAH veya VAL) ulaştığında ne yaptığını okumaktır. Aynı VAH seviyesi tamamen zıt iki sonuca yol açabilir:

### 1. Reddedilme (Rejection) Senaryosu

* Fiyat VAH seviyesinin üzerine çıkar ancak bu bölgede zaman geçiremez ve hacim oluşturamaz.
* Emir akışında (Order Flow) yukarı yönlü agresif alımlar kesilir, pasif satıcılar fiyatı emer (absorption) ve fiyat tekrar VAH çizgisinin altına, yani önceki değer alanının içine geri döner.
* **Sonuç:** Kırılım başarısız olmuştur. Piyasa yüksek fiyatları reddetmiştir ve fiyatın büyük olasılıkla önce POC seviyesine, ardından karşıt sınır olan VAL seviyesine doğru rotasyon yapması beklenir.

### 2. Kabul Edilme (Acceptance) Senaryosu

* Fiyat VAH seviyesinin üzerine çıktıktan sonra geri çekilmelerde VAH üzerinde tutunmayı başarır.
* Yeni fiyat seviyelerinde iki yönlü yoğun işlem gerçekleşir, yeni bir HVN oluşmaya başlar ve Developing POC yukarı doğru taşınır.
* **Sonuç:** Piyasa yüksek fiyatları adil değer olarak kabul etmiştir. Eski VAH seviyesi artık yeni değer alanının tabanı hâline gelmiştir ve trendin bir sonraki makro HVN veya nPOC hedefine doğru devam etmesi beklenir.

---

## Bölüm 4: 5 Adımlı Profesyonel Okuma ve Uygulama Çerçevesi

Grafik başına oturan bir trader, analizini mutlaka şu 5 adımlı hiyerarşiyle yürütmelidir:

1. **Bağlam (Context):** Piyasa şu an dengede mi (Balance) yoksa dengesiz/trend hâlinde mi (Imbalance)? Fiyat mevcut seansa önceki günün veya son 2–7 günün değer alanının içinde mi, dışında mı yoksa bir LVN boşluğunda mı açıldı? Dengeli piyasalarda uçlardan merkeze (POC’ye) dönüş, dengesiz piyasalarda ise kırılım yönünde devam yaklaşımları önceliklidir.
2. **Değer (Value):** Piyasa en son nerede ticareti kabul etmiş? 7 günlük, 2 günlük ve seanslık profillerdeki ana HVN kümeleri ile POC seviyeleri nerede bulunuyor?
3. **Konum (Location):** Bir sonraki fiyat etkileşimi hangi yapısal bölgede anlam kazanıyor? Önceki günün VAH/VAL sınırları, çok günlük profildeki LVN girintileri, test edilmemiş nPOC seviyeleri ve VWAP (Hacim Ağırlıklı Ortalama Fiyat) kesişimleri haritalandırılır. Fiyat boşluğun ortasındayken acele edilmez; fiyatın bu karar noktalarına gelmesi beklenir.
4. **Tepki ve Emir Akışı Teyidi (Reaction & Order Flow Confirmation):** Fiyat belirlenen konuma geldiğinde kör limit emirlerle pozisyon alınmaz. Footprint (ayak izi) grafiği, Delta, Cumulative Volume Delta (CVD) ve emir defteri (DOM) verileri izlenir. Seviyede emilim (absorption), delta uyumsuzluğu veya kırılım yönünde agresif dengesizlik (imbalance) görülüp görülmediği doğrulanır.
5. **Uygulama ve Risk Yönetimi (Execution & Risk Management):** Tepki teyit edildiyse plan uygulanır, yapı henüz netleşmediyse beklenir, tepki yoksa işlem pas geçilir. Her senaryoda geçersiz kılma (invalidation) noktası önceden belirlenir.

---

## Bölüm 5: Yapısal Senaryolar (Playbook) ve Risk Yönetimi

### Senaryo 1: Başarısız Kırılım ve Değer Alanına Dönüş (Mean Reversion Modeli)

* **Piyasa Koşulu:** Dengeli (yatay) piyasa veya önceki günün değer alanı civarında açılış.
* **Tetikleyici:** Fiyat VAH üzerine (veya VAL altına) taşar ancak yeni hacim inşa edemeden değer alanının içine geri döner.
* **Teyit Bölgesi:** Fiyatın değer alanına geri döndüğü hareket sonrası mevcut seans veya 2 günlük profil üzerindeki en yakın LVN eşiğine yapılan ilk geri çekilmede (pullback), Footprint ve Delta üzerinde ters yönlü agresif emir akışı gözlemlenir.
* **Geçersiz Kılma (Stop-Loss Mantığı):** Başarısız kırılım iğnesinin (swing high/low) veya agresif emilim bölgesinin birkaç kademe dışına yerleştirilir.
* **Yapısal Hedefler:** Birinci referans mevcut değer alanının POC seviyesi, ikinci referans ise karşıt değer alanı sınırıdır (VAH’tan dönüldüyse VAL).

### Senaryo 2: Dengesizlik ve Değer Göçü (Trend Continuation Modeli)

* **Piyasa Koşulu:** Piyasa bir HVN bölgesinden güçlü bir impuls dalgasıyla kopar ve VAH üzerinde (veya VAL altında) kabul (acceptance) gösterir.
* **Tetikleyici:** Kırılım bacağı üzerinde belirgin bir LVN boşluğu oluşur ve fiyat bu LVN bölgesine doğru düzeltme yapar.
* **Teyit Bölgesi:** Fiyat LVN bölgesine dokunduğunda VWAP ile aynı yönde olmak şartıyla alıcıların (veya satıcıların) agresif şekilde devreye girdiği emir akışı teyidi aranır.
* **Geçersiz Kılma (Stop-Loss Mantığı):** LVN bölgesinin hemen arkasındaki bir önceki HVN yapısının dışına konur.
* **Yapısal Hedefler:** Fiyatın önündeki LVN boşluğu boyunca ilerleyerek ulaşacağı bir sonraki çok günlük (2g/7g) HVN bölgesi veya test edilmemiş nPOC seviyesidir.

### Kritik Risk Yönetimi Kuralları ve Kaçınılması Gereken 5 Hata

* **Stop-Loss Yerleşimi:** Stop emirlerini asla bir LVN bölgesinin ortasına koymayın; LVN bölgeleri fiyatın hızla taradığı alanlardır ve kolayca stop avına maruz kalır. Geçersiz kılma noktaları her zaman yapısal bir HVN bloğunun veya güçlü bir reddedilme ucunun arkasına yerleştirilmelidir.
* **POC Ortasında İşlem Açmak:** POC bir denge ve savaş alanıdır; yön sinyali vermez. POC tam ortasında giriş yapmak geniş stop gerektirir ve risk-ödül dengesini bozar.
* **HVN İçinde Kırılım Kovalamak:** Fiyat yoğun bir HVN kümesinin içindeyken kırılım beklemek sıkışma (chop) ve ardışık stop-out ile sonuçlanır. HVN genellikle giriş yeri değil hedef bölgesidir; LVN ise yapısal tepki ve giriş bölgesidir.
* **Bağlamı Yok Saymak:** Güçlü bir trend gününde sadece VAH seviyesine geldi diye körü körüne ters yöne girmek en yaygın hatadır. Önce kabul mü reddedilme mi gerçekleştiğini görmek şarttır.
* **Tek Başlarına Seviyelere Güvenmek:** Volume Profile seviyeleri yalnızca haritadır; kararı belirleyen her zaman fiyatın o seviyedeki canlı emir akışı tepkisidir.

---

## Quantsion Terminal’de Volume Profile

[Quantsion Terminal](https://quantsion.com/tr/terminal.html) üzerindeki **LEVELS** ekranında tek seans (`UTC` ve `RTH`), **2 günlük** (dün + bugün) ve **7 günlük** (son 7 kapanmış gün + bugün) birleşik Volume Profile yapıları `vPOC`, `vVAH`, `vVAL`, `HVN/LVN`, alış/satış hacim ayrımı ve `VWAP` ile birlikte canlı olarak izlenir.

> **Yasal Uyarı:** Bu rehber yalnızca eğitim ve bilgilendirme amaçlıdır; yatırım tavsiyesi, alım-satım önerisi veya sinyal hizmeti niteliği taşımaz. **Quantsion Software LLC** — Sheridan, WY 82801, United States · [quantsion.com](https://quantsion.com/tr/)

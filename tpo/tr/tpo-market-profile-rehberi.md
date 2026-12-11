# TPO (Time Price Opportunity) ve Market Profile: İleri Düzey Trader Eğitim Rehberi

> **Yayınlayan:** [Quantsion](https://quantsion.com/tr/) · **Platform:** [Quantsion Terminal](https://quantsion.com/tr/terminal.html)

## Giriş: TPO (Market Profile) Nedir ve Volume Profile ile Farkı Nedir?

J. Peter Steidlmayer tarafından Chicago Ticaret Borsası (CBOT) için geliştirilen ve James Dalton tarafından modernize edilen **Market Profile (Piyasa Profili)**, piyasa verilerini geleneksel mum çubukları yerine **TPO (Time Price Opportunity — Zaman Fiyat Fırsatı)** adı verilen harf bloklarıyla düzenleyen yapısal bir analiz yöntemidir.

**Müzayede Piyasası Teorisi (Auction Market Theory — AMT)** üzerine kurulu olan TPO, piyasanın hangi fiyat seviyelerinde ne kadar **zaman** geçirdiğini ölçer. Finansal piyasalarda kurumsal sermayenin hareketini anlamak için **TPO** ve **Volume Profile (VP)** birbirini tamamlayan iki temel araçtır:

* **TPO (Zaman Odaklı Analiz):** Piyasanın belirli bir fiyat seviyesini “adil değer” olarak kabul edip etmediğini zaman parametresiyle ölçer. Fiyat bir seviyede ne kadar uzun süre kalıyorsa, piyasa o fiyatı o kadar fazla kabul etmiş demektir.
* **Volume Profile (Hacim Odaklı Analiz):** Aynı fiyat seviyesinde gerçekleşen gerçek sermaye el değiştirmesini (işlem hacmini) ölçer.
* **Sinerji Kuralı:** TPO zamanın hikâyesini ve yapısal sınırları çizerken, Volume Profile paranın gerçek izini ve kurumsal katılımın şiddetini doğrular.

**Temel Paradigma Değişimi:** TPO harfleri doğrudan al-sat sinyali üreten bir indikatör değildir; gün içi kısa vadeli katılımcılar ile büyük zaman dilimi kurumsal katılımcıları (Other Timeframe — OTF) arasındaki güç dengesini gösteren canlı bir müzayede haritasıdır.

---

## Bölüm 1: Temel Kavramlar ve TPO Profilinin Anatomisi

![TPO (Market Profile) Anatomisi](../../assets/tpo-anatomy.svg)

### 1. Temel Yapıtaşları ve Seviyeler

* **TPO Blokları (Harfler):** İşlem günü sabit zaman bloklarına bölünür ve her blok alfabetik bir harfle (`A`, `B`, `C`, `D`…) temsil edilir. Fiyat belirli bir periyotta hangi fiyat seviyelerine uğrarsa, o seviyelerin yanına ilgili periyodun harfi yazılır. Geleneksel seanslarda (ör. ABD `RTH`) standart olarak **30 dakikalık** bloklar kullanılır; 7/24 açık piyasalarda ise 24 saatlik `UTC` seansının tamamını tek kesintisiz harf profilinde toplamak için **60 dakikalık (1 saatlik)** bloklar tercih edilir.
* **Initial Balance (IB — İlk Denge):** Seans açılışından sonraki ilk 1 saatte oluşan en yüksek (`IB High`) ve en düşük (`IB Low`) fiyat aralığıdır. Günün geri kalanı için referans çerçevesidir; kısa vadeli gün içi katılımcıların kontrol alanıdır ve bu sınırların (ve `IB±½`, `IB±1` uzantılarının) kırılması kurumsal (OTF) müdahalesine işaret eder.
* **TPO POC (Time Point of Control — Zaman Kontrol Noktası):** Seans boyunca en fazla harf/blok sayısına sahip olan, yani fiyatın üzerinde en uzun süre vakit geçirdiği fiyat seviyesidir. Piyasanın zaman bazlı ağırlık merkezidir.
* **TPO Value Area (VA — Değer Alanı):** Seanstaki toplam TPO bloklarının yaklaşık yüzde 70’inin toplandığı fiyat aralığıdır. Piyasanın o gün için adil kabul ettiği zaman dengesi bölgesini gösterir.
* **TPO VAH ve VAL:** Değer alanının üst (`tVAH`) ve alt (`tVAL`) sınırlarıdır. Otomatik al-sat çizgileri değil, fiyatın mevcut değer alanından çıkıp çıkmayacağının test edildiği karar bölgeleridir.

### 2. İleri Düzey TPO Yapıları (Modern Market Profile Kavramları)

* **Single Prints (Tekil Baskılar — `SP`):** Profilde dikey olarak yalnızca tek bir periyot sütunundan oluşan ince geçiş bölgeleridir. Piyasanın o fiyat aralığından çok hızlı geçtiğini, alıcı veya satıcılardan birinin agresif kontrol sağladığını gösterir. Fiyat bu bölgeye geri döndüğünde Single Print alanının başlangıç noktası güçlü bir yapısal tepki eşiği olarak çalışır.
* **Buying Tail ve Selling Tail (Alım ve Satım Kuyrukları):** Profilin en alt ucunda (`Buying Tail`) veya en üst ucunda (`Selling Tail`) en az 2 veya daha fazla tekil TPO satırından oluşan uzun uçlardır. Fiyatın o ekstrem seviyede şiddetle reddedildiğini (`Excess`) ve karşı tarafın agresif şekilde devreye girdiğini kanıtlar.
* **Excess (Aşırılık) vs. Poor High / Poor Low (`PH` / `PL` — Zayıf Tepe / Zayıf Dip):**
  * **Excess (Tamamlanmış Uç):** Hareketin sonunda belirgin bir kuyruk (`Tail`) oluşmasıdır; müzayedenin o yönde sağlıklı biçimde sona erdiğini gösterir.
  * **Poor High / Poor Low (Tamamlanmamış Uç):** Profilin en tepesinde veya en dibinde kuyruk bulunmaması, iki veya daha fazla periyodun aynı fiyat seviyesinde yan yana durmasıdır (görsel olarak düz bir tavan veya taban). Müzayedenin yarım kaldığını, o seviyede hâlâ temizlenmemiş likidite bulunduğunu ve piyasanın o ucu ilerleyen saatlerde veya günlerde tekrar test etme (tamir etme) olasılığının yüksek olduğunu gösterir.
* **dPOC (Developing TPO POC — Gelişen POC Yolu):** Her kapanan periyot sonrasında `tPOC` seviyesinin seans boyunca nasıl yer değiştirdiğini gösteren basamaklı izdir. Gün içi zaman kabulünün sabit mi kaldığını yoksa yönlü olarak yukarı/aşağı mı taşındığını anlık gösterir.
* **Rotation Factor (`RF` — Rotasyon Faktörü):** Ardışık TPO periyotlarının bir önceki periyoda kıyasla daha yüksek zirve/dip (`+1`) veya daha düşük zirve/dip (`-1`) üretme dengesini ölçen sayısal yapı göstergesidir. Yüksek pozitif `RF` alıcıların, güçlü negatif `RF` ise satıcıların zaman kontrolünü elinde tuttuğunu özetler.
* **Ledges (Çıkıntılar / Raflar):** Profilin orta veya kenar bölgelerinde birden fazla periyodun aynı fiyat seviyesinde hizalanarak keskin bir yatay set oluşturmasıdır. Kısa vadeli emir birikimini gösterir; bu raf kırıldığında genellikle arkasındaki likiditeyle birlikte hızlı bir momentum hareketi tetiklenir.
* **Virgin (Naked) TPO POC ve Virgin Value Area:** Geçmiş seanslarda oluşmuş ancak sonraki işlem günlerinde fiyat tarafından henüz hiç dokunulmamış `tPOC` veya `tVAH/tVAL` seviyeleridir. Yüksek olasılıklı likidite hedefleri ve ilk temas tepki bölgeleridir.

### 3. 2 Günlük ve 7 Günlük Bileşik TPO Profilleri Ne Anlama Gelir, Ne Fayda Sağlar?

![7 Günlük ve 2 Günlük Bileşik TPO Profili](../../assets/tpo-7d-composite.svg)
*Son 7 günün günlük TPO sütunları, 2 günlük pencere (dün + bugün) ve bugünün canlı zaman payının 7 günlük bileşik TPO içindeki yeri.*

Tek günlük harfli TPO profili yalnızca bugünkü zaman dağılımını gösterir; ancak bugünün piyasa bağlamını doğru okumak için **bugünkü zaman kabulünü önceki günlerle kıyaslamak** gerekir:

* **2 Günlük TPO (Dün + Bugün) Ne İşe Yarar?**
  Dünün kapanmış TPO yapısını bugünün canlı zaman dağılımıyla tek bir birleşik profilde toplar ve günlük TPO sütunlarıyla yan yana görmeyi sağlar. Trader şu soruya anında cevap verir: **“Bugün dünün zaman dengesinin (`pVAH–pVAL`) içinde mi kalıyoruz, yoksa dışarıda yeni bir zaman dengesi mi kuruyoruz?”**
  * İki günün değer alanları üst üste biniyorsa piyasa zaman bazlı dengededir; iki günün birleşik `tPOC` seviyesi ana mıknatıs olarak çalışır.
  * Bugünün canlı blokları dünün değer alanının üzerinde veya altında birikiyorsa, zaman kabulünün yeni bölgeye göç ettiği (trend geçişi) erken fark edilir.
* **7 Günlük TPO (Son 7 Kapanmış Gün + Bugün) Ne İşe Yarar?**
  Tek günlük geçici sıçramaları filtreleyerek son bir haftada piyasanın gerçekte en uzun süre kabul ettiği fiyat bölgesini (haftalık `tPOC`, `tVAH`, `tVAL`) ortaya çıkarır. Bugünün canlı zaman payı önceki 7 günden ayrı renkle göründüğü için trader, bugünkü hareketin haftalık zaman dengesine dönüş mü yoksa haftalık yapıdan gerçek bir kopuş mu olduğunu net biçimde ayırır.

---

## Bölüm 2: Piyasa Katılımcıları ve Gün Türleri (Day Types)

![Market Profile Gün Türleri](../../assets/tpo-day-types.svg)
*Initial Balance (IB) genişliğine göre Normal Day, Normal Variation, Trend Day ve Double Distribution gün yapıları.*

TPO analizinin temel amacı, günün erken saatlerinde piyasanın kontrolünün kimde olduğunu tespit etmektir:

* **Day Timeframe Katılımcıları (Kısa Vadeli Traderlar):** Fiyatı mevcut adil değer (`IB`) içinde alıp satarlar. `tVAH` yakınına gelince satar, `tVAL` yakınına gelince alırlar; piyasayı dengede tutarlar.
* **Other Timeframe Katılımcıları (OTF — Kurumsal / Büyük Zaman Dilimi):** Fiyatın mevcut değer alanına göre ucuz veya pahalı olduğuna karar verip agresif emirlerle `IB` sınırlarını kıran ve trend başlatan ana sermayedir.

| Gün Türü (Day Type) | Initial Balance (IB) Yapısı | Profil Görünümü ve Piyasa Dinamiği | Stratejik Yaklaşım |
| :--- | :--- | :--- | :--- |
| **Normal Day** | Çok geniş bir IB oluşur. | Gün boyu fiyat bu geniş IB sınırları içinde kalır ve merkezde D-şekilli simetrik bir profil oluşturur. | IB uçlarından (`tVAH`/`tVAL`) merkeze (`tPOC`) doğru dönüş (Mean Reversion) yaklaşımı. |
| **Normal Variation Day** | Orta genişlikte bir IB oluşur. | Günün ilerleyen saatlerinde OTF devreye girer, IB tek yönde kırılır ve yaklaşık IB boyu kadar uzama (extension) yapar. | Kırılım yönünde geri çekilmelerde (`Single Print` veya kırılan IB sınırında) trend takibi. |
| **Trend Day** | Çok dar bir IB oluşur. | Açılıştan itibaren tek yönlü OTF hâkimiyeti vardır. Her periyot yeni zirve/dip yapar, çok sayıda Single Print içerir, profil ince ve uzundur. | Ters yönlü işlemlerden kaçınılır; yalnızca küçük geri çekilmelerde trend yönü izlenir. |
| **Double Distribution Trend Day** | Başlangıçta dar/orta bir IB ve ilk değer alanı oluşur. | Gün ortasında Single Prints ile sert bir kopuş yaşanır ve yeni fiyat bölgesinde ikinci bir değer alanı kurulur (B-şekilli yapı). | İlk değer alanının kırılım yönünde, ortadaki Single Print sınırından trend devamı aranır. |
| **Neutral Day** | Dar veya orta genişlikte bir IB oluşur. | Fiyat hem `IB High` hem de `IB Low` seviyelerini kırar (çift yönlü likidite temizliği) ancak günü genellikle orta bölgede kapatır. | Yön değişimi veya kararsızlık işaretidir; kapanışın hangi uca yakın olduğuna bakılır. |
| **Non-Trend Day** | Çok dar ve sıkışık bir IB oluşur. | Katılım düşüktür (genellikle FOMC, TÜFE gibi büyük makro veriler öncesi). Fiyat dar bir bantta yatay kalır. | Bekle-gör yaklaşımı; büyük kırılım için veri/haber sonrası izlenir. |

---

## Bölüm 3: Açılış Türleri (Opening Types) ve Erken Sinyal Okuma

Seansın ilk 30–60 dakikası, o gün hangi gün türünün oluşacağına dair en güçlü yapısal ipuçlarını verir:

1. **Open-Drive (OD — Açılış Sürüşü):** Piyasa açılır açılmaz fiyat tek yönde agresif şekilde ilerler ve açılış seviyesini bir daha test etmez. En güçlü kurumsal inisiyatiftir; yüksek olasılıkla Trend Day veya Double Distribution günü habercisidir.
2. **Open-Test-Drive (OTD — Açılış Test ve Sürüşü):** Fiyat açılışta önce önceki günün `pVAH`, `pVAL` veya önceki zirve/dip seviyesini test eder, orada likidite bulamayıp reddedilir ve ardından ters yöne güçlü bir sürüş başlatır.
3. **Open-Rejection-Reverse (ORR — Açılış Reddi ve Dönüşü):** Fiyat açılışta bir yöne doğru ilerler ancak sert bir alış/satış kuyruğu (`Tail`) ile karşılaşarak yön değiştirir ve açılış fiyatının diğer tarafına geçer.
4. **Open-Auction (OA — Açılış Müzayedesi):** Fiyat önceki günün değer alanı içinde sakin ve iki yönlü bir tempoyla açılır. Piyasada aciliyet yoktur; Normal Day veya yatay rotasyon günü olasılığı yüksektir.

---

## Bölüm 4: 5 Adımlı Profesyonel TPO Okuma ve Uygulama Çerçevesi

Grafik başına oturan bir trader, TPO analizini şu 5 adımlı disiplinle yürütmelidir:

1. **Açılış Konumu ve Değer İlişkisi (Open vs. Prior Value):** Fiyat yeni seansa önceki günün (`pVAH–pVAL`) veya son 2–7 günün değer alanının içinde mi, dışında mı yoksa boşlukla mı açıldı?
   * *İçeride Açılış:* Denge ve önceki değer alanı sınırları arasında rotasyon beklentisi ön plandadır.
   * *Dışarıda Açılış:* Fiyat önceki günün değer alanı dışında tutunursa yeni trend başlar; ancak tekrar önceki değer alanının içine dönerse **%80 Kuralı** devreye girer.
2. **Initial Balance (IB), Uzama (Extension) ve RF Takibi:** İlk 1 saatin sonunda IB yüksekliği ölçülür. IB çok darsa yüksek volatilite ve kırılım potansiyeline hazırlanılır. IB kırıldığında hareketin tek periyotluk sarkma mı yoksa `IB±½ / IB±1` uzantıları, `dPOC` kayması ve `RF` ile desteklenen kalıcı kabul mü olduğu izlenir.
3. **Yapısal Kusurların ve Hedeflerin Haritalanması:** Grafikteki tüm **Poor High / Poor Low (`PH/PL`)**, **Single Prints (`SP`)**, **Ledges** ve **Virgin TPO POC** seviyeleri işaretlenir. Piyasa doğası gereği yarım kalmış müzayedeleri tamamlama ve boşlukları test etme eğilimindedir.
4. **TPO + Volume Profile Uyumu:** TPO profilindeki zaman kabulü, Volume Profile üzerindeki `vPOC` ve `HVN/LVN` yapılarıyla karşılaştırılır. `tPOC` ile `vPOC` aynı bölgedeyse o seviye çok güçlü bir kurumsal uzlaşma alanıdır. İkisi ayrışıyorsa (örneğin fiyat yukarıda çok zaman geçirmiş ama hacim aşağıda kalmışsa), yukarı hareketin zayıf katılım taşıdığı ve geri dönüş riskinin arttığı anlaşılır.
5. **Uygulama ve Emir Akışı Teyidi:** Belirlenen TPO karar noktasına fiyat ulaştığında, seviyedeki canlı emir akışı (Footprint / Delta emilimi veya agresif kırılım) teyidi beklenerek risk planı uygulanır.

---

## Bölüm 5: Yapısal TPO Senaryoları (Playbook) ve Risk Yönetimi

### Senaryo 1: %80 Kuralı (80% Rule — Değer Alanı İçi Rotasyon Modeli)

* **Piyasa Koşulu:** Fiyat seansa önceki günün Value Area sınırlarının dışında (`pVAH` üzerinde veya `pVAL` altında) açılır.
* **Tetikleyici:** Fiyat daha sonra önceki günün değer alanının içine geri döner ve ardışık iki standart TPO periyodunu (klasik 30 dk yapıda iki periyot — toplam 1 saatlik zaman kabulü) değer alanının içinde geçirir.
* **İstatistiksel Mantık:** Market Profile gözlemlerine göre, değer alanının dışından dönüp içeride ardışık zaman kabulü oluşturan fiyatın, değer alanının karşıt sınırına kadar (`pVAH`’tan girdiyse `pVAL`’e, `pVAL`’den girdiyse `pVAH`’a) rotasyon yapma eğilimi yüksektir.
* **Teyit & Geçersiz Kılma (Stop-Loss Mantığı):** Zaman kabulü teyit edildikten sonra veya değer alanı sınırına yapılan küçük geri çekilmede değerlendirilir; geçersiz kılma noktası değer alanı dışındaki son dönüş ucunun arkasına yerleştirilir.

### Senaryo 2: Single Print Dolumu ve Trend Devamı

* **Piyasa Koşulu:** Normal Variation veya Double Distribution Trend gününde güçlü bir impuls hareketi arkasında belirgin `Single Prints` bırakmıştır.
* **Tetikleyici:** Fiyat trend yönünde ilerledikten sonra kâr realizasyonuyla geriye çekilerek Single Print bölgesinin başlangıç sınırına yaklaşır.
* **Teyit Bölgesi:** Fiyat Single Print bölgesinin ucuna dokunduğunda, daha önceki harf bloklarının bulunduğu alana geri girmeden alıcıların (veya satıcıların) savunma yaptığı emir akışı teyidi aranır.
* **Geçersiz Kılma (Stop-Loss Mantığı):** Single Print boşluğunun tamamen dolup bir önceki değer alanının içine girildiği seviyenin arkasına konur.
* **Yapısal Hedefler:** Günün zirvesi/dibi ve varsa bölgedeki zayıf uç (`Poor High` / `Poor Low`).

### Senaryo 3: Başarısız IB Kırılımı ve Kuyruk Onaylı Dönüş (Failed IB Extension)

* **Piyasa Koşulu:** Normal Day veya Neutral Day dinamiklerinin hâkim olduğu dengeli piyasa yapısı.
* **Tetikleyici:** Fiyat `IB High` (veya `IB Low`) seviyesini aşar ancak o bölgede zaman geçiremez ve belirgin bir `Selling/Buying Tail` bırakarak tekrar IB içine geri döner.
* **Teyit Bölgesi:** Fiyat IB sınırının içine tekrar yerleştikten sonraki ilk geri çekilmede ters yönlü yapı teyidi aranır.
* **Geçersiz Kılma (Stop-Loss Mantığı):** Oluşan reddedilme kuyruğunun (`Tail`) uç noktasının birkaç kademe dışına yerleştirilir.
* **Yapısal Hedefler:** Birinci referans seansın `tPOC` seviyesi, ikinci referans ise karşıt IB sınırıdır.

### Kritik Risk Yönetimi Kuralları ve Kaçınılması Gereken 5 Hata

* **Poor High / Poor Low Arkasına Stop Koymamak:** Zayıf tepeler ve zayıf dipler piyasanın en sık ziyaret ettiği likidite mıknatıslarıdır. Stop emirlerini tam bir `Poor High` üzerine koymak yüksek ihtimalle stop avıyla sonuçlanır; bunun yerine zayıf ucun kırılımı sonrası oluşacak reddedilme kuyruğu beklenmelidir.
* **Trend Günlerinde %80 Kuralını Zorlamak:** Fiyat güçlü bir `Open-Drive` ile açılmış ve tek yönlü OTF akışı varsa, anlık küçük sarkmalara bakarak %80 kuralıyla trende karşı pozisyon aramak ciddi kayıplara yol açar.
* **TPO POC ile Volume POC Ayrışmasını Gözden Kaçırmak:** `tPOC` fiyatın en uzun süre oyalandığı yeri, `vPOC` ise en yüksek hacmin döndüğü yeri gösterir. İkisi farklı yerlerdeyse fiyat genellikle önce `vPOC`’ye tepki verir; yalnızca tek çizgiye bakarak acele edilmemelidir.
* **İlk 1 Saat Bitmeden IB Yorumu Yapmak:** `Initial Balance` tamamlanmadan (ilk 60 dakika dolmadan) gün türünü kesinleştirmeye çalışmak erken ve hatalı konumlanmaya neden olur.
* **Blok Süresini Piyasaya Uyarlamamak:** Geleneksel vadeli işlemlerde (`ES`, `NQ` ve ABD `RTH`) standart 30 dakikalık bloklar kullanılırken, 7/24 işlem gören kripto piyasalarında 24 saatlik `UTC` seansını 60 dakikalık bloklarla ve **2 günlük / 7 günlük bileşik TPO** görünümüyle birlikte izlemek çok daha tutarlı sonuçlar verir.

---

## Quantsion Terminal’de TPO (Market Profile)

[Quantsion Terminal](https://quantsion.com/tr/terminal.html) üzerindeki **LEVELS** ekranında tek seans (`UTC` harfli TPO ve `RTH`), **2 günlük** (dün + bugün) ve **7 günlük** (son 7 kapanmış gün + bugün) birleşik TPO profilleri; `tPOC`, `tVAH`, `tVAL`, `Initial Balance (IB)` ve `IB±½ / IB±1` uzantıları, `Buying/Selling Tail`, `Poor High / Poor Low (PH/PL)`, `Single Prints (SP)`, `dPOC` yolu, `Rotation Factor (RF)`, `pVAH/pVAL` açılış konumu ve `P / b / D / Thin` profil şekliyle birlikte canlı olarak izlenir.

> **Yasal Uyarı:** Bu rehber yalnızca eğitim ve bilgilendirme amaçlıdır; yatırım tavsiyesi, alım-satım önerisi veya sinyal hizmeti niteliği taşımaz. **Quantsion Software LLC** — Sheridan, WY 82801, United States · [quantsion.com](https://quantsion.com/tr/)

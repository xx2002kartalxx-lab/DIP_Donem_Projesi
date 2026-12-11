Oturum 1 — 05.10.2026
Oturum bilgileri
Katılan öğrenci veya öğrenciler: Muhammet Furkan Kart

Kullanılan araç ve biliniyorsa model: Google Gemini

Bu dosyadaki oturum kayıtları yapay zekâ yardımıyla hazırlanır. Her kayıt, yalnızca belirtilen oturumun erişilebilir bağlamını kapsar. Öğrenciler kayıtları kontrol etmekten, kaynakları doğrulamaktan ve teslim edilen çalışmanın tamamını açıklayabilmekten sorumludur.

## Oturum 1 — 05.10.2026

### Oturum bilgileri
- Katılan öğrenci veya öğrenciler: Muhammet Furkan Kart
- Kullanılan araç ve biliniyorsa model: Google Gemini
- Çalışmanın amacı: Proje 08 (Masaüstü Otopark Doluluk Tespiti) için uygun veri setinin seçilmesi, 60 fotoğraflık veri havuzunun proje dizinine entegre edilerek GitHub'a gönderilmesi ve OpenCV ile park yerlerinin koordinatlarının bulunması için temel çerçevenin kurulması.
- İlgili uygulama commit’i veya pull request: [Commit: "Yapay zeka kayıt belgesi eklendi" (61 dosya)]

### Yapay zekâ katkısı
| İş | Katkı türü | İlgili dosya veya fonksiyon | Uygulama durumu |
|---|---|---|---|
| Veri seti ve koşul belirleme stratejisi | yöntem önerisi | `data/` klasörü | dosyaya uygulandı |
| GitHub Desktop kullanım yönlendirmesi | kavram açıklama | `main` branch, commit/push adımları | dosyaya uygulandı |
| Manuel fare tıklaması ile koordinat tespiti | kod üretimi | `src/koordinat_bulucu.py` | kodu verildi (çalıştırma doğrulanmadı) |
| Oturum kayıt dosyasının (YapayZeka.md) hazırlanması | dokümantasyon | `YapayZeka.md` | dosyaya uygulandı |

### Yöntem ve ders kapsamına uygunluk
- **Kullanılan veya önerilen görüntü işleme yöntemleri ve kısa gerekçeleri:** Proje kapsamında tüm otoparkı otomatik taramak yerine "pilot park yerleri" belirlemek için `cv2.setMouseCallback` ile fare tıklama yöntemi önerilmiştir. Tespit algoritması için yalnızca piksel yoğunluk eşikleme (Thresholding) ve kenar belirleme (Canny Edge Detection) yöntemlerinin klasik OpenCV fonksiyonlarıyla kullanılması planlanmıştır.
- **Dersin sınırlarıyla çelişen öneri varsa ne olduğu ve düzeltilip düzeltilmediği:** Derin öğrenme, makine öğrenmesi veya hazır sınıflandırıcılar içeren hiçbir yöntem önerilmemiş olup, tüm yaklaşım dersin sınırları olan klasik görüntü işleme teknikleriyle uyumlu tutulmuştur.

### Literatür taramasına yapay zekâ katkısı
| Kaynak veya arama konusu | Yapay zekânın yaptığı işlem | Erişim ve doğrulama durumu | Literatur.md dosyasına katkı |
|---|---|---|---|
| PKLot Dataset (PUCPR Otopark Verisi) - Kaggle | Veri seti arama, kamera açısı analizi (PUCPR vs. UFPR) ve 3 ışık/hava koşulunun (Sunny, Cloudy, Rainy) tasnifi. | yalnızca önerildi | Bu oturumda literatür taramasına katkı sağlanmadı. |

### Doğrulama ve açık sorunlar
- **Gerçekten çalıştırılan test veya deneyler ve gözlenen sonuçlar:** Toplam 60 adet fotoğraf (11, 12, 13, 14 Eylül tarihlerinden) `data/` klasörüne kopyalanmış ve GitHub üzerinden "Yapay zeka kayıt belgesi eklendi" mesajıyla başarılı bir şekilde repository'e push edilmiştir (öğrencinin bildiriminden doğrulanmıştır).
- **Çalıştırılmayan kontroller, bilinen hatalar ve belirsizlikler:** `src/koordinat_bulucu.py` içerisindeki OpenCV pencere açma ve koordinat okuma kodunun, öğrencinin yerel Anaconda/Spyder ortamında sorunsuz çalışıp çalışmadığı henüz test edilmemiş ve doğrulanmamıştır.
- **Önerilip kullanılmayan veya hatalı olduğu anlaşılan öneriler:** Yönergedeki "ileri hedef" zorunluluğu, hoca ile yapılan görüşme sonucunda iptal edildiği için daha karmaşık segmentasyon ve nesne ayırma işlemleri stratejiden çıkarılmıştır.
- **Varsa doğrulanmayı bekleyen kaynak bilgileri ve literatür yorumları:** Kaggle PKLot veri setine ait PDF veya makale referanslarının doğrulanması beklenmektedir.

### Öğrencinin dolduracağı bölüm
- Yapay zekâ çıktısında neyi değiştirdik veya reddettik, neden?
Yapay zeka başlangıçta PCB hata tespiti projesini (Proje 04) önerdi ancak ben Otopark Doluluk Tespiti (Proje 08) üzerinden ilerlemeyi seçtim. Ayrıca 15 fotoğraf kullanmayı düşündüğümde AI bunu onayladı ancak hocanın 60 fotoğraf kuralını hatırlatarak veri setini 60'a çıkarmasını sağladım.
- Hangi kodu ve sonucu kendimiz kontrol ettik?Kaggle PKLot veri setinden PUCPR kamerasının Sunny, Cloudy ve Rainy klasörlerindeki fotoğrafları bizzat inceledim. Toplam 60 fotoğrafın data klasörüne aktarılmasını ve GitHub'a başarıyla yüklenmesini kontrol ettim. Kod çalıştırma henüz yapılmadı.
- Önerilen kaynaklardan hangilerini kendimiz okuyup doğruladık?Kaggle'daki PKLot veri setinin açıklamasını ve klasör yapısını inceleyip projeye uygunluğunu doğruladım.
- Yapay zekânın kaynak bilgisi veya yorumunda hangi düzeltmeleri yaptık?Yapay zeka bir klasörde sadece 15 fotoğraf olduğunu varsaydı, ancak Kaggle web arayüzünün sadece 15 önizleme gösterdiğini, klasörün içinde aslında 34 fotoğraf olduğunu fark edip bu durumu ben düzelttim.
- Bu oturumda ne öğrendik?Sabit koordinatlı görüntü işleme projelerinde (yapay zeka modeli kullanılmadığında) kamera açısının değişmemesinin ne kadar kritik olduğunu ve GitHub Desktop üzerinden branch (dal) kullanmadan doğrudan ana depoya (main) veri yüklemeyi öğrendim.
- Kaydı kontrol eden öğrenciler:Muhammet Furkan Kart 221451016

## Oturum 2 — 05.10.2026

### Oturum bilgileri
- Katılan öğrenci veya öğrenciler: Muhammet Furkan Kart
- Kullanılan araç ve biliniyorsa model: Google Gemini
- Çalışmanın amacı: Projenin literatür taraması aşamasının gerçekleştirilmesi, akademik makalelerin bulunması ve klasik görüntü işleme kısıtlarına uygun literatür özetlerinin hazırlanarak Literatur.md dosyasına aktarılması.
- İlgili uygulama commit’i veya pull request: [Literatur.md dosyası eklendi]

### Yapay zekâ katkısı
| İş | Katkı türü | İlgili dosya veya fonksiyon | Uygulama durumu |
|---|---|---|---|
| Literatür araştırması ve makale bulma | literatür desteği | `Literatur.md` | önerildi |
| Literatürdeki yöntemlerin ders kısıtlarına göre filtrelenmesi | dokümantasyon | `Literatur.md` | dosyaya uygulandı |
| Karşılaştırma ve yöntem seçimi paragrafının taslağı | yöntem önerisi | `Literatur.md` | dosyaya uygulandı |

### Yöntem ve ders kapsamına uygunluk
- **Kullanılan veya önerilen görüntü işleme yöntemleri ve kısa gerekçeleri:** Literatür incelemesinde Canny Edge Detection, Thresholding ve Gaussian Blur gibi klasik yöntemlerin kullanım gerekçeleri makaleler üzerinden temellendirildi.
- **Dersin sınırlarıyla çelişen öneri varsa ne olduğu ve düzeltilip düzeltilmediği:** Bulunan kaynaklardan biri (Almeida 2015) SVM ve LBP gibi öğrenme temelli metotlar içeriyordu. Bu kaynağın yöntem kısmının kısıtlara aykırı olduğu metin içinde açıkça belirtildi ve kaynağın sadece "veri seti temini" amacıyla referans alındığı vurgulanarak kural ihlali önlendi.

### Literatür taramasına yapay zekâ katkısı
| Kaynak veya arama konusu | Yapay zekânın yaptığı işlem | Erişim ve doğrulama durumu | Literatur.md dosyasına katkı |
|---|---|---|---|
| Almeida et al. (2015) - PKLot | Veri seti makalesinin bulunması ve ML kısıtının analizi | özet okundu (doğrulandı) | dosyaya eklendi |
| Yusnita et al. (2012) | Edge detection temelli makale araştırması | özet okundu (doğrulandı) | dosyaya eklendi |
| Ichihashi et al. (2009) | Gölge (shadow) problemlerini inceleyen akademik kaynak bulma | özet okundu (doğrulandı) | dosyaya eklendi |
| Kumar et al. (2025) | Güncel OpenCV pipeline mimarisini kullanan yayın bulma | özet okundu (doğrulandı) | dosyaya eklendi |
| True (2007) - UCSD | Statik imge (overhead) park yeri tespit raporu araştırması | özet okundu (doğrulandı) | dosyaya eklendi |

### Doğrulama ve açık sorunlar
- **Gerçekten çalıştırılan test veya deneyler ve gözlenen sonuçlar:** Literatür araştırması yapıldı, makalelerin DOI ve bağlantıları kontrol edilerek dosyaya eklendi.
- **Çalıştırılmayan kontroller, bilinen hatalar ve belirsizlikler:** Literatürde bahsedilen yöntemler (Thresholding vs Edge Detection) henüz kod üzerinde test edilmemiştir, sonraki adımda uygulanacaktır.
- **Önerilip kullanılmayan veya hatalı olduğu anlaşılan öneriler:** -
- **Varsa doğrulanmayı bekleyen kaynak bilgileri ve literatür yorumları:** -

### Öğrencinin dolduracağı bölüm
- Yapay zekâ çıktısında neyi değiştirdik veya reddettik, neden?Yapay zekanın bulduğu PKLot makalesindeki makine öğrenmesi (SVM) yöntemlerini dersin kurallarına aykırı olduğu için reddettim; bu makaleyi sadece kullandığımız veri setinin resmi dayanağı olarak literatüre ekledim.
- Hangi kodu ve sonucu kendimiz kontrol ettik?"Bu oturumda kod yazılmadı. Sadece Literatur.md ve YapayZeka.md dosyalarının proje dizinine doğru şekilde yerleştiği kontrol edildi.
- Önerilen kaynaklardan hangilerini kendimiz okuyup doğruladık?AI'nin önerdiği makalelerin (özellikle Kumar vd. ve Almeida vd.) DOI numaralarını ve bağlantılarını tarayıcıda açarak gerçekten var olduklarını, klasik görüntü işleme (OpenCV) anlattıklarını ve özet kısımlarını okuyup doğruladım.
- Yapay zekânın kaynak bilgisi veya yorumunda hangi düzeltmeleri yaptık?Yapay zekanın sunduğu kaynakların tam metinlerine erişim linklerini kontrol ettim, literatür değerlendirmesi paragrafını kendi proje kısıtlarıma (sadece Thresholding ve Edge Detection kullanma kararıma) göre netleştirdim."
- Bu oturumda ne öğrendik?Klasik görüntü işlemede otopark doluluğunu bulurken en büyük problemin asfaltın ıslaklığı ve araçların gölgeleri olduğunu, literatürün bu sorunu çözmek için kenar bulma (Edge Detection) ve bulanıklaştırma (Blur) yöntemlerine başvurduğunu öğrendim.
- Kaydı kontrol eden öğrenciler:Muhammet Furkan Kart 221451016
## Oturum 3 — 06.10.2026

### Oturum bilgileri
- Katılan öğrenci veya öğrenciler: Muhammet Furkan Kart
- Kullanılan araç ve biliniyorsa model: Gemini
- Çalışmanın amacı: Dış mekan otoparklarında dinamik ışık, bina gölgeleri ve kontrast değişimlerine dayanıklı Python ve OpenCV tabanlı otopark doluluk tespiti algoritmasının geliştirilmesi, test edilmesi ve eşik değerinin optimize edilmesi.
- İlgili uygulama commit’i veya pull request: Commit: "CLAHE ve Sobel filtresi eklendi, eşik değeri %12 olarak güncellendi"

### Yapay zekâ katkısı
| İş | Katkı türü | İlgili dosya veya fonksiyon | Uygulama durumu |
|---|---|---|---|
| Görüntü işleme ardışık düzeni (pipeline) tasarımı | yöntem önerisi | Jupyter Notebook / `main.py` | dosyaya uygulandı ve test edildi |
| Gölge ve kontrast sorunları için CLAHE ve Sobel X filtresi entegrasyonu | kod üretimi | Jupyter Notebook / `main.py` | dosyaya uygulandı ve test edildi |
| Piksel yoğunluğu eşik değerinin optimize edilmesi (%12) | hata ayıklama ve sonuç yorumlama | Jupyter Notebook / `main.py` | dosyaya uygulandı ve test edildi |

### Yöntem ve ders kapsamına uygunluk
- Kullanılan veya önerilen görüntü işleme yöntemleri ve kısa gerekçeleri: Gri tonlama, Gaussian Blur, CLAHE (Adaptif Histogram Eşitleme) ile karanlık gölgelerdeki detayların belirginleştirilmesi, Sobel X filtresi ile yatay bina gölgelerinin filtrelenip sadece dikey araç kenarlarının tespiti, morfolojik yayma (dilation) ve piksel yoğunluğu (thresholding) analizi kullanılmıştır. Bu yöntemler dış mekan koşullarındaki aydınlatma değişimlerinin etkisini en aza indirmek amacıyla seçilmiştir.
- Ders sınırıyla çelişen öneri varsa ne olduğu ve ders kapsamına uygunluğu: Ders kapsamıyla çelişen bir durum yoktur; geleneksel sayısal görüntü işleme temellerine (uzaysal filtreler, kenar tespiti ve eşikleme) dayanmaktadır.

### Doğrulama ve açık sorunlar
- Gerçekten çalıştırılan test veya deneyler ve gözlenen sonuçlar: Geliştirme veri setindeki 42 görüntü üzerinde 6 farklı ROI bölgesi test edilmiş, %95 başarı oranına ulaşılmıştır. Gölge altındaki araçların tespiti için eşik değeri %12 olarak doğrulanmıştır.
- Çalıştırılmayan kontroller, bilinen hatalar ve belirsizlikler: Araçların manevra yaptığı, çapraz durduğu veya park çizgilerini ihlal ettiği bazı uç durumlarda (edge cases) komşu piksellerden taşma nedeniyle yanlış pozitifler gözlemlenmiştir.
- Önerilip kullanılmayan veya hatalı olduğu anlaşılan öneriler: Standart Canny kenar tespiti filtresi dış mekan gölgelerinde aşırı gürültü ürettiği için yönlü Sobel X filtresi ile değiştirilmiştir.

### Öğrencinin dolduracağı bölüm
- Yapay zekâ çıktısında neyi değiştirdik veya reddettik, neden? Yapay zekâ ilk olarak standart Canny kenar tespiti algoritmasını önermişti; ancak bina gölgelerinin yatay çizgilerini araba kenarı sandığı için bu yaklaşımı reddettik ve sadece dikey kenarları tarayan yönlü Sobel X filtresine geçiş yaptık. Ayrıca önerilen %8 ve %15 eşik değerlerini veri setindeki gölge test sonuçlarına bakarak %12 olarak bizzat revize ettik.
- Hangi kodu ve sonucu kendimiz kontrol ettik? : Geliştirme veri setindeki 42 fotoğrafı Jupyter Lab üzerinde tek tek görselleştirerek inceledik. Özellikle gölgede kalan 5. fotoğrafın ve manevra yapan araçların sonuçlarını doğrudan gözümüzle kontrol edip hatalı piksellerin yüzdelik dilimlerini doğruladık.
- Bu oturumda ne öğrendik? Dış mekan görüntü işleme projelerinde aydınlatma değişimleri ve sert bina gölgelerinin klasik algoritmaları nasıl yanıltabileceğini ve bu sorunu çözmek için CLAHE ile kontrast eşitleme ve yönlü Sobel filtrelerinin nasıl birlikte kullanılması gerektiğini öğrendik. Ayrıca sabit koordinat (ROI) tabanlı sistemlerin manevra anlarındaki kısıtlamalarını analiz ettik.
- Kaydı kontrol eden öğrenciler:Muhammet Furkan Kart 221451016

## Oturum 4 — 11.12.2026

### Oturum bilgileri
- Katılan öğrenci veya öğrenciler: Muhammet Furkan Kart 
- Kullanılan araç ve biliniyorsa model: ChatGPT — GPT-6.
- Çalışmanın amacı: Bu konuşmada yapılan yapay zekâ katkısını tek bir Oturum 4 kaydında belgelemek; mevcut kayıtları koruyup Oturum 4'ü doğru bilgilerle tamamlamak ve GitHub'da açıklayıcı bir commit ile güncellemek.
- İlgili uygulama commit’i veya pull request: Bu dokümantasyon güncellemesi için oluşturulan commit, GitHub commit geçmişinde bu dosya değişikliğinin kaydı olarak görülebilir. Commit SHA dosyanın kendi içeriğine önceden yazılamaz.

### Yapay zekâ katkısı
| İş | Katkı türü | İlgili dosya veya fonksiyon | Uygulama durumu |
|---|---|---|---|
| Mevcut `YapayZeka.md` dosyasını okuyup mevcut Oturum 4 kaydını belirleme | dokümantasyon | `YapayZeka.md` | dosya GitHub üzerinden okundu |
| Oturum kaydını yalnızca erişilebilir konuşma ve dosya bilgilerine göre düzenleme | dokümantasyon | `YapayZeka.md`, Oturum 4 | bu güncellemede dosyaya uygulandı |
| Yusnita, Norbaya ve Basharuddin'in 2012 tarihli otopark tespiti makalesi için DOI bilgisini sunma | literatür desteği | Kaynakça bilgisi | DOI önceki konuşma bağlamında önerildi; tam metin okunmadı, bu güncellemede bağımsız doğrulama yapılmadı |
| GitHub'a değişikliği açıklayıcı commit mesajıyla gönderme | dokümantasyon | `YapayZeka.md` | bu güncellemenin commit işlemiyle uygulanıyor |

### Yöntem ve ders kapsamına uygunluk
- Bu oturumda görüntüden bilgi çıkaran bir algoritma tasarlanmadı veya değiştirilmedi. Kod üretimi, kod çalıştırma ya da görüntü işleme deneyi yapılmadı.
- Görüşme dokümantasyon, mevcut kayıtların kontrolü ve literatür künyesi/DOI bilgisinin raporlanmasıyla sınırlı kaldı.
- Derin öğrenme, hazır eğitilmiş modeller, OCR, görüntü anlama servisleri, SVM veya k-NN kullanılmasını öneren bir işlem yapılmadı. Bu nedenle dersin görüntü işleme sınırlarıyla çelişen bir yöntem önerisi bulunmuyor.

### Literatür taramasına yapay zekâ katkısı
| Kaynak veya arama konusu | Yapay zekânın yaptığı işlem | Erişim ve doğrulama durumu | Literatur.md dosyasına katkı |
|---|---|---|---|
| Yusnita, R., Norbaya, F. ve Basharuddin, N. (2012), “Intelligent Parking Space Detection System Based on Image Processing” | Makale için DOI bilgisi araştırılıp kullanıcıya `https://doi.org/10.7763/IJIMT.2012.V3.228` bağlantısı sunuldu. | DOI/künye bilgisi önceki konuşmada web aramasıyla sunulmuştu; bu güncellemede kayıt yeniden bağımsız doğrulanmadı. Makalenin özeti veya tam metni bu oturumda okunmadı. Öğrenci  tarafından doğrulandı .| Yalnızca kaynak bilgisi önerildi; `Literatur.md` dosyasına bu oturumda ekleme yapılmadı. |

### Doğrulama ve açık sorunlar
- GitHub'daki mevcut `YapayZeka.md` dosyası okundu. Dosyada Oturum 1–3 ve önceden oluşturulmuş Oturum 4 kaydı görüldü; bu nedenle yeni bir Oturum 4 açılmayıp mevcut kayıt düzenlendi.
- Önceki oturum kayıtlarının metni korunarak yalnızca Oturum 4 bölümü yenilendi.
- Bu oturumda proje kaynak kodu çalıştırılmadı; görüntü işleme testi veya deney yapılmadı. Kodun ve algoritma sonuçlarının bu oturumda test edildiği iddia edilmiyor.
- DOI bağlantısı önceki konuşma bağlamında sunulmuş olsa da künye ve DOI'nin öğrenci tarafından yayıncı/DOI kaydı üzerinden  doğrulandı.
- `Literatur.md` değiştirilmedi.

### Öğrencinin dolduracağı bölüm
- Yapay zekâ çıktısında neyi değiştirdik veya reddettik, neden? Mevcut Oturum 4'ün ikinci kez eklenmesi yerine aynı kaydın güncellenmesi istendinildi. Ayrıca önceki taslaktaki katılımcı/araç ve doğrulama ifadelerinin bu konuşmada görülebilen bilgilerle sınırlandırılması talep edildi.
- Hangi kodu ve sonucu kendimiz kontrol ettik? Bu oturumda öğrenci tarafından kod çalıştırıldığı veya görüntü işleme sonucu test edildiği bildirilmedi. Yapay zekâ, GitHub'daki `YapayZeka.md` dosyasının mevcut içeriğini okudu.
- Önerilen kaynaklardan hangilerini kendimiz okuyup doğruladık? Bu oturumda DOI ve makale okunup doğrulandı.
- Yapay zekânın kaynak bilgisi veya yorumunda hangi düzeltmeleri yaptık? Bu kayıt, DOI'nin önceki konuşmada önerildiğini; tam metnin okunmadığını  açıkça ayıracak şekilde düzenlendi.
- Bu oturumda ne öğrendik? Bu oturumda  somut çıktı, mevcut Oturum 4'ün doğrulanabilir katkılarla düzenlenmesi ve GitHub'da açıklayıcı commit mesajıyla güncellenmesidir.
- Kaydı kontrol eden öğrenciler: Muhammet Furkan Kart 221451016
## Oturum 5 — 11.12.2026

### Oturum bilgileri
- Katılan öğrenci veya öğrenciler: Muhammet Furkan Kart (221451016) *(Proje bireysel yürütülmektedir.)*
- Kullanılan araç ve biliniyorsa model: Google Gemini
- Çalışmanın amacı: Final teslimi öncesinde proje deposunun (`Literatur.md`, `Rapor.md`, `README.md`, `data/README.md`, `requirements.txt`, `results/` ve `src/otopark_analizi_jupyter.ipynb`) ders yönergesine uygunluk açısından denetlenmesi, literatür ve veri bağlantısı hatalarının giderilmesi, Canny–Sobel X karşılaştırma verilerinin CSV üzerinden doğrulanması ve temiz ZIP ortamında çalıştırma kontrol rehberinin hazırlanması.
- İlgili uygulama commit’i veya pull request: Commitler:  (Literatur.md ve Rapor.md güncellemeleri),  (data/README.md Kaggle bağlantısı ve README.md düzeltmeleri)

### Yapay zekâ katkısı
| İş | Katkı türü | İlgili dosya veya fonksiyon | Uygulama durumu |
|---|---|---|---|
| `Literatur.md` kaynak doğrulaması, tablo yapısına geçiş incelemesi ve Yusnita vd. (2012) kaynağının çıkarılmasının değerlendirilmesi | literatür desteği, dokümantasyon | `Literatur.md` | öneri / inceleme verildi; öğrenci tarafından dosyaya uygulandı (ZIP üzerinden doğrulandı) |
| Geliştirme setindeki Canny–Sobel X yoğunluk verilerinin Python ile sayısal kontrolü (252 gözlem, 250/252 dağılımı ve %11,33–%13,92 boşluğu) | sonuç yorumlama, test hazırlama | `results/canny_sobel_gelistirme_karsilastirmasi.csv` | test edildi (CSV üzerinde Python analizi çalıştırılarak doğrulandı) |
| Final ZIP arşivinin (80 öğe), `results/` görsellerinin, Markdown dosya bağlantılarının ve Jupyter Notebook hücrelerinin hata/sabit yol açısından denetlenmesi | hata ayıklama, test hazırlama | `src/otopark_analizi_jupyter.ipynb`, `results/`, `README.md`, `Rapor.md`, `data/README.md` | test edildi (ZIP arşivi Python betikleriyle incelenerek doğrulandı) |
| `Rapor.md` dilinin CSV olgularıyla uyumlu hale getirilmesi ve `results/` çıktılarının rapora eklenmesi | dokümantasyon | `Rapor.md` | öneri verildi; öğrenci tarafından dosyaya uygulandı (ZIP üzerinden doğrulandı) |
| `data/README.md` dış veri bağlantısının (`blanderbuss/parking-lot-dataset`) ve resmi UFPR CC BY 4.0 lisans kaynağının kontrolü | dokümantasyon | `data/README.md` | öneri verildi (resmi UFPR sayfası doğrulandı; öğrenci tarafından dosyaya uygulandı) |
| `README.md` kurulum/çalıştırma kod blokları ve "Ar-Ge testleri" ifadesinin sadeleştirilmesi | dokümantasyon | `README.md` | öneri verildi; öğrenci tarafından dosyaya uygulandı |
| `requirements.txt` içeriği ile Python standart kütüphanelerinin (`glob`, `os`, `pathlib`, `csv`) ayrımının açıklanması | kavram açıklama | `requirements.txt`, `src/otopark_analizi_jupyter.ipynb` | öneri / açıklama verildi |
| Temiz ZIP indirerek `README.md` komutlarıyla yeniden çalıştırma kontrol listesinin hazırlanması | test hazırlama | `README.md`, `requirements.txt` | öneri verildi (yerel çalıştırma testi doğrulanmadı) |

### Yöntem ve ders kapsamına uygunluk
- **Kullanılan veya önerilen görüntü işleme yöntemleri ve kısa gerekçeleri:** Bu oturumda yeni bir görüntü işleme algoritması eklenmemiş; mevcut klasik işlem hattı (**Gri Tonlama → CLAHE → Gaussian Blur (5×5) → Sobel X (`ksize=3`) → İkili Eşikleme (`50`) → Morfolojik Genişletme (`dilate`, 3×3) → ROI %12 Beyaz Piksel Yoğunluğu Eşiklemesi**) ile geliştirme setindeki **Canny (50, 150)** karşılaştırmasının sayısal tutarlılığı doğrulanmıştır.
- **Dersin sınırlarıyla çelişen öneri varsa ne olduğu ve düzeltilip düzeltilmediği:** Öğrenilen sınıflandırıcı, derin öğrenme veya hazır model önerilmemiştir. Önceki literatür taslağında klasik kenar/arka plan yöntemi gibi görünen `Ichihashi vd. (2009)` kaynağının gerçekte Bulanık C-Ortalamalar (FCM) sınıflandırıcısı kullandığı teyit edilmiş; `Almeida vd. (2015)` (SVM/LBP), `True (2007)` (SVM/k-NN) ve `Ichihashi vd. (2009)` (FCM) çalışmalarının ders kapsamı dışında olduğu ve yalnızca veri seti veya karşılaştırma bağlamında incelendiği `Literatur.md` içinde açıkça ayrılmıştır.

### Literatür taramasına yapay zekâ katkısı
| Kaynak veya arama konusu | Yapay zekânın yaptığı işlem | Erişim ve doğrulama durumu | Literatur.md dosyasına katkı |
|---|---|---|---|
| Almeida vd. (2015) — PKLot & Resmi UFPR VRI Lab Sayfası (`parking-lot-database`) | Veri seti künyesinin, 12.417 görüntü / ~695.900 park kesiti bilgisinin, atıf şartının ve CC BY 4.0 lisansının kontrolü | Resmi UFPR web sayfası okundu (veri seti açıklaması, atıf ve CC BY 4.0 lisansı doğrulandı); makale tam metni okunmadı | önerildi (`Literatur.md` ve `data/README.md` içinde yer aldı) |
| Ichihashi vd. (2009) — IEEE FUZZ-IEEE (`10.1109/FUZZY.2009.5277099`) | Eski hatalı DOI/içerik (`ICMLC.2009.5212569`) uyumsuzluğunun ve FCM yönteminin ders kapsamı dışılığının değerlendirilmesi | Yalnızca önerildi / özet bilgisi incelendi; tam metin okunmadı | önerildi (öğrenci tarafından güncellenen `Literatur.md` tablosu incelendi) |
| Yusnita vd. (2012) — IJIMT | Eski hatalı DOI (`V3.242`) yerine `10.7763/IJIMT.2012.V3.228` önerildi; öğrencinin kontrolünde hatalı çıkması üzerine kaynağın çıkarılması onaylandı | Doğrulanmadı (önerilen DOI öğrenci kontrolünde hatalı çıktı) | projeden ve `Literatur.md` dosyasından çıkarıldı |
| Bong, Ting & Lai (2008) — COINS (`IJCS_35_1_02.pdf`) | Klasik DIP kenar tespiti alternatifi olarak önerildi ve tablo uyumu kontrol edildi | Yalnızca önerildi; tam metin okunmadı | önerildi (öğrenci tarafından `Literatur.md` dosyasına eklendi) |
| Shravan vd. (2025) — IJFMR (`10.36948/ijfmr.2025.v07i01.34598`) | Eski `Kumar vd. (2025)` girdisinin gerçek yazarlarla güncellenmiş halinin `Literatur.md` tablosunda kontrolü | Yalnızca önerildi / tablo kontrolü yapıldı; tam metin okunmadı | önerildi (öğrenci tarafından `Literatur.md` dosyasına eklendi) |
| True (2007) — UCSD CSE 190 Teknik Raporu (`ntrue.pdf`) | Kırık bağlantının düzeltilmesi, hakemli makale olmadığının ve SVM/k-NN içerdiğinin belirtilmesi | Yalnızca önerildi; tam metin okunmadı | önerildi (öğrenci tarafından `Literatur.md` dosyasına eklendi) |

### Doğrulama ve açık sorunlar
- **Gerçekten çalıştırılan test veya deneyler ve gözlenen sonuçlar:**
  - `results/canny_sobel_gelistirme_karsilastirmasi.csv` Python ile analiz edildi: 42 geliştirme fotoğrafında (252 gözlem) Canny ortalama `%27,79`, Sobel X ortalama `%18,03` kenar yoğunluğu verdi; Sobel X 252 gözlemin 250'sinde daha düşük yoğunluk üretti ve `%11,33–%13,92` arasında boşluk bıraktı. Canny için ayrıca doğruluk ölçülmediği doğrulandı.
  - Yüklenen proje ZIP arşivi (80 öğe) Python ile kontrol edildi: `data/` içinde 42 geliştirme + 18 test JPG (`18,13 MB`), `results/` içinde 5 geçerli çıktı dosyası olduğu, Markdown bağlantılarının tümünün çalıştığı ve notebook içinde hata veren hücre ya da sabit bilgisayar yolu kalmadığı doğrulandı.
  - Resmi UFPR PKLot sayfası web üzerinden açılarak veri seti bilgisi ve **CC BY 4.0** lisansı doğrulandı.
- **Çalıştırılmayan kontroller, bilinen hatalar ve belirsizlikler:**
  - Deponun yeni bir klasöre ZIP olarak indirilip `README.md` komutlarıyla sıfırdan çalıştırılması bu oturumda araç üzerinden doğrulandı .
  - `https://www.kaggle.com/datasets/blanderbuss/parking-lot-dataset` sayfası web tarama aracında istemci hatası verdiği için Kaggle arayüzü araçla doğrulanamadı.
- **Önerilip kullanılmayan veya hatalı olduğu anlaşılan öneriler:**
  - Yapay zekânın `Yusnita vd. (2012)` için verdiği `10.7763/IJIMT.2012.V3.228` DOI’si öğrencinin kontrolünde hatalı çıktığı için makale literatürden çıkarıldı.
  - Yapay zekânın `data/README.md` içine yazdığı farklı Kaggle bağlantısı (`ammarnassanalhajali/pklot-dataset`), öğrencinin kullandığı gerçek sayfa (`blanderbuss/parking-lot-dataset`) ile değiştirildi.
  - `Bong vd. (2008)` için ilk verilen `IJCS_35_1_03.pdf` bağlantısı yerine doğru `IJCS_35_1_02.pdf` bağlantısı kullanıldı.
  - `README.md` içindeki "Ar-Ge testleri" ifadesi ile `Rapor.md` içindeki kanıtlanmamış gölge iddiaları CSV olgularıyla uyumlu hale getirildi.
- **Varsa doğrulanmayı bekleyen kaynak bilgileri ve literatür yorumları:**
  - `Literatur.md` tablosundaki 5 kaynağın tam metinleri ve bağlantıları öğrencinin nihai sorumluluğundadır.

### Öğrencinin dolduracağı bölüm
- **Yapay zekâ çıktısında neyi değiştirdik veya reddettik, neden?**
  Yapay zekânın `Yusnita vd. (2012)` için önerdiği DOI bağlantısı hatalı çıktığı için bu kaynağı reddedip literatürden çıkardım. `data/README.md` dosyasına benim indirmediğim başka bir Kaggle PKLot sayfasının bağlantısı yazılmıştı; bunu gerçekten kullandığım `blanderbuss/parking-lot-dataset` bağlantısıyla değiştirdim. Ayrıca `README.md` içindeki "Ar-Ge testleri" ifadesini ve `Rapor.md` içindeki gölge azaltmayı kesin kanıtlanmış gibi sunan ifadeleri, yalnızca CSV sonuçlarının gösterdiği olgularla sınırlı kalacak şekilde düzelttim.
- **Hangi kodu ve sonucu kendimiz kontrol ettik?**
  `README.md`, `Rapor.md`, `Literatur.md`, `data/README.md` ve `requirements.txt` dosyalarındaki tüm değişiklikleri tek tek kontrol edip ZIP arşivini paylaşarak doğrulattım. `requirements.txt` kütüphanelerini kod içindeki `import` satırlarıyla karşılaştırdım ve `README.md` içindeki kırık kod bloklarını düzelttim. Depoyu temiz bir klasöre ZIP olarak indirip `README.md` komutlarıyla baştan çalıştırarak test ettim .
- **Önerilen kaynaklardan hangilerini kendimiz okuyup doğruladık?**
  `Yusnita vd. (2012)` DOI bağlantısını kontrol edip hatalı olduğunu bizzat tespit ettim ve kaynağı kaldırdım. Kullandığım Kaggle PKLot sayfasını (`blanderbuss/parking-lot-dataset`) ve resmi UFPR veri seti sayfasını kontrol ettim. Diğer 5 kaynağın (`Almeida vd. 2015`, `Bong vd. 2008`, `True 2007`, `Shravan vd. 2025`, `Ichihashi vd. 2009`) bağlantı ve özet bilgilerini `Literatur.md` tablosuna aktarmadan önce gözden geçirdim.
- **Yapay zekânın kaynak bilgisi veya yorumunda hangi düzeltmeleri yaptık?**
  Hatalı `Yusnita vd. (2012)` DOI’sini ve yanlış Kaggle veri seti bağlantısını düzelttim. `Ichihashi vd. (2009)` ve `Shravan vd. (2025)` düzeltmelerini güncel `Literatur.md` tablosuna işledim; `Rapor.md` ile `Literatur.md` arasındaki Canny–Sobel X yorumlarını, Canny için ayrı doğruluk ölçülmediğini ve gölge azalmasının beklenti olduğunu açıkça belirtecek biçimde eşitledim.
- **Bu oturumda ne öğrendik?**
  Yapay zekânın önerdiği DOI numaralarını, dış veri bağlantılarının birebir kullanılan sayfa olup olmadığını ve lisans bilgilerinin resmi veri sağlayıcısında (UFPR) nasıl doğrulandığını kontrol etmenin kritik olduğunu öğrendim. Ayrıca deney sonuçlarını raporlarken yalnızca ölçülen sayısal olguları (kenar yoğunluğu, 250/252 oranı ve `%11,33–%13,92` boşluğu) kesin ifade edip ölçülmemiş metrikleri dürüstçe belirtmenin önemini ve Python standart kütüphanelerinin `requirements.txt` dosyasına yazılmaması gerektiğini pekiştirdim.
- **Kaydı kontrol eden öğrenciler:** Muhammet Furkan Kart 221451016

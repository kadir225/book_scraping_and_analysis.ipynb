Python ile Web Scraping: Çok Sayfalı Kitap Verisi Kazıma ve Analizi

Bu projede, veri analitiği süreçlerinde ihtiyaç duyulan dinamik veri toplama yetkinliğini geliştirmek adına books.toscrape.com e-ticaret sitesi üzerinde kapsamlı bir web scraping (veri kazıma) ve veri manipülasyonu çalışması gerçekleştirdim. Proje boyunca sitenin çok sayfalı (paginated) yapısını kodla otomatikleştirerek tüm katalog verilerini ayıkladım, Pandas ile analiz ettim ve diske kaydettim.

🔍 Gerçekleştirdiğim Analiz ve Geliştirme Adımları
1. Kütüphanelerin Hazırlanması ve İlk İstek
Geliştirme sürecini adım adım izleyebilmek ve dokümante edebilmek için bir Jupyter Notebook oluşturdum.

Web sitesine HTTP istekleri göndermek ve gelen HTML içeriğini parse etmek için requests ve BeautifulSoup kütüphanelerini; veriyi işleyip görselleştirmek için ise numpy, pandas ve matplotlib modüllerini projeme import ettim.

Hedef URL'e requests.get() ile başarılı bir istek gönderdikten sonra, dönen ham HTML içeriğini BeautifulSoup(response.content, "html.parser") ile anlamlı bir nesneye dönüştürdüm.

2. HTML Yapısının Keşfi ve Tekil Kitap Analizi
Tarayıcımın inceleme (Inspect) aracını kullanarak web sitesinin kaynak kodlarını analiz ettim ve her kitabın <article class="product_pod"> etiketi altında yapılandırıldığını keşfettim.

find_all metoduyla ilk sayfadaki 20 kitabı tek tek yakaladım ve süreç takibi için ilk elemanı (books_html[0]) alt kırılımlarına kadar inceledim.

Başlık Çıkarma: Kitap başlığının h3 içindeki a etiketinin title özniteliğinde (attrs["title"]) saklandığını fark edip doğru anahtarla veriyi çektim.

Fiyat Çıkarma: Fiyat bilgisini price_color klasına sahip bir p etiketinden string olarak aldım. Başındaki para birimi simgesini (£) slice metoduyla temizleyerek veriyi float tipine dönüştürdüm.

Rating Dönüşümü: Yıldız derecelendirmelerinin metinsel olarak ("One", "Two" vb.) klas isimlerinde tutulduğunu gördüm. Bu yapıyı sayısal değerlere (1-5 arası) eşlemek için dinamik bir parse_rating() fonksiyonu yazdım.

3. Döngü Mimarisi ve Tüm Katalog Verisinin Toplanması (Pagination)
İlk sayfadaki 20 kitaplık döngü mantığımı başarıyla kurduktan sonra, projenin asıl meydan okuması olan çok sayfalı yapıyı çözdüm. URL yapısındaki sayfa mantığını (/page-X.html) analiz ederek 50 sayfalık tüm kataloğu otomatik tarayacak iç içe bir for döngüsü tasarladım.

Toplamda 1000 adet kitabın (50 sayfa × 20 kitap) Title, Price ve Rating bilgilerini dinamik olarak all_books_dict adını verdiğim bir Python sözlüğünde topladım.

4. Verinin Pandas DataFrame'ine Yüklenmesi ve Analizi
Sözlük formatındaki veriyi pd.DataFrame.from_dict() fonksiyonu ile Pandas ortamına aktardım ve all_books_df veri setimi oluşturdum.

Yazdığım bu veri yapısının doğruluğunu, ilk satırdaki başlık, fiyat ve rating değerleri üzerinden nbresult test aracıyla kontrol ettim ve %100 başarı sağladım.

Matplotlib ve Pandas'ın yerleşik grafik araçlarını kullanarak kitapların fiyat dağılımını gösteren bir histogram ve reyting kırılımlarını gösteren bir bar grafiği üreterek analiz çıktılarımı görselleştirdim.

5. Veri Pipeline'ı ve Kalıcı Depolama
Notebook kapatıldığında verinin kaybolmaması ve projenin bir veri hattı (Data Pipeline) mantığıyla çalışabilmesi için elde ettiğim temiz veri setini yerel diskime books.csv adıyla kaydettim.

Alternatif bir format sunmak adına XlsxWriter kütüphanesini entegre ederek verileri books.xlsx ismiyle Excel formatında da raporlanabilir hale getirdim.

🛠️ Kodun Yeniden Yapılandırılması (Refactoring)
Yazdığım kodun okunabilirliğini ve tekrar kullanılabilirliğini artırmak için tüm süreci küçük fonksiyonlara ayırarak (refactoring) optimize ettim:

fetch_page: Verilen sayfaya istek atıp soup nesnesi döner.

add_books_to_dict: İlgili sayfadaki verileri ayıklayıp sözlüğe ekler.

create_books_df: Belirlenen sayfa sayısınca dönerek nihai DataFrame'i üretir.



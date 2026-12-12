# sinearama
# SineArama — Canlı Film ve Dizi Veritabanı

Kullanıcıların film veya dizi adı girerek yapımın afişine, oyuncu kadrosuna, çekim/yayın tarihine, konusuna, puanına, popülerlik sıralamasına ve teknik künyesine anında ulaşmasını sağlayan tek dosyalık web uygulaması.

## Özellikler
- **Yerel Dosya (`file://`) & Web Tam Uyumluluğu:** JSONP ve CORS destekli açık API mimarisi sayesinde dosyayı bilgisayarınızda çift tıklayarak açtığınızda da, GitHub Pages üzerinde yayınladığınızda da tarayıcı engeline takılmadan çalışır.
- **Çoklu Resmi Açık API Entegrasyonu:** Filmler için **Apple iTunes Search API**, diziler ve fotoğraflı oyuncu kadroları için **TVMaze API**, Türkçe/İngilizce özetler için **Wikipedia API** kullanılır.
- **API Anahtarı Gerektirmez:** Tüm veri kaynakları ücretsizdir; harici kurulum veya gizli anahtar yapılandırması istemez.
- **Kapsamlı Yapım Künyesi:** Yüksek çözünürlüklü afiş, puan, popülerlik sıralaması, çekim/yayın tarihi, süre, tür, yönetmen/kanal, ülke, dil ve konu özeti.
- **Oyuncu Kadrosu Kartları:** Oyuncuların fotoğrafları ve canlandırdıkları karakter isimleri.

## GitHub Pages Üzerinde Yayınlama
1. GitHub hesabınızda yeni bir **Public** repository (depo) oluşturun.
2. İndirdiğiniz `index.html` dosyasını bu depoya yükleyin.
3. Depo ayarlarından **Settings > Pages** sekmesine gidin.
4. **Source** kısmından `Deploy from a branch`, dal olarak `main` seçip **Save** butonuna tıklayın.
5. Birkaç dakika içinde siteniz ücretsiz olarak yayına alınacaktır.


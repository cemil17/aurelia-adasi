Bana tek bir HTML dosyası içinde (CDN üzerinden Three.js kullanarak, harici kurulum gerektirmeden) çalışacak, etkileşimli bir 3D sanal ajans/şehir uygulaması oluştur. Tüm arayüz Türkçe olsun.

Görsel ve Mimari Detaylar:
1. Ortam: Etrafı animasyonlu deniz suyuyla çevrili dairesel bir ada (örneğin "Aurelia Adası"). Denizde yavaşça yüzen birkaç küçük tekne/yelkenli olsun.
2. Şehir Düzeni:
   - Adanın tam merkezinde kubbeli/çardaklı bir buluşma alanı, süs havuzu ve etrafından dışa doğru uzanan taş yürüyüş yolları.
   - Bu merkezin etrafına simetrik yerleştirilmiş modern, cam cepheli ofis binaları (Strateji, Tasarım, Yazılım, İçerik, Pazarlama, Finans vb. departmanlar). Binaların içinde masalar, ekranlar ve sandalyeler görünsün.
   - Ağaçlar, çimenlik alanlar, banklar ve yumuşak gün ışığı + gölge (soft shadow) aydınlatması.
3. 11 Çalışan (3D Karakterler):
   - Stilize, sevimli 3D karakterler oluştur (örneğin Deniz, Toprak, Sarp, Zeynep, Sinan, Melis, Eren vb. toplam 11 kişi).
   - Karakterler ofislerde masalarında çalışsın, yürüyüş yollarında dolaşsın ve birbirleriyle etkileşime girer gibi hareket etsin.
   - Her karakterin başının üstünde adını ve anlık durumunu gösteren küçük, okunaklı etiketler (örn: "Rapor hazırlıyor", "Strateji sunuyor", "Mola verdi", "Masasına gidiyor") yer alsın.

Arayüz ve Etkileşim (Glassmorphism / Yarı Saydam Tasarım):
1. Sol Panel: Şehir adı ("Aurelia Adası - Creative Agency") ve 11 çalışanın listesi (ad, unvan, anlık durum). Bir çalışana tıklandığında kamera ona odaklansın.
2. Sağ Panel ("EKİP ÜYESİ" Kartı): Bir karaktere tıklandığında sağda açılan kartta çalışanın adı, görevi, o an yaptığı iş, departmanı ve canlı görünen 3 istatistik (Tamamlanan İş, Verimlilik %, Enerji %) ile "Takip Et / Kapat" butonu bulunsun.
3. Alt Kontrol Çubuğu:
   - "+ Yakınlaş"
   - "- Uzaklaş"
   - "Otomatik döndür" (açıp kapatılabilir)
   - "Tüm şehir" (kamerayı genel kuşbakışı görünüme sıfırlar)
4. Kamera Kontrolleri: Mouse ile sürükleyerek döndürme, tekerlekle yakınlaştırma (OrbitControls) ve karaktere tıklandığında yumuşak geçişli (smooth) kamera animasyonu olsun.

Tüm kodları eksiksiz, tek bir `.html` dosyası olarak ver ki tarayıcıda direkt açıp kullanabileyim.
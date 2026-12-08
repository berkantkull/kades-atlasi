# Kadeş Atlası

**II. Ramses'in Kadeş Seferine Dijital Bir Bakış — Etkileşimli Dijital Harita (v0.3)**

Kadeş Atlası, tarihi dijital yöntemlerle buluşturan bir **dijital tarih** projesidir. Mısır kaynaklarına (Kadeş Şiiri, Resmî Kayıt ve tapınak kabartmaları) göre II. Ramses'in ordusu, saltanatının 5. yılında Tjaru sınır kalesinden çıktı ve 30 gün sonra Kadeş'in güneyine ulaştı. Atlas, bu 30 günün güzergâhın hangi kesiminde nasıl geçtiğini ve seferden Mısır–Hitit barış antlaşmasına uzanan süreci harita üzerinde gösterir.

Yayındaki sürüm: https://berkantkull.github.io/kades-atlasi/

## Çalıştırma

Kurulum gerektirmez: `index.html` dosyasını tarayıcıda açın.
(Leaflet kütüphanesi ve harita karoları CDN'den geldiği için internet bağlantısı gerekir.)

## v0.3 Özellikleri

- **30 günlük takvim**: Tjaru'dan çıkış (Şemu 2. ay 9. gün) ve Kadeş'e varış (3. ay 9. gün), kaynak atıflarıyla; Breasted (1903) ortalamasına dayanan ön hesap
- **Güzergâh kesimleri**: Horus Yolu (Tjaru–Gazze), kıyı ovası, iç kesim ve vadi–Kadeş; her kesim ayrı renkte ve açıklamalı. Kesimlerin uzunluk, eğim ve süreleri henüz hesaplanmamıştır
- **III. Thutmose karşılaştırması**: Megiddo seferinin kayıtlı etap süreleri (Tjaru–Gazze 9–10 gün, Gazze–Yehem 11 gün)
- **Seferden barışa zaman çizelgesi**: 5. yıl (sefer ve muharebe) → 21. yıl (MÖ ~1259, Mısır–Hitit barış antlaşması)
- **9 sefer etabı** ve **muharebe günü katmanı** (sahte istihbarat, Hitit taarruzu, Re tümeni, Ramses'in karşı taarruzu, Ne'arin birlikleri, Halep yanılgısı)
- **Siyasi harita katmanı**: Mısır ve Hatti etki alanları ile Amurru çekişme bölgesi (şematik)
- **Kaynak satırları**: etap, olay ve kesim balonlarında atıf (Breasted'in paragraf numaralarıyla, ör. "par. 307")
- Görünüm düğmeleri (Sefer / Muharebe / İmparatorluk), 3 altyapı seçeneği (uydu / arazi / sokak)

## Teknoloji

Tek dosyalık statik uygulama: Leaflet 1.9.4 (CDN), HTML/CSS/JS. Kurulum, derleme veya sunucu yok.

## Kaynaklar

- Breasted, J. H. 1903. *The Battle of Kadesh: A Study in the Earliest Known Military Strategy*. Chicago: University of Chicago Press.
- Breasted, J. H. 1906a. *Ancient Records of Egypt, Vol. III: The Nineteenth Dynasty*. Chicago: University of Chicago Press. (Kadeş metinleri: par. 298–351; barış antlaşması: par. 367–391)
- Breasted, J. H. 1906b. *Ancient Records of Egypt, Vol. II: The Eighteenth Dynasty*. Chicago: University of Chicago Press. (III. Thutmose: par. 415–419)
- Bryce, T. 2005. *The Kingdom of the Hittites*. Oxford: Oxford University Press.
- Edel, E. 1997. *Der Vertrag zwischen Ramses II. von Ägypten und Ḫattušili III. von Ḫatti*. Berlin: Gebr. Mann.
- Katzenstein, H. J. 1982. "Gaza in the Egyptian Texts of the New Kingdom", *Journal of the American Oriental Society*, 102 (1), 111-113.
- Morris, E. F. 2005. *The Architecture of Imperialism*. Leiden: Brill.
- Obsomer, C. 2016. "La bataille de Qadech de Ramsès II". *De la Nubie à Qadech*, 81-170. Bruxelles: Safran.
- Tobler, W. 1993. *Three Presentations on Geographical Analysis and Modeling* (NCGIA Technical Report 93-1).

## Bilimsel Not

Koordinatlar **temsilidir**. Kaynaklarda adı geçen duraklar Tjaru, Ramses'in adını taşıyan ve sedirle anılan kent (yeri bilinmiyor), Şabtuna ve Kadeş'tir; Gazze'nin kuzeyindeki güzergâh ikincil literatüre dayanan **rekonstrüksiyondur**. "≈ yaklaşık konum" etiketli noktaların yeri özellikle tartışmalıdır. Siyasi alanlar kesin sınır değil, yaklaşık **etki alanlarıdır**. Ön hesaplar kaynaklardaki ortalamalara dayanır; kesim bazlı sonuçlar henüz hesaplanmamıştır.

## Yol Haritası

- [ ] Kesimlerin uzunluk ve eğimlerinin SRTM yükselti verisinden çıkarılması
- [ ] Tobler yürüyüş fonksiyonu ve III. Thutmose kalibrasyonuyla kesim sürelerinin hesaplanması
- [ ] En düşük maliyetli yol karşılaştırması
- [ ] Kesim bazlı etkileşimli sefer hesaplayıcısı
- [ ] Açık veri tablosu (duraklar, kesimler, eğimler, hızlar)

## Lisans

Belirlenecek (öneri: kod için MIT, içerik için CC BY 4.0).

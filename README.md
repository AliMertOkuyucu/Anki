# Tekrar

Kişisel, Anki benzeri aralıklı tekrar (spaced repetition) kart uygulaması. Tek dosya: `index.html`.

## Özellikler

- Desteler, kart ekleme/düzenleme/silme, kart arama
- Anki'nin klasik SM-2 tabanlı zamanlamasına benzer algoritma (öğrenme adımları, kolaylık katsayısı, Tekrar/Zor/İyi/Kolay)
- Günlük yeni kart sınırı, gün başlangıç saati, "bugün atla", geri al
- Toplu içe aktarma (`kelime;anlam` satırları veya .txt/.csv dosyası), ters kart oluşturma, tekrar eden kartları atlama
- Otomatik doldurma: ön yüze yazılan kelime için Türkçe anlam, tür, tanım, örnek cümleler, kullanım, eş anlamlılar ve kalıplar (Claude ile)
- Seslendirme: cihazın kendi İngilizce sesiyle kelime ve örnek cümle okuma
- JSON yedek alma ve geri yükleme

## Çalışma ortamı

Uygulama claude.ai üzerinde artifact olarak çalışacak şekilde yazıldı:

| Özellik | claude.ai içinde | Başka bir yerde (ör. GitHub Pages, yerel dosya) |
|---|---|---|
| Veri saklama | Claude hesabında, cihazlar arası senkron | Sadece o tarayıcının yerel depolaması |
| Otomatik doldurma | Çalışır (Claude kullanımından düşer) | Çalışmaz |
| Yedek indirme | Çalışır | "Yedeği kopyala" çalışır |
| Seslendirme | Çalışır | Çalışır |

claude.ai dışında açıldığında uygulama otomatik olarak yerel moda geçer (sağ üstte "Bu cihaz" yazar).

## Yerelde açmak

`index.html` dosyasını tarayıcıda açman yeterli. Kurulum veya derleme yok.

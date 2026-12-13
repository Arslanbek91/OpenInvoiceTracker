# OpenInvoiceTracker

Tek kullanıcı için çevrimdışı fatura ve sözleşme takibi. Türkçe arayüz, Türk lirası ve satır bazında KDV hesabı içerir. Sunucu, harici kütüphane ve hesap gerekmez.

## Başlangıç

1. ZIP dosyasını ayrı bir klasöre çıkarın. Mevcut bir sitenin dosyaları üzerine yazmayın.
2. Bilgisayarda `index.html` dosyasını güncel Chrome veya Edge ile açın.
3. İlk açılışta kayıt yoktur. **Örnek verileri yükle** ile iki kurgu fatura ve bir sözleşme kalemi ekleyebilirsiniz. Toplam 1.734,00 ₺ olmalıdır.
4. **Sözleşmeler** bölümünde ürün, birim ve miktar belirleyin. Fatura satırında ilgili sözleşmeyi seçin. Arşivlenen faturalar aktif toplamlardan ve sözleşme kullanımından çıkarılır.
5. Fatura numarasını seçip **Teklife aktar** ile üç firmanın KDV hariç fiyatlarını karşılaştırın. Üç sütun dolduğunda en düşük toplam işaretlenir. Taslak geçicidir. Ayrılmadan önce yazdırın.
6. **Veriler** bölümünden JSON yedeği alın. Geri yükleme onayla birlikte yerel kayıtların tamamını değiştirir. CSV yalnızca ekrandaki filtrelenmiş satırları içerir.

## Kapsam ve veri saklama

Bu bağımsız sürüm yerel tarayıcı depolaması kullanır. Dosyanın adı veya yolu, tarayıcı veya kullanıcı profili değişirse kayıtlara erişemeyebilirsiniz. Gizli gezinme ve tarayıcı temizliği veri kaybına yol açabilir. JSON yedekleri şifrelenmez. İçe aktarma sınırı 5 MB. Gizli bilgi ve gerçek kurum verileriyle kullanmayın. Yedekleri depoya eklemeyin.

Fiyatlar kuruş, miktarlar binde bir birim olarak saklanır. Satır tutarı ve ardından KDV en yakın kuruşa yuvarlanır. Bu sürümde çok kullanıcılı oturum, PDF okuma, resmî belge üretimi, sunucu eşitlemesi veya üretim veritabanına bağlantı yoktur.

## Geliştirme

Uygulama tek dosyadır. Tarayıcı testi için Python 3 ve Playwright kullanılır.

```sh
python -m pip install playwright
python -m playwright install chromium
python tests/test_ui.py
```

Kurulu bir Chromium çalıştırılabilir dosyasını kullanmak için CHROME_BIN ortam değişkenini ayarlayın. Testler geçici tarayıcı profiliyle çalışır.

## Lisans

MIT. Lisans yalnızca bu paketteki bağımsız uygulama ve testler içindir.

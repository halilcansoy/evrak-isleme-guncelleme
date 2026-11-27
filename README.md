# evrak-isleme-guncelleme

Evrak İşleme programının **dağıtım deposu**. Kaynak kod burada değildir.

- `parametreler/parametreler.json` (+ `.sig`): mevzuat parametreleri (tatiller, beyan son günleri, vergi oranları…).
- Sürümler (Releases): program paketi, `surum.json` ve `surum.json.sig`.

Her dosya ofisin özel anahtarıyla (Ed25519) imzalıdır; program imzası tutmayan hiçbir dosyayı kurmaz.
Dosyaları elle düzenlemeyin — imza bozulur. Değişiklik kaynak depoda yapılıp `node tools/yayin.js` ile imzalanır.

# Forma Koleksiyonu

Arkadaşlarla ortak forma koleksiyonu sitesi. Sayfa GitHub Pages'te durur, veriler ve fotoğraflar Supabase'e kaydedilir.

## Dosyalar
- `index.html`: site (tek dosya)
- `config.js`: Supabase adresi ve publishable anahtar

## GitHub Pages ile yayınlama
1. github.com'da yeni bir depo (repository) oluştur, örn. `forma-koleksiyonu`. Public olsun.
2. Depoda **Add file > Upload files** de, `index.html`, `config.js` ve `README.md` dosyalarını sürükle, **Commit changes** de.
3. **Settings > Pages** bölümünde Source olarak **Deploy from a branch**, Branch olarak **main** ve **/(root)** seç, Save de.
4. 1-2 dakika sonra sayfanın üstünde site adresi çıkar (`https://KULLANICI-ADIN.github.io/forma-koleksiyonu/`). Bu linki arkadaşlarına at.

## Notlar
- Forma eklemek ve silmek için grup şifresi gerekir. Her cihazda bir kez sorulur.
- Supabase ücretsiz planında proje 7 gün hiç kullanılmazsa duraklar. Duraklarsa Supabase panelinden **Restore** ile açılır, veri silinmez.
- `config.js` içine asla `secret` veya `service_role` anahtarı yazma.

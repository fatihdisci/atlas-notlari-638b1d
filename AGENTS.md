# Atlas Notları — agent devri

Herkese açık depoda duran, tek dosyalık şifreli bir web sayfası; içeriği ve çözme yöntemi bilerek belgelenmez.

## 1. Son durum (2026-12-12)

- **Aktif sürüm:** `main` · `b2a0c29` (2026-12-03). Yayınlanan sayfa `main` kökünden GitHub Pages ile sunulur (Pages API: branch `main`, path `/`, durum built).
- **Geçmiş:** 6 commit. İlk "Update application" (26 Kas), ardından aynı mesajla yenilemeler (26/28/30 Kas, 2/3 Ara) ve 26 Kas'ta "proje devrini belgele". Her "Update application" `index.html`'in yeniden üretilmiş halidir.
- **Yarım kalan iş / bilinen sorun:** yok. Düzenlenebilir kaynak, üretim betiği ve test depoda **yok**; `index.html` yalnızca çıktıdır.

## 2. Mimari ve dosya haritası

| Dosya | Ne |
| --- | --- |
| `index.html` | `<script id="data">` içinde şifreli yük + çözüp gösteren küçük kabuk betiği; sıkı CSP meta etiketi (`default-src 'none'`, betik hash'li), `noindex`, `no-referrer` |

Sayfa yalnızca beklenen istemci bağlamında içeriği açar; aksi halde "Sayfa kullanılamıyor." gösterir. Çözme anahtarı depoda **yoktur**.

## 3. Komutlar

- Kurulum/çalıştırma/test/build: yok.
- Doğrulama: `git diff --check`. Yayın sonrası Pages işinin başarısı ve yayımlanan HTML'in beklenen sürümle aynı olduğu kontrol edilir (`gh api repos/fatihdisci/atlas-notlari-638b1d/pages`).
- Deploy: `main`'e push (GitHub Pages otomatik).

## 4. Ortam değişkenleri / gizli bilgiler

Depoda yok. Çözme anahtarı ve düz metin kaynak kullanıcıda; repoya, commit mesajına, issue/PR'a, örneğe **asla** yazılmaz.

## 5. Kurallar ve konvansiyonlar

- Depo public: doküman ve commit mesajlarına içerik, erişim yöntemi, anahtar adı, kişisel bilgi yazma.
- Dokümanlar Türkçe. Doküman değişikliğini README/AGENTS.md/CLAUDE.md ile sınırla.
- Mevcut commit mesajı kalıbı: "Update application" (araç çıktısı için).

## 6. Dokunma / dikkat

- `index.html`'i elle düzenleme: şifreli yükü ve CSP'deki betik hash'ini bozar; sayfa "kullanılamıyor"a düşer.
- Kaynak olmadan içerik değişikliği yapılamaz; böyle bir görevde proje sahibinden düzenlenebilir kaynak ve beklenen çıktıyı iste.
- Pages ayarlarını (kaynak dal, görünürlük) değiştirme.

## 7. Sıradaki adımlar

Planlı iş yok. İçerik güncellemesi gerekirse sahibinden kaynak al; üretim sürecini ayrı ve **özel** bir yerde belgelemeyi öner.

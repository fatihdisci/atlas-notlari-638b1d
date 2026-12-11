# Atlas Notları

Tek dosyalık, şifreli bir web sayfası: `index.html` bir HTML kabuğu ve şifrelenmiş veri taşır. Yetkisiz açıldığında yalnızca "Sayfa kullanılamıyor." görünür. Bu depo **herkese açıktır**; içeriğe veya erişime dair hiçbir bilgi buraya yazılmaz.

| Durum | |
| --- | --- |
| Çalışan sürüm | `main` dalındaki `index.html` |
| Son commit | `b2a0c29` · 2026-12-03 · "Update application" |
| Nerede çalışıyor | GitHub Pages, `main` dalı, kök dizin (Pages durumu: built) |
| Son aşama | Şifreli yükün periyodik yenilenmesi (commit'ler otomatik/araçla "Update application") |

## Hızlı başlangıç

Kurulum veya derleme yok; paket manifesti ve test takımı yok. Yayın = `main`'e push.

```sh
git diff --check   # tek doğrulama: boşluk/biçim kontrolü
```

## Klasör haritası

- `index.html` — kabuk + şifreli veri (elle düzenlenmez)
- `README.md`, `AGENTS.md`, `CLAUDE.md` — dokümantasyon

Agent devri: **[AGENTS.md](AGENTS.md)**.

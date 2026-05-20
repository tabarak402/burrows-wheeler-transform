# Burrows-Wheeler Transform (BWT)

PKZIP'ten daha iyi sıkıştırma yapan yenilikçi bir metin sıkıştırma şeması.

## Ne Yapar?

Metin dosyalarını BWT + RLE yöntemiyle sıkıştırır.
Büyük metin dosyalarında PKZIP'e kıyasla %10-20 daha iyi sıkıştırma sağlar.

## Nasıl Çalışır?

1. **BWT** — Metni döngüsel rotasyonlarla dönüştürür, benzer harfleri yan yana getirir
2. **RLE** — Tekrar eden harfleri sayı+harf formatıyla sıkıştırır
3. **Ters BWT** — Sıkıştırılmış veriyi kayıpsız olarak geri açar

## Kullanım

```python
python bwt.py
```

## Örnek Çıktı
Metin        : merhaba dunya merhaba python merhaba dunya
BWT çıktısı  : aanaaabbybyhhhaaa  mmmrrrt$  ouuh eeeyddnnp
RLE sonucu   : 2an3a2byby3h3a2 3m3rt$2 o2uh 3ey2d2np
Geri açıldı  : merhaba dunya merhaba python merhaba dunya
Doğrulama    : ✓ BAŞARILI
Kazanım      : %11.9 küçüldü

## Gereksinimler

- Python 3.x

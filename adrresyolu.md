| 18.12.2026| Adres Yolu | ogrenme-gunlugu/adresyolu.md |

# Mikroişlemcilerde Adres Yolu ve Bellek Kapasitesi
## Nerede karşılaştım?
Mikroişlemciler dersinde işlemcinin bellekle nasıl haberleştiğini ve 8086 gibi işlemcilerin en fazla ne kadar bellek kullanabildiğini çalışırken bu konuyla karşılaştım.

## Ne öğrendim?
Adres yolu (Address Bus), mikroişlemcinin erişmek istediği bellek gözünün adresini taşıyan tek yönlü iletim hattıdır. Adres yolundaki hat sayısı (bit genişliği) işlemcinin doğrudan adresleyebileceği maksimum bellek miktarını belirler. Adres yolu n bit olan ve bayt adreslemeli bir işlemci en fazla 2^n adet farklı bellek gözünü, yani 2^n bayt belleği adresleyebilir.

## Örnek
```
Formül: Maksimum Bellek Kapasitesi = 2^n Bayt (n = adres yolu bit sayısı)

Örnek 1 (16-bit adres yolu, örn. Intel 8085):
2^16 = 65.536 Bayt = 64 KB

Örnek 2 (20-bit adres yolu, örn. Intel 8086):
2^20 = 1.048.576 Bayt = 1 MB

Örnek 3 (32-bit adres yolu):
2^32 = 4.294.967.296 Bayt = 4 GB
```
## Kaynak
https://www.youtube.com/watch?v=zllDEavuvjk&list=PLDUOF2Be-kzmv7Hw4lUn9pzqRrAW95uO0&index=2

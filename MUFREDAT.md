# Algolotl Python Müfredatı (MVP)

## Ünite 1: Temel Çıktı ve Değişkenler (unite-01)
Bu ünitenin sonunda kullanıcıdan bilgi alan, bunu değişkenlerde saklayıp işleyen ve sonucu ekrana yazdıran basit programlar okunup tamamlanabilir.

### 1. İlk Kodun: print() (`py-u1-l1`)
- Hedef: Ekrana metin yazdırmayı ve metinlerin tırnak içinde yazıldığını öğrenmek.
- Kavramlar: `print()`, string, `" "`, `' '`, `#` (yorum satırı)
- Soru fikri (`fill_blank`): `___("Merhaba Algolotl")` satırında ekrana yazı yazdıracak komutu tamamlama.

### 2. Değişkenler: Bilgiyi Sakla (`py-u1-l2`)
- Hedef: Bir değere isim verip saklamayı, sonra kullanmayı ve güncellemeyi öğrenmek.
- Kavramlar: `=`, değişken adlandırma kuralları, `print(degisken)`
- Soru fikri (`multiple_choice`): `puan = 10` ve `puan = 25` satırlarından sonra `print(puan)` çıktısının ne olacağını bulma.

### 3. Veri Tipleri (`py-u1-l3`)
- Hedef: Metin, tam sayı, ondalıklı sayı ve mantıksal değerleri birbirinden ayırt etmek.
- Kavramlar: `str`, `int`, `float`, `bool`, `True`, `False`, `type()`
- Soru fikri (`matching`): `"42"`, `42`, `4.2` ve `True` değerlerini `str`, `int`, `float` ve `bool` tipleriyle eşleştirme.

### 4. Python ile Hesaplama (`py-u1-l4`)
- Hedef: Aritmetik operatörleri ve temel işlem önceliğini kullanmak.
- Kavramlar: `+`, `-`, `*`, `/`, `//`, `%`, `**`, `( )`
- Soru fikri (`matching`): `7 / 2`, `7 // 2`, `7 % 2` ve `7 ** 2` ifadelerini `3.5`, `3`, `1` ve `49` sonuçlarıyla eşleştirme.

### 5. Kullanıcıyla Konuş (`py-u1-l5`)
- Hedef: Kullanıcıdan girdi almayı, tipini dönüştürmeyi ve metin içinde değişken göstermeyi öğrenmek.
- Kavramlar: `input()`, `int()`, `float()`, `str()`, f-string (`f"{ad}"`)
- Soru fikri (`fill_blank`): `yas = ___(input("Yaşın kaç? "))` satırında girilen değeri tam sayıya çeviren fonksiyonu yazma.

---

## Ünite 2: Koşullar ve Mantık (unite-02)
Bu ünitenin sonunda koşullara göre farklı işlemler yapan, karar veren programlar kurulabilir.

### 1. Karşılaştırma Operatörleri (`py-u2-l1`)
- Hedef: İki değeri karşılaştırıp sonucun `True` mu `False` mu olacağını bulmak.
- Kavramlar: `==`, `!=`, `<`, `>`, `<=`, `>=`
- Soru fikri (`multiple_choice`): `x = 5` iken seçeneklerden hangisinin `False` sonucunu verdiğini bulma.

### 2. İlk Kararın: if (`py-u2-l2`)
- Hedef: Bir kod bloğunu yalnızca koşul doğruysa çalıştırmayı ve girintinin önemini öğrenmek.
- Kavramlar: `if`, `:`, girinti (indentation)
- Soru fikri (`fill_blank`): `___ puan > 50:` satırında koşulu başlatan anahtar kelimeyi tamamlama.

### 3. Değilse: else (`py-u2-l3`)
- Hedef: Koşul yanlış olduğunda çalışacak alternatif yolu yazmak.
- Kavramlar: `if`, `else`, `%` ile tek/çift kontrolü
- Soru fikri (`multiple_choice`): `sayi = 7` için `sayi % 2 == 0` koşuluna bağlı `if/else` bloğunun ne yazdıracağını bulma.

### 4. Çoklu Seçenekler: elif (`py-u2-l4`)
- Hedef: İkiden fazla olasılığı sırayla kontrol etmek ve yalnızca ilk doğru bloğun çalıştığını kavramak.
- Kavramlar: `if`, `elif`, `else`
- Soru fikri (`matching`): Not hesaplayan bir `if/elif/else` yapısında `95`, `70` ve `30` girdilerini yazdırılacak harf notlarıyla eşleştirme.

### 5. Mantık Operatörleri (`py-u2-l5`)
- Hedef: Birden fazla koşulu tek ifadede birleştirmek veya bir koşulu tersine çevirmek.
- Kavramlar: `and`, `or`, `not`
- Soru fikri (`fill_blank`): `if yas >= 18 ___ bilet == True:` satırında iki koşulun da sağlanmasını isteyen operatörü yazma.

---

## Ünite 3: Döngüler ve Listeler (unite-03)
Bu ünitenin sonunda tekrarlayan işler döngülerle yapılabilir ve birden fazla veri listelerde tutulup işlenebilir.

### 1. Tekrar Et: while (`py-u3-l1`)
- Hedef: Koşul doğru olduğu sürece kodu tekrarlamayı ve sonsuz döngüden kaçınmayı öğrenmek.
- Kavramlar: `while`, `+=`, `-=`, sayaç
- Soru fikri (`multiple_choice`): `sayac = 0` ile başlayan ve `sayac < 3` koşuluyla dönen bir döngünün kaç kez çalışacağını bulma.

### 2. for ve range() (`py-u3-l2`)
- Hedef: Belirli sayıda tekrar yapmayı ve `range()` sınırlarını doğru okumayı öğrenmek.
- Kavramlar: `for`, `in`, `range()`
- Soru fikri (`matching`): `range(3)`, `range(1, 4)` ve `range(0, 6, 2)` ifadelerini ürettikleri sayı dizileriyle eşleştirme.

### 3. Listelerle Tanış (`py-u3-l3`)
- Hedef: Liste oluşturmayı ve elemanlara sıra numarasıyla erişmeyi öğrenmek.
- Kavramlar: `[ ]`, indeks, `liste[0]`, `liste[-1]`, `len()`
- Soru fikri (`multiple_choice`): `meyveler = ["elma", "muz", "kivi"]` listesinde `meyveler[1]` ifadesinin değerini bulma.

### 4. Listeyi Değiştir (`py-u3-l4`)
- Hedef: Listeye eleman eklemeyi, eleman silmeyi ve güncellemeyi öğrenmek.
- Kavramlar: `.append()`, `.remove()`, `.pop()`, `liste[i] = deger`
- Soru fikri (`fill_blank`): `sepet.___("süt")` satırında listenin sonuna eleman ekleyen metodu tamamlama.

### 5. Listede Gezin (`py-u3-l5`)
- Hedef: Liste elemanlarını döngüyle tek tek işleyip toplam bulmayı veya arama yapmayı öğrenmek.
- Kavramlar: `for`, `in`, `if`, `+=`, `break`
- Soru fikri (`fill_blank`): `for sayi in sayilar:` döngüsündeki `toplam ___ sayi` satırında biriktirme operatörünü yazma.

---

## Ünite 4: Fonksiyonlar ve Temel Veri Yapıları (unite-04)
Bu ünitenin sonunda kod tekrar kullanılabilir fonksiyonlara bölünebilir ve veriye uygun temel veri yapısı seçilebilir. *(Not: Çekirdek MVP sonrası zaman kalırsa eklenecek.)*

### 1. Kendi Fonksiyonun (`py-u4-l1`)
- Hedef: Fonksiyon tanımlamak ile fonksiyonu çağırmak arasındaki farkı öğrenmek.
- Kavramlar: `def`, `( )`, `:`, fonksiyon çağrısı
- Soru fikri (`fill_blank`): `___ selamla():` satırında fonksiyon tanımlayan anahtar kelimeyi yazma.

### 2. Parametreler (`py-u4-l2`)
- Hedef: Fonksiyona dışarıdan bilgi göndermeyi öğrenmek.
- Kavramlar: `def`, parametre, argüman, varsayılan değer
- Soru fikri (`multiple_choice`): `def selamla(ad):` fonksiyonu `selamla("Ece")` ile çağrıldığında ekrana ne yazılacağını bulma.

### 3. Sonucu Geri Al: return (`py-u4-l3`)
- Hedef: Fonksiyondan değer döndürmeyi ve `return` ile `print()` farkını kavramak.
- Kavramlar: `return`, `None`, `print()`
- Soru fikri (`matching`): `topla(2, 3)`, `carp(2, 3)` ve `return` içermeyen `selamla()` çağrılarını döndürdükleri `5`, `6` ve `None` değerleriyle eşleştirme.

### 4. Sözlükler (`py-u4-l4`)
- Hedef: Verileri anahtar-değer çiftleri olarak saklamayı, okumayı ve güncellemeyi öğrenmek.
- Kavramlar: `{ }`, `anahtar: deger`, `sozluk[anahtar]`, `.get()`, `.keys()`, `.values()`
- Soru fikri (`fill_blank`): `ogrenci = {"ad": "Can", "puan": 80}` için `print(ogrenci[___])` satırını `80` yazdıracak şekilde tamamlama.

### 5. Demetler ve Kümeler (`py-u4-l5`)
- Hedef: Değiştirilemeyen demetleri ve tekrarsız elemanlar tutan kümeleri listelerden ayırt etmek.
- Kavramlar: `tuple`, `( )`, `set`, `{ }`, `.add()`, `in`
- Soru fikri (`matching`): "liste", "demet", "küme" ve "sözlük" kavramlarını kısa açıklamalarıyla eşleştirme.

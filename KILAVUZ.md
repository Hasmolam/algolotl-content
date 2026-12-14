# Algolotl Ders Yazım Kılavuzu

Bu kılavuzun amacı, kim yazarsa yazsın derslerin aynı uzunlukta, aynı dilde ve aynı tonda çıkması. Okurumuz programlamaya sıfırdan başlıyor ve dersi telefonda çözüyor.

## 1. Ders uzunluğu ve akışı

* Her ders 5-8 sorudan oluşur.

* Ders 3-5 dakikada biter. Soru başına okuma ve çözme için ortalama 30-40 saniye hesapla.

* Bir ders tek bir kazanımı öğretir. İkinci bir konu araya giriyorsa dersi böl.

* Bir soruda en fazla bir yeni kavram tanıt.

* Henüz öğretilmemiş bir komutu kodda kullanma. Sıra için `MUFREDAT.md` dosyasına bak.

Sorular üç aşamada zorlaşır:

1. Giriş: Yeni kavramı tanıtır. Kod 1-2 satırdır ve cevap ipuçlarından çıkarılabilir.

2. Pekiştirme: Aynı kavramı farklı değerlerle ve biçimlerle tekrar ettirir.

3. Birleştirme: Yeni kavramı önceki derslerde öğrenilenlerle birlikte kullandırır.

| Soru sayısı | Giriş | Pekiştirme | Birleştirme | 
| ----- | ----- | ----- | ----- | 
| 5 | 2 | 2 | 1 | 
| 6 | 2 | 3 | 1 | 
| 7 | 2 | 3 | 2 | 
| 8 | 2 | 4 | 2 | 

Dersin ilk sorusu kolay olsun. Kullanıcı daha başlarken takılmamalı.

## 2. Soru tiplerinin dağılımı

Desteklenen tipler yalnızca `multiple_choice`, `fill_blank` ve `matching`.

* Her derste üç tipin her biri en az bir kez geçer.

* Aynı tipten en fazla iki soru art arda gelir.

* Bir derste en fazla iki `matching` sorusu olur.

| Soru sayısı | multiple_choice | fill_blank | matching | 
| ----- | ----- | ----- | ----- | 
| 5 | 2 | 2 | 1 | 
| 6 | 3 | 2 | 1 | 
| 7 | 3 | 3 | 1 | 
| 8 | 3 | 3 | 2 | 

### multiple_choice

Kod çıktısını tahmin ettirmek, hatayı buldurmak veya bir kavramı ilk kez tanıtmak için kullan.

* 3 ya da 4 seçenek, tek doğru cevap.

* Yanlış seçenekler gerçek bir yanılgıya dayansın. `7 // 2` için `3.5` iyi bir çeldiricidir, `100` değildir.

* "Hepsi" ve "Hiçbiri" seçeneklerini kullanma.

* Seçenek en fazla 30 karakter olsun.

### fill_blank

Söz dizimini ve komut adlarını yazdırarak öğretmek için kullan.

* Soru başına tek boşluk, `___` ile gösterilir.

* Kullanıcı klavyeyle yazmaz, `options` içindeki 3-4 parçadan birini seçer.

* Boşluğa tek bir komut, operatör veya değer gelir.

* Seçeneklerden yalnızca biri kodu istenen sonuca götürmeli.

### matching

Birbirine karışan kavramları yan yana göstermek veya kod ile çıktıyı bağlamak için kullan.

* 3 ya da 4 çift.

* Her sol öğenin tek bir karşılığı olur. İki öğe aynı sonucu vermesin.

* Her öğe en fazla 25 karakter olsun.

## 3. Dil, ton ve kod kuralları

### Hitap ve ton

* Kullanıcıya "sen" diye hitap et: "Boşluğu doldur", "Çıktıyı seç".

* Samimi ve sakin yaz. Espri yapacaksan soruyu anlamayı zorlaştırmasın.

* "Çok kolay", "Bunu herkes bilir" gibi ifadeler kullanma.

* Aynı kavrama her yerde aynı adı ver. İlk kullanımda "değişken" dediysen sonra "variable" deme.

### Soru metni (`prompt`)

* En fazla 90 karakter, tek cümle.

* Ne yapılacağını doğrudan söyle: "Bu kod ne yazdırır?"

* Olumsuz soru kökünden kaçın. Gerekiyorsa olumsuz kelimeyi büyük harfle yaz: "Hangisi ÇALIŞMAZ?"

* Kodu `prompt` içine gömme, `code` alanına yaz.

### Kod (`code`)

* En fazla 8 satır.

* Satır başına en fazla 32 karakter. Bu sınır yatay kaydırmayı önlemek için.

* Girinti 4 boşluk, sekme kullanma.

* Değişken adları kısa ve anlamlı olsun: `yas`, `puan`, `toplam`. Türkçe karakter kullanma.

* Metinlerde çift tırnak kullan.

* Ders yorum satırını anlatmıyorsa koda yorum ekleme.

* Her kodu yayına almadan önce çalıştır. `fill_blank` sorularında boşluğu cevapla doldurup çalıştır.

## 4. Açıklama (`explanation`) yazma kuralları

Açıklama, cevap verildikten sonra görünür. Doğru da yanlış da cevaplasa kullanıcının aynı metni okuyacağını düşün.

* Kısa: 1-2 cümle, en fazla 160 karakter.

* Tek fikir: Yalnızca o sorunun öğrettiği şeyi anlat.

* Örnekli: Soyut tanım yerine sorudaki kodu ve değerleri kullan.

* "Doğru!" veya "Yanlış" diye başlama, bunu arayüz zaten gösteriyor.

Örnek soru:

```
x = 7 // 2
print(x)

```

İyi açıklama:

> `//` bölümün tam kısmını verir. Bu yüzden `7 // 2` sonucu `3.5` değil, `3` olur.

Kötü açıklama:

> Tam bölme operatörü Python'da sık kullanılan aritmetik operatörlerden biridir. Ayrıca `%` kalanı verir, `/` ise ondalıklı sonuç döndürür.

Kötü olan sorudaki koda değinmiyor, genel bilgi veriyor ve tek soruda üç operatör anlatıyor.

## 5. JSON alanları

| Alan | İçerik | 
| ----- | ----- | 
| `id` | `py-u{ünite}-l{ders}-q{soru}`, örn. `py-u1-l2-q3` | 
| `type` | `multiple_choice`, `fill_blank` veya `matching` | 
| `prompt` | Soru metni | 
| `code` | Kod bloğu, kod yoksa `null` | 
| `options` | Seçenekler | 
| `answer` | Cevap | 
| `explanation` | Açıklama | 

`options` ve `answer` yapısı soru tipine göre değişir. `answer` değeri seçeneklerdeki metinle birebir aynı olmalı. Seçenekler uygulamada karıştırılabileceği için "ilk şık" gibi ifadeler kullanma.

### multiple_choice

```
{
  "id": "py-u1-l4-q2",
  "type": "multiple_choice",
  "prompt": "Bu kod ne yazdırır?",
  "code": "x = 7 // 2\nprint(x)",
  "options": ["3", "3.5", "1"],
  "answer": "3",
  "explanation": "`//` bölümün tam kısmını verir. Bu yüzden `7 // 2` sonucu `3` olur."
}

```

### fill_blank

```
{
  "id": "py-u1-l1-q3",
  "type": "fill_blank",
  "prompt": "Ekrana Merhaba yazdır.",
  "code": "___(\"Merhaba\")",
  "options": ["print", "len", "type"],
  "answer": "print",
  "explanation": "`print(\"Merhaba\")` parantez içindeki metni ekrana yazar."
}

```

### matching

`options` içinde `left` ve `right` listeleri bulunur. `answer` doğru çiftleri tutar.

```
{
  "id": "py-u1-l3-q4",
  "type": "matching",
  "prompt": "Her değeri tipiyle eşleştir.",
  "code": null,
  "options": {
    "left": ["\"5\"", "5", "5.0"],
    "right": ["float", "str", "int"]
  },
  "answer": [
    ["\"5\"", "str"],
    ["5", "int"],
    ["5.0", "float"]
  ],
  "explanation": "Tırnak içindeki `\"5\"` metindir. `5` tam sayı, noktalı `5.0` ise ondalıklı sayıdır."
}

```

## 6. Göndermeden önce kontrol listesi

* \[ \] Ders 5-8 soru ve tek bir kazanım içeriyor.

* \[ \] Üç soru tipi de en az bir kez kullanıldı.

* \[ \] Zorluk girişten birleştirmeye doğru artıyor.

* \[ \] `prompt`, `code`, seçenek ve açıklama sınırları aşılmıyor.

* \[ \] Kodlar çalıştırıldı ve cevaplar doğrulandı.

* \[ \] Her sorunun tek doğru cevabı var.

* \[ \] Dersi telefonda baştan sona çözdün ve 5 dakikayı geçmedi.

# 

### 1: (bazı tabloları şemaları ve bu dosyayı md dosyasına dönüştürmek için yapay zekadan yardım aldım

1) **15 girildiğinde:** `Teşekkürler, zamanında iade ettiniz.`  
2) **16 girildiğinde:** `2 gün boyunca yeni kitap alamazsınız.`&nbsp;  
* **30 girildiğinde:** `30 gün boyunca yeni kitap alamazsınız.`&nbsp;  
* **31 girildiğinde:** `Kütüphane sorumlusu ile görüşünüz.`

**b) 10\. günde ikinci mesajın yazdırılmamasının nedeni:** `if - elif - else` blokları yukarıdan aşağıya doğru sırayla kontrol edilir ve **koşulu sağlayan ilk blok** çalıştırıldıktan sonra diğer bloklar atlanır. 10 sayısı ilk koşul olan `gun <= 15` şartını sağladığı için ilk blok çalışır ve program `elif gun <= 30:` satırını hiç kontrol etmeden sonlanır.

&nbsp;

### 2:&nbsp;

**a) Akış Şeması (Metin Tabanlı Diyagram):**

```
      [ Başla ]
          │
          ▼
    / sicaklik gir /
          │
          ▼
  < sicaklik < 190 ? > ── Evet ──► / "Isıtılıyor, bekleyiniz." / ──┐
          │ Hayır                                                  │
          ▼                                                        │
  < sicaklik <= 220 ? > ── Evet ──► / "Baskı başlatıldı." / ───────┤
          │ Hayır                                                  │
          ▼                                                        │
 / "Aşırı ısınma! Yazıcı durduruldu." / ───────────────────────────┤
                                                                   ▼
                                                      / "Kontrol tamamlandı." /
                                                                   │
                                                                   ▼
                                                               ( Bitir )
```

**b) "Kontrol tamamlandı." mesajı tüm sıcaklık değerlerinde yazdırılır**

&nbsp;

### &nbsp;3:&nbsp;

**a) (1):** `or`**(2):** `elif`**(3):** `==`**(4):** `else:`

**b) (1) numaralı boşluğa `and` yazılması durumu:** Bir kişinin aynı anda hem 6 yaşından küçük **hem de** 65 yaş ve üzeri olması imkânsızdır. Bu yüzden `if` koşulu hiçbir zaman `True` (Doğru) değerini üretmez.

* **Örnek girdi:** Yaşı `4` olan ve öğrenci kartı olmayan (`"H"`) bir çocuk girildiğinde ücretsiz binmesi gerekirken `if` bloğuna giremeyeceği için `else` bloğu çalışır ve yanlış olarak **20 TL** ücret hesaplanır.

&nbsp;

### 4:

**a) Python Programı:**

```py
ort = float(input("Ortalama?: "))
dvm = int(input("Devamsızlık?:"))

if dvm > 5:
    print("Belge verilmez")
elif ort >= 85:
    print("Takdir Belgesi")
elif ort >= 70:
    print("Teşekkür Belgesi")
else:
    print("Belge verilmez")
```

**b) Örnek Çıktılar:**

* Ortalama `85`, devamsızlık `6`: **`Belge verilmez`** *(Devamsızlık 5 günü geçtiği için)*  
* Ortalama `70`, devamsızlık `5`: **`Teşekkür Belgesi`** *(5 günü "geçmediği" ve ortalama 70 ve üzeri olduğu için)*

---

### &nbsp;5:&nbsp;

**a) Hata Analiz Tablosu:**

| Satır No | Hatanın Nedeni | Satırın Doğru Yazımı |
| :---: | :---- | :---- |
| **1** | `input()` metin (`str`) döndürür, sayısal karşılaştırma için `int` veya `float`'a çevrilmelidir. | `sicaklik = int(input("Sera sıcaklığı: "))` |
| **2** | `if` koşulunun sonunda iki nokta (`:`) eksiktir. | `if sicaklik < 18:` |
| **4** | Küçük eşittir operatörü `=<` değil `<=` şeklinde yazılır. | `elif sicaklik <= 28:` |
| **6** | `else` anahtar kelimesi yanına koşul almaz. (Koşul yazılacaksa `elif` kullanılmalıdır.) | `else:` *(veya `elif sicaklik > 28:`)* |
| **7** | `print` satırı `else` bloğunun içinde olması için girintili (boşluklu) yazılmalıdır. | `&nbsp;&nbsp;&nbsp;&nbsp;print("Havalandırma açıldı.")` |

**b) 28 değeri girildiğinde çıktı:** Hatalar düzeltildikten sonra 28 değeri `sicaklik <= 28` koşulunu sağladığı için ekrana **`Sıcaklık ideal.`** yazılır.

&nbsp;

### &nbsp;6:&nbsp;

**a) Öğrenci Değerlendirmeleri:**

* **Elif (`"E"`, 65, `"E"`):** `True` *(Veli izni var `True` AND (65\>=70 `False` OR kulüp üyesi `True`) \-\> `True and True = True`)*  
* **Mert (`"H"`, 90, `"E"`):** `False` *(Veli izni yok `False` olduğu için `and` operatörü sonucu doğrudan `False` yapar)*  
* **Zeynep (`"E"`, 70, `"H"`):** `True` *(Veli izni var `True` AND (70\>=70 `True` OR kulüp üyesi `False`) \-\> `True and True = True`)*  
* **Can (`"E"`, 69, `"H"`):** `False` *(Veli izni var `True` AND (69\>=70 `False` OR kulüp üyesi `False`) \-\> `True and False = False`)*

**b) Parantezler kaldırıldığında sonucu değişen öğrenci:**

* **Değişen Öğrenci:** **Mert**  
* **Nedeni:** İşlem önceliğine göre **`and` operatörü `or` operatöründen önce çalışır**. Parantezler kaldırıldığında ifade şu şekle dönüşür: `(veli_izni == "E" and ortalama >= 70) or kulup_uyesi == "E"`. Mert'in veli izni `"H"` olduğu için sol taraf `False` çıkar; ancak Mert kulüp üyesi (`"E"`) olduğu için `False or True` işlemi **`True`** sonucunu verir.

---

### 7:&nbsp;

**a) Çıktılar:**

| Girdi | Program A Çıktısı | Program B Çıktısı |
| :---: | :---- | :---- |
| **32** | `Bol su için.`<br>`Tişört yeterli.`<br>`Ceket alın.` | `Bol su için.` |
| **22** | `Tişört yeterli.`<br>`Ceket alın.` | `Tişört yeterli.` |
| **5** | `Mont giyin.` | `Mont giyin.` |

**b) Doğru program ve nedeni:**

* Görevi doğru yerine getiren **Program B**'dir.  
* **Nedeni:** Program A'da birbirinden bağımsız `if` blokları kullanıldığı için her koşul ayrı ayrı test edilir ve sağlanan tüm koşulların çıktıları ekrana yazılır. Program B'de ise `if - elif - else` zinciri kullanıldığı için sağlanan ilk koşul çalışır ve diğer koşullara bakılmaz.

### &nbsp;8:&nbsp;

**a) Python Programı:(10.satırda yapay zekadan yardım almak zorunda kaldım)**

```py
abone_turu = input("Abone türü (M/T): ")
tuketim = float(input("Aylık tüketim (kWh): "))

if (abone_turu != "M" and abone_turu != "T") or tuketim < 0:
    print("Hatalı giriş")
else:
    if abone_turu == "M":
        if tuketim <= 240:
            fatura = tuketim * 2
        else:
            fatura = (240 * 2) + ((tuketim - 240) * 3)
    else:
        fatura = tuketim * 4

    print("Fatura tutarı:", fatura, "TL")
    if fatura > 1000:
        print("Tasarruf önerilerimizi inceleyiniz.")
```

**b) 300 kWh Mesken Abonesi Hesabı:**

* İlk 240 kWh için: $240 \times 2 = 480\text{ TL}$
* Kalan $(300-240)=60$ kWh için: $60 \times 3 = 180\text{ TL}$
* **Toplam:** $480 + 180 = \mathbf{660\text{ TL}}$

**c) 900 TL sonucundaki mantık hatası:** Öğrenci kademeli hesaplama yapmak yerine, tüketim 240 kWh'i aştığı için **tüm tüketimi (300 kWh) 3 TL ile çarpmıştır** ($300 \times 3 = 900\text{ TL}$).

### &nbsp;9:

**a) İki farklı hatayı ortaya çıkaran örnekler:**

1. **Örnek 1 (Disiplin cezası hatası):** `ortalama = 90`, `ceza = "E"`, `dev = 0`  
   * *Program çıktısı:* `Yarım burs` (Çünkü ilk koşulda `or` yerine `and` kullanılmış, iki şartın birden sağlanmasını bekliyor.)  
   * *Olması gereken:* `Burs verilemez.`  
2. **Örnek 2 (Sıralama hatası):** `ortalama = 90`, `ceza = "H"`, `dev = 0`  
   * *Program çıktısı:* `Yarım burs` (Çünkü `ort >= 70` koşulu `ort >= 85` koşulundan önce yazılmış.)  
   * *Olması gereken:* `Tam burs`

**b) "Tam burs" mesajının hiçbir zaman yazılamamasının nedeni**  85 ve üzerindeki her sayı aynı zamanda 70 ve üzerindedir. Kodda `elif ort >= 70:` şartı daha üstte yer aldığı için 85'ten büyük ortalamalar da bu şartı sağlar, `"Yarım burs"` yazdırır ve alttaki `elif ort >= 85:` satırına asla ulaşılamaz.

**c) Düzeltilmiş Python Programı:**

```py
ort = float(input("Ortalama: "))
ceza = input("Disiplin cezası var mı? (E/H): ")
dev = int(input("Özürsüz devamsızlık (gün): "))

if ceza == "E" or dev > 10:
    print("Burs verilemez.")
elif ort >= 85:
    print("Tam burs")
elif ort >= 70:
    print("Yarım burs")
else:
    print("Burs verilemez.")
```

&nbsp;

### 10:

**a) İç içe `if` olmadan yeniden yazılmış hali:(saat şartı için yapay zekadan yardım aldım)**

```py
plaka_kayitli = input("Plaka kayıtlı mı? (E/H): ")
saat = int(input("Saat (0-23): "))
bos_yer = int(input("Boş yer sayısı: "))

if plaka_kayitli != "E":
    print("Giriş izniniz yok.")
elif saat < 7 or saat >= 19:
    print("Otopark kapalı.")
elif bos_yer <= 0:
    print("Otopark dolu.")
else:
    print("Bariyer açıldı.")
```

**b) Test Tablosu:**

| `plaka_kayitli` | `saat` | `bos_yer` | Beklenen Çıktı |
| :---: | :---: | :---: | :---- |
| `"H"` | `10` | `5` | `Giriş izniniz yok.` |
| `"E"` | `6` | `5` | `Otopark kapalı.` |
| `"E"` | `19` | `5` | `Otopark kapalı.` *(Sınır değer)* |
| `"E"` | `7` | `0` | `Otopark dolu.` *(Sınır değer)* |
| `"E"` | `7` | `3` | `Bariyer açıldı.` *(Sınır değer)* |

**c) Yeni kuralın eklenmesi:** (a) şıkkındaki ilk `if` satırı şu şekilde güncellenmelidir:

```py
if plaka_kayitli != "E" and saat < 17:
    print("Giriş izniniz yok.")
```

### &nbsp;11:&nbsp;

**a) Python Programı:**

```py
ay = int(input("Ay numarası (1-12): "))
yil = int(input("Yıl: "))

if ay < 1 or ay > 12:
    print("Geçersiz ay")
elif ay in [4, 6, 9, 11]: 
    print("30 gün")
elif ay == 2:
    if (yil % 4 == 0 and yil % 100 != 0) or (yil % 400 == 0):
        print("29 gün")
    else:
        print("28 gün")
else:
    print("31 gün")
```

**b) Örnek Çıktılar:**

* **2 / 2024:** `29 gün` *(4'e bölünür, 100'e bölünmez \-\> Artık yıl)*  
* **2 / 1900:** `28 gün` *(100'e bölünür ama 400'e bölünmez \-\> Artık yıl değil)*  
* **2 / 2000:** `29 gün` *(400'e bölünür \-\> Artık yıl)*  
* **13 / 2026:** `Geçersiz ay`

**c) Yalnızca `yil % 4 == 0` kullanılması durumu:** **`2 / 1900`** girdisinde yanlış sonuç (29 gün) verir. Çünkü 1900 sayısı 4'e tam bölünür ancak 100'ün katı olup 400'e tam bölünemediği için aslında artık yıl **değildir**.

### 12:&nbsp;

**a) Adım Adım Ücret Hesabı:**

* **(3 kg, 80 km, E):**  
  * Başlangıç: `40` \-\> Hızlı teslimat (+25): `65` \-\> **Çıktı:** `Kargo ücreti: 65 TL`  
* **(10 kg, 300 km, H):**  
  * Başlangıç: `40` \-\> Ağırlık \> 5 (`(10-5)*8 = +40`): `80` \-\> Mesafe \> 100 (+30): `110` \-\> **Çıktı:** `Kargo ücreti: 110 TL`  
* **(25 kg, 600 km, E):**  
  * Başlangıç: `40` \-\> Ağırlık \> 5 (`(25-5)*8 = +160`): `200` \-\> Ağırlık \> 20 (+50): `250` \-\> Mesafe \> 500 (`*2`): `500` \-\> Hızlı teslimat şartı (`mesafe <= 500`) sağlanmaz \-\> **Çıktı:** `Kargo ücreti: 500 TL`

**b) 80 TL sonucunu veren iki örnek:**

* **5 kg ve altı örnek:** `(3 kg, 50 km, H)` \-\> Başlangıç: 40 \+ ... *(Durum düzeltme: 40 başlangıç, mesafe \> 100 ise \+30 \= 70, hızlı teslimat \+25 \= 95\. 80 TL için:)* **`(5 kg, 600 km, H)`** \-\> Başlangıç `40` \* 2 (`mesafe > 500`) \= **`80 TL`**  
* **5 kg'dan ağır örnek:** **`(10 kg, 80 km, H)`** \-\> Başlangıç `40` \+ `(10 - 5) * 8 = 40` \-\> **`80 TL`**

**c) `elif mesafe > 100:` yerine `if mesafe > 100:` yazılması:**

* **Değişen gönderi:** **`(25 kg, 600 km, E)`**  
* **Yeni ücret:** **`530 TL`**  
* **Nedeni:** `elif` yerine `if` yapıldığında, 600 sayısı hem 500'den hem de 100'den büyük olduğu için her iki blok da çalışır. `500 TL`'nin üzerine fazladan `+30 TL` daha eklenir.

13:

**a) Karar Tablosu:**

| Nem (%) | Yağmur | Saat | Sıcaklık (°C) | Karar / Ekran Çıktısı |
| :---: | :---: | :---: | :---: | :---- |
| `< 10` | Fark etmez | Fark etmez | `>= 30` | `Sulama başladı: 20 dakika` *(K5)* |
| `< 10` | Fark etmez | Fark etmez | `< 30` | `Sulama başladı: 10 dakika` *(K5)* |
| `>= 30` | Fark etmez | Fark etmez | Fark etmez | `Sulama gerekmiyor.` *(K1)* |
| `10 - 29` | `"E"` | Fark etmez | Fark etmez | `Yağmur bekleniyor, sulama iptal.` *(K2)* |
| `10 - 29` | `"H"` | `11 - 15` | Fark etmez | `Sulama ertelendi.` *(K3)* |
| `10 - 29` | `"H"` | `< 11` veya `>= 16` | `>= 30` | `Sulama başladı: 20 dakika` *(K4)* |
| `10 - 29` | `"H"` | `< 11` veya `>= 16` | `< 30` | `Sulama başladı: 10 dakika` *(K4)* |

**b) Python Programı:**

```py
nem = float(input("Toprak nemi (%): "))
sicaklik = float(input("Hava sıcaklığı (°C): "))
yagmur = input("Yağmur beklentisi var mı? (E/H): ")
saat = int(input("Saat (0-23): "))

if nem >= 30:
    print("Sulama gerekmiyor.")
elif nem < 10:
    sure = 20 if sicaklik >= 30 else 10
    print(f"Sulama başladı: {sure} dakika")
elif yagmur == "E":
    print("Yağmur bekleniyor, sulama iptal.")
elif 11 <= saat < 16:
    print("Sulama ertelendi.")
else:
    sure = 20 if sicaklik >= 30 else 10
    print(f"Sulama başladı: {sure} dakika")
```

**c) Örnek Çıktılar:**

* `(nem 8, sıcaklık 33, yağmur E, saat 13)`: **`Sulama başladı: 20 dakika`** *(K5 acil durumu devreye girer)*  
* `(nem 25, sıcaklık 20, yağmur H, saat 11)`: **`Sulama ertelendi.`** *(K3 kuralı devreye girer)*

**d) K5 kuralının çıkarılmasının etkileri:**

* **Su tasarrufu açısından:** Öğle saatlerindeki buharlaşma ve yağmur öncesi sulama önlendiği için kısa vadede su tasarrufu artar.  
* **Bitki sağlığı açısından:** Nem kritik eşiğin (%10) altına düştüğünde bitkiler kuruma ve solma tehlikesi yaşar. Özellikle hava sıcaklığının yüksek olduğu veya yağmurun geciktiği durumlarda bitkiler kalıcı zarar görebilir.
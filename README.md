# BIL207 Sayısal Mantık Tasarımı — Proje 5: Ürün Tartımında Tolerans Denetimi

**İstanbul Kent Üniversitesi / Bilgisayar Mühendisliği Bölümü**  

### Grup Üyeleri
* **Nariya Norpulat** — `250702003`
* **Neslihan Kaplan** — `2507020071`
* **Meryem Cevahiroğlu** — `2507020080`
* **Rahime Aksoy** — `2507020081`
* **Makbal Tastanbekova** — `2507020025`

**CircuitVerse Canlı Devre Simülatörü:** [Devreyi CircuitVerse Üzerinde Aç](https://circuitverse.org/users/499715/projects/5-proje-urun-tartiminda-tolerans-denetimi/simulator/embed)

---

## 1. Problem Analizi ve Değişken Tanımları

Bu projede, bir terazinin 0–3 aralığındaki 2-bitlik ölçüm kademesi ile 0–3 aralığındaki 2-bitlik hedef kademesini karşılaştıran kombinasyonel bir **2-bitlik sayısal karşılaştırıcı (digital comparator)** devresi tasarlanmıştır. Devrenin 4 girişi ($2^4 = 16$ olası durum) ve 2 çıkışı bulunmaktadır.

### Giriş Değişkenleri (4 Bit)
* **$A$ (Ölçümün 2 ağırlıklı biti):** Ölçüm değerinin en anlamlı biti ($2^1$ ağırlıklı)
* **$B$ (Ölçümün 1 ağırlıklı biti):** Ölçüm değerinin en anlamsız biti ($2^0$ ağırlıklı)
* **$C$ (Hedefin 2 ağırlıklı biti):** Hedef değerinin en anlamlı biti ($2^1$ ağırlıklı)
* **$D$ (Hedefin 1 ağırlıklı biti):** Hedef değerinin en anlamsız biti ($2^0$ ağırlıklı)

**Sayısal Değer Hesabı:**
$$\text{Ölçüm } (AB)_2 = A \cdot 2^1 + B \cdot 2^0 = 2A + B$$
$$\text{Hedef } (CD)_2 = C \cdot 2^1 + D \cdot 2^0 = 2C + D$$

### Çıkış Değişkenleri ve Çalışma Koşulları (2 Bit)
* **$Y_1$ ($F_1$ — Hedefin Altında):** Ölçüm kademesi hedef kademesinden küçükse ($AB < CD$) çıkış **`1`**, diğer durumlarda **`0`** olur.
* **$Y_2$ ($F_2$ — Hedefin Üstünde):** Ölçüm kademesi hedef kademesinden büyükse ($AB > CD$) çıkış **`1`**, diğer durumlarda **`0`** olur.
* **Eşitlik Durumu ($AB = CD$):** İki ışık da sönüktür ($Y_1 = 0, Y_2 = 0$).

---

## 2. Doğruluk Tablosu (16 Satır)

Dört girişin tüm birleşimlerine (m<sub>0</sub>–m<sub>15</sub>) karşılık gelen ölçüm, hedef, karşılaştırma ve çıkış değerleri aşağıda verilmiştir:

| Satır (m) | A | B | C | D | Ölçüm (AB) | Hedef (CD) | Ölçüm Karşılaştırma | Y<sub>1</sub> (Hedefin Altında) | Y<sub>2</sub> (Hedefin Üstünde) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| m<sub>0</sub> | 0 | 0 | 0 | 0 | 0 | 0 | 0 = 0 | 0 | 0 |
| m<sub>1</sub> | 0 | 0 | 0 | 1 | 0 | 1 | 0 < 1 | **1** | 0 |
| m<sub>2</sub> | 0 | 0 | 1 | 0 | 0 | 2 | 0 < 2 | **1** | 0 |
| m<sub>3</sub> | 0 | 0 | 1 | 1 | 0 | 3 | 0 < 3 | **1** | 0 |
| m<sub>4</sub> | 0 | 1 | 0 | 0 | 1 | 0 | 1 > 0 | 0 | **1** |
| m<sub>5</sub> | 0 | 1 | 0 | 1 | 1 | 1 | 1 = 1 | 0 | 0 |
| m<sub>6</sub> | 0 | 1 | 1 | 0 | 1 | 2 | 1 < 2 | **1** | 0 |
| m<sub>7</sub> | 0 | 1 | 1 | 1 | 1 | 3 | 1 < 3 | **1** | 0 |
| m<sub>8</sub> | 1 | 0 | 0 | 0 | 2 | 0 | 2 > 0 | 0 | **1** |
| m<sub>9</sub> | 1 | 0 | 0 | 1 | 2 | 1 | 2 > 1 | 0 | **1** |
| m<sub>10</sub> | 1 | 0 | 1 | 0 | 2 | 2 | 2 = 2 | 0 | 0 |
| m<sub>11</sub> | 1 | 0 | 1 | 1 | 2 | 3 | 2 < 3 | **1** | 0 |
| m<sub>12</sub> | 1 | 1 | 0 | 0 | 3 | 0 | 3 > 0 | 0 | **1** |
| m<sub>13</sub> | 1 | 1 | 0 | 1 | 3 | 1 | 3 > 1 | 0 | **1** |
| m<sub>14</sub> | 1 | 1 | 1 | 0 | 3 | 2 | 3 > 2 | 0 | **1** |
| m<sub>15</sub> | 1 | 1 | 1 | 1 | 3 | 3 | 3 = 3 | 0 | 0 |

---

## 3. Sadeleştirilmemiş Boolean Denklemleri (SOP)

Doğruluk tablosunda her bir çıkışın `1` olduğu satırlara karşılık gelen mintermlerin (çarpım terimlerinin) toplamı (Sum of Products):

* **$Y_1$ (Hedefin Altında) için `1` olan satırlar:** $m_1, m_2, m_3, m_6, m_7, m_{11}$
  $$Y_1 = A'B'C'D + A'B'CD' + A'B'CD + A'BCD' + A'BCD + AB'CD$$

* **$Y_2$ (Hedefin Üstünde) için `1` olan satırlar:** $m_4, m_8, m_9, m_{12}, m_{13}, m_{14}$
  $$Y_2 = A'BC'D' + AB'C'D' + AB'C'D + ABC'D' + ABC'D + ABCD'$$

---

## 4. Karnaugh Haritaları ve Denklemlerin Sadeleştirilmesi

### A) F1 Çıkışı (Hedefin Altında) Karnaugh Haritası
Doğruluk tablosuna göre F1 çıkışının 1 olduğu durumlar (m1, m2, m3, m6, m7, m11) haritaya yerleştirilmiş ve gruplandırılmıştır:

* 🟦 **1. Grup (Dörtlü Grup):** m2, m3, m6, m7 ➔ **A'C**
* 🟩 **2. Grup (İkili Grup):** m1, m3 ➔ **A'B'D**
* 🟨 **3. Grup (İkili Grup - Üst/Alt Katlama):** m3, m11 ➔ **B'CD**

| AB \ CD | 00 | 01 | 11 | 10 |
| :---: | :---: | :---: | :---: | :---: |
| **00** | 0 | **1** 🟩 | **1** 🟦🟩🟨 | **1** 🟦 |
| **01** | 0 | 0 | **1** 🟦 | **1** 🟦 |
| **11** | 0 | 0 | 0 | 0 |
| **10** | 0 | 0 | **1** 🟨 | 0 |

**Sadeleştirilmiş F1 Denklemi:**
> **F1 = A'C + A'B'D + B'CD**

---

### B) F2 Çıkışı (Hedefin Üstünde) Karnaugh Haritası
Doğruluk tablosuna göre F2 çıkışının 1 olduğu durumlar (m4, m8, m9, m12, m13, m14) haritaya yerleştirilmiş ve gruplandırılmıştır:

* 🟦 **1. Grup (Dörtlü Grup):** m8, m9, m12, m13 ➔ **AC'**
* 🟩 **2. Grup (İkili Grup):** m4, m12 ➔ **BC'D'**
* 🟪 **3. Grup (İkili Grup - Sol/Sağ Katlama):** m12, m14 ➔ **ABD'**

| AB \ CD | 00 | 01 | 11 | 10 |
| :---: | :---: | :---: | :---: | :---: |
| **00** | 0 | 0 | 0 | 0 |
| **01** | **1** 🟩 | 0 | 0 | 0 |
| **11** | **1** 🟦🟩🟪 | **1** 🟦 | 0 | **1** 🟪 |
| **10** | **1** 🟦 | **1** 🟦 | 0 | 0 |

**Sadeleştirilmiş F2 Denklemi:**
> **F2 = AC' + BC'D' + ABD'**

---

## 5. CircuitVerse Devre Tasarımı

Sadeleştirilen $Y_1$ ($F_1$) ve $Y_2$ ($F_2$) Boolean denklemleri CircuitVerse platformunda tek bir kombinasyonel devre üzerinde `NOT`, `AND` ve `OR` mantık kapıları kullanılarak gerçekleştirilmiştir:

![CircuitVerse Devre Şeması](images/circuitverse_devre.png)

* **Canlı Simülasyon Bağlantısı:** [https://circuitverse.org/users/499715/projects/5-proje-urun-tartiminda-tolerans-denetimi/simulator/embed](https://circuitverse.org/users/499715/projects/5-proje-urun-tartiminda-tolerans-denetimi/simulator/embed)

---

## 6. Genel Çözüm Özeti (Görsel Rapor)

Aşağıdaki görsel raporda doğruluk tablosundan elde edilen ham Boolean denklemleri, Karnaugh haritası gruplandırmaları ve sadeleştirilmiş nihai denklemler toplu olarak özetlenmiştir:

![Boolean Denklemleri ve Karnaugh Haritaları Çözüm Raporu](images/cozum_ozeti.png)

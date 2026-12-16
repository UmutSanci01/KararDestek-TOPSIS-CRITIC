# 🚗 Araç Seçimi Karar Destek Sistemi

Bu proje, Çok Kriterli Karar Verme (ÇKKV) yöntemlerini kullanarak farklı araç alternatiflerini değerlendirmek ve en uygun aracı belirlemek amacıyla geliştirilmiştir.

Projede araçlar belirlenen teknik ve ekonomik kriterlere göre karşılaştırılır. TOPSIS yöntemiyle alternatifler sıralanarak karar verme sürecine yardımcı olunur.

## 🎯 Projenin Amacı

Araç satın alma sürecinde birden fazla kriteri aynı anda değerlendirerek kullanıcıya sistematik ve matematiksel temelli bir karar desteği sunmak.

## 🧮 Kullanılan Yöntemler

### 1. CRITIC (Criteria Importance Through Intercriteria Correlation)

CRITIC yöntemi, değerlendirme kriterlerinin objektif önem ağırlıklarını belirlemek için kullanılan çok kriterli karar verme yöntemidir.

- Kriterlerin standart sapmalarını değerlendirir.
- Kriterler arasındaki korelasyon ilişkilerini dikkate alır.
- Kriterlerin bilgi miktarına göre ağırlıklarını hesaplar.

### 2. TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)

TOPSIS yöntemi, alternatifleri pozitif ve negatif ideal çözümlere olan uzaklıklarına göre değerlendirir.

- Karar matrisi oluşturulur.
- Karar matrisi normalize edilir.
- Ağırlıklı normalize matris hesaplanır.
- Pozitif ve negatif ideal çözümler belirlenir.
- Alternatiflerin ideal çözümlere uzaklıkları hesaplanır.
- Bağıl yakınlık değerleri elde edilir.
- Araçlar en iyi alternatiften en kötü alternatife doğru sıralanır.

## 📊 Değerlendirme Kriterleri

Projede kullanılan araç değerlendirme kriterleri:

| Kriter | Açıklama | Tür |
|---|---|---|
| Motor HP | Motor beygir gücü | Fayda |
| Yakıt Türü | Kullanılan yakıt türü | Kodlama bilgisine bağlı |
| Yakıt Tüketimi | Yakıt tüketim miktarı | Maliyet |
| Güvenlik | Güvenlik puanı | Fayda |
| Fiyat | Araç fiyatı | Maliyet |
| Bagaj | Bagaj hacmi | Fayda |
| 0-100 | 0-100 km/s hızlanma süresi | Maliyet |

## 🚘 Araç Alternatifleri

Sistemde 10 farklı araç alternatifi bulunmaktadır:

- M1
- M2
- M3
- M4
- M5
- M6
- M7
- M8
- M9
- M10

Her araç, belirlenen değerlendirme kriterlerine göre karşılaştırılır.

## ⚙️ Sistemin Çalışma Mantığı

1. Araç alternatifleri belirlenir.
2. Değerlendirme kriterleri oluşturulur.
3. Araçlara ait veriler karar matrisine aktarılır.
4. Kriter ağırlıkları belirlenir.
5. TOPSIS yöntemi uygulanır.
6. Pozitif ve negatif ideal çözümler hesaplanır.
7. Alternatiflerin ideal çözümlere uzaklıkları bulunur.
8. Bağıl yakınlık değerlerine göre araçlar sıralanır.

## 🏆 Sonuç

Sistem, birden fazla kriteri dikkate alarak araç alternatiflerinin karşılaştırılmasını ve en uygun seçeneğin belirlenmesini amaçlamaktadır.

CRITIC ve TOPSIS yöntemlerinin birlikte kullanılması durumunda kriter ağırlıkları objektif olarak hesaplanabilir ve alternatifler bu ağırlıklara göre sıralanabilir.

## 🛠️ Kullanılan Teknolojiler

- Excel
- TOPSIS
- CRITIC

## 📌 Proje Hakkında

Bu proje, çok kriterli karar verme yöntemlerinin araç seçimi problemine uygulanmasını göstermek amacıyla geliştirilmiştir.

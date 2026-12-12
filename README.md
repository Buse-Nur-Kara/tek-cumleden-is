# Tek cümleden iş

[![15 saniyelik tanıtım videosu](tanitim.gif)](tanitim.mp4)

**[Sesli videoyu izle (15 saniye)](tanitim.mp4)**

### Videodaki rakamlar
| | Süre | Nasıl bulundu? |
|---|---|---|
| Yapay zekâyla | 294 saniye | Ölçüm: fikrin seçilmesinden ilk sürümün GitHub'da yayınlanmasına kadar. Tasarım ve test dahil. |
| Elle | 7.822 saniye | Hesap: 26.074 karakter, dakikada 200 vuruş. Yalnızca yazma süresi; düşünme, tasarım ve test hariç. |

Video ve müziği de Claude Code ile kodla üretildi.

Tek cümlelik bir iş fikrini yapay zekâyla markaya, fiyat listesine, web sitesi taslağına ve dört haftalık plana çeviren web uygulaması.

Örnek: "Kadıköy'de kahveci açacağım" yazılır, iş ekranda adım adım kurulur.

## Özellikler
- **Canlı kurulum:** Cevap geldikçe bölümler oluşur, dükkânın kepengi açılır ve sayfa markanın renklerine bürünür.
- **Marka:** İsim, slogan, logo ve okunabilirliği programca denetlenen renkler.
- **Başabaş hesabı:** Günde kaç müşteriyle kâra geçileceğini gösterir. Fiyat, kira ve giderler değiştirilebilir.
- **Düzenleme:** "Daha lüks olsun" gibi bir istekle iş yeniden düzenlenir, önceki sürüme dönülebilir.

## Nasıl çalışır?
1. Yapay zekâ cevabı satır satır JSON olarak verir.
2. Program her satırı denetler ve ekrana yerleştirir.
3. Kâr ve başabaş hesabını yapay zekâ değil program yapar.

Yapay zekâdan gelen metinler sayfaya kod olarak değil, düz yazı olarak eklenir.

## Çalıştırma
`index.html` tarayıcıda açıldığında örnek iş ve hesaplayıcı çalışır. Yeni iş kurma özelliği, sayfa Claude üzerinde yapay zekâ izniyle (`sample`) yayınlandığında çalışır. Depoda API anahtarı yoktur.

## Sınırlar
Fiyat ve giderler yapay zekânın varsayımıdır, yatırım kararı için tek başına kullanılmamalıdır. Vergi hesaba dahil değildir. İsim kullanılmadan önce marka tescili kontrol edilmelidir.

## Yapay zekâ destekli geliştirme
- **Araç:** Kod, tasarım ve dokümantasyon **Claude Code** ile üretildi. Uygulama da çalışırken Claude'u kullanır.
- **Bağlam:** Yönetim Bilişim Sistemleri eğitimi kapsamında hazırlanan portföy çalışması.

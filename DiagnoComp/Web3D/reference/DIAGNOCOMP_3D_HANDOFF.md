# DiagnoComp — kompyuterni 3D gavdalantirish

Yangi chat uchun loyiha holati · 2026-12-13

## Maqsad va joriy holat

DiagnoComp turli Windows kompyuterlarida o‘rnatilgan fizik komponentlarni aniqlab, korpusning tashqi va ichki ko‘rinishini haqiqiy yig‘ilmaga imkon qadar yaqin ko‘rsatishi kerak. Ushbu suhbatda diqqat diagnostika maslahatlaridan komponentning shakli, soni, yo‘nalishi va o‘rnatilgan joyiga ko‘chirildi. Muhokama natijasi — talablar va dizayn taklifi. Ushbu suhbatda 3D modul kodi, tayyor modellar yoki apparatda o‘tkazilgan testlar taqdim etilmadi.

## Asosiy qaror

Har bir detal uchun uch savolga alohida javob saqlanadi: **nima o‘rnatilgan, tashqi shakli qanday, qayerga va qanday yo‘nalishda mahkamlangan?** Masalan, GPU chipining nomi ma’lum bo‘lishi mumkin, lekin kartaning ishlab chiqaruvchi varianti, ventilyatorlari soni va tik yoki yotiq o‘rnatilgani mustaqil aniqlanadi.

Geometriyani **aniq model**, **form-faktor bo‘yicha** yoki **sxematik** deb belgilash taklif qilindi. Joylashuv uchun dalil manbasini saqlash kerak: qurilmadan o‘qilgan ma’lumot, aynan shu plata yoki korpusning hujjati, foydalanuvchi tasdig‘i. Qo‘llanmadagi montaj varianti o‘rnatish mumkinligini ko‘rsatadi. Amaldagi yig‘ilishni tasdiqlash uchun alohida dalil kerak.

## 10 ta namunaviy korpus

Foydalanuvchining taklifi — sodda ofis kompyuteridan ko‘p komponentli ish stansiyasigacha 10 ta toifa. Quyidagi nomlar ishchi katalog uchun taklif. Ma’lum haqiqiy korpus birinchi tanlov. Korpus noma’lum bo‘lsa, unumdorlik boshlang‘ich variantni beradi, plata formati, detallar soni, o‘lchamlari va ular orasidagi bo‘shliq yakuniy tanlovni belgilaydi.

| № | Korpus | Tanlashga asos |
|---|---|---|
| 01 | Basic Desktop | Sodda ofis tizimi, integratsiyalashgan grafika |
| 02 | Compact Office | Ingichka shassi, past profilli karta uchun joy |
| 03 | Mini Tower | Ixcham plata va bitta kichik diskret karta |
| 04 | Standard Mid Tower | Odatdagi to‘liq balandlikdagi GPU bilan universal desktop |
| 05 | Airflow Mid Tower | Old paneldan havo kiradigan namunaviy konfiguratsiya |
| 06 | Performance Tower | Uzun yoki qalin GPU, baland sovitgich uchun bo‘shliq |
| 07 | High-End Tower | Yirik GPU bilan qo‘shimcha kartalar birga joylashadi |
| 08 | Full Tower | Katta plata, qo‘shimcha slotlar yoki ko‘p disk uyasi |
| 09 | Multi-GPU Workstation | Bir nechta yirik fizik kartaning qalinligi va oralig‘i keng shassi talab qiladi |
| 10 | Flagship Workstation | Katta plata, bir nechta tezlatkich, disklar va sovitish birgalikda katta joy talab qiladi |

Mini PC, All-in-One, noutbuk va rack server uchun o‘z shassi shakli qo‘llanadi. Masalan, ikki CPU topilishi avtomatik ravishda 10-toifadagi tower tanlanishiga olib kelmaydi. Qurilma turi ham noma’lum bo‘lsa, komponentlarni vaqtincha korpussiz sxemada ko‘rsatish mumkin.

## Noutbukning yaxlit 3D modeli

Noutbuk yaxlit tashqi model sifatida ko‘rsatiladi. Katalogda aniqlangan korpus variantiga mos geometriya bo‘lsa, shu model ishlatiladi. Aniq model noma’lum yoki uning geometriyasi katalogda yo‘q bo‘lsa, mavjud konfiguratsiyaga eng yaqin yaxlit 3D noutbuk yasaladi.

Avval ma’lum fizik belgilar — korpus turi, ichki ekran diagonali va tomonlar nisbati — asosida shablon tanlanadi. O‘lchamlar mavjud bo‘lsa, korpus va ekran proporsiyalari ularga moslanadi. CPU va GPU sinfi fizik belgilari birdek mos shablonlar orasidan tanlashga yordam beradi. RAM yoki SSD sig‘imi korpus shaklini belgilamaydi. Portlar joyi, logotip, RGB va ventilyatsiya panjaralari faqat tegishli tashqi detal tasdiqlanganda kiritiladi.

Yaqinlashtirilgan tasvir **«Konfiguratsiyaga mos taxminiy 3D model»** deb belgilanadi. Qurilmadan o‘qilgan haqiqiy konfiguratsiya yon panelda ko‘rsatiladi.

## 3D yig‘ish qoidalari

| Detal | Fizik ko‘rinish va joylashtirish |
|---|---|
| Korpus va ona plata | Shassi ichidagi plata tayanchlari va orqa portlar tekisligi asos qilib olinadi. Aniq plata sxemasi soket, DIMM, PCIe va M.2 joylarini belgilaydi. Faqat ATX formati ma’lum bo‘lsa, plata konturi namunaviy bo‘ladi. |
| CPU va RAM | Fizik protsessorlar o‘rnatilgan soketlariga joylashadi. Ikki soketli platada bitta CPU bo‘lsa, ikkinchisi bo‘sh qoladi. DIMM, SO-DIMM va kavsharlangan xotira alohida ko‘rinadi. Jami 32 GB qiymatidan modul soni yoki band slotlar chiqarilmaydi. |
| GPU va kengaytma kartalari | Har bir fizik karta alohida obyekt. Integratsiyalashgan GPU qo‘shimcha karta hosil qilmaydi. Bir nechta GPU, riser orqali tik o‘rnatish, tashqi GPU, tarmoq va disk kontrollerlari hisobga olinadi. Elektron slot manzili bilan kartaning korpusdagi yo‘nalishi alohida tekshiriladi. |
| HDD va SSD | M.2 plata, 2,5 dyuymli disk va 3,5 dyuymli disk uchun alohida geometriya. NVMe yozuvining o‘zi disk uzunligini aniqlamaydi. Disk uya raqami mavjud bo‘lsa, aynan o‘sha uyaga joylanadi. RAID bitta mantiqiy qurilma qaytarsa, yashirin fizik disklar soni noma’lum qoladi. |
| Quvvat va tarmoq | ATX/SFX blok yoki noutbuk batareyasi haqidagi dalilga mos model tanlanadi. Wi-Fi adapter uchun PCIe karta, M.2 modul yoki plataga integratsiyalashgan variant ajratiladi. |

## Suvli va havo sovitishini ajratish

1. USB orqali taniladigan AIO sovitgich modeli va mavjud telemetriya tekshiriladi. Moslik ro‘yxatidagi model topilsa, blok, radiator va ventilyatorlar geometriyasi shu variantdan olinadi.
2. AIO_PUMP ulagichi, RPM yoki kuchli CPU turi o‘zicha o‘rnatilgan sovitgich turini tasdiqlamaydi. USB orqali hech narsa topilmasligi ham havo sovitgichi o‘rnatilganini anglatmaydi.
3. Radiator uchun old, tepa yoki yon paneldagi mos joylar tekshiriladi. Bir necha joy mos kelsa, kerakli joyni foydalanuvchi 3D sahnada bir marta tanlashi mumkin. Tanlov shu kompyuter uchun saqlanadi. Foto faqat ko‘rinadigan detallarga yordam beradi.
4. Individual suv konturida nasos, rezervuar, bloklar, radiatorlar va quvur yo‘li haqida mavjud dalil ishlatiladi. Ko‘rinmaydigan yo‘l sxematik belgilanadi. Havo sovitgichida ham past profilli, minorali yoki ikki minorali shakl faqat asos bo‘lganda tanlanadi.

## Fizik aniqlik va interfeys

3D katalogda o‘lchamlar millimetrda, mahkamlash nuqtalari va detal egallaydigan hajm saqlanadi. Masalan, old paneldagi radiator va ventilyatorlarning **jami qalinligi** GPU uchun qoladigan masofadan ayriladi. Shuningdek, CPU sovitgichi bilan RAM yoki yon panel, qalin GPU bilan qo‘shni slot, disk savati bilan karta orasidagi to‘qnashuv tekshiriladi. Nomuvofiqlik chiqsa, o‘lcham, variant yoki joylashuv qayta tekshiriladi.

Tashqi va ichki ko‘rinish taklif qilingan. Diagnostika ekranida ochiq korpusdan boshlash, tanlangan komponent konturini yoritish va mavjud ko‘rsatkichlarni chiqarish mumkin. Sensor javob bermasa «Ma’lumot mavjud emas» ko‘rsatiladi. Haqiqiy nol qiymati kelgandagina 0 RPM yoziladi.

## Yangi chatda davom ettirish

Birinchi ish — Windows’da olinadigan qurilma ma’lumotlarini 3D katalogdagi fizik qismlar va mahkamlash nuqtalariga bog‘lash uchun texnik spetsifikatsiya tuzish. Mavjud kodga integratsiyadan oldin loyiha fayllari va ishlatilayotgan 3D texnologiya ko‘rib chiqiladi.

Qabul sinovlari uchun boshlang‘ich to‘plam: oddiy iGPU desktop, riser bilan tik GPU, radiator o‘rni noma’lum USB AIO, ikkita CPU va bir nechta GPU, bitta CPU o‘rnatilgan ikki soketli plata, 8 uyada joylashuvi noma’lum 4 disk, RAID ortida fizik disklari ko‘rinmaydigan tizim. Har birida aniqlangan qismlar soni, montaj joyi, fizik sig‘ish va noaniqlikning ekranda to‘g‘ri ko‘rsatilishi tekshiriladi.

## Suhbatda ko‘rib chiqilgan texnik manbalar

- [Microsoft — fizik protsessor va soket ma’lumotlari](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-processor)
- [Microsoft — fizik xotira modullari](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-physicalmemory)
- [Microsoft — tizim slotlari](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-systemslot)
- [Microsoft — fizik disklar](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/msft-physicaldisk)
- [liquidctl — qo‘llab-quvvatlanadigan USB sovitgichlar va kontrollerlar](https://github.com/liquidctl/liquidctl)
- [Supermicro — ikki soket, DIMM va riser joylashuvi ko‘rsatilgan shassi sxemasi](https://www.supermicro.com/QuickRefs/superserver/2U/QRG-1961.pdf)

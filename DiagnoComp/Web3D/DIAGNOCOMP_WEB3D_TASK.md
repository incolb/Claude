# DiagnoComp · Web 3D modulini asosiy Windows ilovasiga integratsiya qilish

**Ish turi** — mavjud mahsulotga funksional modul qo‘shish. **Ijrochi** — asosiy DiagnoComp repozitori bilan ishlayotgan GPT/Codex. **Tahrir** — 1.0, 2026-12-13.

## 0. Ijrochi uchun topshiriq

Arxivni och, ushbu hujjatni to‘liq o‘qi, loyihadagi amaldagi ko‘rsatmalar va kodni tekshir. Ishni mavjud ishlab chiqish jarayoniga mustaqil vazifalar qilib kirit. Quyidagi bosqichlarni kod, integratsiya, sinov va natijalar hisobotigacha bajar. Har bir bosqichdan so‘ng ishlaydigan sinov yig‘ilmasini saqla. Odatdagi texnik qarorlarni mustaqil qabul qil. Foydalanuvchi bilan o‘zbekcha gaplash, kod va texnik identifikatorlarni inglizcha yoz.

**Foydalanuvchi kutayotgan natija.** Windows ilovasida «3D» ko‘rinishi ochilganda, shu kompyuterning aniqlangan konfiguratsiyasiga mos aylantiriladigan model chiqadi. Desktop ichida har bir o‘rnatilgan detal imkon qadar haqiqiy joyida turadi. Noutbuk yaxlit tashqi model sifatida chiqadi. Foydalanuvchi detalni tanlaydi, mos sensorlarni ko‘radi va tizimga qaytadi. Modelning taxminiy qismi aniq ko‘rsatiladi. 3D ishlamay qolsa ham asosiy monitoring davom etadi.

**Bajarilgan ish chegarasi.** Paketda bir desktop uchun ishlaydigan veb-prototip, vizual etalonlar va integratsiya talablari bor. Jonli Windows integratsiyasi, noutbuk generatori, 10 korpus, aniq mahsulotlar katalogi va fizik joylashuvni aniqlash ijrochining vazifasi. Barcha kompyuterlarga mutlaq fizik moslikni va’da qilma. Har bir rejimda aniqlik qanday dalilga tayanganini ko‘rsat.

### Paket xaritasi

| Fayl | Vazifasi |
|---|---|
| [DiagnoComp_3D_Demo.html](DiagnoComp_3D_Demo.html) | Avval brauzerda och. Oflayn demo, boshqaruv ikonkalari fayl ichida. GPU yuklamasi qo‘lda almashtiriladi. |
| [prototype/prior.html](prototype/prior.html) | Topilgan asl HTML/CSS/JS fragmenti. O‘qish, solishtirish va qayta foydalanish uchun. Ikonkalar aslida tashqi Lucide ishga tushirilishiga tayangan. |
| [reference/DIAGNOCOMP_VISUAL_REFERENCE_V1.png](reference/DIAGNOCOMP_VISUAL_REFERENCE_V1.png) | Tasdiqlangan X-Ray Linear 3D / CAD Wireframe V1.0 etaloni. Rasmdagi menyu, raqamlar va apparat nomlari konsept. |
| [reference/DesktopDetail.webp](reference/DesktopDetail.webp) | Korpus va detallar chiziqlarining yaqin ko‘rinishi. |
| [reference/DIAGNOCOMP_VISUAL_STATE.md](reference/DIAGNOCOMP_VISUAL_STATE.md) | Tasdiqlangan stil qoidalari va dastlabki qarorlar. |
| [reference/DIAGNOCOMP_3D_HANDOFF.md](reference/DIAGNOCOMP_3D_HANDOFF.md) | Oldingi muhokama, noutbuk bo‘yicha yakuniy talab va apparat manbalari. |
| [tests/scenarios.json](tests/scenarios.json) | Sintetik kirishlar va tekshiriladigan natijalar. Test adapteri orqali joriy kodga moslashtir. |

Tarixiy hujjatlardagi «hali prototip yo‘q» kabi holat yozuvlari o‘sha paytga tegishli. Ushbu topshiriqda foydalanuvchining eng so‘nggi noutbuk qarori va tasdiqlangan V1.0 stili birga amal qiladi. Demo konstruksiyasi bitta misol. Agar repozitorida yangi versiya mavjud bo‘lsa, farqlarni tekshirib, foydali funksiyalarni saqla.

## 1. Ishni asosiy loyihaga kiritish

1. Amaldagi branch, ishchi daraxt, AGENTS.md, loyiha holati va vazifalar reyestri, solution, build va test yo‘lini tekshir. Boshqa ishlar va foydalanuvchi o‘zgartirishlarini saqla. Ishchi muhitdagi haqiqiy fayllarni asos qil.
2. Avvalgi loyiha holatida Windows, WPF, .NET 8, `src/DiagnoComp/Monitoring`, `MainWindow.xaml` va `MainWindow.xaml.cs` ko‘rsatilgan. Joriy repozitoriy ushbu paket tayyorlanayotganda tasdiqlanmadi. Mosligini tekshir. Amaldagi koddan inventar, sensorlar, tanlangan element, sozlamalar, mavzu, lokalizatsiya, ilova hayot sikli va test qatlamini top.
3. O‘zgarishdan avval mavjud build/test natijasini, ishga tushish vaqtini va monitoring resurs sarfini qayd qil. Topilgan oldingi xatolarni yangi regressiyalardan ajrat. Mavjud sensor qidiruvi, filtr, mahkamlash, tarix, grafik va tanlash oqimini saqla.
4. Mavjud System/Overview sahifasida «3D» ko‘rinishini qo‘sh. Navigatsiya boshqa tuzilishda bo‘lsa, loyihaning eng yaqin asosiy sahifasiga moslashtir. 3D birinchi ochilganda yuklansin. O‘ng panel yoki mavjud tafsilotlar sohasi komponent ma’lumotini ko‘rsatsin. Rasmda ko‘ringan qo‘shimcha menyularni yaratish vazifa doirasiga kirmaydi.
5. WPF tasdiqlansa va tayyor veb-host mavjud bo‘lmasa, mahalliy WebView2 birinchi nomzod. Amaldagi host mavjud bo‘lsa, uni qayta ishlat. SDK, Runtime, minimal Windows va arxitektura bilan mosligini, publish tarkibini, litsenziyalarni tekshir. Boshqa texnologiyaga o‘tish zarur bo‘lsa, o‘lchangan sabab va migratsiya ta’sirini qayd et.
6. Paketdagi yo‘llar faqat kirish manbasi. Ishlaydigan loyiha ZIP, foydalanuvchining Downloads papkasi yoki ishlab chiquvchining absolut yo‘liga bog‘lanmasin. Kerakli HTML, JS, CSS, ikonka va katalogni Release/publish tarkibiga kirit. Grafik qatlam mahalliy ishlasin.

## 2. Prototipni qanday o‘zgartirish kerak

Asl kod XYZ nuqtalari, normal va chuqurlik bo‘yicha guruhlangan chiziqlarni JavaScript’da proyeksiyalab, Canvas 2D ga chizadi. Bu protsedurali fazoviy model. Tayyor GLB yoki WebGL sahnasi deb qabul qilma. Avval mavjud geometriya va kamera sifatini saqlagan holda ma’lumotga bog‘la. Boshqa rendererni o‘lchovlar yoki ko‘rinish aniqligi talab qilsa tanla.

| Asl fragmentdagi joy | Ishlab chiqarish versiyasida bajariladigan ish |
|---|---|
| `parts`, `part`, `groups` | Yagona `gpu` yoki `ssd` kaliti o‘rniga har bir jismoniy nusxaga barqaror ID ber. Geometriya bo‘laklari egasining ID sini saqlasin. |
| `basis`, `layer`, `box`, `fan`, `tube`, `bolt` | Qayta ishlatiladigan detal quruvchilariga ajrat. Lokal koordinata, o‘lcham va mahkamlash nuqtalarini parametr sifatida uzat. |
| `part='case'` dan `part='wire'` gacha | Qattiq yozilgan bitta yig‘ilmani katalog shablonlariga ajrat. CPU bilan suv blokini, RAM modullarini, disklarni va ularning sensorlarini alohida identifikatsiya qil. |
| `xyz`, `batches`, `render()` | Geometriyani keshla. Faqat topologiya yoki shakl o‘zgargan detalni qayta qur. Telemetriya material holatini yangilaydi. Lokal chiziqlarni to‘g‘ri chuqurlikda ko‘rsat. |
| `home`, `angles`, `490/518`, `anchor`, `up()` | Kamera chegarasini yig‘ilmaning haqiqiy o‘lchamidan hisobla. Har tanlanadigan obyektga fokus nuqtasi ber. Qattiq yozilgan GPU/PSU koordinatalarini proyeksiyalangan kontur yoki nur bilan kesishuvga almashtir. |
| `hot=true`, `changeMode(true)`, `data-hot`, `paletteId` | Release’da qo‘lda GPU yuklamasini almashtirishni olib tashla. Birinchi haqiqiy o‘lchovgacha rang neytral. Demo rejimi alohida test manbasida aniq belgilansin. |
| `update`, `step`, `fit`, kuzatuvchilar | Talab bo‘yicha chizishni saqla. Host yashirilishi, qayta ochilishi, DPI, nol o‘lcham va yakunlash holatlarini qayta ishla. Observer, event va animatsiyalarni tozala. |

**Vizual qabul.** To‘q grafit fon, ingichka yarim shaffof fazoviy chiziqlar, xira kulrang passiv shassi. Faol detal juda yengil och ko‘k. Yuqori yuklamada faqat tegishli komponentning barcha tegishli qismlari bir tekis xira qizil. GPU korpusi, PCB, sovitgichi va o‘z ventilyatorlari bitta rang guruhiga kiradi. Korpus, yonidagi GPU va umumiy kabellar o‘z holatida qoladi. Tanlash uchun kontur yoki chiziq qalinligini ishlat. Xato holatini belgi va matn bilan ham ko‘rsat. RGB, kuchli bloom, neon va yopiq fotorealistik sirtlardan saqlan. Sahna burilganda haqiqiy chuqurlik va parallax saqlansin. Kichik o‘lchamda mayda bolt va qanotcha chiziqlarini kamaytir, asosiy siluet va slotlarni saqla.

## 3. Ma’lumotlar oqimi va egalik

Windows qatlami inventar, o‘lchovlar va saqlangan tuzatishlar uchun javobgar. Joylashtirish qatlami shu ma’lumotdan deterministik sahna tuzadi. Veb-qism tayyor sahnani chizadi va foydalanuvchi tanlovini qaytaradi. Bir xil kirish va katalog versiyasi bir xil joylashuv bersin. Quyidagi nomlar tavsiya, mavjud ekvivalentlarni ishlat.

| Ma’lumot | Minimal maydonlar va ma’no |
|---|---|
| `HardwareSnapshot` | `revision, deviceKind, manufacturer, product, sku, board, chassis, components[], relations[]`. Faqat inventar o‘zgarganda yangi tahrir. |
| `Component` | `id, kind, parentId, model, formFactor, dimensionsMm, evidence[], sensorIds[]`. Har bir nusxani ajrat. Noma’lum maydon null yoki aniq status. |
| `Placement` | `componentId, mountId, positionMm, rotation, status, source, candidates[], reason`. Ulanish manzili va fizik o‘rin mustaqil. |
| `SceneNode` | `id, componentId, parentId, geometryKey, transform, geometryQuality, placementStatus, colorOwnerId, selectable`. Faqat vizual shablon uchun componentId bo‘sh bo‘lishi mumkin. |
| `MetricSample` | `sensorId, componentId, metric, value, unit, status, observedAtUtc`. Agregat qiymat tegishli guruhga bog‘lanadi. |
| `UserOverride` | Mahalliy qurilma profili, tegishli detal va montaj identifikatori, tanlangan variant, sxema versiyasi. O‘zgarishlarni qaytarish va avtomatik holatga o‘tish bo‘lsin. |

**Identifikatsiya.** Qurilma turi, aynan qaysi variant, tashqi geometriya, o‘rnatilgan joy va sensor bog‘lanishining ishonchliligini alohida yurit. Katalogdagi haqiqiy geometriya ham o‘z-o‘zidan aniq joylashuvni tasdiqlamaydi. Geometriya uchun `exact / formFactor / schematic`, o‘rin uchun `verified / userConfirmed / inferred / unknown / conflict` holatlarini qo‘lla. Har bir muhim xulosaga manba va qisqa sabab saqla. Interfeysda tushunarli nomlar ishlat.

- Windows manbalaridagi takror yozuvlarni birlashtir. Ikkita bir xil model nomi ikkita qurilmada takrorlanishi mumkin. Sensor va inventarni mavjud barqaror ID, mos PnP yoki kontroller identifikatori, adapter manzili va tekshirilgan bog‘lanish orqali ulash kerak. Ro‘yxat tartibi va nomning o‘zi yetarli emas.
- ID ni seanslar orasida xavfsiz bog‘lab bo‘lmasa, tanlovni yangi qurilmaga ko‘chirma. Veb-qismga qisqa mahalliy ID uzat. Xom seriya raqami, shaxsiy yo‘llar va qurilma UUID sini jurnal yoki veb-xabarga chiqarma.
- Dalillar ziddiyatli bo‘lsa, avvalgi tasdiqning shu qurilmaga tegishliligini tekshir. Imkonsiz joyni majburlama. Shubhali detalga sabab bilan `conflict` ber, qolgan sahna ishlasin.
- Inventar olishni fon oqimida, bekor qilish va vaqt chegarasi bilan bajar. Sensor har yangilanganda apparat inventarini qayta yig‘ma. Qurilma almashishi, uyqudan qaytish va qo‘lda yangilashda qayta tekshir. Eski natija yangi tahrir ustiga yozilmasin.

### Windows bo‘yicha tekshiruv xaritasi

Avval mavjud provayderlarni ishlat. Yetishmayotgan ma’lumot uchun quyidagi nomzodlarni maqsadli Windows versiyasida tekshir. API maydonining mavjudligi aniq qiymat qaytishini kafolatlamaydi.

| Savol | Nomzod manba | Xulosa chegarasi |
|---|---|---|
| Kompyuter, plata, korpus qaysi? | `Win32_ComputerSystem`, `Win32_ComputerSystemProduct`, `Win32_BaseBoard`, `Win32_SystemEnclosure` | OEM umumiy satrlari, bo‘sh qiymat, «Default string» va ziddiyatlar filtrlanadi. Alohida sotilgan desktop korpusi noma’lum qolishi mumkin. |
| CPU, RAM va slotlar qayerda? | `Win32_Processor.SocketDesignation`, `Win32_PhysicalMemory.DeviceLocator`, `BankLabel`, `Win32_SystemSlot`, plata sxemasi | Slot yorlig‘ini aynan shu plata profiliga mosla. CPU oqimlari va fizik paketlar alohida hisoblanadi. |
| Nechta GPU va qaysi sensor? | Mavjud GPU provayderi, DXGI/PnP, tasdiqlangan PCI bog‘lanishlari | Virtual, dasturiy adapterlar va dublikatlar ajratiladi. Adapter indeksi yoki bir xil nom bilan rang biriktirilmaydi. |
| Disk va uya | `MSFT_PhysicalDisk`, kontroller, enclosure va qurilma ma’lumoti | Disk harfi, bo‘lim va RAID mantiqiy hajmi fizik disk sonini bermaydi. `PhysicalLocation` bo‘sh yoki umumiy bo‘lishi mumkin. |
| Noutbuk ekrani | Ichki panelga moslangan ekran ma’lumoti, EDID o‘lchamlari va ishlab chiqaruvchi profili | Tashqi monitorni chiqarib tashla. Faqat piksel soni diagonalni bermaydi. |
| Sovitish | Mavjud sensorlar, tekshirilgan USB identifikatori, mos o‘qish provayderi, OEM ma’lumoti | Oddiy fan hub, AIO_PUMP yozuvi yoki RPM yakka holda sovitgich turini tasdiqlamaydi. |

## 4. Korpus va montaj algoritmi

**Tartib** — qurilma turini ajratish, aniq shassi profilini qidirish, komponentlar hajmini va o‘rinlarini hisoblash, mos shablonlarni filtrlash, mumkin bo‘lgan joylarni aniqlash, to‘qnashuvlarni tekshirish, sahnani chiqarish.

- Katalogda ishlab chiqaruvchi, model/reviziya va SKU mos bo‘lsa, aniq shassini tanla. Katalogdagi geometriya va moslik manbasini versiyala. Korpus ma’lum bo‘lib, hisoblashda detal sig‘masa, nomuvofiqlikni tekshir. Korpusni avtomatik kattalashtirish tasdiqlangan faktni buzadi.
- Desktop korpusi noma’lum bo‘lsa, **10 ta amalda farqlanadigan parametrik shablon** ber. Validatsiyadan o‘tgan mavjud CPU/GPU unumdorlik tasnifi bo‘lsa, boshlang‘ich pog‘onani shundan tanla. U bo‘lmasa fizik konfiguratsiya va o‘lchamlarga mos eng sodda variantdan boshla. Joriy yuklama, harorat yoki GHz bilan toifani almashtirma.
- Barcha nomzodlarni tekshir. 09 va 10 kabi maxsus shassilar har doim oldingi toifalarning barcha montaj imkoniyatlarini qamramaydi. Sig‘maydigan variantlarni chiqar, qolganlari orasida ma’lum format, real disk joylari va kengaytma slotlariga eng yaqinini tanla. Teng holatda kamroq taxmin, keyin barqaror katalog ID ustun. Hech biri mos kelmasa, shassisiz sxematik sahna va sababni ber.
- Bir xil shassiga rang yoki nom almashtirish bilan 10 toifa hosil qilma. Har profilda o‘lcham, plata tayanchlari, orqa slotlar, sovitish sirtlari, disk savatlari va PSU zonasi konfiguratsiyasi bo‘lsin. Namunaviy o‘lchamlarni katalogda taxminiy deb belgilab, fizik moslikni kafolatlangan deb ko‘rsatma.

| ID | Model | Geometriya va qo‘llash |
|---|---|---|
| 01 | Basic Desktop | Oddiy ofis shassisi, tekis old panel, minimal kengaytma joyi. |
| 02 | Compact Office | Ingichka vertikal korpus, low-profile kartalar. |
| 03 | Mini Tower | Qisqa minora, ixcham plata va qisqa diskret GPU. |
| 04 | Standard Mid Tower | To‘liq balandlikdagi odatiy karta va quvvat bo‘limi. |
| 05 | Airflow Mid Tower | To‘rli old panel, olddan orqaga ochiq zona. Ventilyatorlar soni mustaqil dalildan olinadi. |
| 06 | Performance Tower | Uzun yoki qalin karta va baland CPU sovitgichi uchun kenglik. |
| 07 | High-End Tower | GPU ostida va yuqori radiator zonasida qo‘shimcha joy. |
| 08 | Full Tower | Katta plata, ko‘p disk savatlari va qo‘shimcha vertikal joy. |
| 09 | Multi-GPU Workstation | Bir nechta yirik karta uchun tekshirilgan slot oralig‘i, tayanchlar va bo‘shliq. |
| 10 | Flagship Workstation | Katta plata, bir nechta tezlatkich, disklar va sovitish uchun modulli zonalar. |

**Boshqa turdagi qurilmalar.** Mini PC uchun past quti, SFF uchun ixcham shassi, All-in-One uchun ekran orqa korpusi, rack uchun gorizontal shassi va kerak bo‘lsa riser profilidan foydalan. OEM ish stansiyasida o‘ziga xos plata va PSU orientatsiyasini saqla. Virtual mashinada fizik host ichki qismlari noma’lum bo‘lsa, virtual inventar holatini ko‘rsat. Noma’lum qurilma turiga tower majburlanmasin.

### Fazoviy hisob

Katalogni millimetrda saqla. Bitta koordinata konvensiyasini hujjatlashtir. Masalan, prototipga mos X orqadan old panelga, Y yuqoridan pastga, Z plata tayanchidan tomoshabinga. Lokal detal → montaj nuqtasi → ota obyekt → sahna → kamera tartibini qo‘lla. Har nuqtada pozitsiya, yo‘nalish, mos detal turlari, sig‘im, bandlik va zarur bo‘shliq bo‘lsin. Prototip koordinatalarini o‘lchovsiz ishlab chiqaruvchi chizmasi sifatida qabul qilma.

1. Shassi, plata va orqa port tekisligini biriktir. O‘rni tasdiqlangan qismlarni avval joylashtir. Keyin katta va mos o‘rinlari kam detallarni joylashtir. Bog‘liq qismlarda variantlarni qayta tekshir. Birinchi bo‘sh slotni avtomatik haqiqiy deb belgilama.
2. GPU uzunligi va haqiqiy qalinligi, qopqoq, quvvat ulagichi, qo‘shni slot, CPU sovitgichi balandligi, RAM, radiator hamda ventilyatorlar, disk savati va PSU orasidagi bo‘shliqlarni tekshir. Dastlab hajm chegaralari, zarur bo‘lsa orientatsiyalangan hajm va montaj istisnolarini ishlat. Mahkamlash yuzalari tegishi kutiladi.
3. Misol uchun, bitta yo‘nalishdagi xom bo‘shliq 350 mm, unga kiradigan radiator 30 mm va ventilyator 25 mm bo‘lsa, 295 mm qoladi. 310 mm karta bu variantga sig‘maydi. Katalog allaqachon radiator bilan sof bo‘shliqni bergan bo‘lsa, qalinlik ikkinchi marta ayirilmaydi. Yonma-yon, kesishmaydigan zonalar alohida hisoblanadi.
4. Tasdiqlangan o‘lchamlarni kichraytirib sig‘dirma. Bir nechta mumkin bo‘lgan o‘rinda foydalanuvchiga qisqa tanlov ber. Javobsiz holatda noma’lum qismlarni guruhda yoki aniq belgilangan sxematik ko‘rinishda saqla. Tasdiqlangan detalga begona nomer berma. Har sensor namunasida detallar joyidan siljimasin.

## 5. Har bir komponent bo‘yicha majburiy xatti-harakat

| Komponent | Fizik model va tekshiruv |
|---|---|
| Ona plata | ATX, microATX, Mini-ITX va boshqa formatlar konturga asos. Slot va soketlarning aniq koordinatalari uchun model hamda reviziya profili kerak. OEM va ikki soketli platalarda universal desktop maketiga tayanma. |
| CPU | O‘rnatilgan fizik paketlar sonini aniqlab, CPU1 va CPU2 ni o‘z soketiga bog‘la. Ikki soketda faqat bitta protsessor bo‘lsa, ikkinchisi bo‘sh. Har bir sovitgich alohida obyekt. CPU tanlanganda to‘sib turgan blok vaqtincha xiralashadi. Ikkala paketning faqat umumiy yuklamasi bo‘lsa, uni guruhda ko‘rsat. |
| RAM | DIMM, SO-DIMM, kavsharlangan chip va aralash variantni ajrat. Har modulning joyini plata yorlig‘iga mosla. Ikki CPU uchun banklarni ularning platadagi sxemasiga ko‘ra joyla. Faqat 32 GB ma’lum bo‘lsa, «RAM · 32 GB» guruh belgisi yetarli. Jami RAM bandligi individual modul bandligini bermaydi. |
| GPU | Diskret karta fizik nusxalarini hisobla. iGPU tegishli CPU yoki chip bilan bog‘lanadi. GPU chip nomi fan soni, PCB uzunligi va sovitgich variantini aniqlamaydi. Xuddi bir xil ikki kartaning ranglari mustaqil. Riser orqali tik, odatiy yotiq va tashqi eGPU alohida talqin qilinadi. Karta ventilyatorlarining yon tomondan ko‘rinishi real orientatsiyaga mos bo‘lsin. |
| Disklar | M.2 uzunlik turi, 2,5 va 3,5 dyuymli korpus, hot-swap savati, PCIe adapter yoki tashqi USB diskni ajrat. NVMe yozuvidan 2280 degan xulosa qilma. RAID/HBA ortidagi ko‘rinmaydigan disklar soni ochiq qoladi. 8 uyada 4 disk borligi tasdiqlansa, lekin raqamlari noma’lum bo‘lsa «4 disk · joyi noma’lum» guruhi chiqar. |
| PSU | ATX, SFX, OEM moduli, zaxirali ikki blok yoki tashqi adapter uchun tegishli profil. Quvvat nominali va yuklamasini tasdiqlangan manbadan ol. CPU va GPU quvvatlari yig‘indisini PSU foizi sifatida ishlatma. |
| Tarmoq va kengaytmalar | PCIe, M.2 Wi-Fi, integratsiyalashgan port, disk kontrolleri, capture karta va tashqi adapterni ajrat. Virtual interfeysga alohida fizik karta qo‘shma. Noma’lum shaklni guruh yoki belgi bilan ko‘rsat. |
| Kabellar va ventilyatorlar | Kabel va shlang haqiqiy ulanish nuqtalarini bog‘lasin. Detal va qopqoqni kesib o‘tmasin. Yo‘nalish noma’lum bo‘lsa, sxematik ekanini ko‘rsat yoki yashir. Bitta hub tezligidan nechta ventilyator borligini chiqarma. Havo oqimi strelkasi yo‘nalish tasdiqlanganda yoki belgilangan sxemada chiqishi mumkin. |

### Havo, AIO va individual suv konturi

1. Sovitgichni qaysi CPU, GPU yoki konturga tegishliligini aniqlashdan boshla. Mos USB/PnP mahsulot identifikatori, aniq OEM yig‘ilma, o‘qish provayderi va katalog bog‘lanishini tekshir. Umumiy kontroller bir nechta mahsulotga xizmat qilsa, SKU aniqlanmaguncha aniq radiator yoki fan sonini bermasin.
2. Havo sovitgichi tasdiqlansa past profilli, bir yoki ikki minorali mos geometriyani tanla. AIO tasdiqlansa suv bloki, quvurlar, radiator va fanlar bitta yig‘ilmaga bog‘lansin. Nasosning haqiqiy joyi mahsulotga bog‘liq. CPU, GPU va sovitish sensorlarini aralashtirma.
3. Radiatorning nominal klassi bilan korpusdagi to‘liq o‘lchamini ajrat. 240/280/360/420 kabi nomlar montaj profili bo‘lishi mumkin. Sig‘ish hisobida yon baklar, rama, portlar, ventilyator qalinligi va quvur chiqishi uchun joyni tekshir. Old, tepa, yon va mavjud boshqa montaj nuqtalarini profil bo‘yicha bahola.
4. AIO modeli aniq, ammo radiator joyi noma’lum bo‘lsa, mos joylarni belgilab tanlashga imkon ber. Yagona mumkin bo‘lgan o‘rin ham cheklovlardan chiqarilgan xulosa sifatida saqlanadi. Bir nechta nomzoddan birini namunaviy tanlaganda uning taxmin ekanini yashirma.
5. Individual suv konturi uchun tasdiqlangan nasos, rezervuar, CPU/GPU bloklari va radiatorlarni bir-biriga bog‘lash mumkin bo‘lsin. Ikki CPU albatta ikkita AIO degani emas. Kontur yo‘nalishi noma’lum bo‘lsa, aniq quvur yo‘lini o‘ylab topma.
6. AIO_PUMP header, RPM, baland harorat, kuchli CPU/MB, yuqori korpus toifasi yoki USB javobining yo‘qligi sovitish turini mustaqil isbotlamaydi. Dalil yetmasa «Sovitish turi noma’lum» va ixtiyoriy tuzatish ber. Fotosurat bilan aniqlashtirish kelajakdagi alohida imkoniyat. Majburiy kamera, foto yuklash yoki bulutli tahlil kiritilmasin.
7. Sensor holatini o‘qish bilan cheklan. Yangi kernel drayver, fan/pump boshqaruvi, BIOS yozuvi yoki apparat parametrlarini o‘zgartirish bu modulga kirmaydi.

## 6. Noutbuk uchun yakuniy talab

**Noutbuk bir butun, ochilgan holatdagi tashqi 3D model sifatida gavdalanadi.** Ekran, ramka, sharnir, asos, klaviatura va touchpad o‘z proporsiyasida. Desktop shassisi, ichki detallarni ochib ko‘rsatish va pastki qopqoqni yechish noutbuk oqimiga kirmaydi. Haqiqiy CPU, GPU, RAM, disk va batareya ma’lumoti mavjud tafsilotlar panelida qoladi. Sensor yuqori bo‘lganda butun noutbuk qizarib ketmasin. Mos indikator panelda chiqadi.

1. Ishlab chiqaruvchi, model, oila, SKU va reviziyani normallashtir. Tasdiqlangan shassi bir xil bo‘lgan konfiguratsiyalar bitta aktivdan foydalanishi mumkin. Aniq moslikda mos tashqi geometriyani ko‘rsat.
2. Model aniqlanmasa **yoki** nom ma’lum bo‘lib, katalogda geometriya bo‘lmasa, mavjud konfiguratsiyaga eng yaqin **yaxlit parametrik noutbukni yasa**. Haqiqiy nom ma’lum bo‘lsa uni sarlavhada saqla. Yonida «Konfiguratsiyaga mos taxminiy 3D model» yozuvi bo‘lsin.
3. Ma’lum korpus turi va o‘lchamiga zid shablonlarni chiqar. Qolganlarini ichki panel diagonali, ekran tomonlar nisbati, ma’lum eni, chuqurligi va balandligi bo‘yicha solishtir. Noma’lum parametrga nol qiymat qo‘yma. CPU/GPU sinfi faqat yaqin variantlar orasida yordamchi omil. Disk va RAM hajmi korpus shaklini belgilamaydi.
4. Tayyor shablon yetarli bo‘lmasa, ekran va asosni mutanosib parametrik yasash mumkin. Diagonal D millimetrda va tomonlar nisbati a:b bo‘lsa, ko‘rinadigan panel eni D × a / √(a²+b²), balandligi D × b / √(a²+b²). Dyuymlarni 25,4 ga ko‘paytir. Ramka, sharnir va korpus o‘lchamlarini alohida hisobla. Faol ekran maydoni butun korpus o‘lchami emas.
5. Masalan, 14 dyuym va 16:10 tasdiqlansa, kuchli CPU sababli 17 dyuymli gaming korpusiga o‘tma. Ulangan tashqi monitor o‘lchami noutbukka o‘tmasin. Ma’lumot nihoyatda kam bo‘lsa, neytral, brendsiz, sxematik noutbuk ko‘rsat. Tasdiqlanmagan marka, portlar, yoritish va ventilyatsiya naqshini qo‘shma.

## 7. Telemetriya, veb-host va foydalanuvchi boshqaruvi

### Jonli qiymatlar

- Mavjud sensor oqimiga obuna bo‘l. Oldingi loyiha yozuvida 1 soniyalik sikl qayd etilgan. Real intervalni amaldagi provayderdan ol. 3D uchun takroriy kollektor ochma. Bir xil vaqtdagi kartochka va 3D rangga bitta qiymat asos bo‘lsin.
- Holatlar kamida `ok, missing, unsupported, stale, error`. Haqiqiy 0 RPM, 0% yoki 0 W bilan yo‘q qiymatni ajrat. Eskirgan, xatoli va noma’lum o‘lchovda rang neytrallashadi, sabab ko‘rinadi. Xavfsiz chegara yoki haroratni universal taxmin bilan berma.
- V1 rang metrikasi yuklama. Mavjud yuqori yuklama qoidasi bo‘lsa uni qayta ishlat. Mavjud bo‘lmasa faqat foizli bandlik uchun taklif etilgan sozlanadigan vizual qoida — ketma-ket ikki haqiqiy namunada kamida 90% bo‘lsa qizil, ikki namunada 85% dan pastga tushsa yana ko‘k. Bu apparat xavfsizlik chegarasi emas. Yo‘q yoki eskirgan ma’lumot hisoblagichni tozalaydi. Issiqlik ogohlantirishini boshqa indikator bilan chiqar.
- GPU yadrosi bandligi, VRAM bandligi, disk faol vaqti, disk to‘lishi va haroratlar alohida metrikalar. Har rang uchun metrika nomi, birlik va oxirgi o‘lchov vaqtini ko‘rish mumkin bo‘lsin. Qurilmaga ishonchli bog‘lanmagan termal zonani unga yozma. Bir vaqtning o‘zida bir necha qurilma yuqori yuklamada bo‘lishi mumkin.
- Fan animatsiyasi ixtiyoriy. Faqat ishonchli biriktirilgan RPM bo‘lganda va unumdorlik imkon bersa yoq. Nol tezlikda to‘xtasin, noma’lumda statik holat va «Tezlik noma’lum». Kam harakat rejimini hurmat qil.

### Xabar almashinuvi

Mavjud protokol bo‘lsa unga mosla. Quyidagi misol bitta rang yangilanishining sintetik formati. Birlik va ID larni real modelga xaritalovchi qatlamda tekshir.

```json
{
  "version": 1,
  "type": "metrics",
  "sessionId": "sample-session",
  "revision": 8,
  "sequence": 104,
  "samples": [
    {
      "componentId": "gpu-b",
      "sensorId": "gpu-b-load",
      "metric": "gpu.utilization",
      "unit": "%",
      "value": 94,
      "status": "ok",
      "observedAtUtc": "2026-12-13T12:00:00Z"
    }
  ]
}
```

| Oqim | Amal va kutiladigan javob |
|---|---|
| Web → host, `ready` | Protokol versiyasi kelishiladi. Yangi seans uchun to‘liq sahna va so‘nggi tegishli qiymatlar beriladi. |
| Host → web, `scene` | Obyektlar, mount, sifat va bog‘lanishlar bir tahrir sifatida atomar almashtiriladi. Mavjud tanlov hali bor bo‘lsa saqlanadi. |
| Host → web, `metrics` | Faqat faol seans va sahna tahririga mos yangi sequence qabul qilinadi. Navbatda har sensorning oxirgi holati saqlanadi. Rang qoidasi namunalarni yo‘qotishdan avval hostda hisoblanadi. Zarur bo‘lsa hisoblangan rang holatini ham uzat. |
| Web ↔ host, `select` | Ikkala tomonda bir xil ID tanlanadi. Bir xil tanlovni qayta yuborish siklini to‘xtat. O‘chgan detal umumiy ko‘rinishga qaytadi. |
| Web → host, `requestOverride` | Host taklif qilingan variantni mavjud mos joylar bilan solishtirib saqlaydi yoki sababni qaytaradi. Yangi tahrirda sahna qayta hisoblanadi. |
| Host → web, `visibility` va `dispose` | Yashirilganda chizish to‘xtaydi. Qaytganda oxirgi holat tiklanadi. Yopilganda obunalar va resurslar bo‘shatiladi. |

- Faqat paketdagi mahalliy origin va ruxsat etilgan xabarlar. SDK mos bo‘lsa WebView2 virtual host orqali alohida statik katalogni xaritala. JSON parser, versiya, tur, hajm, ID, ruxsat, sonning chekli ekanini tekshir. Dinamik matnni textContent orqali chiqar. Qurilma nomini HTML yoki bajariladigan skriptga qo‘shma. Tashqi navigatsiya, yangi oynalar va keraksiz host API larini chekla.
- WebView2 Runtime yo‘qligi, sahifa yuklanish xatosi yoki renderer ishdan chiqishida faqat 3D sohasi muammo holatiga o‘tsin. «Qayta urinish» va oddiy inventar/sensorlar ro‘yxatini qoldir. Avtomatik qayta urinishlar sonini chekla. Yangi seans eski xabarlarni qabul qilmasin.

### UX va resurs sarfi

Desktop uchun ichki ko‘rinish standart. Tashqi ko‘rinishda qopqoq joyiga qaytsin. Drag, pinch, boshqaruv tugmalari, masshtab, chap/o‘ng, Home, Escape, «Tizim»ga qaytish, detallarga fokus va klaviatura orqali tanlash saqlansin. Panel fokusda bo‘lmaganda global sahifa scrollini egallama. Ko‘p detalli sahnada yozuvlarni guruhla, ro‘yxat orqali har bir nusxani tanlashga imkon ber. Fokusga o‘tilganda sahna chegaradan chiqmasin. 100/125/150/200% DPI, tor oyna va bir nechta monitorda tekshir.

Noma’lum joylar uchun «Joylashuvni aniqlashtirish» orqali mos variantlarni yorit. «Bilmayman», «Saqlash» va «Avtomatik holatga qaytish» bo‘lsin. O‘zgarishlar atomar saqlansin. Disk yoki GPU almashganda faqat tegishli eskirgan tanlovni bekor qil. Foto talab qilma.

Geometriya, matritsa va takror detallarni qayta ishlat. Holat o‘zgarmasa yangi kadr chizma. Yashirin yoki minimallashtirilgan panelda animatsiya sikli to‘xtasin. Kuch past qurilmalarda oldin mayda detallar, piksel zichligi va animatsiya chastotasini kamaytir. Fizik komponent sonini saqla. O‘lchovda ilova va veb-renderer jarayonlarini birga hisobga ol.

## 8. Ishlab chiqish navbati

Quyidagi ID larni joriy konveyerning haqiqiy task raqamlariga mosla. Har bir qator mustaqil tekshiriladigan natija berishi kerak. Boshlang‘ich demo yoki faqat dizayn chizmasida to‘xtama.

| ID | Bog‘liqlik | Ish | Bosqich yopilishi |
|---|---|---|---|
| W3D-01 | — | Repozitoriy xaritasi, bazaviy build/test, demo va vizual etalon tahlili | Integratsiya nuqtalari va mavjud sensor ID lari qayd etilgan. |
| W3D-02 | 01 | Mahalliy host, veb-resurslar, yuklanish va xatodan qaytish | Ilova ichida demo deb belgilangan sahna oflayn ochiladi. Joriy monitoring ishlaydi. |
| W3D-03 | 01 | Windows inventari, dalil va ID bog‘lanishlari | Snapshot qayta tartiblanganda bir xil qurilma bir xil ID oladi. Yolg‘on dublikat yo‘q. |
| W3D-04 | 02, 03 | Prototipni parametrik quruvchilarga ajratish, sahna va seleksiya | Bitta real desktopda mavjud detallar tanlanadi. Diskret GPUsiz sahna ham ishlaydi. |
| W3D-05 | 04 | 10 korpus, mahkamlash nuqtalari, sig‘ish, dual CPU, multi-GPU, ko‘p disk va maxsus shassi | Har profil alohida sinovdan o‘tadi. Imkonsiz yig‘ilma joylashuv xatosini bildiradi. |
| W3D-06 | 05 | Havo, AIO, individual kontur va tuzatishlarni saqlash | Tur va o‘rin mustaqil tasdiqlanadi. Qayta ishga tushirish va detal almashish tekshiriladi. |
| W3D-07 | 03, 04 | Noutbuk uchun aniq katalog, o‘xshash shablon va parametrik generator | To‘liq moslik, katalogda yo‘q model va noma’lum modelning uchalasi ishlaydi. |
| W3D-08 | 04 | Jonli metrikalar, ikki tomonlama tanlov, holat va ogohlantirishlar | Demo boshqaruvlari Release’dan chiqarilgan. Noto‘g‘ri GPU qizarmaydi. |
| W3D-09 | 05–08 | Integratsiya, DPI, uzilishlar, tezlik, regressiya va paketlash | Qabul sinovlari natijalari, Release ishga tushishi va qolgan cheklovlar hujjatlashtirilgan. |

## 9. Qabul va tekshiruvlar

1. [Sinov ma’lumotlari](tests/scenarios.json) ichidagi har bir ID ni test yoki qayta bajariladigan tekshiruvga bog‘la. JSON maydonlari shartli faktlar va kutilmalar. Ularni ishlab chiqarish oqimiga yuborma. Sinovda berilgan faktlar o‘zgarmasa, kutilma ham o‘zgarmasin.
2. Katalog uchun 01–10 har birini alohida sahnada tekshir. To‘qnashuv, bir o‘ringa ikkita detal, noto‘g‘ri ota ID, sikl, nol yoki manfiy o‘lcham va mavjud bo‘lmagan aktivni sinab ko‘r. Kamida bitta real profil bo‘yicha katalog manbasi, haqiqiy o‘lcham va montaj nuqtasini ishlab chiqaruvchi chizmasi bilan solishtir. Tekshirilmagan profilni namunaviy qoldir.
3. Vizual regressiya uchun bir xil rakursda umumiy tizim, odatiy GPU, yuqori yuklamali GPU, ikki GPUdan faqat bittasi qizil, noutbuk, tor ekran va noaniq joylashuv tasvirlarini saqla. Klaviatura, sichqoncha, touch, ro‘yxat orqali tanlash va qaytishni tekshir. Yozuvlar ustma-ust tushmasin.
4. Noma’lum xabar turi, begona origin, eskirgan tahrir, noto‘g‘ri payload, qurilma nomidagi HTML, WebView qayta yuklanishi, uyqudan qaytish va qurilma olib tashlanishini sinab ko‘r. Ilova asosiy monitoringi uzilmasin.
5. Bir xil qurilmada 3D ochilmagan, ko‘rinib turgan tinch sahna, faol aylantirish va minimallashtirilgan holatni solishtir. Taklif etilgan metod — har holatga 60 soniya, panelni 20 marta ochib-yopish. O‘rtacha CPU, xotira, GPU, kadr vaqti p95, sensor oralig‘i, obuna soni va o‘sib borayotgan resurslarni qayd et. Statik sahna o‘zgarmasa qayta chizish soni 0, yashirin panelda faol animatsiya 0, takror sensor kollektori 0 bo‘lsin. Sensor yangilanishidan keyin chizilgan zarur kadrni bekor turish bilan aralashtirma.
6. Windows’da odatiy foydalanuvchi sifatida Release/publish papkasidan tarmoqsiz ishga tushir. Qidiruv, filtr, saqlangan sensorlar, tarix, o‘lchov birliklari va dastur yopilishini tekshir. Sinov mavjud bo‘lmagan apparatda bajarilmagan bo‘lsa, «sintetik test» yoki «haqiqiy qurilmada tekshirilmagan» deb ajrat.
7. Yakunda foydalanuvchiga qisqa o‘zbekcha hisobot ber. Unda o‘zgargan fayllar, aniq build/test buyruqlari, tayyor ilova yo‘li, 3D ni ochish qadamlari, o‘tgan va o‘tmagan sinovlar, real apparat qamrovi, o‘lchangan sarf va keyingi ochiq ishlar bo‘lsin. Loyiha holati va task reyestrini haqiqiy natijalar bo‘yicha yangila.

## 10. Tekshirish uchun manbalar

- [Microsoft — WPF WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/get-started/wpf) · [Mahalliy resurslar](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/working-with-local-content) · [WebView2 xavfsizligi](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/security)
- [Microsoft — SMBIOS va kompyuter identifikatorlari](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/computer-hardware-ids) · [Mahsulot ma’lumotlari](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-computersystemproduct)
- [Fizik protsessor](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-processor) · [RAM](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-physicalmemory) · [Slotlar](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-systemslot) · [Fizik disk](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/msft-physicaldisk)
- [Supermicro — ikki soket va riser joylashuvi namunasi](https://www.supermicro.com/QuickRefs/superserver/2U/QRG-1961.pdf) · [liquidctl — qo‘llab-quvvatlanadigan qurilmalar ro‘yxati](https://github.com/liquidctl/liquidctl). Bu manbalar texnik tekshiruv uchun. Begona kod yoki modelni tarqatishdan oldin litsenziya va moslikni tekshir.

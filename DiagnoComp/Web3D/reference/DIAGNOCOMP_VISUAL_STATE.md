# DiagnoComp — Visual Design State

**Sana:** 2026-12-12  
**Vizual standart:** X-Ray Linear 3D / CAD Wireframe V1.0  
**Status:** LOCKED — muallif tomonidan tasdiqlangan  
**Repository:** https://github.com/incolb/diagnocomp

## 1. Loyiha mazmuni

DiagnoComp — Windows uchun apparat diagnostikasi va real vaqt monitoring dasturi. Turli konfiguratsiyadagi kompyuterlarga moslashishi, mavjud apparat komponentlari va o'qilishi mumkin bo'lgan ko'rsatkichlarni aniqlashi kerak. Vizual model monitoring ma'lumotlarini tushunarli tarzda aks ettirishi rejalashtirilgan.

Ushbu hujjat vizual yo'nalishni boshqa chatga o'zgartirmasdan ko'chirish uchun tayyorlangan. Bu dastur kodining amaldagi holati yoki to'liq loyiha hisoboti emas.

## 2. Tasdiqlangan referens

![DiagnoComp — LOCKED V1.0](DIAGNOCOMP_VISUAL_REFERENCE_V1.png)

**Referens fayli:** `DIAGNOCOMP_VISUAL_REFERENCE_V1.png`  
**Original fayl:** `a_highly_detailed_ultra_technical_diagnocomp_sy.png`  
**Generation ID:** `4c2975d8-71ff-46ed-8201-708b6f60a880`

Muallifning yakuniy qarori: “shu variantni lock qilish kerak. yaxshi shunda qolamiz”.

Yangi chatga ushbu MD bilan birga referens PNG faylini ham yuklash kerak. Referensdagi raqamlar, apparat nomlari va interfeys elementlari konseptual namuna; ular real telemetriya yoki tasdiqlangan funksional spetsifikatsiya emas.

## 3. Majburiy vizual standart

| Parametr | Talab |
|---|---|
| Asosiy uslub | X-Ray Linear 3D / CAD Wireframe |
| Geometriya | Hajmli, chiziqli, yarim shaffof |
| Detalizatsiya | Yuqori: komponentlar va ularning mayda konstruktiv detallari ko'rinadi |
| Korpus | Ingichka, xira neytral kulrang konturlar; yoritilmaydi |
| Passiv konstruksiya | Xira kulrang; neon yoki emissive effekt yo'q |
| Faol komponent | Sezilar-sezilmas och ko'k rang |
| Yuqori yuklama | Butun komponent bo'ylab bir tekis, xira qizil rang |
| Fon | To'q grafit, chalg'ituvchi bezaklarsiz |
| Yorug'lik | Minimal; kuchli glow, bloom va RGB effektlaridan qochish |
| Sirtlar | Chiziqli geometriya ustuvor; fotorealistik yopiq sirtlar ustun bo'lmasligi kerak |

### 3.1. Linear 3D talqini

- Kompyuter oddiy fotorealistik render yoki 2D konturli rasm bo'lmasligi kerak.
- Korpus va ichki komponentlarning fazoviy geometriyasi ingichka chiziqlar bilan ifodalanadi.
- Yarim shaffoflik orqali oldingi va orqadagi konstruktiv qismlar ko'rinadi.
- PCB, radiator qanotchalari, ventilyator parraklari, kontaktlar, slotlar, mahkamlash elementlari, kabel va ulagichlar kabi detallar ham chiziqli uslubda tasvirlanadi.
- Detalizatsiyani oshirish asosiy uslubni yo'qotish yoki ortiqcha vizual shovqin hosil qilish hisobiga bo'lmasligi kerak.

### 3.2. Rang indikatsiyasi

Rang dekoratsiya emas, komponent holatini ifodalash vositasi.

- Korpus, ramka va passiv konstruktiv qismlar doimo neytral kulrang qoladi.
- Normal ishlayotgan faol qismlar yengil och ko'k bo'lishi mumkin.
- Yuqori yuklamadagi komponent to'liq qizil tusga o'tadi. Masalan, GPU yuklamada bo'lsa, uning korpusi, PCB, radiator, ventilyatorlar va boshqa ichki detallari bir xil qizil rang tizimida aks ettiriladi.
- Faqat markaz, chip yoki ayrim konturlar qizarishi yetarli emas.
- Qizil rang qo'shni komponent yoki umumiy korpusga tarqalmasligi kerak.
- Qizil va ko'k ranglarning intensivligi past, nazoratli va sezilar-sezilmas bo'lishi kerak.
- Yuqori yuklama va yuqori harorat bir xil narsa emas. Kelajakdagi monitoring integratsiyasida qaysi metrika rangni boshqarayotgani aniq bo'lishi kerak.

## 4. Qilinmasligi kerak bo'lgan o'zgarishlar

- Gaming RGB, kuchli neon, yorqin emissive korpus yoki cyberpunk bezaklari.
- Linear 3D uslubini fotorealistik plastik/metall renderga almashtirish.
- Faqat GPU yoki CPU markazini qizartirib, qolgan komponentni boshqa rangda qoldirish.
- Tasdiqlangan asosiy uslubni muallif ruxsatisiz almashtirish.
- Konsept rasmini haqiqiy interaktiv 3D model yoki real monitoring natijasi deb taqdim etish.

## 5. Keyingi bosqich uchun takliflar (hali tasdiqlanmagan)

1. Tasdiqlangan referens asosida interfeyssiz, alohida desktop PC 3D assetini tayyorlash.
2. Korpus, motherboard, CPU, GPU, RAM, storage, PSU va cooling qismlarini mustaqil boshqariladigan 3D segmentlarga ajratish.
3. Wireframe va yarim shaffoflikni saqlagan holda har bir segment rangini alohida boshqarish.
4. Modelni real telemetriyaga ulash; yuklama, harorat va ma'lumot mavjud emas holatlarini farqlash.
5. Turli apparat konfiguratsiyalari (masalan, diskret GPUsiz qurilma yoki laptop) uchun moslashuvchan vizualizatsiya yo'nalishini ishlab chiqish.
6. 3D renderning CPU/GPU resurs sarfini o'lchash va monitoring dasturiga mos optimallashtirish.

3D texnologiya, model fayl formati, polygon budget, aniq rang kodlari, opacity qiymatlari, yuklama chegaralari va yangilanish chastotasi hali ushbu suhbatda belgilanmagan. Ular alohida texnik qaror sifatida ko'rib chiqiladi. Universal vizual model real qurilmaning fizik geometriyasiga avtomatik ravishda aynan mos tushadi deb faraz qilinmasin.

## 6. Amaldagi holat

- [x] Dastlabki vizual konsepsiyalar ko'rib chiqildi.
- [x] X-Ray Linear 3D yo'nalishi tanlandi.
- [x] Passiv kulrang, faol och ko'k va yuqori yuklamada xira qizil rang tizimi kelishildi.
- [x] V1.0 yakuniy konsepti muallif tomonidan tasdiqlandi va LOCK qilindi.
- [ ] Haqiqiy tahrirlanadigan 3D model tayyorlash (ushbu suhbatda bajarilmagan).
- [ ] Interaktiv vizualizatsiya va monitoring integratsiyasi (ushbu suhbatda bajarilmagan).
- [ ] Ishlash tezligi, moslik va resurs sarfi testlari (ushbu suhbatda bajarilmagan).

Repository kodi ushbu vizual suhbat davomida tekshirilmagan va o'zgartirilmagan.

## 7. Yangi chat uchun instruktsiya

Ushbu hujjat va unga biriktirilgan PNG — DiagnoComp vizual dizaynining tasdiqlangan baseline referensi. Ishni noldan konsepsiya izlashdan boshlama. LOCK qilingan X-Ray Linear 3D uslubini, yarim shaffof geometriyani, nurlanmaydigan kulrang konstruksiyani va minimal rang indikatsiyasini saqla. Keyingi topshiriqlar doirasida detalizatsiya, texnik aniqlik, interaktivlik va unumdorlikni rivojlantir. Asosiy vizual yo'nalishni o'zgartirish uchun muallifning aniq ruxsati talab qilinadi. Tasdiqlangan talablarni yangi takliflar va implementatsiya holatidan ajratib ko'rsat. Muallif bilan o'zbek tilida muloqot qil, texnik identifikatorlarni ingliz tilida saqla.

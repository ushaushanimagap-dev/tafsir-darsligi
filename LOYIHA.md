# LOYIHA: Tafsir darsligi

Bu fayl Project bilimlar bazasi uchun. Unda loyiha bo'yicha kelishilgan hamma narsa jamlangan. Sana: 2026-12-05.

## 1. Loyiha nima

- «Tafsir darsligi»: madrasa talabalari uchun Tafsir al-Jaloloyn **usullari** (uslubi) bo'yicha qo'llanma.
- Bu yangi tafsir emas. Maqsad oyat tafsiri emas, Jaloloyn sohibining tafsir uslubini o'rgatish.
- Repo: https://github.com/ushaushanimagap-dev/tafsir-darsligi
- Manbalar:
  - Jaloloyn: OpenITI 0925AH, nusxa JK000818-ara1.
  - Hoshiyatus-Soviy: OpenITI 1250AH; to'liq, lekin sahifalanmagan.
  - Futuhotul ilohiya (Sulaymon Jamal): OpenITI 1225AH; tuzatilmagan OCR.
  - turath.io da ikkala hoshiyaning skaner PDF'lari bor.
- Matn ogohlantirishlari (hozircha topilganlar):
  - OpenITI ba'zi oyat lemmalarini Hafsga o'zgartirgan: 1:4 «ملك», 2:259 «ننشرها», 3:146 «قتل». Qoida: lemma Jaloloynning «وفي قراءة / ومن قرأ» so'ziga zid bo'lsa, Soviy lemmasiga ergashamiz.
  - 1:5 da «ونطلب» emas, «وبطلب» bo'lishi kerak.

## 2. Asosiy qoidalar (kelishuvlar)

- Har bir ibora uchun asosiy savol: «Muallif buni nega yozdi?»
- Faqat Jaloloynning o'zi aytgan narsa tushuntiriladi. Hoshiyalar faqat uning so'zini izohlash yoki tasdiqlash uchun keltiriladi.
- Bir iborada bir necha usul bo'lishi mumkin («usullar jamlanishi»). Buni o'rgatish talabaning istixroj salohiyatini ochadi.
- Muallifning qiroat mazhabi butun kitobdan keyin aniqlanadi.
- «Ishning sababi»: muqaddar savol va uning javobi musannifning zehnida bo'lgan; o'sha davr talabalari uni ochiq aytilmasa ham tushungan. Bugun uni ochiq bayon qilish kerak.
- Tekshirilmagan narsani aytmaymiz. Tekshirilmagan bo'lsa, «tekshirilmagan» deb yozamiz.
- Muqaddima rejasi: yangi usul chiqsa, to'liq tushuntiriladi; takrorlansa, faqat nomi aytiladi. Hamma usullar ajralgach, Fotiha «Muallif buni nega yozdi?» savoli bilan qayta ko'riladi.

## 3. Usullar ro'yxati (13 ta)

1. **Sura taqdimi**: tafsirdan oldin sura haqida ma'lumot beriladi.
2. **Ixtilof bayoni**: muallifning o'zi ixtilofni ochiq aytadi.
3. **Mahzufni taqdir qilish**: aytilmagan so'z o'rniga qo'yiladi.
4. **Muqaddar savolga javob**: yozilmagan savolga javob beriladi.
5. **Bir necha tarkib yoki qovl**: muallif bitta o'qishni yozadi, boshqalari sharhlardan ma'lum bo'ladi.
6. **Lafzni izohlash**: so'z sinonim, ta'rif yoki asli bilan ochiladi.
7. **Aqidaviy tanzih**: Alloh sifatining lug'aviy ma'nosi munosib bo'lmasa, Allohga yarasha ma'noda izohlanadi.
8. **Qiroat bayoni**: muallif qiroatni eslatib, boshqa o'qishni va uning ma'nosini yoki nahviy natijasini aytadi.
9. **Qur'ondan shohid keltirish**: izoh boshqa oyat bilan tasdiqlanadi yoki o'xshash holga qiyoslanadi.
10. **Murodni ta'yin qilish**: umumiy ibora nimani anglatishini aniq aytadi.
11. **Balog'iy nuktani bayon qilish**: so'z tartibi kabi balog'iy nozik ma'noni ochadi.
12. **Umumiylikni bayon qilish**: «وغيره» kabi qo'shimcha bilan so'z bir turga cheklanmaganini ko'rsatadi.
13. **I'robni bayon qilish**: so'zning gapdagi nahviy vazifasini (badal, sifat) aytadi.

Qarorlar:
- «Ixtilofni tarjih bilan keltirish»: muallif bir qovlni tanlagan joyda yoziladi. Misol: Fotiha «مكية» (bir necha qovl, makkiy tanlangan). «Ixtilof bayoni»: muallif qovllarni ochiq aytganda. Misol: basmala.
- Mahzufdan chiqqan muqaddar savol «Mahzufni taqdir qilish» ichida ko'riladi. Mahzuf jumlani sahih qilish uchun taqdir qilinadi. Misol: Yusuf 82 «واسأل القرية» → «أهلها».
- «جملة خبرية قصد بها الثناء» — «Bir necha tarkib» deb tasniflanadi: lafzan xabariya, ma'nan inshoiya; ikki jihat birga olingan.
- Nomzod usullar: «Qayd bilan cheklash» («لأهله»), «Atf bilan qisqartirish» («وبطلب»).

## 4. Darslik formati (yakuniy kelishilgan)

Ikki shakl:

**(a) Qisqa qo'llanma** (`darslik/01-fotiha.md`): Jaloloynning har bir iborasi uchun bir satr — usul.

**(b) Dalilli kitob shakli** (`darslik/01-fotiha-dalilli.md`):
- **Yagona andoza (2026-12-05).** Har oyat (va sura taqdimi) bir xil tuziladi:
  1. Sarlavha (`## N-oyat`), ostida oyat iqtibosi.
  2. «Muallif bu yerda shunday yozganlar:» — Jaloloynning shu yerdagi izohi to'liq, arabcha iqtibos.
  3. Ostida butun izohning o'zbekcha ma'nosi, «» ichida.
  4. «Bu izohdan chiqadigan usullar:» — jadval: | № | Usul | Ibora |, arabcha ibora o'ng ustunda (o'ngga tekislangan). Faqat arabcha, izoh yo'q. Iboralar ketma-ket va to'liq: butun izoh qoldiqsiz bo'linadi, «...» bilan qisqartirilmaydi.
  5. Har usul alohida blok, `---` bilan ajratiladi: ro'yxatdagi o'sha arabcha ibora aynan iqtibos → qalin usul nomi → tushuntirish → «Bu borada N qovl bor:» (bandlar «Kim — nima.») → «Muallif … tanlaganlar» → «Dalil: …». Blok oldida qisqa izoh satri yozilmaydi.
- Arabcha ibora alohida iqtibos satrida.
- Qisqa gap: arabchadan ko'rinib turgan narsa takrorlanmaydi.
- Usul nomi alohida satrda qalin sarlavha bo'lib turadi.
- Ixtilofda: «Bu borada N qovl bor»; har qovl alohida satrda («kimlar — nima degan»); keyin «Muallif … tanlagan/tanlamagan»; keyin «Dalil: …».
- O'zbekcha gap ichida arab yozuvi yo'q (lotincha translitatsiya). Arabcha iqtibos alohida satrda, ostida o'zbekcha ma'nosi.
- Olimlar va muallif uchun hurmat ko'plik fe'llari.
- Birinchi tilga olishda: «Futuhotul ilohiya sohibi» va «Jaloloynga hoshiya yozgan Ahmad Soviy».
- Satr raqami, fayl nomi, kod va HTML yozilmaydi.
- Yozishda skill'lar: uzbek-humanizer va uzbek-adabiy-dars-uslubi.
- Lotin yozuvi.

**Ish tartibi:** foydalanuvchi har bir satrni alohida ko'rib chiqadi. Satr tasdiqlansa, keyingisiga o'tiladi.

## 5. Ish holati (2026-12-05)

- Fotiha tahlili tugagan: 13 usul, `fotiha-usullari.md`, `usullar.md`.
- Butun Fotiha uchun qisqa qo'llanma tayyor.
- Kitob shakli: sura taqdimi (3 blok) tasdiqlangan. 2-oyat: «جملة خبرية» bloki tasdiqlangan; «مالك لجميع الحمد» bloki yozilgan, ko'rib chiqishni kutyapti.
- Keyingi: «مالك ... أو مستحق لأن يحمدوه».
- Muqaddima: qoralama bor (`darslik/00-muqaddima.md`), keyin qayta yoziladi.
- `ish/05-oyat-dars.md` eski uzun nusxa, tafsirga og'ib ketgan. Uni namuna qilmang.

## 6. Ochiq savollar

- «بالهداية» «Qayd bilan cheklash» ning ikkinchi misoli bo'lsinmi? Shunda u to'liq usul bo'ladi.
- Alloh uchun olmoshlar kichik harfdami (uslub skill'i qoidasi) yoki bosh harfdami?

## 7. Kelajak rejasi: qayta nashr va QR

- Jaloloynni klassik tartibda qayta nashr qilish: o'rtada Qur'on, chetda Jaloloyn.
- Foydalanuvchi bosma nashrni beradi. Nashr madrasa nomidan chiqariladi.
- **1-bosqich:** butun kitob uchun bitta QR, qo'llanma sahifasiga olib boradi. O'quvchi bet raqamini kiritadi va shu bet qo'llanmasini oladi. Buning uchun bosma nashrdan «bet → oyatlar» xaritasi kerak. Joylash: GitHub Pages (bepul, doimiy, kirishsiz). Claude.ai artifakti Claude akkauntisiz odamlarga ochiladimi — tekshirilmagan.
- **2-bosqich (keyin):** har nusxaga alohida kod, login va parol. Buning uchun foydalanuvchi akkauntlari bor kichik server kerak. Har nusxa uchun bosma narxi noma'lum; bosmaxonadan so'rash kerak.
- Bosishdan oldin matn bosma nashr bilan solishtirib tekshiriladi.

## 8. Ish uslubi (foydalanuvchi qoidalari)

- Javob qisqa, o'zbekcha, «siz» deb murojaat bilan.
- Har ish boshida: model maslahati, vaqt, to'xtashlar soni, taxminiy token.
- Chat agenti koordinator; ish subagentlarga beriladi (mexanik ish — Sonnet, yozish — Opus, audit — Fable).
- Klassik matnlar OpenITI'dan olinadi.

## 9. Fayllar xaritasi

- `README.md` — loyiha tavsifi: kitob va mualliflar.
- `usullar.md` — Jaloloyn usullari: umumiy jadval (13 usul), har biriga Fotihadan misol va sharhlar.
- `fotiha-usullari.md` — Fotiha usullari tahlili: muqaddima va asosiy savol.
- `darslik/01-fotiha.md` — Fotiha bo'yicha qisqa qo'llanma (bir iborada bir satr).
- `darslik/01-fotiha-dalilli.md` — Fotiha, dalilli kitob shakli (ish davom etmoqda).
- `darslik/00-muqaddima.md` — muqaddima qoralamasi.
- `darslik/04-muqaddar-savolga-javob.md` — «Muqaddar savolga javob» darsi (qoralama dars matni).
- `darslik/manba-xaritasi.md` — ichki fayl: har iqtibos manbasi (satr raqamlari shu yerda).
- `darslik/_eski/` — eski nusxalar (muqaddima v1, uzun Fotiha).
- `ish/01-fotiha.md` — «ish» materiali: uch manbadan Fotiha matni, o'zgartirilmagan.
- `ish/05-oyat-dars.md` — eski uzun dars, namuna emas.
- `ish/muqaddima-uchun.md` — muqaddima uchun qaydlar (asosiy qoida, ishning sababi, reja, matn ogohlantirishi).
- `manba/` — manba matnlari (OpenITI): Jaloloyn, `hoshiyatus-soviy/`, `futuhotul-ilohiyya/` (har biri matn va .yml).

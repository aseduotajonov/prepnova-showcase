# PrepNova

**IELTS'ga tayyorlanish platformasi: haqiqiy imtihon ko'rinishidagi vaqtli testlar, Writing uchun AI baholash va natijalarni kuzatish. Jonli: [prepnova.uz](https://prepnova.uz)**

> Bu sahifa loyihaning namoyishi (portfolio). Manba kodi yopiq, shuning uchun bu repoda yo'q. Savollar bo'lsa, GitHub profilim orqali murojaat qiling.

![Bosh sahifa](screens/bosh-sahifa-light.png)

## Muammo va yechim

O'zbekistonda IELTS'ga tayyorlanayotganlar mashq matnlarini topa oladi, lekin kompyuterdagi imtihon ko'rinishida vaqt bilan mashq qilish va Writing bo'yicha tez fikr olish qiyin. Writing'ni odatda o'qituvchi tekshirib berishini kutish kerak.

**PrepNova** shuni hal qiladi: narxlar so'mda, lug'at vositalarida o'zbekcha tarjima bor, Writing javobi topshirilishi bilanoq to'rtta IELTS mezoni bo'yicha baho va izoh oladi. Sayt bu baholar rasmiy emas, mashq uchun taxmin ekanini ochiq aytadi.

## Nimalar qila oladi

**O'quvchi uchun**
- Listening va Reading: kompyuterdagi imtihon ko'rinishida vaqtli testlar
- Bepul diagnostika testi, mini mock va to'liq mock imtihonlar
- Writing Task 1 va Task 2: har bir mezon bo'yicha AI baho va qayta yozish uchun maslahat
- Ask AI: o'quvchining o'z natijalarini biladigan yordamchi chat
- Xatolar daftari, lug'at (o'zbekcha tarjima bilan) va kartochkalar bilan takrorlash
- Natijalar dinamikasi va doim bitta aniq keyingi qadam
- Qorong'i va yorug' mavzu, telefonda ham qulay

**Administrator uchun**
- Testlar, maqolalar, foydalanuvchilar va tariflarni boshqarish paneli
- Audio va rasmlarni brauzerdan to'g'ridan-to'g'ri yuklash
- Tarif so'rovlari va server xatolari Telegram bot orqali keladi

## Ilova ichida

![Boshqaruv paneli](screens/panel.png)

| | |
|---|---|
| ![Barcha testlar](screens/testlar.png) | ![Natijalar](screens/natijalar.png) |
| Barcha testlar va davom ettirish | Natijalar va band o'sishi |
| ![Listening](screens/listening.png) | ![Reading](screens/reading.png) |
| Listening: audio, taymer, savollar paneli | Reading: matn va savollar yonma-yon |
| ![Writing](screens/writing.png) | ![To'liq mock](screens/full-mock.png) |
| Writing: so'z sanagich, avtomatik saqlash | To'liq mock: Listening, Reading, Writing ketma-ket |
| ![Ask AI](screens/ask-ai.png) | ![Lug'at](screens/lugat-tanlash.png) |
| Ask AI: IELTS bo'yicha yordamchi | Lug'at: ma'noni tanlash, o'zbekcha tarjima bilan |

> Ichki skrinshotlar mening o'z test akkauntimdan olingan. Test matnlari, savollar va test nomlari mualliflik huquqi sababli xiralashtirilgan.

## Sayt sahifalari

| | |
|---|---|
| ![Qorong'i mavzu](screens/bosh-sahifa-dark.png) | ![Imkoniyatlar](screens/imkoniyatlar.png) |
| Qorong'i mavzu | Imkoniyatlar |
| ![Kirish](screens/kirish.png) | ![Tariflar](screens/tariflar.png) |
| Kirish: Google yoki email | Tariflar (hozircha tariflar qo'lda, bepul beriladi) |

| Telefonda |
|---|
| ![Telefon](screens/telefon.png) |

## Arxitektura

![Arxitektura](screens/arxitektura.png)

Bitta Next.js ilovasi Vercel'da ham sahifalarni, ham API'ni beradi. Ma'lumotlar Neon Postgres'da, audio va rasmlar Cloudflare R2'da. Writing baholash va Ask AI Groq orqali ishlaydi; AI provayderi bitta modulda tanlanadi, shuning uchun uni bitta sozlama bilan almashtirish mumkin.

## Ishonchlilik va xavfsizlik

- Kirish, ro'yxatdan o'tish, parol tiklash, AI va yuklashlarda urinishlar cheklangan; cheklov hisoblagichlari bazada turadi, shuning uchun serverless nusxalar orasida ham ishlaydi
- Ro'yxatdan o'tish va parol tiklashda bot tekshiruvi (Cloudflare Turnstile)
- Rollar server tomonida tekshiriladi, admin sahifalari faqat admin uchun
- Parol almashtirilganda barcha qurilmalardagi sessiyalar yopiladi
- Ma'lumot o'zgartiradigan so'rovlar faqat saytning o'zidan qabul qilinadi
- Writing baholash bepul AI tarifining cheklovlariga moslangan: rad etilgan so'rov kichikroq hajm bilan qayta yuboriladi, hammasi muvaffaqiyatsiz bo'lsa o'quvchi baribir mahalliy mashq izohini oladi
- 230 ta unit test (42 fayl): javoblarni tekshirish, Writing baholash qoidalari, ko'chirilgan matnni aniqlash, cheklovlar va boshqalar

## Holati

- 2026-yil dekabrdan [prepnova.uz](https://prepnova.uz) da ishlaydi, birinchi foydalanuvchilar bor
- Speaking bo'limi hozircha o'chirilgan: nutqni baholash xarajati hal bo'lgach qaytadi
- To'lov tizimlari ulanmagan: hozir maqsad mahsulotni sinash va foydalanuvchi yig'ish, shuning uchun tariflar Telegram bot orqali qo'lda, bepul beriladi
- Keyingi qadamlar: foydalanuvchilar duch kelgan muammolarni birinchi tuzatish, testlarni har bir push'da avtomatik ishga tushirish (CI)

## Mening rolim

Loyihani yolg'iz o'zim yarataman va yuritaman: nimani va qaysi tartibda qilishni hal qilaman, barcha production xizmatlarini (Vercel, domen, Neon, R2, Resend, Groq, Google kirish, Turnstile, Telegram botlar) o'zim sozlaganman va qaysi o'zgarish chiqishini o'zim tanlayman. Kodning katta qismini AI kod yordamchilari mening ko'rsatmalarim bo'yicha yozgan.

## Texnologiyalar

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · Prisma 7 · PostgreSQL (Neon) · NextAuth · Groq AI · Cloudflare R2 · Resend · Cloudflare Turnstile · Telegram Bot API · Vercel

PrepNova mustaqil loyiha, IELTS, British Council, IDP yoki Cambridge bilan bog'liq emas.

© Barcha huquqlar himoyalangan.

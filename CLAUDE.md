# Loyiha: efootball-turnir

eFootball turnirlari uchun Telegram Mini App.

## Foydalanuvchi haqida
Dasturlashni umuman bilmaydi, faqat telefondan ishlaydi. O‘zbek tilida yozing. Undan biror ish kerak bo‘lsa, tugma nomlarigacha qadamma-qadam tushuntiring. Maxfiy kalitlarni chatga yoki kodga yozdirmang.

## Texnologiya
- Next.js (TypeScript), Tailwind, Telegram WebApp SDK
- Supabase (ma’lumotlar bazasi)
- Vercel (hosting)

## Dizayn
Mobil uchun, juda qulay va professional. Telegram yorug‘/qorong‘i mavzusiga moslashsin. Pastki menyu: Turnirlar, Mening o‘yinlarim, Reyting, Profil. Yuklanish, bo‘sh holat va xato ekranlari bo‘lsin. Til: o‘zbek.

## Foydalanuvchi funksiyalari
- Majburiy kanal obunasi (obunasiz ilova ochilmaydi)
- Ro‘yxatdan o‘tish: eFootball nik va ID
- Turnirga qo‘shilish, qoidalar, ishtirokchilar, jadval
- Natija yuborish (hisob va skrinshot), raqib tasdiqlaydi yoki e’tiroz bildiradi
- Reyting va o‘yinlar tarixi

## Admin panel (faqat ADMIN_ID)
- Turnir yaratish va tahrirlash; formatni admin tanlaydi: play-off, guruh + play-off, liga
- Jadvalni avtomatik tuzish, natija va e’tirozlarni hal qilish
- Statistika
- Barcha foydalanuvchilarga xabar yuborish (Telegram limitlariga rioya qilib)

## To‘lov
Hozircha hamma turnir bepul. Keyin Telegram Stars qo‘shiladigan qilib tuzing.

## Xavfsizlik
- Har bir so‘rovda Telegram initData serverda tekshirilsin
- Admin huquqi serverda tekshirilsin
- SUPABASE_SECRET_KEY faqat serverda ishlatilsin, jadvallarda RLS yoqilsin
- Xabar yuborish uchun requestWriteAccess orqali ruxsat so‘ralsin

## Muhit o‘zgaruvchilari (Vercel’da saqlanadi)
- BOT_TOKEN
- ADMIN_ID = 7936267470
- CHANNEL_USERNAME = @mephnavo
- SUPABASE_URL
- SUPABASE_SECRET_KEY

## Deploy tartibi
1. Kodni tekshiring: `npm run build` xatosiz o‘tsin.
2. Baza jadvallari uchun `supabase.sql` faylini yarating.
3. O‘zgarishlarni GitHub’dagi `main` branchga yetkazing (yoki Pull Request ochib, foydalanuvchiga Merge qilishni o‘rgating).
4. Vercel GitHub’ga ulangan: `main` yangilansa, production deploy avtomatik bo‘ladi. Token kerak emas.

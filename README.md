# YouTube

YouTube kanalini yuritish uchun Claude Code ko'nikmalari (skills).

Ko'nikmalar `.claude/skills/` papkasida turibdi. Shu loyiha bilan Claude Code sessiyasini
ochsangiz, ular avtomatik yuklanadi va `/yt-script` kabi buyruqlar ishlaydi.

## Ko'nikmalar

| buyruq | nima qiladi |
| --- | --- |
| `/yt-script` | G'oyadan ssenariy: 21 formula asosida 5 ta ochilish jumlasi (hook), baholangan, so'ng to'liq matn |
| `/yt-package` | Sarlavha va muqova (thumbnail) matnini birga yozadi va tekshiradi |
| `/yt-edit` | Transkriptdan montaj ro'yxati: bo'sh joylar, ortiqcha so'zlar, qayta olishlar, vaqt belgilari bilan |
| `/yt-comment` | Izohlarni saralaydi va sizning uslubingizda javob yozadi |
| `/yt-plan` | Vaqtingizga mos haftalik yoki oylik reja |
| `/yt-viral` | Sohangizda nima ishlayotganini topadi va tartiblaydi |
| `/yt-retention` | YouTube Studio'dagi tomoshabinlarni ushlab qolish (retention) eksportini o'qib, odamlar qayerda chiqib ketganini ko'rsatadi |
| `/yt-shorts` | Uzun videodan Shorts uchun bo'laklar topadi |
| `/yt-seo` | Tavsif, teglar va qidiruv uchun matn |
| `/yt-chapters` | Transkriptdan bo'limlar (chapters) |
| `/yt-audit` | Butun kanal tahlili va birinchi navbatda tuzatiladigan bitta narsa |

## Uslub profili

`templates/voice.md` faylini to'ldirib, `~/.claude/youtube/voice.md` ga nusxalang.
Yoki Claude'ga uchta videongizni berib, "voice.md ni shulardan yoz" deng.

## Manba

Ko'nikmalar [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill)
loyihasidan olingan (commit `a2feb21`), MIT litsenziyasi asosida. Litsenziya matni `LICENSE` faylida.

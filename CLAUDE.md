# NOBEKMEDIA AI VIDEO STUDIO — loyiha qoidalari

Bu repozitoriy ochiq (public). Ishni boshlashdan oldin shu qoidalarni o'qing.

## Til

- Muallif bilan o'zbek tilida gaplashing.
- Raqamlarni so'z bilan yozing (bir, ikki, uch), chunki matn ovozli o'qiladi.

## Ochiq repozitoriy xavfsizligi

- Parol, API kalit, shaxsiy akkaunt ma'lumotlari va maxfiy narsalar yozilmaydi.
- Hali ochilmagan syujet sirlari (masalan, serial oxiridagi burilishlar) bu yerga yozilmaydi. Ular muallifning Google Drive hujjatlarida saqlanadi.
- Nashr qilish, o'chirish yoki ochiq kanallarda katta o'zgarish qilish faqat muallif ruxsati bilan.

## Kanon

- Serial qoidalari: `KICHKINTOY/series-bible.md`
- Qahramonlar va davomiylik: `KICHKINTOY/character-continuity.md`
- Kanon o'zgarsa, avval muallif tasdiqlaydi, keyin shu hujjatlar yangilanadi.
- Ochiq savollar `character-continuity.md` oxirida turadi. Ularni o'zingiz taxmin bilan hal qilmang, muallifdan so'rang.

## Klip formati

- Har seriya sakkizta klipdan, har klip sakkiz soniya (Google Flow).
- Bitta klip: bitta sahna, bitta mavzu, sakkiz soniya ichida boshlanib tugaydi.
- Dialog qisqa bo'lishi shart.
- Tayyor klip promptini qayta yuborish shart emas, avval qaysi klip tayyorligini aniqlang.

## Yordamchi agentlar

`.claude/agents/` papkasida:

- `continuity-tekshiruvchi` — ssenariy yoki promptni kanonga qarshi tekshiradi.
- `flow-prompt-yozuvchi` — bitta klip uchun Flow prompti yozadi.
- `ssenariy-puxtalovchi` — sahnani kulgiliroq va qisqaroq qiladi.

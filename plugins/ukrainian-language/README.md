# Грамотна українська

Два скіли за чинним «Українським правописом» (редакція 2019 року, офіційне видання 2026 року):

- **ukrainian-spellcheck** виправляє текст із міткою «Т:», звіряє правки з текстом Правопису й указує потрібний параграф.
- **ukrainian-writing** допомагає Claude самому писати без помилок і кальок. Листи, дописи й документи він звіряє з Правописом, а у звичайних відповідях перевіряє лише сумнівні слова.

Текст Правопису встановлюється разом із плагіном, завантажувати його окремо не треба.

Це неофіційний проєкт. Важливі тексти перечитуйте самостійно.

## Як користуватися

Щоб виправити текст, почніть повідомлення з мітки **Т:** і вставте текст після неї. Літера може бути українською або латинською, великою чи малою.

Усе без цієї мітки Claude вважає звичайним запитанням або завданням: відповідає на нього й помилок не виправляє.

Приклади повідомлень:

- «Т: Прийміть участь у нашому міроприємстві на протязі тижня»: Claude виправить текст.
- «Як правильно відмінити прізвище Мельник?»: Claude відповість на запитання.

## Дані та приватність

Скіли складаються лише з текстових інструкцій і тексту Правопису. Вони не запускають програм, нікуди не надсилають даних і нічого не зберігають. Ваш текст обробляє тільки Claude.

## Якщо щось не працює

- Скіл не спрацював: перевірте, чи повідомлення починається саме з мітки «Т:» із двокрапкою.
- Знайшли помилку: напишіть про неї в розділі Issues репозиторію цього плагіна на GitHub.

## In English

This plugin contains two text-only skills for Ukrainian. **ukrainian-spellcheck** corrects Ukrainian text when the message starts with the label “Т:” in Cyrillic or Latin script, fixing spelling, punctuation, grammar and calques from Russian, and explains the main changes. **ukrainian-writing** guides Claude's own Ukrainian writing. Both follow the official Ukrainian orthography. The plugin includes the text of the 2026 official edition, an official state document reformatted for search, so that both skills can check the rules without downloading anything. The plugin runs no code, connects to no servers, and collects or stores no data. It is an independent project, not affiliated with any government body or with Anthropic.

## Ліцензія

MIT. Можна вільно користуватися, змінювати й поширювати. Повний текст є у файлі LICENSE.

Текст «Українського правопису» в теці pravopys є офіційним документом, ліцензія MIT на нього не поширюється. Джерело: видання Національної комісії зі стандартів державної мови 2026 року, перероблене для пошуку.

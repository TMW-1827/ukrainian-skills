# Грамотна українська для Claude та інших ШІ

Два безкоштовні скіли за чинним «Українським правописом» (редакція 2019 року, офіційне видання 2026 року):

- **ukrainian-spellcheck** виправляє текст із міткою «Т:», звіряє правки з текстом Правопису й указує потрібний параграф.
- **ukrainian-writing** допомагає Claude самому писати без помилок і кальок. Листи, дописи й документи він звіряє з Правописом, а у звичайних відповідях перевіряє лише сумнівні слова.

Текст Правопису встановлюється разом із плагіном, завантажувати його окремо не треба.

Це неофіційний проєкт. Важливі тексти перечитуйте самостійно.

## Як підключити в Claude

Потрібен браузер або програма Claude для комп'ютера. Підходить будь-який тариф.

1. Відкрийте [claude.ai/customize](https://claude.ai/customize) і перейдіть на вкладку **Plugins**.
2. Натисніть **Add**, потім **Add marketplace**, далі **Add from a repository**.
3. Вставте `TMW-1827/ukrainian-skills`.
4. На вкладці **Discover** виберіть **Грамотна українська** (ukrainian-language) і натисніть **Add**.

## Як підключити в Claude Code

```
claude plugin marketplace add TMW-1827/ukrainian-skills
claude plugin install ukrainian-language@tmw-ukrainian-skills
```

## Інші ШІ (ChatGPT, Gemini тощо)

Скопіюйте весь текст із файлу [dlia-inshykh-shi.md](dlia-inshykh-shi.md) в інструкції свого ШІ або надішліть його першим повідомленням у чаті.

## Як користуватися

Щоб виправити текст, почніть повідомлення з мітки **Т:** і вставте текст після неї. Літера може бути українською або латинською, великою чи малою.

Усе без цієї мітки ШІ вважає звичайним запитанням або завданням: відповідає на нього й помилок не виправляє.

**Приклади**

- `Т: Прийміть участь у нашому міроприємстві на протязі тижня`: ШІ виправить текст.
- `Як правильно відмінити прізвище Мельник?`: ШІ відповість на запитання.

## Дані та приватність

Скіли складаються лише з текстових інструкцій і тексту Правопису. Вони не запускають програм, нікуди не надсилають даних і нічого не зберігають. Ваш текст обробляє тільки той ШІ, яким ви користуєтеся.

## Якщо щось не працює

- Скіл не спрацював: перевірте, чи повідомлення починається саме з мітки «Т:» із двокрапкою.
- Знайшли помилку: напишіть про неї в [Issues](https://github.com/TMW-1827/ukrainian-skills/issues).

## In English

This plugin contains two text-only skills for Ukrainian. **ukrainian-spellcheck** corrects Ukrainian text when the message starts with the label “Т:” in Cyrillic or Latin script, fixing spelling, punctuation, grammar and calques from Russian, and explains the main changes. **ukrainian-writing** guides Claude's own Ukrainian writing. Both follow the official Ukrainian orthography. The plugin includes the text of the 2026 official edition, an official state document reformatted for search, so that both skills can check the rules without downloading anything. The plugin runs no code, connects to no servers, and collects or stores no data. It is an independent project, not affiliated with any government body or with Anthropic.

## Ліцензія

[MIT](LICENSE): можна вільно користуватися, змінювати й поширювати.

Текст «Українського правопису» в теці pravopys є офіційним документом, ліцензія MIT на нього не поширюється. Джерело: видання Національної комісії зі стандартів державної мови 2026 року, перероблене для пошуку. [Оригінал на сайті Комісії](https://mova.gov.ua/diyalnist-i-proyekti/termini/pravopys-ukrainskoi-movy).

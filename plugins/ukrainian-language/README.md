# Грамотна українська для Claude та інших ШІ

Два безкоштовні скіли за чинним «Українським правописом» (редакція 2019 року, офіційне видання 2026 року):

- **ukrainian-spellcheck** виправляє текст, який ви надіслали, і коротко пояснює головні правки.
- **ukrainian-writing** допомагає Claude самому писати без помилок і кальок.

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

Скопіюйте весь текст із файлу [dlia-inshykh-shi.md](https://github.com/TMW-1827/ukrainian-skills/blob/main/dlia-inshykh-shi.md) в інструкції свого ШІ або надішліть його першим повідомленням у чаті.

## Як користуватися

| Що написати на початку | Що станеться |
|---|---|
| `Т:` або `Текст:` | ШІ виправить усе, що далі |
| `П:` або `Питання:` | ШІ відповість на запитання |

Без мітки ШІ сам визначить, що йому надіслали: на запитання відповість, а готовий текст (лист, допис, оголошення) виправить.

**Приклади**

- `Т: Прийміть участь у нашому міроприємстві на протязі тижня`
- `Перевір цей лист: ...`
- `Як правильно відмінити прізвище Мельник?`

## Дані та приватність

Скіли складаються лише з текстових інструкцій. Вони не запускають програм, нікуди не надсилають даних і нічого не зберігають. Ваш текст обробляє тільки той ШІ, яким ви користуєтеся.

## Якщо щось не працює

- Скіл не спрацював: почніть повідомлення з `Т:` або попросіть «виправ цей текст за правописом».
- ШІ виправив запитання замість відповіді: почніть його з `П:`.
- Знайшли помилку: напишіть про неї в [Issues](https://github.com/TMW-1827/ukrainian-skills/issues).

## In English

This plugin contains two text-only skills for Ukrainian. **ukrainian-spellcheck** corrects Ukrainian text the user submits (spelling, punctuation, grammar, calques from Russian) and explains the main changes. **ukrainian-writing** guides Claude's own Ukrainian writing. Both follow the official Ukrainian orthography (2019 edition). The plugin runs no code, connects to no servers, and collects or stores no data. It is an independent project, not affiliated with any government body or with Anthropic.

## Ліцензія

[MIT](https://github.com/TMW-1827/ukrainian-skills/blob/main/LICENSE): можна вільно користуватися, змінювати й поширювати.

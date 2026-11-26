# English IPA → Кириллица

Небольшой офлайн-конвертер английской фонетической транскрипции IPA в расширенную кириллическую запись.

Проект использует авторскую подборку кириллических соответствий, т. е. она не является общепринятой или академически стандартизированной системой англо-кириллической транскрипции. Таблицу можно полностью изменять: добавлять, редактировать и удалять правила; изменения сохраняются в `localStorage` браузера.

## Использование

Откройте `ipa_to_cyrillic.html` в браузере. Интернет, сервер и установка дополнительных библиотек не требуются.

Конвертер нормализует несколько вариантов записи английских аффрикат, приравнивает `g` к `ɡ`, удаляет знаки ударения `ˈ`, `ˌ` и надстрочную `ᵊ`. Символы без заданного правила остаются без изменений. Пунктуация и переносы строк сохраняются, а после знаков конца предложения следующая буква становится заглавной.

## Пример

**Исходный текст (GNU):**

> GNU is an operating system that is free software—that is, it respects users' freedom. The GNU operating system consists of GNU packages (programs specifically released by the GNU Project) as well as free software released by third parties. The development of GNU made it possible to use a computer without software that would trample your freedom.

Источник: [GNU Project](https://www.gnu.org/).

**IPA:**

```text
ɡnuː ɪz ən ˈɒpᵊreɪtɪŋ ˈsɪstəm ðæt ɪz friː ˈsɒftweə-ðæt ɪz, ɪt rɪˈspɛkts ˈjuːzəz ˈfriːdəm. ðə ɡnuː ˈɒpᵊreɪtɪŋ ˈsɪstəm kənˈsɪsts ɒv ɡnuː ˈpækɪʤɪz (ˈprəʊɡræmz spəˈsɪfɪkᵊli rɪˈliːst baɪ ðə ɡnuː ˈprɒʤɛkt) æz wɛl æz friː ˈsɒftweə rɪˈliːst baɪ θɜːd ˈpɑːtiz. ðə dɪˈvɛləpmənt ɒv ɡnuː meɪd ɪt ˈpɒsəbᵊl tuː juːz ə kəmˈpjuːtə wɪˈðaʊt ˈsɒftweə ðæt wʊd ˈtræmpᵊl jɔː ˈfriːdəm.
```

**Результат:**

```text
Гнӯ із ән о̆преітің сістәм ҙӓт із фрӣ со̆фтўеә-ҙӓт із, іт ріспэктс йӯзәз фрӣдәм. Ҙә гнӯ о̆преітің сістәм кәнсістс о̆в гнӯ пӓкіӂіз (прәұгрӓмз спәсіфікли рілӣст бaі ҙә гнӯ про̆ӂэкт) ӓз ўэл ӓз фрӣ со̆фтўеә рілӣст бaі ҫә̄д па̄тиз. Ҙә дівэләпмәнт о̆в гнӯ меід іт по̆сәбл тӯ йӯз ә кәмпйӯтә ўіҙaұт со̆фтўеә ҙӓт ўұд трӓмпл йѡ̄ фрӣдәм.
```

## Шрифт

Предпочтительный шрифт интерфейса — [Noto Sans](https://fonts.google.com/noto/specimen/Noto+Sans), но также предусмотрен запасной вариант [DejaVu Sans](https://dejavu-fonts.github.io/). В Kubuntu Noto Sans можно установить командой:

```bash
sudo apt install fonts-noto-core
```

## Лицензия
**GNU GPL v3.0 or later**.

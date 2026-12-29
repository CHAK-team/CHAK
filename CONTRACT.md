# CHAK · Проверка контракта 29 декабря 2026 года

[История](https://tonviewer.com/EQBbDQ-NCaR4F8Urh3CsbMYoEGoHLJa409C-MthkQGA8roAF) · [Исходники](https://tonviewer.com/EQBbDQ-NCaR4F8Urh3CsbMYoEGoHLJa409C-MthkQGA8roAF?section=inspect&inspectTab=sources) · [Методы](https://tonviewer.com/EQBbDQ-NCaR4F8Urh3CsbMYoEGoHLJa409C-MthkQGA8roAF?section=inspect&inspectTab=getters) · [Держатели](https://tonviewer.com/EQBbDQ-NCaR4F8Urh3CsbMYoEGoHLJa409C-MthkQGA8roAF?section=holders)

Проверены публичные данные и показанный Tonviewer файл jetton-minter.fc. Независимую сборку, сравнение байткода и аудит кода кошелька держателя не проводили.

## Как воспроизвести проверку

1. Сверить адрес в [README](README.md) с адресом карточки. В формате raw он равен `0:5b0d0f8d09a47817c52b8770ac6cc628106a072c96b8d3d0be32d86440603cae`.
2. В Inspect → Getters запустить get_jetton_data без аргументов. На дату проверки total_supply = 100000000000000000. При decimals = 9 получаем 100 000 000 CHAK.
3. Сравнить admin_address с первым держателем после приведения к одному формату. На дату проверки адреса совпадают. 99 994 000 + 6 × 1 000 = 100 000 000. Адреса не позволяют установить число независимых владельцев.
4. Сопоставить [первый выпуск 21 млн 30.12.2024](https://tonviewer.com/transaction/20ab5f4d3fbe25f4b31d228155cb7b5efd00aafa76b9420d4bb91e3d84e2f7e6) и [дополнительный выпуск 79 млн 26.01.2025](https://tonviewer.com/transaction/6035c3eb643c52ec6c09ac92e5d1fb0da5920e4d0cc3f879e84476a929666e12) с текущим объёмом.

## Полномочия

| Ветка кода | Что проверяет и меняет |
| --- | --- |
| mint | Сверяет отправителя с администратором и увеличивает total_supply. Проверки лимита в 100 млн нет. |
| op 3 | Текущий администратор заменяет адрес администратора без второго шага принятия. |
| op 4 | Администратор заменяет всю ячейку метаданных. Изменение картинки требует сохранения остальных полей. |
| burn_notification | Проверяет вычисленный адрес кошелька держателя и уменьшает total_supply на сожжённую сумму. |

get_jetton_data возвращает константу −1 для mintable. Даже при потере доступа к администратору этот флаг останется true. Отдельной операции отключения выпуска в показанном коде нет. Потеря управления затронет и метаданные. [Стандартный интерфейс TON](https://docs.ton.org/contracts/standard/tokens/jettons/api).

## Логотип и каталог

В поле image используется временная подписанная ссылка. [PNG 256 × 256 из фиксированной версии GitHub](https://raw.githubusercontent.com/CHAK-team/CHAK/432d2865963fc47c60d229dbfa6526886f251557/256x256.png) подходит как кандидат для замены. До подписания проверить публичную загрузку без авторизации, сохранить исходные метаданные, сверить все поля и протестировать отображение. Изменение README не меняет блокчейн.

Заявки Tonkeeper [1926](https://github.com/tonkeeper/ton-assets/pull/1926) и [1941](https://github.com/tonkeeper/ton-assets/pull/1941) закрыты без принятия. Причина второго отказа не раскрыта. Перед новой подачей проверить [правила каталога](https://github.com/tonkeeper/ton-assets#structure) и совпадение описания с фактическими возможностями проекта.

# CHAK · Обновление карточки и заявка Tonkeeper

Подготовлено 29.12.2026. Изменений в TON нет. Заявка не отправлена.

## Что меняется

[Исходник контракта в Tonviewer](https://tonviewer.com/EQBbDQ-NCaR4F8Urh3CsbMYoEGoHLJa409C-MthkQGA8roAF?section=inspect&inspectTab=source) · [Поля для сверки](CHAK.json) · [Логотип](https://raw.githubusercontent.com/CHAK-team/CHAK/432d2865963fc47c60d229dbfa6526886f251557/256x256.png)

| Поле | Сейчас | Предложение |
| --- | --- | --- |
| image | Временный адрес GitHub с параметром jwt | Публичный PNG 256 × 256 из фиксированной версии |
| description | Длинное описание, в том числе о скидках | Community meme token for snowboarders, skiers and mountain lovers. |
| name / symbol / decimals | CHAK-CHAK Family / CHAK / 9 | Без изменений |

Короткий текст не обещает скидок до запуска программы. Его нужно отдельно одобрить. Если меняется только картинка, оставить прежнее описание и повторно согласовать текст каталога.

SHA-256 проверенного PNG — `08bf10e25ea8b1e9996ae24c41c0bf689deabd9cf5a94ceea2530591410b19ba`. Ссылка зависит от публичного доступа к репозиторию.

## Проверка до подписи

1. В [get_jetton_data](https://tonviewer.com/EQBbDQ-NCaR4F8Urh3CsbMYoEGoHLJa409C-MthkQGA8roAF?section=inspect&inspectTab=getters) проверить сеть TON mainnet и адрес мастера `EQBbDQ-NCaR4F8Urh3CsbMYoEGoHLJa409C-MthkQGA8roAF`. Администратор на дату сверки — `UQCV5ynrU2YGbdYtashjiBp_AaLNH84Ct8xDn6t5v9y_5IAY`. Если значения изменились, остановиться и заново сверить полномочия.
2. Сохранить исходную ячейку jetton_content локально. Не помещать временную ссылку в публичные файлы. Сравнить все ключи словаря TEP-64 с новой версией. Сохранить дополнительные поля и исходный способ хранения. JSON служит для сверки значений. Не отправлять его как тело сообщения.
3. Для этого мастера операция 4 заменяет всю ячейку. Использовать совместимый редактор существующего Jetton с предпросмотром. Проверить получателя, операцию, поля, комиссию и результат симуляции. Если инструмент предлагает создание токена, передачу прав, выпуск или не показывает изменения, не подписывать.
4. После подписи владельцем сверить транзакцию и повторить чтение. Ожидаемые неизменные параметры — администратор, decimals 9, mintable true и при отсутствии иных операций total_supply 100000000000000000. Проверить картинку в обозревателе и кошельке.

## Повторная заявка

[Файл в форке](https://github.com/CHAK-team/ton-assets/blob/a64c87ef9f41f0f9812f8c9819445de6f5477b43/jettons/CHAK.yaml) · [Правила каталога](https://github.com/tonkeeper/ton-assets#structure) · [TEP-64](https://github.com/ton-blockchain/TEPs/blob/master/text/0064-token-data-standard.md)

Ветка CHAK-team/ton-assets `jettons/chak-family-20261229` создана от `663897c641fe3e7334800e30f03791bcabbecbaf`. На момент проверки добавлен только jettons/CHAK.yaml. Перед отправкой заново исключить дубликаты по адресу, проверить канал, совпадение полей с TON и состав изменений относительно tonkeeper/ton-assets main.

### Draft PR

**Add CHAK-CHAK Family (CHAK) on TON**

Please review the CHAK-CHAK Family community jetton for snowboarders, skiers and mountain lovers.

- [Jetton master](https://tonviewer.com/EQBbDQ-NCaR4F8Urh3CsbMYoEGoHLJa409C-MthkQGA8roAF)
- [Direct PNG](https://raw.githubusercontent.com/CHAK-team/CHAK/432d2865963fc47c60d229dbfa6526886f251557/256x256.png)
- [Community](https://t.me/chak_family)
- Previous submissions [#1926](https://github.com/tonkeeper/ton-assets/pull/1926) and [#1941](https://github.com/tonkeeper/ton-assets/pull/1941) were closed without merging. This submission adds one YAML file under jettons and uses a pinned public PNG URL.

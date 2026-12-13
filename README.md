# Shiny IDS

[Русский](#русский) · [English](#english)

## Русский

Проект IDS/IPS на Rust, подготовленный для хакатона. Основная идея — типизированный язык правил с синтаксисом, похожим на фильтры Wireshark.

В презентации разобраны обработка трафика, сборка TCP-потоков, анализ прикладных протоколов, проверка правил и интеграция с nftables.

- [Презентация](index.html)
- [Архитектура](docs/architecture.md)
- [Авторство](NOTICE.md)

При разработке и подготовке презентации использовались LLM. Встроенного ML в описании проекта нет. Исходный код не опубликован; заявленные характеристики производительности не проверены независимо.

## English

Rust IDS/IPS prototype developed for a hackathon with a typed rule language inspired by Wireshark filters. The presentation covers traffic processing, TCP reassembly, protocol parsing, rule evaluation and nftables integration.

LLM tools assisted development and presentation. Source code is not public; performance claims have not been independently reproduced.

# Архитектура / Architecture

## Русский

Концептуальный конвейер обработки трафика: захват пакетов, разбор L2–L4, учёт потоков, сборка TCP, определение прикладного протокола, проверка правил и формирование событий. Предусмотрена интеграция с nftables для IPS.

Язык правил использует типизированные поля, логические выражения и проверку доступности полей для соответствующего события.

## English

The conceptual processing pipeline consists of packet capture, L2–L4 parsing, flow tracking, TCP reassembly, application protocol parsing, rule evaluation and alert generation. IPS integration with nftables is described in the case study.

The rule language uses typed fields, logical expressions and event-specific field validation.

The public case study does not contain sensor source code. Architecture and performance claims cannot be independently reproduced from this repository alone.

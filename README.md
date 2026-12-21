# Alpha Sound System — Web Flasher

Прошивка ESP32-S3 N16R8 (USB-спикерфон, AFE V3) через браузер.

## Как прошить

Откройте: https://VGCH.github.io/alpha-sound-system/

Требуется Chrome / Edge / Opera (Web Serial API).

## Что прошивается

| Файл | Адрес | Назначение |
|---|---|---|
| bootloader.bin | 0x0 | Загрузчик ESP32-S3 |
| partition-table.bin | 0x8000 | Таблица разделов |
| firmware.bin | 0x10000 | Прошивка |
| model.bin | 0x410000 | Модели esp-sr (SPIFFS) |

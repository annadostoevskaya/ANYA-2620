# ANYA-2620 / A2027

Двухслойная плата на STM32F103C8T6 с USB, RS-232, внешним I²C, часами реального времени и EEPROM.

**V2I1 · A2027 Rev 0.2 · KiCad 10.0.6**

Плата изготовлена и собрана. Ниже показан полученный экземпляр. В репозитории опубликована конфигурация STM32CubeMX.

Авторы — **Kanat M. M. и Anna D. A.**

![3D-рендер A2027 из исходного проекта KiCad](docs/release/v2i1/A2027-3d.png)

## Документация

| Материал | Файл |
|---|---|
| Электрическая схема, PDF, лист A3 | [A2027-schematic.pdf](docs/release/v2i1/A2027-schematic.pdf) |
| Проект KiCad | [A2027.kicad_pro](hardware/v2i1/A2027.kicad_pro) |
| Схема KiCad | [A2027.kicad_sch](hardware/v2i1/A2027.kicad_sch) |
| Разводка платы | [A2027.kicad_pcb](hardware/v2i1/A2027.kicad_pcb) |
| Gerber и сверловка | [A2027_Gerber_Drill.zip](manufacturing/v2i1/A2027_Gerber_Drill.zip) |
| BOM JLCPCB | [JLCPCB_BOM.csv](manufacturing/v2i1/JLCPCB_BOM.csv) |
| Координаты установки | [JLCPCB_CPL.csv](manufacturing/v2i1/JLCPCB_CPL.csv) |
| Конфигурация STM32CubeMX | [Firmware.ioc](firmware/Firmware.ioc) |
| Структурная схема | [block-diagram.excalidraw](docs/design/block-diagram.excalidraw) |
| Расчёты Mathcad | [calculations.mcdx](docs/design/calculations.mcdx) |

PDF экспортирован из текущей схемы KiCad.

## Устройство

| Узел | Реализация |
|---|---|
| Микроконтроллер | STM32F103C8T6, кварц 16 МГц |
| Питание | Вход 12 В, TPS560200 на 5 В, выбор внешнего питания / USB через TPS2113A, LM1117 на 3,3 В |
| USB | Micro-B, защита USBLC6-2SC6 |
| RS-232 | MAX3232E, DE-9 |
| Внешний I²C | Разъёмы для логики 3,3 В и 5 В, преобразование уровней на BSS138 |
| Часы реального времени | DS3231MZ+TRL, резервное питание от батареи |
| Память | 24LC256 |
| Отладка | SWD, переключатель BOOT0 |
| Плата | 89 × 69 мм, два слоя, четыре крепёжных отверстия |

## Дополнительный 3D-ракурс

![A2027 со стороны разъёма RS-232](docs/release/v2i1/A2027-3d-alternate.png)

## Собранная плата

![Собранная A2027 на рабочем столе](docs/release/v2i1/A2027-assembled-desk.png)

## Работа с проектом

Откройте `hardware/v2i1/A2027.kicad_pro` в KiCad. Локальные библиотеки и пользовательские 3D-модели находятся рядом с проектом. Стандартные модели берутся из установленной библиотеки KiCad.

Артикулы производителей, поставщики и ссылки на документацию хранятся в полях символов схемы. Закупочные данные редактируются через **Tools → Edit Symbol Fields…**. Пресеты BOM доступны через **Tools → Generate Bill of Materials…**. Перед закупкой проверьте DNP, артикулы, наличие и количество.

Повторный экспорт схемы из корня репозитория:

```powershell
kicad-cli sch export pdf --output docs/release/v2i1/A2027-schematic.pdf hardware/v2i1/A2027.kicad_sch
```

Перед новым заказом выполните ERC/DRC, проверьте Gerber и сверловку, сопоставьте BOM/CPL и подтвердите ориентацию компонентов в PCBA-просмотрщике. [Отчёт JLCDFM](docs/reviews/DFM%20analysis%20report_JLCDFM_v2i1.pdf) относится к ранее проверенному комплекту.

## Структура

- `hardware/v2i1/` — проект KiCad, локальные библиотеки и 3D-модели.
- `manufacturing/v2i1/` — производственный архив, BOM и CPL.
- `docs/release/v2i1/` — PDF схемы, 3D-рендер и фотографии.
- `docs/design/` — структурная схема и расчёты.
- `docs/reviews/` — отчёты проверки.
- `docs/references/` — справочные документы.
- `firmware/` — конфигурация STM32CubeMX.
- `archive/` — предыдущая версия, материалы Altium и прежние шаблоны.

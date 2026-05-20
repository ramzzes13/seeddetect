# SeedDetect

SeedDetect считает отношение площади черных семечек ко всем семечкам на фото листа бумаги и может обновлять CSV-таблицу с лабораторными результатами.

## Установка

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

## Запуск одного фото

```bash
.venv/bin/python run_pipeline_v2.py \
  --input /path/to/photo.jpg \
  --output /path/to/output \
  --metrics-only \
  --results-table /path/to/results.csv
```

## Запуск батча

```bash
.venv/bin/python run_pipeline_v2.py \
  --input /path/to/photos_dir \
  --output /path/to/output \
  --metrics-only \
  --results-table /path/to/results.csv
```

Если убрать `--metrics-only`, пайплайн дополнительно сохранит маски, overlay-картинки, визуализацию найденного листа и contact sheet.

## CSV-таблица

Ожидаемые колонки:

```csv
Image Name,Lab Result,SeedDetect Result,delta
20260514_133207,5.3%,,
```

`Lab Result` не изменяется. `SeedDetect Result` и `delta` обновляются по `Image Name`, где имя совпадает с названием файла без расширения. Если строки для фото нет, она будет добавлена. Перед записью создается backup CSV, если не передан флаг `--no-table-backup`.

`delta = SeedDetect Result - Lab Result`.

## Основные артефакты

- `summary.json` - полный результат обработки.
- `audit.json` - метрики контроля качества.
- `*_paper_detect.jpg` - визуализация найденного листа.
- `*_all_overlay.jpg` и `*_black_overlay.jpg` - визуализация найденных семечек.

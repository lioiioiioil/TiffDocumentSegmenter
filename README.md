# TiffDocumentSegmenter

Утилита на C++ делит TIFF-страницу на текст, изображения и фон. Она читает TIFF самостоятельно, вычисляет порог Оцу и градиент Собеля, затем классифицирует блоки 32 × 32 и объединяет соседние области.

## Сборка и запуск

Нужны C++17, CMake 3.16 или новее, заголовки OpenCV 4 для C++ и Python 3 для демонстрационного скрипта.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
python3 scripts/run_demo.py
```

По умолчанию используется [examples/document.tif](examples/document.tif). Для другой страницы передайте `--input /path/to/page.tif`. Если бинарник находится в другом каталоге, укажите, например, `--binary build/Release/segmenter.exe`.

Маска, карта классов и итоговые прямоугольники сохраняются в `runs/demo/results/`. Повторный запуск перезаписывает одноимённые файлы.

## Поддерживаемые изображения

Читается первая страница несжатого 8-битного TIFF, в оттенках серого или в RGB с чередующимися каналами. Данные должны храниться полосами. Фиксированные пороги могут давать ошибки на другом масштабе текста или сложной вёрстке.

## Демонстрационные данные

Чтобы пересоздать `examples/document.tif`, установите Pillow и запустите генератор.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-demo.txt
.venv/bin/python scripts/generate_examples.py
```

[GitHub Actions](.github/workflows/build.yml) проверяет сборку и запуск на демонстрационной странице.

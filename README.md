# ДЗ4. Калибровка камеры и 3D-измерения

По 20 фотографиям шахматной доски откалибрована камера Samsung Galaxy S24+. По отдельному снимку измерено расстояние между двумя отметками на листе. На трёх ректифицированных стереопарах методом SGBM рассчитаны диспаратность и глубина, построены цветные облака точек.

## Результаты

| Эксперимент | Результаты |
|---|---|
| Калибровка | После исключения двух кадров RMS уменьшился с 1.436 до 1.231 px. [Коррекция дисторсии](out/undistort-comparison.jpg) |
| Измерение на плоскости | По фото получено 19.219 см. Замер линейкой - 19.2-19.3 см. [Разметка кадра](out/measurement-marked.jpg) |
| Стерео | На всех трёх парах покрытие валидной области GT составило 100%, bad2 - 0%. [Карты глубины и диспаратности](out/stereo-comparison.png) · [Облако точек](out/cloud-case1.png) |

Параметры, таблицы и разбор ошибок приведены в [отчёте](REPORT.md).

## Запуск

Команды выполняются из корня проекта. Папка `out/` с результатами прилагается к сдаче отдельно от исходного кода. Для просмотра иллюстраций поместите её рядом с `REPORT.md`.

```bash
python -m pip install -r requirements.txt
python -m pytest tests -q
python calib3d.py calibrate --images data/boards --square-m 0.025 --max-error 2.27 -o out/camera-clean.json
python calib3d.py pose data/measurement-frame.jpg --calibration out/camera-clean.json --square-m 0.025 -o out/pose.json
python calib3d.py measure out/measurement.json
python calib3d.py stereo sample_data/case1 --num-disparities 32 --block-size 9 -o out/stereo/case1
```

[Собственные фотографии](data/) · [Контрольные примеры курса](sample_data/README.md) · [Реализация](calib3d.py)

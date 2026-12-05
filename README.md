# Kaggle Competitions

Семь решений для соревнований курса Practical Machine Learning and Deep Learning (PMLDL). В каждой папке лежат ноутбук, описание задачи, схема решения и результаты сохранённого прогона.

[Профиль на Kaggle](https://www.kaggle.com/kite121) · [Портфолио](https://kite121.github.io/)

| Проект | Папка | Направление | Подход |
| --- | --- | --- | --- |
| Поиск изображений по тексту | [`text-to-image-retrieval/`](text-to-image-retrieval/) | CV / поиск | Ранжирование фотографий по текстовым описаниям с SigLIP 2 и LoRA. |
| Классификация отзывов о товарах | [`product-review-classification/`](product-review-classification/) | NLP | Ансамбль DeBERTa и линейного SVM определяет категорию товара по отзыву. |
| Прогноз цены по временному ряду | [`price-time-series-forecasting/`](price-time-series-forecasting/) | Classic ML | Долгосрочный прогноз цены с CatBoost и проверкой на исторических окнах. |
| Классификация статуса курения | [`smoking-status-prediction/`](smoking-status-prediction/) | Classic ML | Сравнение трёх семейств бустинга и рангового ансамбля на табличных данных. |
| Определение частей речи | [`part-of-speech-tagging/`](part-of-speech-tagging/) | NLP | Контекстная разметка токенов на основе fastText и двух уровней BiLSTM. |
| Распознавание блюд по фото | [`food-101-image-classification/`](food-101-image-classification/) | CV | Дообучение ViT-B/16 с LoRA на подмножестве Food-101. |
| Классификация цвета волос по фото | [`blond-hair-image-classification/`](blond-hair-image-classification/) | CV | Остаточная CNN предсказывает бинарный признак Blond_Hair на подмножестве CelebA. |

## Запуск

Откройте нужную папку, импортируйте ноутбук в Kaggle и подключите данные соответствующего соревнования. В README каждого проекта указаны файлы, настройки среды и формат сабмита.

Числа в описаниях взяты из сохранённых запусков ноутбуков. Метрики подписаны по типу проверки: локальная валидация, бэктестинг, кросс-валидация или обучение.

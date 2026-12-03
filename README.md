<div align="center">

# Александр | SashaStudios

**Junior Python / FastAPI Developer · Junior AI/ML Engineer**  
**Junior IT Project / Product Manager**

Python-разработка, интеграция ML-моделей и проектирование цифровых сервисов.

[Проекты](#проекты) · [Технологии](#технологии) · [Проектный подход](#проектный-подход)

</div>

---

## Обо мне

Развиваюсь на стыке backend-разработки, машинного обучения и управления IT-продуктами. В портфолио — пять проектов: от обработки HTTP-запросов и работы с базой данных до компьютерного зрения, NLP и описания бизнес-процессов.

Мне интересно создавать сервисы, в которых техническое решение связано с конкретной задачей пользователя. Рассматриваю junior-позиции и стажировки в трёх направлениях:

| Направление | Что можно оценить по моим проектам |
| --- | --- |
| **Python / FastAPI** | REST API, Pydantic, SQLite, серверная валидация, интеграция компонентов, демонстрационный интеграционный сценарий |
| **AI / ML** | Детекция объектов, OCR, обработка изображений, NLP, подготовка данных для дообучения, применение регрессионной модели |
| **IT Project / Product Management** | Описание пользовательских сценариев, бизнес-процессов, функциональных требований, ролей, отчётности и сценариев приёмки |

## Проекты

### 01 · [Smart Parking — умная парковка](https://github.com/SashaStudios/smart-parking)

**Дипломный проект · Python · FastAPI · YOLO · EasyOCR · SQLite · Kotlin**

Система учёта парковочных сессий на основе распознавания автомобильных номеров. Объединяет видеопоток, backend и мобильное приложение водителя.

[![Экраны приложения: карта, выбор парковки и таймер](https://raw.githubusercontent.com/SashaStudios/smart-parking/main/docs/gallery/android.png)](https://github.com/SashaStudios/smart-parking#приложение-водителя)

```mermaid
flowchart LR
    A["Камера"] --> B["YOLO / EasyOCR"]
    B --> C["FastAPI"]
    C --> D["SQLite"]
    E["Android / Kotlin"] <-->|HTTP API| C
```

- **Backend:** API для парковок, автомобилей, профилей, баланса и истории; открытие и закрытие сессий, расчёт стоимости.
- **Computer Vision:** выделение области номера, OCR, нормализация символов по формату российского номера, подтверждение по трём совпадающим чтениям.
- **Android:** карта, выбор парковки, таймер, уведомления и история парковочных сессий.
- **Проверка бизнес-логики:** демонстрационный сценарий через FastAPI TestClient и временную SQLite-базу проверяет отсутствие повторной сессии, длительность и списание средств.

#### Результаты детектора

| Precision | Recall | mAP50 | mAP50–95 |
| :---: | :---: | :---: | :---: |
| 98,87% | 99,23% | **99,41%** | **80,44%** |

Источник: [журнал обучения ru_plate640_new2](https://github.com/SashaStudios/smart-parking/blob/main/docs/recognition/results.csv), эпоха 84. Метрики получены на валидации для **детекции рамки номера**, не для точности чтения OCR. Независимая оценка полного распознавания не опубликована.

[Backend](https://github.com/SashaStudios/smart-parking/blob/main/backend/main.py) · [Распознавание](https://github.com/SashaStudios/smart-parking/blob/main/vision/load.py) · [Демо без камеры](https://github.com/SashaStudios/smart-parking/blob/main/demo/session.py) · [Документация и запуск](https://github.com/SashaStudios/smart-parking)

---

### 02 · [Russian Spellchecker — корректор русского текста](https://github.com/SashaStudios/russian-spellchecker)

**NLP · Python · Django · T5 · PyTorch · Hugging Face Transformers**

Веб-приложение для исправления опечаток и пунктуации с помощью модели T5.

[![Интерфейс корректора](https://raw.githubusercontent.com/SashaStudios/russian-spellchecker/main/docs/gallery/overview.png)](https://github.com/SashaStudios/russian-spellchecker)

- Интеграция модели генерации текста в Django, токенизация и beam search.
- Скрипт подготовки данных и дообучения с генерацией искусственных опечаток четырёх типов.
- Сохранение исходного и исправленного текста в SQLite, JSON API частот слов.

[Код обучения](https://github.com/SashaStudios/russian-spellchecker/blob/main/train.py) · [Инференс и API](https://github.com/SashaStudios/russian-spellchecker/blob/main/main/views.py)

*Для запуска нужны совместимые веса T5 и токенизатор. Независимые метрики качества не опубликованы.*

---

### 03 · [Apartment Price Estimator — оценка стоимости квартиры](https://github.com/SashaStudios/apartment-price-estimator)

**Machine Learning · Python · CatBoost · Tkinter**

Настольное приложение для расчёта полной стоимости квартиры и цены квадратного метра по 12 признакам.

[![Пример расчёта стоимости](https://raw.githubusercontent.com/SashaStudios/apartment-price-estimator/main/docs/gallery/overview.png)](https://github.com/SashaStudios/apartment-price-estimator)

- Применение готовой модели CatBoostRegressor с числовыми и категориальными признаками.
- Валидация входных параметров, проверка площадей и этажности.
- Загрузка сохранённой модели и преобразование прогноза в денежную оценку.

[Исходный код](https://github.com/SashaStudios/apartment-price-estimator/blob/main/app.py) · [Описание и запуск](https://github.com/SashaStudios/apartment-price-estimator)

*Учебный прогноз: данные обучения и метрики независимой проверки не опубликованы.*

---

### 04 · [Delivery Service — сервис доставки грузов](https://github.com/SashaStudios/delivery-service-django)

**Backend · Python · Django · SQLite · HTML**

Курсовой веб-проект: оформление заявки на доставку от выбора услуги до сохранения сведений об отправителе и получателе.

- Django Forms, обработка GET/POST, серверная валидация и сохранение данных.
- Перенаправление после успешной отправки формы для предотвращения её повторной отправки при обновлении страницы.
- Пользовательские страницы услуг, оформления заявки и справочной информации.

[Обработка запросов](https://github.com/SashaStudios/delivery-service-django/blob/main/main/views.py) · [Формы](https://github.com/SashaStudios/delivery-service-django/blob/main/main/forms.py) · [Скриншоты](https://github.com/SashaStudios/delivery-service-django#что-видит-отправитель)

*Учебная версия без интеграций с платёжными системами и перевозчиками.*

---

### 05 · [Repair Service — проект учёта ремонта в 1С](https://github.com/SashaStudios/repair-service-1c)

**IT Project / Product · Бизнес-процессы · Требования · Сценарии приёмки**

Проектная документация для автоматизации работы ремонтной мастерской: от регистрации заявки до завершения ремонта и отчётности.

[![Схема обработки заявки](https://raw.githubusercontent.com/SashaStudios/repair-service-1c/main/docs/gallery/workflow.png)](https://github.com/SashaStudios/repair-service-1c)

- Описание процесса, ролей сотрудников и требований к разграничению доступа.
- Определение данных заявки, статусов, передачи заказа между сотрудниками.
- Требования к отчётности: количество завершённых ремонтов, средняя длительность, распределение неисправностей.
- Сценарии проверки ожидаемого поведения системы.

[Проектная документация](https://github.com/SashaStudios/repair-service-1c)

*В открытом репозитории опубликовано описание процесса и требований, а не рабочая конфигурация 1С. Фактическая приёмка не проводилась.*

## Технологии

Стек, представленный в исходниках и документации проектов:

| Область | Технологии |
| --- | --- |
| Backend | Python, FastAPI, Pydantic, Django |
| AI / Computer Vision | YOLO (Ultralytics), OpenCV, EasyOCR |
| NLP / ML | PyTorch, Transformers, T5, Hugging Face Datasets, pandas, CatBoost |
| Данные | SQL, SQLite, Django ORM |
| Интерфейсы | HTML, Tkinter, Kotlin, Android, Yandex MapKit |
| Интеграция и проверка | HTTP / JSON, requests, FastAPI TestClient |

## Проектный подход

Для позиций Junior IT Project Manager и Junior Product Manager в портфолио можно выделить следующие практические материалы:

| Что оценить | Пример |
| --- | --- |
| Пользовательский сценарий | Заезд, активная парковочная сессия, выезд и история начислений в Smart Parking |
| Декомпозиция системы | Разделение парковочного сервиса на модуль распознавания, API, БД и мобильный клиент |
| Описание бизнес-процесса и требований | Передача заявки между менеджером и мастером в Repair Service |
| Критерии проверки | Сценарии приёмки в Repair Service и автоматизированная проверка парковочной сессии |
| Работа с ограничениями | Ошибки OCR, ограничения обработки состояния парковки при потере связи, отсутствие независимой оценки ML-моделей |

Это проектный и учебный опыт; коммерческое управление командой, бюджетом или запуском продукта здесь не заявлено.

---

<div align="center">

**Открыт к junior-вакансиям и стажировкам**

[Все репозитории](https://github.com/SashaStudios?tab=repositories)

</div>

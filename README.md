# Статистика и анализ данных

Репозиторий содержит пять лабораторных работ по курсу «Статистика и анализ данных» в Университете ИТМО. Каждая работа хранится в отдельной папке и включает условие задания в формате PDF и решение в Jupyter Notebook.

Лектор: Свинцов Михаил Викторович
## Структура проекта

```text
lab-01-geometric-probability/
├── materials/   # Условие лабораторной работы
├── notebooks/   # Решение в Jupyter Notebook
└── README.md    # Навигация по материалам работы
```

Аналогичная структура используется для лабораторных работ 2–5:

1. [Геометрическая вероятность](./lab-01-geometric-probability/)
2. [Описательная статистика](./lab-02-descriptive-statistics/)
3. [Бутстрап-оценки](./lab-03-bootstrap-estimation/)
4. [Дисперсионный анализ (ANOVA)](./lab-04-analysis-of-variance/)
5. [Временные ряды](./lab-05-time-series/)

## Запуск ноутбуков

Требуется Python 3.10 или новее. Установите зависимости и запустите Jupyter:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook
```

В Windows активируйте окружение командой `.venv\Scripts\activate`.

Для пятой лабораторной работы требуется подключение к интернету: ноутбук загружает исторические данные об акциях Tesla через Yahoo Finance.

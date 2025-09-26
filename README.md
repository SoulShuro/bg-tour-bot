# 🏖 Tour Bot

Telegram-бот для поиска дешёвых туров через [bgoperator.ru](https://www.bgoperator.ru) API.  
Написан на [aiogram](https://docs.aiogram.dev/).

---

## ✨ Возможности
- Выбор города вылета (Москва, Иваново, Ярославль).
- Выбор страны (Китай, Вьетнам, Таиланд).
- Выбор направления внутри страны (например, Хайнань, Нячанг).
- Указание количества человек (1–3 взрослых).
- Фильтр по датам вылета (в ближайшие 2 недели или «без разницы»).
- Фильтр по длительности (5–12 ночей или «без разницы»).
- Показ 10 самых дешёвых туров + кнопка «Следующие 10».

---

## 🚀 Запуск

### 1. Клонируем репозиторий
```bash
git clone https://github.com/<твой-логин>/tour-bot.git
cd tour-bot

### 2. Устанавливаем зависимости
```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

pip install -r requirements.txt

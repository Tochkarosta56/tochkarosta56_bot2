# bot.py
import os
import json
from pathlib import Path
from typing import Dict, List, Optional

from aiogram import Bot, Dispatcher, F
from aiogram.enums import ParseMode
from aiogram.filters import Command, CommandStart
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.types import (
    CallbackQuery, InlineKeyboardButton, InlineKeyboardMarkup,
    KeyboardButton, Message, ReplyKeyboardMarkup, FSInputFile
)
from aiogram.utils.keyboard import InlineKeyboardBuilder, ReplyKeyboardBuilder
from dotenv import load_dotenv

load_dotenv()

BOT_TOKEN = os.getenv("BOT_TOKEN")
if not BOT_TOKEN:
    raise RuntimeError("BOT_TOKEN is not set. Put it in .env")

# === 🔧 ТЕПЕРЬ ДВА АДМИНА ===
ADMIN_IDS = [5224351326, 5282827326]

DATA_DIR = Path("data")
DATA_DIR.mkdir(parents=True, exist_ok=True)
CENTERS_PATH = DATA_DIR / "centers.json"
SCHEDULE_PATH = DATA_DIR / "schedule.json"
CONFIG_PATH = DATA_DIR / "config.json"

DEFAULT_CENTERS = {
    "salmysh": {
        "title": "Салмышская, 67/1",
        "address": "г. Оренбург, ул. Салмышская, д. 67/1",
        "maps": "https://yandex.ru/maps/?text=Оренбург%20Салмышская%2067/1",
    },
    "donetskaya": {
        "title": "Донецкая, 2/1",
        "address": "г. Оренбург, ул. Донецкая, д. 2/1",
        "maps": "https://yandex.ru/maps/?text=Оренбург%20Донецкая%202/1",
    },
}
DEFAULT_SCHEDULE: Dict[str, Dict[str, List[str]]] = {}
DEFAULT_CONFIG = {
    "YANDEX_FORM_URL": "https://forms.yandex.ru/u/EXAMPLE_FORM"
}

def load_json(path: Path, default):
    if path.exists():
        try:
            return json.loads(path.read_text(encoding="utf-8"))
        except Exception:
            return default
    return default

CENTERS = load_json(CENTERS_PATH, DEFAULT_CENTERS)
SCHEDULE = load_json(SCHEDULE_PATH, DEFAULT_SCHEDULE)
CONFIG = load_json(CONFIG_PATH, DEFAULT_CONFIG)

def save_json(path: Path, data):
    path.write_text(json.dumps(data, ensure_ascii=False, indent=2), encoding="utf-8")

YANDEX_FORM_URL = CONFIG.get("YANDEX_FORM_URL", DEFAULT_CONFIG["YANDEX_FORM_URL"])
bot = Bot(BOT_TOKEN, parse_mode=ParseMode.HTML)
dp = Dispatcher()

# ===============================
# 🔹 Обычные функции пользователя
# ===============================
AGE_BANDS = ["1–1,5","1,5–2","2–2,5","2,5–4","3–5","4–7","5–10","3–7 (англ.)"]

AGE_TO_COURSES = {
    "1–1,5": ["ГОРОШИНКИ"],
    "1,5–2": ["ГОРОШИНКИ"],
    "2–2,5": ["ГОРОШИНКИ"],
    "2,5–4": ["РОСТОЧКИ", "ИЗО-ЛЕПКА", "МИНИ-САД"],
    "3–5":   ["РИТМИКА", "МИНИ-САД"],
    "4–7":   ["STEAM-школа", "STEAM-сад"],
    "5–10":  ["Летний клуб"],
    "3–7 (англ.)": ["Hello / Английский"],
}

class PickStates(StatesGroup):
    center = State()
    age = State()
    course = State()

def main_menu_kb() -> ReplyKeyboardMarkup:
    kb = ReplyKeyboardBuilder()
    kb.button(text="🏫 Адреса центров")
    kb.button(text="📚 Подобрать занятия")
    kb.button(text="🕒 Расписание")
    kb.button(text="📞 Связаться")
    kb.adjust(2, 2)
    return kb.as_markup(resize_keyboard=True)

def centers_inline() -> InlineKeyboardMarkup:
    b = InlineKeyboardBuilder()
    for cid, c in CENTERS.items():
        b.button(text=c["title"], callback_data=f"center:{cid}")
    b.button(text="🏠 Меню", callback_data="nav:home")
    b.adjust(1)
    return b.as_markup()

def ages_inline() -> InlineKeyboardMarkup:
    b = InlineKeyboardBuilder()
    for a in AGE_BANDS:
        b.button(text=a, callback_data=f"age:{a}")
    b.button(text="◀️ Назад", callback_data="nav:back")
    b.button(text="🏠 Меню", callback_data="nav:home")
    b.adjust(4,4,4,2)
    return b.as_markup()

def courses_inline(center_key: str, age: str) -> InlineKeyboardMarkup:
    b = InlineKeyboardBuilder()
    for course in AGE_TO_COURSES.get(age, []):
        b.button(text=course, callback_data=f"course:{course}")
    b.button(text="◀️ Назад", callback_data="nav:back")
    b.button(text="🏠 Меню", callback_data="nav:home")
    b.adjust(1,2)
    return b.as_markup()

def enroll_inline() -> InlineKeyboardMarkup:
    b = InlineKeyboardBuilder()
    b.row(InlineKeyboardButton(text="📝 Записаться (форма)", url=YANDEX_FORM_URL))
    b.button(text="🔔 Сообщить администратору", callback_data="enroll:notify")
    b.button(text="◀️ Назад", callback_data="nav:back")
    b.button(text="🏠 Меню", callback_data="nav:home")
    b.adjust(1,2,2)
    return b.as_markup()

def back_home_inline() -> InlineKeyboardMarkup:
    b = InlineKeyboardBuilder()
    b.button(text="◀️ Назад", callback_data="nav:back")
    b.button(text="🏠 Меню", callback_data="nav:home")
    b.adjust(2)
    return b.as_markup()

def join_lines(lines: List[str]) -> str:
    return "\n• " + "\n• ".join(lines) if lines else ""

def center_title(center_key: str) -> str:
    return CENTERS[center_key]["title"]

def safe_get_schedule(center_key: str, course: str) -> List[str]:
    return SCHEDULE.get(center_key, {}).get(course, [])

@dp.message(CommandStart())
async def start(message: Message, state: FSMContext):
    await state.clear()
    text = (
        "<b>Добро пожаловать в международную сеть детских центров «Точка Роста»!</b>\n"
        "Выберите раздел ниже: адреса, подбор занятий, расписание или связь с нами."
    )
    await message.answer(text, reply_markup=main_menu_kb())

# — остальная логика пользователя такая же (адреса, подбор, расписание, и т.д.) —

@dp.callback_query(F.data == "enroll:notify")
async def enroll_notify(cb: CallbackQuery, state: FSMContext):
    data = await state.get_data()
    center_key = data.get("center", "")
    age = data.get("age", "")
    course = data.get("course", "")
    admin_msg = (
        "📩 <b>Новый интерес к записи</b>\n"
        f"Пользователь: {cb.from_user.full_name} (@{cb.from_user.username or 'no_username'})\n"
        f"User ID: <code>{cb.from_user.id}</code>\n"
        f"Центр: {center_title(center_key)}\n"
        f"Возраст: {age}\n"
        f"Курс: {course}\n"
        f"Форма: {YANDEX_FORM_URL}"
    )
    for admin_id in ADMIN_IDS:
        try:
            await bot.send_message(admin_id, admin_msg)
        except Exception:
            pass
    await cb.answer("Сообщили администраторам. Спасибо!")

# ==============================
# 🔹 Проверка прав администратора
# ==============================
def admin_only(func):
    async def wrapper(event, *args, **kwargs):
        user_id = getattr(event.from_user, "id", None)
        if user_id not in ADMIN_IDS:
            if isinstance(event, Message):
                await event.answer("⛔️ Доступ только для администраторов.")
            elif isinstance(event, CallbackQuery):
                await event.answer("Доступ запрещён", show_alert=True)
            return
        return await func(event, *args, **kwargs)
    return wrapper

# — далее идёт код админ-панели (/admin) —
# все функции, где раньше была проверка `user_id != ADMIN_ID`, теперь работают с `ADMIN_IDS`

# В функции уведомлений также используется цикл `for admin_id in ADMIN_IDS:` — все админы получат уведомления.
# Остальная логика (редактирование расписания, импорт, экспорт и т.д.) остаётся прежней.

def main():
    dp.run_polling(bot)

if __name__ == "__main__":
    main()

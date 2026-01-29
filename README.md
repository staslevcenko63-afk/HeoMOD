from aiogram import Bot, Dispatcher, executor, types
from aiogram.types import (
    ReplyKeyboardMarkup, KeyboardButton,
    InlineKeyboardMarkup, InlineKeyboardButton
)

# ====== НАСТРОЙКИ ======
TOKEN = os.getenv(8559865776:AAEMMXHKcFzMbd4DhB_mIo1W85g_shz7eMQ)
SUPER_ADMIN = int(os.getenv("SUPER_ADMIN", "7549390143"))


admins = [SUPER_ADMIN]
files = []

waiting_add = {}
waiting_remove = {}
waiting_file = {}
waiting_delete_file = {}

bot = Bot(token=TOKEN)
dp = Dispatcher(bot)

# ====== НИЖНЕЕ МЕНЮ ======
menu = ReplyKeyboardMarkup(resize_keyboard=True)
menu.add(
    KeyboardButton("🛠 Поддержка"),
    KeyboardButton("📁 Файлы")
)

# ====== /START ======
@dp.message_handler(commands=["start"])
async def start(message: types.Message):
    await message.answer(
        "👋 Добро пожаловать!\n\n"
        "Для связи с нами нажмите кнопку «Поддержка» 👇",
        reply_markup=menu
    )

# ====== ПОДДЕРЖКА ======
@dp.message_handler(lambda m: m.text == "🛠 Поддержка")
async def support(message: types.Message):
    await message.answer(
        "Здравствуйте! 👋\n\n"
        "Вас приветствует команда NEOMOD.\n\n"
        "✍️ Напишите в чат свой вопрос, и мы постараемся как можно быстрее ответить на него."
    )

# ====== ФАЙЛЫ (ПОЛЬЗОВАТЕЛИ) ======
@dp.message_handler(lambda m: m.text == "📁 Файлы")
async def show_files(message: types.Message):
    if not files:
        await message.answer("📂 Файлы пока не добавлены.")
        return

    await message.answer("📁 Доступные файлы:")
    for f in files:
        try:
            await bot.send_document(message.chat.id, f)
        except:
            pass

# ====== АДМИН ПАНЕЛЬ ======
@dp.message_handler(commands=["admin"])
async def admin_panel(message: types.Message):
    if message.from_user.id != SUPER_ADMIN:
        return

    kb = InlineKeyboardMarkup(row_width=2)
    kb.add(
        InlineKeyboardButton("👥 Список админов", callback_data="list_admins"),
        InlineKeyboardButton("➕ Добавить админа", callback_data="add_admin"),
        InlineKeyboardButton("❌ Удалить админа", callback_data="remove_admin"),
        InlineKeyboardButton("📁 Добавить файл", callback_data="add_file"),
        InlineKeyboardButton("👀 Посмотреть файлы", callback_data="list_files"),
        InlineKeyboardButton("🗑 Удалить файл", callback_data="delete_file")
    )

    await message.answer("⚙️ Админ панель", reply_markup=kb)

# ====== СПИСОК АДМИНОВ ======
@dp.callback_query_handler(lambda c: c.data == "list_admins")
async def list_admins(callback: types.CallbackQuery):
    if callback.from_user.id != SUPER_ADMIN:
        return

    text = "👥 Админы:\n\n"
    for a in admins:
        if a == SUPER_ADMIN:
            text += f"• {a} (владелец)\n"
        else:
            text += f"• {a}\n"

    await bot.send_message(callback.from_user.id, text)
    await callback.answer()

# ====== ДОБАВИТЬ АДМИНА ======
@dp.callback_query_handler(lambda c: c.data == "add_admin")
async def add_admin_start(callback: types.CallbackQuery):
    if callback.from_user.id != SUPER_ADMIN:
        return

    waiting_add[callback.from_user.id] = True
    await bot.send_message(callback.from_user.id, "Введите Telegram ID нового админа:")
    await callback.answer()

@dp.message_handler(lambda m: waiting_add.get(m.from_user.id))
async def add_admin_finish(message: types.Message):
    try:
        new_admin = int(message.text)
        if new_admin not in admins:
            admins.append(new_admin)
            await message.answer(f"✅ Админ добавлен: {new_admin}")
        else:
            await message.answer("⚠️ Этот пользователь уже админ.")
    except:
        await message.answer("❌ Введите корректный числовой ID.")

    waiting_add.pop(message.from_user.id, None)

# ====== УДАЛИТЬ АДМИНА ======
@dp.callback_query_handler(lambda c: c.data == "remove_admin")
async def remove_admin_start(callback: types.CallbackQuery):
    if callback.from_user.id != SUPER_ADMIN:
        return

    waiting_remove[callback.from_user.id] = True
    await bot.send_message(
        callback.from_user.id,
        "Введите Telegram ID админа, которого нужно удалить:"
    )
    await callback.answer()

@dp.message_handler(lambda m: waiting_remove.get(m.from_user.id))
async def remove_admin_finish(message: types.Message):
    try:
        admin_id = int(message.text)

        if admin_id == SUPER_ADMIN:
            await message.answer("❌ Нельзя удалить владельца.")
        elif admin_id in admins:
            admins.remove(admin_id)
            await message.answer(f"✅ Админ удалён: {admin_id}")
        else:
            await message.answer("⚠️ Такого админа нет.")
    except:
        await message.answer("❌ Введите корректный числовой ID.")

    waiting_remove.pop(message.from_user.id, None)

# ====== ДОБАВИТЬ ФАЙЛ ======
@dp.callback_query_handler(lambda c: c.data == "add_file")
async def add_file_start(callback: types.CallbackQuery):
    if callback.from_user.id != SUPER_ADMIN:
        return

    waiting_file[callback.from_user.id] = True
    await bot.send_message(
        callback.from_user.id,
        "📎 Отправьте файл, который нужно добавить"
    )
    await callback.answer()

@dp.message_handler(content_types=types.ContentType.DOCUMENT)
async def save_file(message: types.Message):
    if not waiting_file.get(message.from_user.id):
        return

    files.append(message.document.file_id)
    await message.answer("✅ Файл добавлен")
    waiting_file.pop(message.from_user.id, None)

# ====== ПРОСМОТР ФАЙЛОВ ======
@dp.callback_query_handler(lambda c: c.data == "list_files")
async def admin_list_files(callback: types.CallbackQuery):
    if callback.from_user.id != SUPER_ADMIN:
        return

    if not files:
        await bot.send_message(callback.from_user.id, "📂 Файлов нет")
    else:
        await bot.send_message(callback.from_user.id, "📁 Загруженные файлы:")
        for f in files:
            try:
                await bot.send_document(callback.from_user.id, f)
            except:
                pass

    await callback.answer()

# ====== УДАЛИТЬ ФАЙЛ ======
@dp.callback_query_handler(lambda c: c.data == "delete_file")
async def delete_file_start(callback: types.CallbackQuery):
    if callback.from_user.id != SUPER_ADMIN:
        return

    if not files:
        await bot.send_message(callback.from_user.id, "📂 Файлов нет")
        await callback.answer()
        return

    text = "🗑 Введите номер файла для удаления:\n\n"
    for i in range(len(files)):
        text += f"{i+1}. Файл\n"

    waiting_delete_file[callback.from_user.id] = True
    await bot.send_message(callback.from_user.id, text)
    await callback.answer()

@dp.message_handler(lambda m: waiting_delete_file.get(m.from_user.id))
async def delete_file_finish(message: types.Message):
    try:
        index = int(message.text) - 1
        if index < 0 or index >= len(files):
            await message.answer("❌ Неверный номер файла.")
        else:
            files.pop(index)
            await message.answer("✅ Файл удалён.")
    except:
        await message.answer("❌ Введите номер файла цифрой.")

    waiting_delete_file.pop(message.from_user.id, None)

# ====== СООБЩЕНИЯ → АДМИНАМ ======
@dp.message_handler()
async def forward_to_admins(message: types.Message):
    if message.from_user.id in admins:
        return

    for admin in admins:
        try:
            await bot.forward_message(
                admin,
                message.chat.id,
                message.message_id
            )
        except:
            pass

    await message.answer("✅ Сообщение передано в поддержку.")

# ====== ЗАПУСК ======
if __name__ == "__main__":
    executor.start_polling(dp, skip_updates=True)

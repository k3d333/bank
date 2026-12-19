# bank
import telebot
from telebot import types
import os

# Токен бота (получите у @BotFather в Telegram)
BOT_TOKEN = os.environ.get("BOT_TOKEN", "9244542188:AAFUfited55kFFF4VjZPhcQwpjks2q02PeM")
bot = telebot.TeleBot(BOT_TOKEN)

# Хранилище данных пользователей (в памяти)
# В реальном боте нужна база данных!
users = {}

def get_user(user_id):
    """Получить или создать данные пользователя"""
    if user_id not in users:
        users[user_id] = {
            'balance': 10,      # Стартовый баланс 100кк
            'debt': 0,           # Долг
            'deposit': 0,        # Вклад
            'deposit_interest': 5  # Процент по вкладу
        }
    return users[user_id]

@bot.message_handler(commands=['start'])
def start(message):
    user = get_user(message.chat.id)
    markup = main_menu()
    
    text = f"""💰 *Добро пожаловать в Игровой Банк!* 💰

Ваш баланс: *{user['balance']} кк*
Долг: *{user['debt']} кк*
Вклад: *{user['deposit']} кк* (5% при снятии)

Выберите действие:"""
    
    bot.send_message(message.chat.id, text, parse_mode='Markdown', reply_markup=markup)

def main_menu():
    """Главное меню с кнопками"""
    markup = types.InlineKeyboardMarkup(row_width=2)
    
    btn_balance = types.InlineKeyboardButton("💳 Баланс", callback_data='balance')
    btn_loan = types.InlineKeyboardButton("💸 Взять в долг", callback_data='loan')
    btn_pay = types.InlineKeyboardButton("💰 Погасить долг", callback_data='pay')
    btn_deposit = types.InlineKeyboardButton("🏦 Открыть вклад", callback_data='deposit')
    btn_withdraw = types.InlineKeyboardButton("💵 Забрать вклад", callback_data='withdraw')
    btn_reset = types.InlineKeyboardButton("🔄 Сбросить", callback_data='reset')
    
    markup.add(btn_balance)
    markup.add(btn_loan, btn_pay)
    markup.add(btn_deposit, btn_withdraw)
    markup.add(btn_reset)
    
    return markup

@bot.callback_query_handler(func=lambda call: True)
def callback_handler(call):
    user = get_user(call.message.chat.id)
    
    if call.data == 'balance':
        text = f"""💳 *Ваш баланс:*
        
💰 На руках: *{user['balance']} кк*
💸 Долг: *{user['debt']} кк*
🏦 Вклад: *{user['deposit']} кк*"""
        bot.answer_callback_query(call.id, "Баланс обновлен!")
        bot.send_message(call.message.chat.id, text, parse_mode='Markdown', reply_markup=main_menu())
    
    elif call.data == 'loan':
        msg = bot.send_message(call.message.chat.id, 
                              "💸 *Сколько взять в долг?*\n\nВведите сумму (максимум 1000 кк):",
                              parse_mode='Markdown')
        bot.register_next_step_handler(msg, process_loan)
    
    elif call.data == 'pay':
        if user['debt'] == 0:
            bot.answer_callback_query(call.id, "У вас нет долга!")
            bot.send_message(call.message.chat.id, "✅ У вас нет долга!", reply_markup=main_menu())
        else:
            msg = bot.send_message(call.message.chat.id,
                                  f"💰 *Сколько погасить?*\n\nВаш долг: {user['debt']} кк\nВведите сумму:",
                                  parse_mode='Markdown')
            bot.register_next_step_handler(msg, process_pay)
    
    elif call.data == 'deposit':
        msg = bot.send_message(call.message.chat.id,
                              "🏦 *Сколько положить на вклад?*\n\nПроцент: 5% при снятии\nВведите сумму:",
                              parse_mode='Markdown')
        bot.register_next_step_handler(msg, process_deposit)
    
    elif call.data == 'withdraw':
        if user['deposit'] == 0:
            bot.answer_callback_query(call.id, "У вас нет вклада!")
            bot.send_message(call.message.chat.id, "❌ У вас нет вклада!", reply_markup=main_menu())
        else:
            interest = user['deposit'] * user['deposit_interest'] // 100
            total = user['deposit'] + interest
            user['balance'] += total
            user['deposit'] = 0
            
            text = f"""✅ *Вклад закрыт!*

💰 Получено: *{total} кк*
💵 Из них проценты: *{interest} кк*
💳 Новый баланс: *{user['balance']} кк*"""
            
            bot.send_message(call.message.chat.id, text, parse_mode='Markdown', reply_markup=main_menu())
    
    elif call.data == 'reset':
        users[call.message.chat.id] = {
            'balance': 100,
            'debt': 0,
            'deposit': 0,
            'deposit_interest': 5
        }
        bot.answer_callback_query(call.id, "Данные сброшены!")
        start(call.message)

def process_loan(message):
    user = get_user(message.chat.id)
    
    try:
        amount = int(message.text)
        if amount <= 0:
            bot.send_message(message.chat.id, "❌ Сумма должна быть больше 0!")
        elif amount > 1000:
            bot.send_message(message.chat.id, "❌ Максимум 1000 кк!")
        else:
            user['balance'] += amount
            user['debt'] += amount
            
            text = f"""✅ *Кредит одобрен!*

💰 Получено: *{amount} кк*
💸 Новый долг: *{user['debt']} кк*
💳 Баланс: *{user['balance']} кк*"""
            
            bot.send_message(message.chat.id, text, parse_mode='Markdown', reply_markup=main_menu())
    except ValueError:
        bot.send_message(message.chat.id, "❌ Введите число!")

def process_pay(message):
    user = get_user(message.chat.id)
    
    try:
        amount = int(message.text)
        if amount <= 0:
            bot.send_message(message.chat.id, "❌ Сумма должна быть больше 0!")
        elif amount > user['balance']:
            bot.send_message(message.chat.id, "❌ Недостаточно средств!")
        elif amount > user['debt']:
            bot.send_message(message.chat.id, "❌ Сумма больше долга!")
        else:
            user['balance'] -= amount
            user['debt'] -= amount
            
            text = f"""✅ *Долг погашен!*

💰 Списано: *{amount} кк*
💸 Остаток долга: *{user['debt']} кк*
💳 Баланс: *{user['balance']} кк*"""
            
            bot.send_message(message.chat.id, text, parse_mode='Markdown', reply_markup=main_menu())
    except ValueError:
        bot.send_message(message.chat.id, "❌ Введите число!")

def process_deposit(message):
    user = get_user(message.chat.id)
    
    try:
        amount = int(message.text)
        if amount <= 0:
            bot.send_message(message.chat.id, "❌ Сумма должна быть больше 0!")
        elif amount > user['balance']:
            bot.send_message(message.chat.id, "❌ Недостаточно средств!")
        else:
            user['balance'] -= amount
            user['deposit'] += amount
            
            text = f"""✅ *Вклад открыт!*

🏦 Положено: *{amount} кк*
💳 Остаток на руках: *{user['balance']} кк*
💰 На вкладе: *{user['deposit']} кк*"""
            
            bot.send_message(message.chat.id, text, parse_mode='Markdown', reply_markup=main_menu())
    except ValueError:
        bot.send_message(message.chat.id, "❌ Введите число!")

if __name__ == '__main__':
    print("Бот запущен!")
    bot.infinity_polling()

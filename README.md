import telebot
impo (Secrets)
API_TOKEN =،،5e375270bb4a7a46065e85f1c10fa5d640953e23،، os.environ.get('TELEGRAM_TOKEN')

# أنشئ كائن البوت
bot = telebot.TeleBot(API_TOKEN)

# دالة للتعامل مع الأمر /start
@bot.message_handler(commands=['start'])
def send_welcome(message):
    bot.reply_to(message, "أهلاً بك! أنا بوت تجريبي.")

# دالة للرد على أي رسالة نصية أخرى
@bot.message_handler(func=lambda message: True)
def echo_all(message):
    bot.reply_to(message, message.text)

# ابدأ تشغيل البوت
bot.polling(none_stop=True)


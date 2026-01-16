from telebot.types import InlineKeyboardButton, InlineKeyboardMarkup
from telebot import types
import requests
import telebot
import sqlite3
import html
import json
import os
import re
import urllib3

r_9he = '1782606899:AAGwYWctUO00XaFv8accZN4cDKETQDlZl6s'
ch = 'r_9he'  # يوزر قناتك من دونـ@
ID = '1219775387'  # ايديك
ADMIN = [1219775387] #ايديك
API = "https://zecora0.serv00.net/fake.php"
 
zo = telebot.TeleBot(r_9he)
owner = zo.get_chat(ID)
us = owner.username
conn = sqlite3.connect('channels.db', check_same_thread=False)
cursor = conn.cursor()
cursor.execute('''CREATE TABLE IF NOT EXISTS channels (id INTEGER PRIMARY KEY, channel_name TEXT, invite_link TEXT)''')
data = {}
current_messages = {}
current_message_index = {}
if not os.path.exists('data'):
    os.makedirs('data')
if not os.path.exists('data/data.json'):
    with open('data/data.json', 'w') as f:
        json.dump({}, f)
with open('data/data.json', 'r') as f:
    try:
        data = json.load(f)
    except:
        data = {}
  
@zo.callback_query_handler(func=lambda call: call.data == 'Back')
def show_settings(call):
    markup = types.InlineKeyboardMarkup(row_width=2)

    user = zo.get_chat(call.from_user.id)
    owner_name = user.first_name
    owner_link = f"[{owner_name}](tg://user?id={call.from_user.id})"

    k_add = types.InlineKeyboardButton('➕ إضافة قناة', callback_data='add_channel')
    k_remove = types.InlineKeyboardButton('➖ حذف قناة', callback_data='remove_channel')
    k_show = types.InlineKeyboardButton('🗂 قائمة القنوات', callback_data='show_channels')
    k_delete_all = types.InlineKeyboardButton('🗑️ حذف جميع القنوات', callback_data='delete_all_channels')
    markup.add(k_show)
    markup.add(k_add, k_remove)
    markup.add(k_delete_all)
    
    zo.edit_message_text(
        chat_id=call.message.chat.id, 
        message_id=call.message.message_id,
        text=f'👤 *لوحة الأدمن*:\n\n👑 مرحباً {owner_link} في اللوحة الخاصة بك:',
        reply_markup=markup, 
        parse_mode='Markdown'
    )
    zo.clear_step_handler(call.message
    )
  
def subscs(user_id):
    channels = cursor.execute("SELECT channel_name, invite_link FROM channels").fetchall()
    for channel in channels:
        channel_username, invite_link = channel
        try:
            member_status = zo.get_chat_member(chat_id=channel_username, user_id=user_id).status
            if member_status not in ["member", "administrator", "creator"]:
                return False, invite_link
        except Exception as e:
            continue
    return True, None
    
def not_subscrip(message, invite_link):
    na = message.from_user.first_name
    if invite_link:
        channel_url = invite_link.replace('@', '')
        button = telebot.types.InlineKeyboardMarkup(row_width=1)
        subscribe_button = telebot.types.InlineKeyboardButton(text="اشترك", url=f"{channel_url}")
        button.add(subscribe_button)
        zo.reply_to(
            message, 
            text=f'''
❕ | عذراً عزيزي المستخدم {na}
❗️ | يجب عليك الاشتراك في قناة المطور أولاً
❕ | اشترك ثم أرسل /start 
د==========================د
د🔗 - {invite_link}
د==========================د
''',
            disable_web_page_preview=True,
            reply_markup=button
        )

def not_subscrip1(call, invite_link):
    na = call.from_user.first_name
    if invite_link:
        channel_url = invite_link.replace('@', '')
        button = telebot.types.InlineKeyboardMarkup(row_width=1)
        subscribe_button = telebot.types.InlineKeyboardButton(text="اشترك", url=f"{channel_url}")
        button.add(subscribe_button)
        zo.edit_message_text(
            chat_id=call.message.chat.id,
            message_id=call.message.message_id, 
            text=f'''
❕ | عذراً عزيزي المستخدم {na}
❗️ | يجب عليك الاشتراك في قناة المطور أولاً
❕ | اشترك ثم أرسل /start 
د==========================د
د🔗 - {invite_link}
د==========================د
''',
            disable_web_page_preview=True,
            reply_markup=button
        )
        zo.clear_step_handler(call.message)

@zo.message_handler(commands=['start'])
def vip1(message):
    is_subscribed, channel = subscs(message.from_user.id)
    if not is_subscribed:
        not_subscrip(message, channel)
        return
    chatid = message.chat.id 
    if str(chatid) not in data:
        api1 = call_api('token')
        if api1.get('success'):
            data[str(chatid)] = api1['token']
            save_data()
    name1 = message.from_user.first_name
    name = f"[{name1}](tg://{message.from_user.id})"
    text = f'''
• اهـلا بـك عـزيـزي {name} 
• فـي بـوت انـشـاء ايـmـيلات مـزيـفـة
• يـمـكـن اسـتـخـدامـهـا فـي جـmـيـع الـبـرامـج و الـمـواقـع
    '''
    zeco = InlineKeyboardMarkup()
    rnd = InlineKeyboardButton("• عشوائي •", callback_data = 'rndemail')
    cif = InlineKeyboardButton("•محدد•", callback_data ='specifemail')
    mye = InlineKeyboardButton("• عرض الايـمـيـلات •", callback_data ='myemail')
    dele = InlineKeyboardButton("• حذف الجميع •", callback_data ='deleteall1')
    
    ad = InlineKeyboardButton("• المطور •", url=f"https://t.me/{us}")
    zeco.add(rnd,cif)
    zeco.add(mye)
    zeco.add(dele)
    zeco.add(ad)
    zo.reply_to(message,text, 
    reply_markup=zeco,
    parse_mode='Markdown'
    )
  
@zo.callback_query_handler(func=lambda call: call.data == 'back2')
def vip11(call):
    is_subscribed, channel = subscs(call.from_user.id)
    if not is_subscribed:
        not_subscrip1(call, channel)
        return
    
    chatid = call.message.chat.id
    messageid = call.message.message_id
    name = call.from_user.first_name
    name_tag = f"[{name}](tg://user?id={call.from_user.id})"
    
    text = f'''
• اهـلا بـك عـزيـزي {name_tag} 
• فـي بـوت انـشـاء ايـmـيلات مـزيـفـة
• يـمـكـن اسـتـخـدامـهـا فـي جـmـيـع الـبـرامـج و الـمـواقـع
'''
    
    zeco = InlineKeyboardMarkup()
    rnd = InlineKeyboardButton("• عشوائي •", callback_data='rndemail')
    cif = InlineKeyboardButton("• محدد •", callback_data='specifemail')
    mye = InlineKeyboardButton("• عرض الايـمـيـلات •", callback_data='myemail')
    dele = InlineKeyboardButton("• حذف الجميع •", callback_data='deleteall1')
    ad = InlineKeyboardButton("• المطور •", url=f"https://t.me/{us}")
    
    zeco.add(rnd, cif)
    zeco.add(mye)
    zeco.add(dele)
    zeco.add(ch1, ad)
    
    zo.edit_message_text(
        text,
        chatid,
        messageid,
        parse_mode='Markdown',
        reply_markup=zeco
    )
  
@zo.callback_query_handler(func=lambda call: call.data == 'deleteall1')
def vip2(call):
    is_subscribed, channel = subscs(call.from_user.id)
    if not is_subscribed:
        not_subscrip1(call, channel)
        return
    chatid = call.message.chat.id
    message_id = call.message.message_id
    data2 = call.data
    if str(chatid) not in data:
        api1 = call_api('token')
        if api1.get('success'):
            data[str(chatid)] = api1['token']
            save_data()

    token = data.get(str(chatid))
    api1 = call_api('my-emails', {}, token)

    confirm = InlineKeyboardButton("• تأكيد •", callback_data="deleteall2")
    cancel = InlineKeyboardButton("• إلغاء •", callback_data="back2")
    markup = InlineKeyboardMarkup()
    markup.add(confirm, cancel)

    if api1.get('success') and api1.get('emails'):
        email_count = len(api1['emails'])
        text = f"*⚠️ ¦ هل أنت متأكد من حذف جميع الإيميلات؟ ({email_count}) ¦ ⚠️*"
        zo.edit_message_text(
            chat_id=chatid,
            message_id=message_id,
            text=text,
            reply_markup=markup,
            parse_mode='Markdown'
        )
    else:
        zo.edit_message_text(
            chat_id=chatid,
            message_id=message_id,
            text="*❎ ¦ لا توجد ايـمـيـلات لـيـتـم حـذفـهـا ¦ ❎*",
            reply_markup=markup,
            parse_mode='Markdown',
            disable_web_page_preview=True
        )
  
@zo.callback_query_handler(func=lambda call: call.data == 'deleteall2')
def vip3(call):
    is_subscribed, channel = subscs(call.from_user.id)
    if not is_subscribed:
        not_subscrip1(call, channel)
        return
    chatid = call.message.chat.id
    messageid = call.message.message_id
    data2 = call.data
    token = data.get(str(chatid))
    api1 = call_api('delete-all', {}, token)
    back2 = InlineKeyboardButton("• رجوع •", callback_data='Back2')
    zeco = InlineKeyboardMarkup()
    zeco.add(back2)
    if api1.get('success'):
        text = "*✅ ¦ تم حذف جميع الإيميلات بنجاح ¦ ✅*"
        zo.edit_message_text(
            chat_id=chatid,
            message_id=messageid,
            text=text,
            parse_mode='Markdown',
            disable_web_page_preview=True,
            reply_markup=zeco
        )
    else:
        errormsg = api1.get('error', 'خطأ غير معروف')
        text = f"*❌ ¦ فشل في حذف الإيميلات : {errormsg} ¦ ❌*"
        zo.edit_message_text(
            chat_id=chatid,
            message_id=messageid,
            text=text,
            parse_mode='Markdown',
            disable_web_page_preview=True,
            reply_markup=zeco
        )
             
@zo.callback_query_handler(func=lambda call: call.data == 'rndemail')
def vip4(call):
    is_subscribed, channel = subscs(call.from_user.id)
    if not is_subscribed:
        not_subscrip1(call, channel)
        return
    chatid = call.message.chat.id
    messageid = call.message.message_id
    data2 = call.data
    token = data.get(str(chatid))
    api1 = call_api('random', {}, token)
    if api1.get('success'):
        email = api1['email']
        zo1 = InlineKeyboardButton('• جلب الرسائل •', callback_data=f'getemails:{email}')
        zo2 = InlineKeyboardButton('• حذف الايـمـيـل •', callback_data=f'confirm_delete:{email}')
        zo3 = InlineKeyboardButton('• رجوع •', callback_data='back2')
        zeco = InlineKeyboardMarkup()
        zeco.add(zo1, zo2)
        zeco.add(zo3)
        text = (
            f"*✅ ¦ الايـمـيـل الخاص بك جاهز لتلقي الرسائل :*\n"
            f"*============================*\n"
            f"*¦ {email} ¦*\n"
            f"*============================*\n"
            f"📪 ¦ يمكنك تلقي الرسائل الآن من جميع المواقع"
        )
        zo.edit_message_text(
            chat_id=chatid,
            message_id=messageid,
            text=text,
            parse_mode='Markdown',
            disable_web_page_preview=True,
            reply_markup=zeco
        )
    else:
        zo1 = InlineKeyboardButton('• رجوع •', callback_data='back2')
        zeco = InlineKeyboardMarkup()
        zeco.add(zo1)
        zo.edit_message_text(
            chat_id=chatid,
            message_id=messageid,
            text="*❌ ¦ فشل في إنشاء الإيميل ¦ ❌*",
            parse_mode='Markdown',
            reply_markup=zeco
        )
        
  
@zo.callback_query_handler(func=lambda call: call.data == 'specifemail')
def vip5(call):
    is_subscribed, channel = subscs(call.from_user.id)
    if not is_subscribed:
        not_subscrip1(call, channel)
        return
    chatid = call.message.chat.id
    message_id = call.message.message_id
    token = data.get(str(chatid))
    api1 = call_api('domains', {}, token)
    if api1.get('success') and api1.get('domains'):
        zeco = InlineKeyboardMarkup(row_width=2)
        buttons = []
        
        for domain in api1['domains']:
            buttons.append(InlineKeyboardButton(domain['name'], callback_data=f'domainis:{domain["name"]}'))
        
        for i in range(0, len(buttons), 2):
            if i + 1 < len(buttons):
                zeco.add(buttons[i], buttons[i+1])
            else:
                zeco.add(buttons[i])
        zo2 = InlineKeyboardButton('• رجوع •', callback_data='back2')
        zeco.add(zo2)
        
        zo.edit_message_text(
            "*📑 ¦ قـم بـالأخـتـيـار الـدومـيـن الـذي تـريـده :*",
            chat_id=chatid,
            message_id=message_id,
            parse_mode='Markdown',
            disable_web_page_preview=True,
            reply_markup=zeco
        )
    else:
        zeco = InlineKeyboardMarkup()
        zo1 = InlineKeyboardButton('• رجوع •', callback_data='back2')
        zeco.add(zo1)
        zo.edit_message_text(
            "*❌ ¦ فشل في جلب قائمة النطاقات ¦ ❌*",
            chat_id=chatid,
            message_id=message_id,
            parse_mode='Markdown',
            reply_markup=zeco
        )
          
@zo.callback_query_handler(func=lambda call: call.data.startswith('domainis:'))
def vip6(call):
    chat_id = call.message.chat.id
    message_id = call.message.message_id
    
    if str(chat_id) not in data:
        api1 = call_api('token')
        if api1.get('success'):
            data[str(chat_id)] = api1['token']
            save_data()
    domain = call.data.split(':', 1)[1]
    data[f'{chat_id}_domain'] = domain
    save_data()
    zeco = InlineKeyboardMarkup()
    zeco.add(InlineKeyboardButton('• رجوع •', callback_data='back2'))
    
    text = (
        f"*✅ ¦ تم اختيار الدومين بنجاح ¦ ✅*\n"
        f"*============================*\n"
        f"*¦ {domain} ¦*\n"
        f"*============================*\n"
        f"🏷 ¦ الان ارسل اسم الايـمـيـل :"
    )
    zo.edit_message_text(
        text,
        chat_id=chat_id,
        message_id=message_id,
        parse_mode='Markdown',
        disable_web_page_preview=True,
        reply_markup=zeco
    )
      
@zo.callback_query_handler(func=lambda call: call.data == 'myemail')
def vip7(call):
    chatid = call.message.chat.id
    messageid = call.message.message_id
    
    if str(chatid) not in data:
        api1 = call_api('token')
        if api1.get('success'):
            data[str(chatid)] = api1['token']
            save_data()
    
    token = data.get(str(chatid))
    api1 = call_api('my-emails', {}, token)
    
    if api1.get('success') and api1.get('emails'):
        zeco = InlineKeyboardMarkup()
        
        for email in api1['emails']:
            zo_btn = InlineKeyboardButton(email, callback_data=f'selectmail:{email}')
            zeco.add(zo_btn)
        
        zo1 = InlineKeyboardButton('• رجوع •', callback_data='back2')
        zeco.add(zo1)
        
        zo.edit_message_text(
            "*🗂 ¦ لـديـك الايـمـيـلات الـتـالـيـه عـزيـزي  ¦ 🗂*",
            chatid,
            messageid,
            parse_mode='Markdown',
            reply_markup=zeco
        )
    else:
        zeco = InlineKeyboardMarkup()
        zo1 = InlineKeyboardButton('• رجوع •', callback_data='back2')
        zeco.add(zo1)
        
        zo.edit_message_text(
            "*⚠️ ¦ لا تـوجـد أي ايـمـيـلات لـعـرضـهـا ¦ ⚠️*",
            chatid,
            messageid,
            parse_mode='Markdown',
            reply_markup=zeco
        )

  
@zo.callback_query_handler(func=lambda call: call.data.startswith('selectmail:'))
def handle_selectmail(call):
    chatid = call.message.chat.id
    messageid = call.message.message_id
    email = call.data.split(':', 1)[1]
    
    zeco = InlineKeyboardMarkup()
    zo1 = InlineKeyboardButton('• جلب الرسائل •', callback_data=f'getemails:{email}')
    zo2 = InlineKeyboardButton('• حذف الايـمـيـل •', callback_data=f'confirm_delete:{email}')
    zo3 = InlineKeyboardButton('• رجوع •', callback_data='back2')
    zeco.add(zo1,zo2)
    zeco.add(zo3)
    
    zo.edit_message_text(
        f"*• البريد المحدد\n•* `{email}`",
        chatid,
        messageid,
        parse_mode='Markdown',
        disable_web_page_preview=True,
        reply_markup=zeco
    )
  
@zo.callback_query_handler(func=lambda call: call.data.startswith('confirm_delete:'))
def handle_confirm_delete(call):
    chatid = call.message.chat.id
    messageid = call.message.message_id
    email = call.data.split(':', 1)[1]
    
    zeco = InlineKeyboardMarkup()
    zo1 = InlineKeyboardButton('• تأكيد •', callback_data=f'delete:{email}')
    zo2 = InlineKeyboardButton('• إلغاء •', callback_data='back2')
    zeco.add(zo1, zo2)
    
    zo.edit_message_text(
        f"*⚠️ ¦ هل أنت متأكد من حذف الإيميل؟ ¦ ⚠️*\n`{email}`",
        chatid,
        messageid,
        parse_mode='Markdown',
        disable_web_page_preview=True,
        reply_markup=zeco
    )
  
@zo.callback_query_handler(func=lambda call: call.data.startswith('delete:'))
def handle_delete(call):
    chatid = call.message.chat.id
    messageid = call.message.message_id
    email = call.data.split(':', 1)[1]
    
    if str(chatid) not in data:
        api1 = call_api('token')
        if api1.get('success'):
            data[str(chatid)] = api1['token']
            save_data()
    
    token = data.get(str(chatid))
    api1 = call_api('delete-email', {'email': email}, token)
    
    zeco = InlineKeyboardMarkup()
    zo1 = InlineKeyboardButton('• رجوع •', callback_data='back2')
    zeco.add(zo1)
    
    if api1.get('success'):
        zo.edit_message_text(
            "*✅ ¦ تم حذف الايـمـيـل بنجاح من الخادم ¦ ✅*",
            chatid,
            messageid,
            parse_mode='Markdown',
            disable_web_page_preview=True,
            reply_markup=zeco
        )
    else:
        error_msg = api1.get('error', 'خطأ غير معروف')
        zo.edit_message_text(
            f"*❌ ¦ فشل في حذف الإيميل : {error_msg} ¦ ❌*",
            chatid,
            messageid,
            parse_mode='Markdown',
            disable_web_page_preview=True,
            reply_markup=zeco
        )
  
@zo.callback_query_handler(func=lambda call: call.data.startswith('getemails:'))
def handle_getemails(call):
    chatid = call.message.chat.id
    messageid = call.message.message_id
    email = call.data.split(':', 1)[1]
    
    if str(chatid) not in data:
        api1 = call_api('token')
        if api1.get('success'):
            data[str(chatid)] = api1['token']
            save_data()
    
    token = data.get(str(chatid))
    
    zo.edit_message_text(
        "⏳ ¦ جاري جلب الرسائل يرجى الانتظار...",
        chatid,
        messageid,
        parse_mode='Markdown'
    )
    
    api1 = call_api('messages', {'email': email}, token)
    
    if api1.get('success') and api1.get('messages'):
        total_messages = len(api1['messages'])
        current_messages[str(chatid)] = api1['messages']
        current_message_index[str(chatid)] = 0
        
        display_message(
            chatid,
            messageid,
            0,
            total_messages,
            api1['messages'][0],
            email
        )
    else:
        zeco = InlineKeyboardMarkup()
        zo1 = InlineKeyboardButton('⟳ تحديث ⟳', callback_data=f'refresh:{email}')
        zo2 = InlineKeyboardButton('• رجوع •', callback_data='back2')
        zeco.add(zo1)
        zeco.add(zo2)
        
        zo.edit_message_text(
            "*📭 ¦ لا توجد رسائل في هذا الإيميل ¦ 📭*",
            chatid,
            messageid,
            parse_mode='Markdown',
            reply_markup=zeco
        )
  
@zo.callback_query_handler(func=lambda call: call.data.startswith('refresh:'))
def handle_refresh(call):
    chatid = call.message.chat.id
    messageid = call.message.message_id
    email = call.data.split(':', 1)[1]
    
    if str(chatid) not in data:
        api1 = call_api('token')
        if api1.get('success'):
            data[str(chatid)] = api1['token']
            save_data()
    
    token = data.get(str(chatid))
    
    zo.edit_message_text(
        "⏳ ¦ جاري التحقق من الرسائل الجديدة يرجى الانتظار...",
        chatid,
        messageid,
        parse_mode='Markdown'
    )
    
    api1 = call_api('messages', {'email': email}, token)
    
    if api1.get('success') and api1.get('messages'):
        total_messages = len(api1['messages'])
        current_messages[str(chatid)] = api1['messages']
        current_message_index[str(chatid)] = 0
        
        display_message(
            chatid,
            messageid,
            0,
            total_messages,
            api1['messages'][0],
            email
        )
    else:
        zeco = InlineKeyboardMarkup()
        zo1 = InlineKeyboardButton('⟳ تحديث ⟳', callback_data=f'refresh:{email}')
        zo2 = InlineKeyboardButton('• رجوع •', callback_data='back2')
        zeco.add(zo1)
        zeco.add(zo2)
        
        zo.edit_message_text(
            "*📭 ¦ لا توجد رسائل جديدة في هذا الإيميل ¦ 📭*",
            chatid,
            messageid,
            parse_mode='Markdown',
            reply_markup=zeco
        )
  
@zo.callback_query_handler(func=lambda call: call.data.startswith('prevmsg:') or call.data.startswith('nextmsg:'))
def handle_navigation(call):
    chatid = call.message.chat.id
    messageid = call.message.message_id
    
    if str(chatid) in current_messages:
        messages = current_messages[str(chatid)]
        current_index = current_message_index.get(str(chatid), 0)
        
        if call.data.startswith('prevmsg:') and current_index > 0:
            current_index -= 1
        elif call.data.startswith('nextmsg:') and current_index < len(messages) - 1:
            current_index += 1
        
        current_message_index[str(chatid)] = current_index
        
        email = messages[0].get('to', '')
        
        display_message(
            chatid,
            messageid,
            current_index,
            len(messages),
            messages[current_index],
            email
        )
  
@zo.message_handler(func=lambda message: True)
def handle_messages(message):
    chatid = message.chat.id
    text = message.text
    
    if f'{chatid}_domain' in data:
        domain = data[f'{chatid}_domain']
        
        if re.search("[\u0600-\u06FF]", text):
            zo.send_message(
                chatid,
                "*⚠️ ¦ الاسم غير صالح استخدم اسما اخر* ¦ ⚠️",
                parse_mode='Markdown',
                reply_to_message_id=message.message_id
            )
        else:
            token = data.get(str(chatid))
            api1 = call_api('custom', {'name': text, 'domain': domain}, token)
            
            if f'{chatid}_domain' in data:
                del data[f'{chatid}_domain']
                save_data()
            
            if api1.get('success'):
                email = api1['email']
                zeco = InlineKeyboardMarkup()
                zo1 = InlineKeyboardButton('• جلب الرسائل •', callback_data=f'getemails:{email}')
                zo2 = InlineKeyboardButton('• حذف الايـمـيـل •', callback_data=f'confirm_delete:{email}')
                zo3 = InlineKeyboardButton('• رجوع •', callback_data='back2')
                zeco.add(zo1,zo2)
                zeco.add(zo3)
                
                text = (
                    f"*✅ ¦ الايـمـيـل الخاص بك جاهز لتلقي الرسائل :*\n"
                    f"*============================*\n"
                    f"*¦ {email} ¦*\n"
                    f"*============================*\n"
                    f"📪 ¦ يمكنك تلقي الرسائل الان من جميع المواقع"
                )
                
                zo.send_message(
                    chatid,
                    text,
                    parse_mode='Markdown',
                    disable_web_page_preview=True,
                    reply_to_message_id=message.message_id,
                    reply_markup=zeco
                )
            else:
                zo.send_message(
                    chatid,
                    "*❌ ¦ فشل في إنشاء الإيميل ¦ ❌*",
                    parse_mode='Markdown',
                    reply_to_message_id=message.message_id
                )
  
def call_api(endpoint, params=None, token=None):
    if params is None:
        params = {}
    url = f"{API}?mail={endpoint}"
    if token:
        params['token'] = token
    if params:
        url += '&' + '&'.join([f"{k}={v}" for k, v in params.items()])
    try:
        response = requests.get(
            url,
            verify=False,
            timeout=30,
            headers={'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36'},
            
        )
        if response.status_code == 200:
            return response.json()
        else:
            return {'success': False, 'error': f'فشل الاتصال بالخادم: {response.status_code}'}
    except Exception as e:
        return {'success': False, 'error': f'فشل الاتصال بالخادم: {str(e)}'}
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
def format_file_size(bytes):
    if bytes == 0:
        return "0 B"
    sizes = ['B', 'KB', 'MB', 'GB']
    i = 0
    while bytes >= 1024 and i < len(sizes) - 1:
        bytes /= 1024.0
        i += 1
    return f"{round(bytes, 2)} {sizes[i]}"
def save_data():
    with open('data/data.json', 'w') as f:
        json.dump(data, f)
def display_message(chat_id, message_id, current_index, total_messages, message, email):
    body_text = html.unescape(message.get('body_text', 'لا يوجد محتوى'))
    from_email = html.unescape(message.get('from', 'مرسل مجهول'))
    subject = html.unescape(message.get('subject', 'بدون موضوع'))
    to_email = message.get('to', email)
    created_at = message.get('created_at', 'غير معروف')
    attachments_text = ""
    if message.get('attachments'):
        attachments_text = "\n• المرفقات :\n"
        for attachment in message['attachments']:
            attachment_name = html.unescape(attachment.get('name', 'ملف بدون اسم'))
            attachment_size = format_file_size(attachment.get('size', 0))
            has_preview = ' (مع معاينة)' if attachment.get('has_preview') else ''
            attachments_text += f"  • {attachment_name} - {attachment_size}{has_preview}\n"
    navigation_buttons = []
    if total_messages > 1:
        if current_index > 0:
            navigation_buttons.append(types.InlineKeyboardButton('←', callback_data=f'prevmsg:{current_index}'))
        else:
            navigation_buttons.append(types.InlineKeyboardButton(' ', callback_data='none'))
        navigation_buttons.append(types.InlineKeyboardButton(f'{current_index + 1}/{total_messages}', callback_data='none'))
        if current_index < total_messages - 1:
            navigation_buttons.append(types.InlineKeyboardButton('→', callback_data=f'nextmsg:{current_index}'))
        else:
            navigation_buttons.append(types.InlineKeyboardButton(' ', callback_data='none'))
    keyboard = []
    if navigation_buttons:
        keyboard.append(navigation_buttons)
    keyboard.append([types.InlineKeyboardButton('⟳ تحديث ⟳', callback_data=f'refresh:{email}')])
    keyboard.append([types.InlineKeyboardButton('• رجوع •', callback_data='back2')])
    message_text = f"""
• 📜 رسالة {current_index + 1} من {total_messages}
---------------------------------
• ↩️ من: {from_email}
• ↪️ الى: {to_email}
• 🛎 الوقت: {created_at}
• 🧾 الموضوع: {subject}
• 💬 الرسالة: {body_text}
{attachments_text}
    """
    markup = types.InlineKeyboardMarkup(keyboard)
    zo.edit_message_text(
        message_text,
        chat_id,
        message_id,
        reply_markup=markup
    )
      
@zo.message_handler(commands=['admin'])
def admin_command(message):
    user_id = message.from_user.id
    if user_id in ADMIN:
    	markup = types.InlineKeyboardMarkup(row_width=2)
    	
    	user = zo.get_chat(message.from_user.id)
    	owner_name = user.first_name
    	owner_link = f"[{owner_name}](tg://user?id={message.from_user.id})"
    	k_add = types.InlineKeyboardButton('➕ إضافة قناة', callback_data='add_channel')
    	k_remove = types.InlineKeyboardButton('➖ حذف قناة', callback_data='remove_channel')
    	k_show = types.InlineKeyboardButton('🗂 قائمة القنوات', callback_data='show_channels')
    	k_delete_all = types.InlineKeyboardButton('🗑️ حذف جميع القنوات', callback_data='delete_all_channels')
    	markup.add(k_show)
    	markup.add(k_add, k_remove)
    	markup.add(k_delete_all)
    	zo.reply_to(
                message, 
                text=f'👤 *لوحة الأدمن*:\n\n👑 مرحباً {owner_link} في اللوحة الخاصة بك:',
            reply_markup=markup, 
            parse_mode='Markdown'
)
  

@zo.callback_query_handler(func=lambda call: True)
def callback_handler(call):
    markup = types.InlineKeyboardMarkup()
    back_button = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
    markup.add(back_button)

    if call.data == 'add_channel':
        add_text = '🔹 قم بإرسال يوزر القناة بـ(@) لإضافتها :'
        zo.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=add_text, reply_markup=markup)
        zo.register_next_step_handler(call.message, add_channel)

    elif call.data == 'remove_channel':
        markup = types.InlineKeyboardMarkup()
        back_button = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
        markup.add(back_button)
        delete_text = '🔸 قم بإرسال يوزر القناة بـ(@) لحذفها :'
        zo.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=delete_text,reply_markup=markup)
        zo.register_next_step_handler(call.message, remove_channel)


    elif call.data == 'delete_all_channels':
        confirmation_markup = types.InlineKeyboardMarkup()
        confirm_button = types.InlineKeyboardButton("✔️ | تأكيد الحذف | ✔️", callback_data='confirm_delete_all')
        cancel_button = types.InlineKeyboardButton("❌ | تراجع | ❌", callback_data='cancel_delete')
        confirmation_markup.add(confirm_button, cancel_button)

        confirmation_text = '''
⚠️ | *هل أنت متأكد أنك تريد حذف جميع القنوات والمجموعات؟*
✨ | *ستتم عملية الحذف بشكل نهائي*
'''
        zo.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=confirmation_text, parse_mode='Markdown', reply_markup=confirmation_markup)
  
    elif call.data == 'confirm_delete_all':
        cursor.execute('SELECT channel_name FROM channels')
        channels = cursor.fetchall()

        if channels:
            deletes_text = '''
👑 | عزيزي المالك 😊❤️
✔️ | *تم حذف جميع القنوات بنجاح*

🗑️ | *القنوات المحذوفة :*
د— — — — — — — — — — —
'''
            for channel in channels:
                deletes_text += f'👉 | {channel[0]}\n'
            deletes_text += 'د— — — — — — — — — — —'

            cursor.execute('DELETE FROM channels')
            conn.commit()
            zo.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=deletes_text, parse_mode='Markdown', reply_markup=markup)

        else:
            erer_deletes_text = '''
⚠️ | عزيزي المالك 🌚❤️
❌ | *لا توجد قنوات لحذفها*
د— — — — — — — — — — —
'''
            zo.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=erer_deletes_text, parse_mode='Markdown', reply_markup=markup)
    elif call.data == 'cancel_delete':
        cancel_text = '😮‍💨 | *تم إلغاء عملية الحذف* | 😮‍💨'
        zo.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=cancel_text, parse_mode='Markdown', reply_markup=markup)

    elif call.data == 'show_channels':
        cursor.execute("SELECT channel_name FROM channels")
        channels = cursor.fetchall()
        markup = types.InlineKeyboardMarkup()
        if channels:
            show_text = '📋 قنوات الاشتراك الإجباري :'
            for channel in channels:
                channel_name = channel[0].replace("@", "")
                button = types.InlineKeyboardButton(
                    text=f'🔹 {channel_name}',
                    url=f'https://t.me/{channel_name}'
                )
                markup.add(button)
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            markup.add(Back)
            zo.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=show_text, reply_markup=markup)
        else:
            not_exist_text = '❌ ¦ لا توجد قنوات مسجله حاليا ¦ ❌'
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            markup.add(Back)

            zo.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=not_exist_text, reply_markup=markup)
  
def add_channel(message):
    channel_name = message.text.strip()
    if not channel_name.startswith('@'):
        channel_name = '@' + channel_name
    try:
        chat_info = zo.get_chat(channel_name)
        if chat_info.type not in ['channel', 'supergroup', 'group']:
            markup = types.InlineKeyboardMarkup()
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            markup.add(Back)
            text = '❌ ¦ يجب أن يكون اليوزر قناة أو مجموعة ¦ ❌'
            zo.reply_to(message, text=text, reply_markup=markup, parse_mode='Markdown')
            return
        
        chat_members = zo.get_chat_administrators(channel_name)
        bot_is_admin = any(member.user.id == zo.get_me().id for member in chat_members)

        if not bot_is_admin:
            markup = types.InlineKeyboardMarkup()
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            markup.add(Back)
            text = '🚫 ¦ يجب أن يكون البوت أدمن في القناة أو المجموعة  ¦ 🚫'
            zo.reply_to(message, text=text, reply_markup=markup, parse_mode='Markdown')
            return

        cursor.execute("SELECT * FROM channels WHERE channel_name = ?", (channel_name,))
        channel = cursor.fetchone()

        if channel:
            markup = types.InlineKeyboardMarkup()
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            Zo_text = f'''
            👑 | عزيزي المالك 😢💔
❌ | القناة موجودة بالفعل 
د— — — — — — — — — — —
د - {channel_name}
د— — — — — — — — — — —
'''
            markup.add(Back)
            zo.reply_to(message, Zo_text, reply_markup=markup)
        else:
            invite_link = zo.export_chat_invite_link(chat_info.id)
            cursor.execute("INSERT INTO channels (channel_name, invite_link) VALUES (?, ?)",
                       (channel_name, invite_link))
            conn.commit()
            markup = types.InlineKeyboardMarkup()
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            Zo_text = f'''
            👑 | عزيزي المالك 😊❤️
✔ | تم إضافة القناة بنجاح 
د— — — — — — — — — — —
د - {channel_name}
🔗 | رابط الدعوة: {invite_link}
د— — — — — — — — — — —
'''
            markup.add(Back)
            zo.reply_to(message, Zo_text, reply_markup=markup)

    except telebot.apihelper.ApiException as e:
        if "chat not found" in e.description:
            markup = types.InlineKeyboardMarkup()
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            markup.add(Back)
            text = '❌ ¦ اسم القناة أو المجموعة غير صحيح ¦ ❌'
            zo.reply_to(message, text=text, reply_markup=markup, parse_mode='Markdown')
        elif "Forbidden: bot was kicked" in e.description:
            markup = types.InlineKeyboardMarkup()
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            markup.add(Back)
            text = '🚫 ¦ البوت محظور من المجموعة أو القناة ¦ 🚫'
            zo.reply_to(message, text=text, reply_markup=markup, parse_mode='Markdown')
        else:
            zo.reply_to(message, f'خطأ: {e.description}')
    except Exception as e:
        text = f"حدث خطأ: {str(e)}"
        markup = types.InlineKeyboardMarkup()
        Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
        markup.add(Back)
        zo.reply_to(message, text=text, reply_markup=markup, parse_mode='Markdown')

def remove_channel(message):
    channel_name = message.text.strip()
    
    with sqlite3.connect('channels.db') as conn:
        cursor = conn.cursor()
        cursor.execute("SELECT * FROM channels WHERE channel_name = ?", (channel_name,))
        channel = cursor.fetchone()
        
        if channel:
            cursor.execute("DELETE FROM channels WHERE channel_name = ?", (channel_name,))
            conn.commit()
            
            markup = types.InlineKeyboardMarkup()
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            Zo_text = f'''
👑 | عزيزي المالك 😢💔
✔ | تم حذف القناة بنجاح 
د— — — — — — — — — — —
د - {channel_name}
د— — — — — — — — — — —
            '''
            markup.add(Back)
            zo.send_message(
                message.chat.id,
                text=Zo_text,
                reply_markup=markup
            )
        else:
            markup = types.InlineKeyboardMarkup()
            Back = types.InlineKeyboardButton("• رجوع •", callback_data='Back')
            Zo_text = f'''
👑 | عزيزي المالك 🌚❤️
❌ | القناة غير موجودة لحذفها 
د— — — — — — — — — — —
د - {channel_name}
د— — — — — — — — — — —
            '''
            markup.add(Back)
            zo.send_message(
                message.chat.id,
                text=Zo_text,
                reply_markup=markup
            )
print("🖤 لا تيأس حاول حتى يعمل 🖤")
zo.delete_webhook()
zo.infinity_polling()

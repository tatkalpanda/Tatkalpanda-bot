# Educational example: Telegram bot using long polling
# Allowed modules only: requests, json, time

import requests
import json
import time

# ==========================
# CONFIG
# ==========================

BOT_TOKEN = "8528262670:AAHaA80zSC52hzEcmwl732B0j1E5Gtad1Wo"          # Put your Telegram Bot Token here
API_URL = "https://paid2flix-num-info-api.alphamovies.workers.dev/?num=9918824247&key=premium_key_909"            # Put external API URL here

BASE_URL = f"https://api.telegram.org/bot{BOT_TOKEN}"

# Dummy HTTPS URL example (not used)
DUMMY_HTTPS_SERVER = "https://example.com"

# ==========================
# TELEGRAM FUNCTIONS
# ==========================

def send_message(chat_id, text, reply_markup=None):
    url = BASE_URL + "/sendMessage"

    payload = {
        "chat_id": chat_id,
        "text": text,
        "parse_mode": "HTML"
    }

    if reply_markup is not None:
        payload["reply_markup"] = json.dumps(reply_markup)

    try:
        requests.post(url, data=payload, timeout=20)
    except Exception as e:
        print("Send error:", e)


def get_updates(offset=None):
    url = BASE_URL + "/getUpdates"

    params = {
        "timeout": 30
    }

    if offset is not None:
        params["offset"] = offset

    try:
        response = requests.get(url, params=params, timeout=35)
        return response.json()
    except Exception as e:
        print("Update error:", e)
        return {"ok": False}


# ==========================
# KEYBOARD
# ==========================

def main_keyboard():
    return {
        "keyboard": [
            [
                {"text": "📱 Phone Lookup"}
            ]
        ],
        "resize_keyboard": True,
        "one_time_keyboard": False
    }


# ==========================
# PHONE CHECK
# ==========================

def is_valid_phone(number):
    return number.isdigit() and len(number) == 10


def lookup_phone(phone):
    try:
        url = API_URL + phone

        response = requests.get(url, timeout=20)

        data = response.json()

        return json.dumps(
            data,
            indent=4,
            ensure_ascii=False
        )

    except Exception as e:
        return json.dumps(
            {
                "error": str(e)
            },
            indent=4
        )


# ==========================
# COMMAND HANDLER
# ==========================

def handle_message(chat_id, text):

    # /start command
    if text == "/start":

        welcome = (
            "👋 Welcome!\n\n"
            "Use the button below.\n"
            "Choose:\n"
            "📱 Phone Lookup"
        )

        send_message(
            chat_id,
            welcome,
            main_keyboard()
        )

        return

    # Button click
    if text == "📱 Phone Lookup":

        send_message(
            chat_id,
            "📞 Send 10 digit mobile number:"
        )

        return

    # Phone input
    if is_valid_phone(text):

        send_message(
            chat_id,
            "🔍 Checking..."
        )

        result = lookup_phone(text)

        send_message(
            chat_id,
            f"<pre>{result}</pre>"
        )

        return

    # Unknown command handling
    if text.startswith("/"):

        send_message(
            chat_id,
            "❌ Unknown command.\nUse /start"
        )

        return

    # Invalid input
    send_message(
        chat_id,
        (
            "❌ Invalid input\n\n"
            "Please send:\n"
            "• Press 📱 Phone Lookup\n"
            "• Then send a valid 10 digit mobile number"
        )
    )


# ==========================
# LONG POLLING LOOP
# ==========================

def run_bot():

    offset = 0

    print("Bot started...")

    while True:

        updates = get_updates(offset)

        if updates.get("ok"):

            results = updates.get(
                "result",
                []
            )

            for update in results:

                offset = update["update_id"] + 1

                if "message" not in update:
                    continue

                message = update["message"]

                chat_id = message["chat"]["id"]

                text = message.get(
                    "text",
                    ""
                ).strip()

                if text == "":
                    continue

                handle_message(
                    chat_id,
                    text
                )

        time.sleep(1)


# ==========================
# START
# ==========================

if __name__ == "__main__":
    run_bot()

import os, json, http://urllib.request, http://urllib.parse, threading
from http://http.server import HTTPServer, BaseHTTPRequestHandler
TOKEN = http://os.environ["BOT_TOKEN"]
API = "https://api.telegram.org/bot" + TOKEN + "/"
def call(method, data):
    req = http://urllib.request.Request(API + method, http://json.dumps(data).encode(), {"Content-Type": "application/json"})
    return http://json.load(urllib.request.urlopen(req, timeout=60))
def ask_ai(q):
    prompt = "انت الدكتور محمود، مدرس بيشرح للطلبة ببساطة وبالمصري. اشرح واجاوب على السؤال ده: " + q
    url = "https://text.pollinations.ai/" + http://urllib.parse.quote(prompt)
    return http://urllib.request.urlopen(url, timeout=120).read().decode()
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        http://self.send_response(200); http://self.end_headers(); http://self.wfile.write(b"ok")
    def log_message(self, *a): pass
http://threading.Thread(target=lambda: HTTPServer(("0.0.0.0", int(os.environ.get("PORT", 10000))), H).serve_forever(), daemon=True).start()
offset = 0
while True:
    try:
        for u in call("getUpdates", {"offset": offset, "timeout": 50}).get("result", []):
            offset = u["update_id"] + 1
            m = http://u.get("message", {})
            text, chat = http://m.get("text", ""), http://m.get("chat", {}).get("id")
            if not chat or not text: continue
            if text == "/start":
                reply = "أهلا بيك، أنا دكتور محمود. اسألني في أي حاجة مش فاهمها وهشرحهالك ببساطة."
            else:
                call("sendChatAction", {"chat_id": chat, "action": "typing"})
                try: reply = ask_ai(text)
                except Exception: reply = "حصلت مشكلة، جرب تسأل تاني."
            call("sendMessage", {"chat_id": chat, "text": reply[:4000]})
    except Exception:
        pass
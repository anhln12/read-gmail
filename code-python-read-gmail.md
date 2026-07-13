Đoạn code Python mẫu kết nối gmail

```
import imaplib

imap_host = "imap.gmail.com"
imap_user = "notification.sys.vas@gmail.com"
imap_pass = "axzc cxxl jvgy krnq"

# Kết nối qua SSL với port 993
mail = imaplib.IMAP4_SSL(imap_host, 993)
mail.login(imap_user, imap_pass)

# Chọn hộp thư đến
mail.select("inbox")
print("Kết nối thành công!")
```

# Challenge: is this a crypto chall?
- Author: VuiVe
- Category: Misc

Bài này minh làm cùng với team của mình. *(i love UIT-AncungbaTuyet <3)* Challenge cho mình một file `6d616769635f6279746573.zip`. Mình extract file thì được `jpgpngjpeg.png`. 

<img width="804" height="720" alt="jpgpngjpeg" src="https://github.com/user-attachments/assets/34d90bf0-4332-4cae-90d9-ca36feef6853" />

Inspect metadata của ảnh thì thấy không có gì hot.

<img width="854" height="338" alt="image" src="https://github.com/user-attachments/assets/7e8e214c-a29a-4289-af65-1ae0aac8a136" />

Tên file `.zip` có vẻ là một chuỗi hex, và ta có gợi ý của author là hex to text.

<img width="764" height="364" alt="image" src="https://github.com/user-attachments/assets/6e6903c0-32d3-49f5-9e36-466e11b54eca" />

Ta được "magic_bytes". Thử inspect metadata của file ZIP luôn

<img width="860" height="425" alt="image" src="https://github.com/user-attachments/assets/880c1853-381f-4f79-85bb-9658164954a1" />

<img width="864" height="428" alt="image" src="https://github.com/user-attachments/assets/11eb92b8-32e1-4fe6-9779-4207f4978347" />

File ZIP này thật ra là một file PNG nên ta đổi đuôi file thử. Ta được một file nhìn khá tương tự.

<img width="804" height="720" alt="6d616769635f6279746573" src="https://github.com/user-attachments/assets/34b651db-ebf6-4428-915a-3dd18e90c881" />

Cả 2 ảnh đều là ảnh RGBA và các điểm ảnh có vẻ bị lộn xộn. Đoạn này thì bạn `lun` team mình bảo là có idea là XOR 2 ảnh lại vói nhau. Vì 2 ảnh này là RGBA nên ta chỉ XOR các kênh màu RGB, nếu để cả 2 ảnh RGBA XOR với nhau thì `A ^ A = 0` và ảnh sẽ bị mất màu. Script solve của `lun`:

```py
from PIL import Image

anhzip = Image.open("anhzip.png").convert("RGB")
jpgpngjpeg = Image.open("jpgpngjpeg.png").convert("RGB")

xor_bytes = bytes(a ^ b for a, b in zip(anhzip.tobytes(), jpgpngjpeg.tobytes()))

Image.frombytes(
    mode="RGB",
    size=anhzip.size,
    data=xor_bytes
).save("key.png")
```

<img width="804" height="720" alt="hello" src="https://github.com/user-attachments/assets/f9e63a34-afe8-455d-bd3d-1367806b9bcc" />


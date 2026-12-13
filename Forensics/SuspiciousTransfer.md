# Challenge: Suspicious Transfer
- Author: NG_Bao
- Category: Forensics

Challenge cho mình một file `.pcap`

<img width="959" height="563" alt="image-1" src="https://github.com/user-attachments/assets/955df20a-33b9-443b-b8d6-7ce62d641516" />

Filter theo HTTP thì thấy trong traffic có `Secret.png` nên mình export ảnh đó.

<img width="959" height="565" alt="image-7" src="https://github.com/user-attachments/assets/70f44688-0948-4165-921d-c0aad9d339a3" />

Nhưng mà ảnh bị corrupted.

<img width="707" height="395" alt="image-8" src="https://github.com/user-attachments/assets/9ffaf2c7-1d0e-4904-81f1-14a199fc3158" />

Mình mở ảnh trong Hex Editor thì thấy chunk IHDR bị sai.

<img width="959" height="564" alt="image-9" src="https://github.com/user-attachments/assets/ab1b7ef7-0d08-4813-ab8e-7e7fac4f94f6" />

Sửa lại cho đúng... 

<img width="959" height="563" alt="image-10" src="https://github.com/user-attachments/assets/55da2cbd-6408-4170-abe1-b2ac396937a7" />

...và ta có flag.

<img width="474" height="496" alt="hello" src="https://github.com/user-attachments/assets/1e801bf7-06a2-414b-a0d7-69ddde259bca" />

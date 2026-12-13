# Challenge: Log Log Log
- Author: Ketsosad
- Category: Forensics

Mình may mắn được first blood cho challenge này hehe :D. Bài thuộc dạng Q&A, cho mình `audit.txt` và một vài câu hỏi về nó.

**Question 1: What was the source IP address of the successful SSH login?**

<img width="959" height="564" alt="image-2" src="https://github.com/user-attachments/assets/0903acc8-fbfc-4a53-a4d5-eccdb97714a5" />

Mình có thể thấy successful SSH login từ IP address `10.81.3.1` (sau 2 lần fail)

> `Ans: 10.81.3.1`

**Question 2: Which user account successfully login via SSH?**

Cũng tại thời điểm successful SSH login ở câu 1, mình có thể thấy `acct=ubuntu` cho biết tên của tài khoản người dùng

> `Ans: ubuntu`

**Question 3: What full URL was passed to the wget command?**

Mình đơn giản là search từ khóa `wget` và có thể thấy rằng URL đã được passed vào command `wget`.

<img width="959" height="566" alt="image" src="https://github.com/user-attachments/assets/9b0fdad2-4bbb-4a0e-9c8f-3750ab8b7a8d" />

> `Ans: http://172.22.85.56:8000/r4ns0m.py`

**Question 4: A malicious Python script was executed. What was the PID of the process that ran it?**

Lướt xuống một chút và mình thấy cái script đã được chạy (command `python3`)

<img width="947" height="92" alt="image-3" src="https://github.com/user-attachments/assets/6b8f61eb-e70b-4b4c-bc6a-3bbab35ada47" />

PID của process này là 6192.

> `Ans: 6192`

**Question 5: A file on Desktop was renamed. What were its original and new filenames?**

<img width="955" height="70" alt="image-4" src="https://github.com/user-attachments/assets/fac26060-f0de-4eb7-a7aa-0fe31f683f8f" />

File lúc này đã được mã hóa và thêm hậu tố `.locked`, khá là điển hình khi bị dính ransomware (malicious script có tên là "ransom.py").

> `Ans: baitapvenha.txt,baitapvenha.txt.locked`

**Question 6: The Python process created another file on the Desktop. What was the filename?**

<img width="944" height="185" alt="image-5" src="https://github.com/user-attachments/assets/25ff5196-39f8-4367-9348-1ab9bd3cedd9" />

Sau khi mã hóa file `baitapvenha.txt` thì bước tiếp theo là để lại note đòi tiền chuộc và attacker đã tạo file `duahettienday.txt`

> `Ans: duahettienday.txt`

Trả lời hết 6 câu hỏi là lụm lúa :>

<img width="833" height="115" alt="image-6" src="https://github.com/user-attachments/assets/8d87cc74-3fc5-44e8-a5e7-2ac129559a34" />

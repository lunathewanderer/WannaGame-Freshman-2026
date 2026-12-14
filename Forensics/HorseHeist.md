# Challenge: waiter!!! waiter!!! there's a horse in my soup!!!
- Author: Devobass
- Category: Forensics

Mình làm bài này sau giải. Mình thấy bài này khá giống bài Free Minecrap hồi training nhưng mà mình quá ngốc nên mình đã không làm được trong giải :( (sorry devobass)

Đề cho một file `.pcap` và artifact về một Linux filesystem. Lướt qua file `.pcap` thì có thể thấy HTTP traffic có một vài uploads.

<img width="959" height="564" alt="image" src="https://github.com/user-attachments/assets/7daf9d0a-928c-49e8-8790-2c34e3bb2cc3" />

Export thử các files đó để inspect thì ta thấy `tmp/revshell.sh` được uploaded (vào máy của victim, bởi hacker) với nội dung như sau

<img width="959" height="563" alt="image" src="https://github.com/user-attachments/assets/7fb96a81-65dc-4fa6-b188-203d7fd8cabe" />

Trong giải thì mình đã nhầm về chức năng của cái script này nên không progress được. Script này thật ra được dùng để decrypt `msg` (ở đây là command) của hacker bằng cách đưa nó lần lượt qua base64 và aes-128-ecb (với key là md5 của `helloguysitsmehorsehorse`, và aes-ecb không cần iv). Sau đó thì command được chạy và response được encrypted để gửi lại cho máy hacker. Reverse shell này đã bị xóa đi, nhưng mình đã nắm được logic và có thể vận dụng nó để tái hiện decryption của `msg`. 

Nhưng mà `msg` nằm ở đâu? Author có gợi ý là: "Can you recover the reverse shell traffic somehow and know what the hacker ran on the system?" Ta tiếp tục inspect các files được uploaded ở HTTP traffic thì có thấy đoạn này.

<img width="959" height="272" alt="image" src="https://github.com/user-attachments/assets/428c064a-7a67-4874-a9d1-2f95dc363f09" />

Ta thấy có một cronjob được tạo, `ncat` kết nối với port 9999. Và `ncat` thường dùng với TCP, và đúng là có rất nhiều TCP traffic tới port 9999.

<img width="959" height="566" alt="image" src="https://github.com/user-attachments/assets/3bb4dfca-5f38-4db8-b4fc-b22b8a459a24" />

Khi follow TCP stream thì mình có thấy rất nhiều đoạn base64 khá sus. Đây thực ra chính là dữ liệu được mã hóa send từ máy attacker, được giải mã bằng revshell để command được pass vào, sau đó mã hóa lại response và gửi lại về máy của hacker.

<img width="959" height="565" alt="image" src="https://github.com/user-attachments/assets/c94df5b8-e026-43f4-8675-db48949090e9" />

Tuy nhiên vì lúc đó mình không hiểu đúng logic nên mình cũng chỉ đơn thuần base64 decode thôi thì không ra kết quả gì. Sau khi apply thêm AES Decrypt thì mình mới recover được các fragment của các `msg`. Lưu ý, From Base64 trả lại giá trị Raw nên input của AES Decrypt cũng phải là Raw.

<img width="601" height="378" alt="image" src="https://github.com/user-attachments/assets/80f54f69-3268-4248-931e-0dc6a7660a58" />

Tiếp tục follow TCP stream và inspect các đoạn `msg`, mình thấy ở stream 9 có đoạn script như sau:

<img width="767" height="371" alt="image" src="https://github.com/user-attachments/assets/ec520666-9380-41ac-bf53-7f0c0b4c35fd" />

Đây chính là logic để decrypt `flag.txt.enc`. Vẫn dùng aes-128-ecb, nhưng lần này key là md5 của `"$USER"|"$(hostname)"|"toiyeuphunu"`

Ở TCP stream 4 (ảnh trên) decode `msg` được command từ client là `whoami` và respond từ server là `root`, nên user ở đây là `root`.

Và khi Google thì biết được hostname trong Linux filesystem có thể tìm thấy ở `/etc/hostname`

<img width="584" height="434" alt="image" src="https://github.com/user-attachments/assets/da5fdde4-9eb0-404a-9f3d-c36faab1ce3a" />

<img width="521" height="515" alt="image" src="https://github.com/user-attachments/assets/377e4197-fe4f-4958-ad19-b9fd84da46b2" />

Từ đó, ta tính được key của `flag.txt.enc`

<img width="623" height="398" alt="image" src="https://github.com/user-attachments/assets/db28e743-ec25-4008-90c1-ef0ffd028a17" />

`flag.txt.enc` nằm ở `/root`, và apply AES Decrypt sử dụng key mới tính được, ta có flag.

<img width="749" height="395" alt="image" src="https://github.com/user-attachments/assets/d67ab79c-01a7-4d9c-927a-36cf856cffdd" />


# Challenge: Classified Document
- Author: NG_Bao
- Category: Forensics

Bài này mình làm được sau giải nhờ một vài gợi ý của bạn đã giải bài này :<

Bài này cho chúng ta một file `memory.dmp`. Đầu tiên chúng ta sẽ quét để xem các files hiện có với `vol -f memory.dmp windows.filescan`

<img width="437" height="23" alt="image-11" src="https://github.com/user-attachments/assets/a9dda0bb-bb21-49f7-8a5c-e621aa8f6adc" />

Ta thấy có một file `.rar` lạ trong `/Downloads`. Trích xuất nó với `vol -f memory.dmp windows.dumpfiles --virtaddr 0xd902a03613a0`

Trong file RAR, chúng ta có `flag.txt` nhưng nó cần mật khẩu, cùng với dòng gợi ý "You need "DB Browser for SQLite" to solve this challenge."

<img width="959" height="563" alt="image" src="https://github.com/user-attachments/assets/19fd9d97-ba9e-4f4e-8e65-3850168bc834" />

<img width="1177" height="165" alt="image" src="https://github.com/user-attachments/assets/d4c4eccc-4484-4cee-a05f-7249dd52d049" />

Và đề bài có nhắc đến "The password is shared via a website", nên chúng ta sẽ cần sử dụng DB Browser for SQLite để tra lịch sử tìm kiếm trong file database.

Khi xem các process bằng `windows.pstree` ta có thể thấy người dùng đã dùng trình duyệt Microsoft Edge.

<img width="947" height="542" alt="image-13" src="https://github.com/user-attachments/assets/77316a5f-2536-42ed-ad69-d563c626505c" />

Tìm kiếm trên mạng, ta có được vị trí của file `History` của trình duyệt Edge.

<img width="1396" height="697" alt="image-14" src="https://github.com/user-attachments/assets/b0aebd05-e82e-4903-8597-b25d0aed47d9" />

`vol -f memory.dmp windows.filescan | grep "History"`

<img width="948" height="210" alt="image-15" src="https://github.com/user-attachments/assets/48166fc2-9bc7-45fe-8948-f42489deba55" />

`vol -f memory.dmp windows.dumpfiles --virtaddr 0xd9029f1a7d70` để trích xuất file database lịch sử tìm kiếm.

<img width="959" height="563" alt="image-16" src="https://github.com/user-attachments/assets/5a1c930e-9152-4ba1-b6a3-f23134e8d0f5" />

Giữa lịch sử tìm kiếm ta thấy một link pastebin.

<img width="452" height="143" alt="image-17" src="https://github.com/user-attachments/assets/b1a7cd4e-99c4-4c7c-8b98-039a757d4b4a" />

Đây chính là password của `flag.txt`.

<img width="708" height="388" alt="image-18" src="https://github.com/user-attachments/assets/168d909d-ff35-497d-abdf-f6c26934d4f4" />

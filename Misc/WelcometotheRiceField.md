# Challenge: Welcome to the Rice Field
- Author: yuwkaa
- Category: Misc

Bài này đơn giản là đánh cờ với bot. Một vài lần đầu đánh thì chưa hiểu luật cờ nên thua mãi, nhưng đọc kỹ xong rồi thì sẽ thắng rất dễ dàng. Và bài này mình cũng được First Blood :)

Tóm tắt luật chơi:
- Mỗi ô đất sẽ có số. Chiếm được một ô đất sẽ có điểm tương ứng với số đó
- Ngoài ra cũng sẽ có những ô nước, không thể chiếm. Những ô đất chiếm được sẽ được cộng điểm dựa trên số ô nước liền kề.
- Khi chiếm một ô đất, những ô đất bên cạnh nó sẽ biến mất. 2 người chơi thay phiên nhau, mỗi lần chiếm một ô đất và cộng điểm tương ứng. Khi hết ô đất, ai có điểm cao hơn là người chiến thắng.
- Người chơi sẽ là người chơi sau, nhưng mình cũng sẽ có 3 phép bổ trợ. Trận mình thắng mình chỉ dùng 2 trong 3 phép bổ trợ là đủ rồi.

Cách để thắng:
- Vì mỗi ô số sẽ có đánh số điểm mình nhận được, và số điểm cộng dựa trên số nước liền kề nên mình sẽ thấy được tổng điểm của mỗi ô mình có thể chọn. Đơn giản là chọn ô có số điểm cao nhất cho mỗi lượt chọn thôi.
- Lựa thời điểm thích hợp để dùng phép bổ trợ. Mình nghĩ có 2 phép bổ trợ nên dùng và 1 cái không nên dùng (vì nó tốn lượt). Trong 2 cái nên dùng, một cái sẽ cộng điểm cho mình dựa trên 1 ô của đối thủ và bỏ lượt, nên bạn chỉ cần nhớ một ô của bot có số điểm cao nhất và đợi gần cuối game (khi đó các ô còn lại có điểm khá thấp vì các ô điểm cao đã được chọn hết rồi) để kích hoạt và được 1 lượt điểm cao. Cái còn lại không mất lượt là tạo một ô nước, mình có thể dùng ngay vào ô liền kề để cộng thêm điểm của mình vào lượt đánh đó.
- Không nên dùng phép bổ trợ cộng điểm vào một ô đất và bỏ lượt bởi vì khi cộng xong mình mất lượt thì con bot cũng sẽ ăn luôn ô đó thôi à.
- Với các cách tối ưu điểm như vậy thì người chơi sẽ thắng game với tỉ lệ hơn 80% (và được flag).

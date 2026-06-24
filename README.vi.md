# Tra cộng đồng trước

Một con server sinh ảnh tôi đang chạy treo cứng hơn mười tiếng. Tôi đọc code, đọc
lại, gắn log, đổ lỗi cho máy mình cấu hình sai. Code không sai gì cả. Sai ở đúng
một dòng: nó ghi cứng tên một model mà nhà cung cấp đã lặng lẽ gỡ từ mấy tuần
trước. Câu trả lời nằm sẵn trong changelog của họ suốt cả đêm. Tôi không ngó tới,
vì tôi đinh ninh lỗi là của mình.

Skill này là để chặn đúng cái đêm đó. Hễ có gì treo, lỗi, hay chạy lạ, nhất là
trong một công cụ của người khác, một thư viện, một API, một model, thì nước đi
đầu tiên không phải ngồi đoán hay chọc vào code của mình. Mà là đi hỏi cộng đồng
xem có ai vừa dính y vậy chưa. GitHub issue, cả cái đang mở lẫn cái đã đóng. Rồi
changelog. Rồi Reddit, diễn đàn. Phần lớn lỗi bí hiểm trong đồ của người khác là
do trạng thái bên ngoài vừa đổi: một model bị gỡ, một endpoint bị dời, một API bị
khai tử. Có ngồi mò trong máy cả đêm cũng không thấy, vì cái hỏng đâu nằm trong
máy.

## Luật

1. Lỗi hiện ra. Trước khi dựng giả thuyết, tra cộng đồng trước: GitHub issue (mở
   và đóng), rồi changelog, rồi Reddit, diễn đàn.
2. Trí nhớ của mình chỉ là manh mối, không phải kết luận. Chưa có nguồn vừa tra
   lượt này thì chưa biết nguyên nhân, mới chỉ đang đoán.
3. Đừng đẩy việc kiểm về cho người dùng khi chính mình có công cụ để tự kiểm.
4. Chỉ khi tra cộng đồng ra rỗng mới quay vào mò trong máy.

## Chỗ nó dừng

Tôi nói thẳng nó nhỏ hơn người anh em. Nó đúc từ hai đêm thật, không qua bộ test
đối kháng như skill xác tín. Nó đổi nước đi đầu của bạn, chứ không hứa tìm ra
nguyên nhân. Khi cộng đồng chưa ai dính lỗi của bạn, tra ra rỗng, bạn quay về tay
trắng, mà đó đúng là lúc biết mình đã tra sạch lại đáng giá nhất. Theo cách phân
cỡ của skill-upgrade, đây là skill phản xạ: một luật, vài cò mồi, cố tình gọn.
Gọn là đúng cỡ của nó, không phải thiếu.

## Người anh em

Cùng một gốc với xác tín (ground-or-abstain): không bao giờ khẳng định từ trí nhớ
huấn luyện, neo mọi điều vào một nguồn vừa tra. Xác tín là kỷ luật kiểm luôn bật.
Cái này là đúng phản xạ đó, nhắm vào đúng khoảnh khắc một con lỗi hiện ra.

(Bản đầy đủ tiếng Anh ở README.md cùng thư mục.)

Tác giả: Lê Công Hoàng. Giấy phép Apache-2.0.

# L09 - Kiến trúc Lambda và Kappa

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

### Câu L09-01

Kiến thức nền · Nguồn slide L09, tr. 8–11

Ba lớp chính của Lambda Architecture là gì?

- A. Bronze, silver và gold
- B. Producer, broker và consumer
- C. Batch, speed và serving
- D. Driver, executor và cluster manager

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Batch, speed và serving

**Giải thích:** Batch tạo kết quả trên lịch sử, speed xử lý phần dữ liệu mới và serving phục vụ kết quả truy vấn.

Medallion tổ chức mức độ tinh chế dữ liệu; ba tầng Lambda tổ chức đường tính và phục vụ nên không ánh xạ một-một.

</details>

### Câu L09-02

Kiến thức nền · Nguồn slide L09, tr. 22–25

Kappa xử lý lại lịch sử theo ý tưởng nào?

- A. Phát lại event log qua luồng xử lý
- B. Tạo một nhánh batch độc lập cho mọi lần chạy lại
- C. Yêu cầu client gửi lại dữ liệu từ đầu
- D. Chỉ đọc trạng thái tổng hợp mới nhất và bỏ lịch sử

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Phát lại event log qua luồng xử lý

**Giải thích:** Kappa dùng lại đường xử lý stream với log có thể replay. Một lần triển khai lại có thể dùng phiên bản logic mới.

Kappa không buộc có job tính batch độc lập cho replay. Điều kiện là log hoặc lịch sử phát lại còn đủ.

</details>

### Câu L09-03

Kiến thức nền · Nguồn slide L09, tr. 15, 17–18

Vì sao kiến trúc dữ liệu giữ bản ghi nguồn bất biến?

- A. Để kết quả tổng hợp không bao giờ được cập nhật
- B. Để không cần giữ dấu thời gian trong bản ghi
- C. Để mọi truy vấn đều có cùng độ trễ
- D. Có thể tái tính kết quả khi sửa logic hoặc khôi phục sai sót

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Có thể tái tính kết quả khi sửa logic hoặc khôi phục sai sót

**Giải thích:** Nguồn bất biến cho phép tái dựng các view. Bản sửa có thể được biểu diễn bằng sự kiện hoặc phiên bản mới.

Sự kiện sửa có thể tạo bản mới; sửa mất bản gốc khiến việc so sánh trước/sau khó hơn.

</details>

### Câu L09-04

Áp dụng · Nguồn slide L09, tr. 9–11, 14

Batch view đã bao phủ dữ liệu đến hết ngày hôm qua. Để dashboard hiện cả hôm nay theo Lambda, cần kết hợp gì?

- A. Batch view lịch sử và speed view của phần mới chưa được batch bao phủ
- B. Hai batch view cùng tính dữ liệu đến hôm qua
- C. Batch view chưa mới và dữ liệu thô không qua tính toán
- D. Hai speed view cùng xử lý tất cả dữ liệu kể từ lúc bắt đầu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Batch view lịch sử và speed view của phần mới chưa được batch bao phủ

**Giải thích:** Serving kết hợp lịch sử đã xử lý với phần mới từ speed view. Ranh giới phải rõ để không đếm trùng.

Hai view chồng mốc sẽ đếm lặp. Đầu ra cần ghi kỳ đã bao phủ.

</details>

### Câu L09-05

Áp dụng · Nguồn slide L09, tr. 28

Một công thức trong pipeline Kappa đã sai. Nếu log còn đủ lịch sử, cách dựng kết quả sửa an toàn là gì?

- A. Xóa đầu ra hiện tại và chỉ tính các sự kiện đến sau mốc sửa
- B. Giữ nguyên kết quả cũ vì log nguồn không thay đổi
- C. Replay vào bảng cũ với phép cộng không chống trùng
- D. Replay vào đầu ra phiên bản mới rồi chuyển truy vấn khi đã kiểm tra

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Replay vào đầu ra phiên bản mới rồi chuyển truy vấn khi đã kiểm tra

**Giải thích:** Có thể chạy lại logic mới trên lịch sử và so sánh đầu ra. Tách phiên bản đầu ra giúp kiểm tra trước khi đổi kết quả phục vụ.

Replay đè vào đích đang phục vụ bằng phép cộng dễ nhân đôi số liệu; đích riêng cho phép đối chiếu trước chuyển.

</details>

### Câu L09-06

Áp dụng · Nguồn slide L09, tr. 20, 29–31

Nhóm duy trì hai bản triển khai của cùng quy tắc tính phí, một cho batch và một cho stream, và chúng dễ lệch nhau. Kappa giảm chi phí nào nếu cùng một engine có thể đáp ứng cả hai?

- A. Kiểm tra lược đồ của dữ liệu đã ghi
- B. Duy trì nguồn dữ liệu hoặc cơ chế replay
- C. Duy trì hai code path cho cùng nghiệp vụ
- D. Xác định thứ tự xử lý của mọi dữ liệu đến trễ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Duy trì hai code path cho cùng nghiệp vụ

**Giải thích:** Kappa gom xử lý lịch sử và hiện tại về cùng logic stream. Vẫn cần lưu giữ hoặc khôi phục được nguồn dữ liệu phù hợp.

Kappa giảm phiên bản logic cần duy trì, vẫn phải giữ trạng thái, retention và xử lý đến trễ.

</details>

### Câu L09-07

Tình huống · Nguồn slide L09, tr. 25, 28–30

Log chỉ giữ 7 ngày, nhưng cần tính lại 90 ngày sau khi đổi quy tắc phân loại. Chẩn đoán nào đúng?

- A. Giảm độ trễ của sink giúp đọc lại phần log đã xóa
- B. Replay từ log hiện tại không đủ, cần nguồn lịch sử khác còn đủ khoảng thời gian
- C. Đặt offset về 0 luôn khôi phục được đủ 90 ngày
- D. Tăng số consumer khôi phục được bản ghi hết hạn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Replay từ log hiện tại không đủ, cần nguồn lịch sử khác còn đủ khoảng thời gian

**Giải thích:** Replay bị giới hạn bởi dữ liệu còn truy xuất được. Nếu có kho lưu trữ lịch sử, có thể tái nạp phần thiếu từ đó.

Offset 0 không tái tạo record đã bị loại theo retention. Cần kho lưu lịch sử còn đầy đủ.

</details>

### Câu L09-08

Tình huống · Nguồn slide L09, tr. 7–11, 20, 31

Hệ thống cần số liệu gần thời gian thực và lần tính chính thức dùng một batch job phức tạp riêng đã được kiểm toán. Thiết kế nào phù hợp nhất với yêu cầu giữ hai đường tính này?

- A. Chỉ batch chính thức theo lịch ngày một lần
- B. Lambda với speed view tạm thời và batch view chính thức
- C. Kappa buộc bỏ batch job hiện có ngay lập tức
- D. Chỉ speed view, không còn cách đối chiếu với số liệu chính thức

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Lambda với speed view tạm thời và batch view chính thức

**Giải thích:** Lambda giữ hai đường tính và phục vụ kết quả theo mức độ hoàn chỉnh. Nhóm cần quy định khi nào batch thay thế phần tạm thời.

Dùng chỉ speed hoặc chỉ batch bỏ một yêu cầu; Lambda cần quy tắc xác định bản kết quả chính thức.

</details>

## Đường tính và vai trò từng tầng

### Câu L09-09

Kiến thức nền · Nguồn slide L09, tr. 5–7

Nhu cầu nào thúc đẩy kiến trúc kết hợp thay vì chỉ batch truyền thống?

- A. Nguồn không cần SLA về độ mới
- B. Không phải giữ lịch sử nào
- C. Cần trả tín hiệu nhanh trong khi vẫn tính lịch sử lớn
- D. Chỉ cần một báo cáo tĩnh cuối năm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Cần trả tín hiệu nhanh trong khi vẫn tính lịch sử lớn

**Giải thích:** Tách đường tính đáp ứng cả độ trễ thấp và tái tính lịch sử.

</details>

### Câu L09-10

Kiến thức nền · Nguồn slide L09, tr. 8–9

Batch layer làm gì trên master dataset?

- A. Chỉ hiển thị số liệu lên UI
- B. Giữ và commit offset cho mọi ứng dụng
- C. Tính batch view từ lịch sử có thể đọc lại
- D. Chỉ đọc bucket thời gian đang đến theo sự kiện

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tính batch view từ lịch sử có thể đọc lại

**Giải thích:** Batch view là kết quả tính trước. Dữ liệu gốc vẫn là nguồn để recompute.

</details>

### Câu L09-11

Áp dụng · Nguồn slide L09, tr. 10

Một luồng đến hôm nay chưa có trong batch view. Speed layer dùng cho việc gì?

- A. Lập catalog tên file cục bộ
- B. Thay vai trò giữ bản lịch sử chính thức
- C. Tạo view gia tăng cho phần mới
- D. Xóa mọi sự kiện đã tổng hợp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tạo view gia tăng cho phần mới

**Giải thích:** Speed layer thu hẹp khoảng trễ; batch vẫn xây lại lịch sử.

</details>

### Câu L09-12

Áp dụng · Nguồn slide L09, tr. 11, 14

**Chọn 2 đáp án.** Hai việc nào thuộc serving trong mô hình Lambda minh họa?

- A. Cho truy vấn đọc các view đã được tính
- B. Cấp container và lập lịch reducer
- C. Ghép phạm vi batch và speed có quy tắc
- D. Sản sinh định danh cho các sự kiện nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Cho truy vấn đọc các view đã được tính; C. Ghép phạm vi batch và speed có quy tắc

**Giải thích:** Serving tối ưu đọc kết quả và chọn phần bao phủ, không cấp tài nguyên xử lý.

</details>

### Câu L09-13

Đọc code hoặc tính tay · Nguồn slide L09, tr. 8–14

Batch view có 125 đơn trong [00:00,12:00), speed view có 17 đơn trong [12:00,13:00). Tổng đúng đến 13:00?

- A. 125
- B. 142
- C. 108
- D. 17

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 142

**Giải thích:** Hai khoảng rời nhau. Cộng 125 + 17; trừ 17 sẽ làm mất phần gần nhất.

</details>

### Câu L09-14

Tình huống · Nguồn slide L09, tr. 14, 19

Batch chứa đến 12:00 và speed chứa từ 11:55, 8 đơn có trong cả hai. Tổng thô 150. Nếu ngoài chồng lấn không còn vấn đề, số đúng?

- A. 150
- B. 142
- C. 134
- D. 158

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 142

**Giải thích:** Mỗi đơn trùng đã được tính hai lần. Trừ đúng một lần cho mỗi đơn trùng.

</details>

### Câu L09-15

Tình huống · Nguồn slide L09, tr. 9–11, 14

Khi batch view mới sẵn sàng, cập nhật nào tránh phục vụ kết quả lẫn giữa hai phiên bản?

- A. Bỏ timestamp ở cả hai đường
- B. Công bố batch mới nhưng giữ speed cũ không ghi mốc
- C. Xóa offset nguồn vì view cũ đã lệch
- D. Chuyển view và mốc phủ cùng lúc theo hợp đồng publish

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Chuyển view và mốc phủ cùng lúc theo hợp đồng publish

**Giải thích:** Mốc mới quyết định phần speed nào còn hợp lệ. Chuyển rời rạc có thể tạo lỗ hoặc chồng.

</details>

### Câu L09-16

Tình huống · Nguồn slide L09, tr. 7–11, 19

Một KPI phiên tạm khác KPI batch cùng ngày do sự kiện đến muộn. Dashboard nên cho biết gì?

- A. Chỉ giữ số lớn hơn
- B. Chuyển tất cả dữ liệu đến muộn thành 0
- C. Mức hoàn chỉnh, mốc bao phủ và nguồn view
- D. Coi hai số chắc chắn mô tả hai đại lượng khác nhau

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Mức hoàn chỉnh, mốc bao phủ và nguồn view

**Giải thích:** Nếu cùng logic nhưng khác độ phủ, nhãn phiên tạm và mốc giúp đọc đúng.

</details>

## Bất biến, sửa lỗi và tính lại

### Câu L09-17

Kiến thức nền · Nguồn slide L09, tr. 15–17

Vì sao master dataset thường append thay vì sửa mất bản cũ?

- A. Khiến tất cả truy vấn trở thành lookup đơn khóa
- B. Sửa mã chương trình tự thay đổi payload nguồn
- C. Giữ đầu vào kiểm toán được và có thể chạy lại logic
- D. Tránh mọi nhu cầu quản trị dung lượng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Giữ đầu vào kiểm toán được và có thể chạy lại logic

**Giải thích:** Bất biến hỗ trợ truy vết, gần như độc lập với yêu cầu dung lượng hay kiểu query.

</details>

### Câu L09-18

Áp dụng · Nguồn slide L09, tr. 15–18

**Chọn 2 đáp án.** Hai thứ nào cần lưu nếu muốn tái hiện kết quả tính trước khi sửa logic?

- A. Tên hiển thị trên dashboard
- B. Phiên bản logic/tùy chọn chạy
- C. Tập đầu vào hoặc phiên bản được dùng
- D. Chỉ giá trị trung bình hiện tại

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Phiên bản logic/tùy chọn chạy; C. Tập đầu vào hoặc phiên bản được dùng

**Giải thích:** Kết quả là hàm của cả dữ liệu lẫn phép tính. Một số tổng đơn lẻ không đủ tái hiện.

</details>

### Câu L09-19

Tình huống · Nguồn slide L09, tr. 17–18

Dữ liệu nguồn sai 10 đơn do hủy giao dịch đến muộn. Mô hình append-only có thể sửa thế nào?

- A. Ghi sự kiện hủy có liên hệ đơn gốc và lập lại view
- B. Chỉ trừ 10 ở dashboard mà không lưu nguyên nhân
- C. Bỏ mọi sự kiện hủy nếu sau giờ batch
- D. Xóa dấu vết đơn gốc ở mọi lớp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Ghi sự kiện hủy có liên hệ đơn gốc và lập lại view

**Giải thích:** Sự kiện điều chỉnh giữ lịch sử và cho phép tái tính theo quy tắc.

</details>

### Câu L09-20

Tình huống · Nguồn slide L09, tr. 16–18

Lỗi công thức đã tồn tại một tháng. Sau khi sửa code, chỉ chạy từ hôm nay có hạn chế nào?

- A. Dữ liệu nguồn chắc chắn không còn
- B. Mọi KPI lịch sử tự đổi theo Git
- C. Các kỳ lịch sử vẫn mang logic cũ và có thể không nhất quán
- D. Batch view cũ luôn đúng dù logic sai

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Các kỳ lịch sử vẫn mang logic cũ và có thể không nhất quán

**Giải thích:** Phải tái xử lý phạm vi bị ảnh hưởng hoặc ghi rõ phiên bản; code không tự viết lại kết quả cũ.

</details>

### Câu L09-21

Áp dụng · Nguồn slide L09, tr. 15–18

**Chọn 2 đáp án.** Hai kiểm tra nào giúp xác nhận kết quả replay do sửa lỗi?

- A. Chỉ đếm worker
- B. Đối chiếu tập sự kiện nguồn và kỳ bao phủ
- C. Lấy tổng log lớn hơn làm tiêu chí
- D. So kết quả cũ/mới ở kỳ có và không bị tác động

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Đối chiếu tập sự kiện nguồn và kỳ bao phủ; D. So kết quả cũ/mới ở kỳ có và không bị tác động

**Giải thích:** Kiểm cả đúng phạm vi và sai khác theo mong đợi. Tăng quy mô cluster không xác minh logic.

</details>

### Câu L09-22

Đọc code hoặc tính tay · Nguồn slide L09, tr. 15, 17–18

Lịch sử có 30 ngày; chỉ ngày 8–12 tính sai. Recompute đúng 5 ngày này giảm bao nhiêu ngày so với dựng lại cả lịch sử?

- A. 25
- B. 18
- C. 5
- D. 22

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 25

**Giải thích:** Khoảng 8–12 tính cả hai đầu có năm ngày, còn 25 ngày không cần đổi nếu không có phụ thuộc chéo.

</details>

### Câu L09-23

Tình huống · Nguồn slide L09, tr. 17–19

KPI là rolling 7 ngày. Sửa dữ liệu ngày 8 tác động điểm ngày nào nếu cửa sổ gồm ngày hiện tại và sáu ngày trước?

- A. Ngày 9 đến 15
- B. Chỉ ngày 8
- C. Ngày 8 đến 14
- D. Ngày 2 đến 8

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Ngày 8 đến 14

**Giải thích:** Mỗi điểm từ ngày 8 tới 14 còn chứa ngày 8. Xác định phạm vi theo phụ thuộc cửa sổ.

</details>

### Câu L09-24

Tình huống · Nguồn slide L09, tr. 16–20

Sau lỗi công thức, nhóm muốn phục vụ view cũ trong lúc xây lại dữ liệu. Chiến lược nào dễ xác minh và quay lại nhất?

- A. Sửa từng hàng ngẫu nhiên trên view đang đọc
- B. Xóa master dataset sau khi sửa code
- C. Dựng view phiên bản mới cạnh view cũ, so kiểm trước khi chuyển
- D. Sửa mỗi đường batch/speed theo công thức khác

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Dựng view phiên bản mới cạnh view cũ, so kiểm trước khi chuyển

**Giải thích:** Xây song song tránh rơi vào trạng thái trộn và cho phép đối chiếu trước publish.

</details>

## Replay, retention và đưa logic mới vào Kappa

### Câu L09-25

Kiến thức nền · Nguồn slide L09, tr. 22–25

Trong Kappa, đâu là đầu vào lịch sử cho replay?

- A. Chỉ schema đích
- B. Một screenshot của console
- C. Chỉ chỉ số cuối mỗi ngày
- D. Các sự kiện thô còn trong log hoặc kho có thể phát lại

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Các sự kiện thô còn trong log hoặc kho có thể phát lại

**Giải thích:** Logic mới cần sự kiện đầy đủ đến mức nghiệp vụ yêu cầu; aggregate có thể mất chi tiết.

</details>

### Câu L09-26

Áp dụng · Nguồn slide L09, tr. 23–28

**Chọn 2 đáp án.** Hai điều nào cần định nghĩa để replay có điểm bắt đầu rõ?

- A. Phạm vi lịch sử cần xử lý
- B. Phiên bản view cũ thay cho điểm bắt đầu của log
- C. Offset hoặc mốc thời gian bắt đầu có thể phân giải
- D. Số cột partition trong dashboard

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Phạm vi lịch sử cần xử lý; C. Offset hoặc mốc thời gian bắt đầu có thể phân giải

**Giải thích:** Phải biết replay từ đâu và bao nhiêu dữ liệu. Đặt tên không ảnh hưởng phạm vi.

</details>

### Câu L09-27

Đọc code hoặc tính tay · Nguồn slide L09, tr. 25, 28–30

Retention 21 ngày. Nhu cầu backfill 30 ngày ngay hôm nay. Trong mô hình đều, bao nhiêu ngày cần tìm ngoài log?

- A. 30 ngày
- B. 51 ngày
- C. 9 ngày
- D. 21 ngày

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 9 ngày

**Giải thích:** Log còn 21, cần bù 30 − 21 = 9. Kiểm lại mốc thực tế nếu log không bao phủ đều.

</details>

### Câu L09-28

Tình huống · Nguồn slide L09, tr. 25, 28

Replay được chạy vào cùng bảng đang phục vụ bằng phép cộng không khóa. Hệ quả hợp lý?

- A. Consumer group tự phân biệt replay để DB bỏ qua mọi ghi
- B. Tăng số partition làm bảng tự trở lại trạng thái đúng
- C. Thời gian nguồn tự đổi, nên không thể trùng
- D. Các sự kiện cũ có thể cộng lặp vào kết quả

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Các sự kiện cũ có thể cộng lặp vào kết quả

**Giải thích:** Nếu ghi chung đích, cần idempotency. Nếu dựng đích riêng, đối chiếu trước khi chuyển. Replay từ đầu không thay đổi định danh của sự kiện.

</details>

### Câu L09-29

Tình huống · Nguồn slide L09, tr. 25, 28–30

Đích mới đã replay tới hôm qua nhưng luồng live còn đang tạo dữ liệu. Cần điều gì trước khi chuyển đọc?

- A. Đổi tên topic mà không kiểm tiến độ
- B. Chuyển ngay chỉ vì số file bằng nhau
- C. Xóa live và chờ người dùng báo lỗi
- D. Đuổi kịp mốc live đã chọn và đối chiếu phần ranh giới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Đuổi kịp mốc live đã chọn và đối chiếu phần ranh giới

**Giải thích:** Phải kiểm cả độ phủ và kết quả ở ranh giới để không thiếu hoặc đếm lặp.

</details>

### Câu L09-30

Đọc code hoặc tính tay · Nguồn slide L09, tr. 28–30

Cụm xử lý replay 70.000 sự kiện/phút, luồng mới tiếp tục thêm 20.000/phút. Backlog 500.000, công suất đều. Cần bao lâu để bắt kịp?

- A. 10 phút
- B. 25 phút
- C. 5,56 phút
- D. 7,14 phút

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 10 phút

**Giải thích:** Bắt kịp bằng công suất ròng 50.000/phút. Chia backlog cho throughput thô bỏ tốc độ đến.

</details>

### Câu L09-31

Tình huống · Nguồn slide L09, tr. 25, 28–30

**Chọn 2 đáp án.** Backfill dùng object storage cho phần không còn trong log. Hai chi tiết nào tránh đếm trùng ở ranh giới?

- A. Bắt buộc đổi event ID trong replay
- B. Định danh sự kiện ổn định qua hai đường nạp
- C. Số tệp lịch sử bằng số partition của Kafka
- D. Định nghĩa phạm vi giữa hai nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Định danh sự kiện ổn định qua hai đường nạp; D. Định nghĩa phạm vi giữa hai nguồn

**Giải thích:** Có ranh giới rõ và cùng khóa nghiệp vụ giúp nhận lại bản lặp.

</details>

### Câu L09-32

Tình huống · Nguồn slide L09, tr. 29–30

Công suất replay bằng tốc độ dữ liệu mới. Điều gì xảy ra với backlog nếu tiếp tục dùng chung tài nguyên đó?

- A. Không thu hẹp khi các tốc độ giữ nguyên
- B. Luôn về 0 sau một phút
- C. Tốc độ đến tự đổi thành 0
- D. Tăng số bản sao tự giảm backlog xuống một nửa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Không thu hẹp khi các tốc độ giữ nguyên

**Giải thích:** Hiệu số công suất và tốc độ đến bằng không. Muốn bắt kịp cần thêm headroom hoặc tách tài nguyên.

</details>

## Chọn kiến trúc và vận hành

### Câu L09-33

Áp dụng · Nguồn slide L09, tr. 20, 29–31

**Chọn 2 đáp án.** Hai dấu hiệu nào ủng hộ Kappa hơn trong bài giảng?

- A. Mọi nguồn đều hết hạn trước khi có thể đọc lại
- B. Cùng một logic dùng được cho live và replay
- C. Nguồn có thể giữ/phát lại đủ lịch sử cần thiết
- D. Batch chính thức bắt buộc dùng công thức khác

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Cùng một logic dùng được cho live và replay; C. Nguồn có thể giữ/phát lại đủ lịch sử cần thiết

**Giải thích:** Kappa giảm hai code path khi cùng phép xử lý và log phù hợp.

</details>

### Câu L09-34

Tình huống · Nguồn slide L09, tr. 20, 30–31

Báo cáo lịch sử cần multi-way join lớn, còn live chỉ phát cảnh báo đơn giản. Chọn Kappa có rủi ro nào?

- A. Một đường replay stream có thể tốn hơn hoặc khó đáp ứng lịch sử
- B. Kappa luôn chạy nhanh hơn batch do ít thành phần
- C. Lịch sử được bảo đảm dù log thiếu
- D. Dữ liệu live bắt buộc chuyển thành file cục bộ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Một đường replay stream có thể tốn hơn hoặc khó đáp ứng lịch sử

**Giải thích:** Khác mẫu tải khiến một engine không nhất thiết tối ưu cả hai.

</details>

### Câu L09-35

Tình huống · Nguồn slide L09, tr. 19–20

Batch và speed dùng hai bản triển khai quy tắc giảm giá. Hai số lệch ngay cả khi trên cùng tập sự kiện. Kiểm gì?

- A. Giảm interval dashboard
- B. So ngữ nghĩa và phiên bản của hai quy tắc, kể cả xử lý null và làm tròn
- C. Chỉ đổi tên biến của một engine
- D. Chỉ tăng số replica cho log

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. So ngữ nghĩa và phiên bản của hai quy tắc, kể cả xử lý null và làm tròn

**Giải thích:** Cùng đầu vào mà khác kết quả gợi ý drift logic. So test case nghiệp vụ theo hai đường.

</details>

### Câu L09-36

Áp dụng · Nguồn slide L09, tr. 8–11, 20

**Chọn 2 đáp án.** Hai phép kiểm nào cần có cho serving Lambda?

- A. Không đếm lặp khi hai view chuyển kỳ
- B. Không bỏ khoảng giữa hai mốc thời gian
- C. Mọi lần recompute phải có đúng cùng số task vật lý
- D. Tổng số file luôn giảm sau publish

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Không đếm lặp khi hai view chuyển kỳ; B. Không bỏ khoảng giữa hai mốc thời gian

**Giải thích:** Serving cần bao phủ đầy đủ và đúng một lần từng phần. Layout không nói về ranh giới logic.

</details>

### Câu L09-37

Tình huống · Nguồn slide L09, tr. 15, 25, 31

Nhóm đổi định nghĩa sự kiện nhưng chỉ lưu aggregate từ hôm trước. Khi nào việc replay sai dù còn aggregate?

- A. Khi công thức mới cần trường thô chưa được lưu
- B. Khi dashboard đổi cách hiển thị nhưng chỉ đọc cùng số
- C. Khi công thức mới đúng bằng định nghĩa cũ và aggregate đủ cho phép tính
- D. Khi giữ trọn raw và code mới đọc được

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Khi công thức mới cần trường thô chưa được lưu

**Giải thích:** Aggregate không giữ mọi thông tin cần cho phép tính khác. Cần event gốc hoặc nguồn tương đương.

</details>

### Câu L09-38

Áp dụng · Nguồn slide L09, tr. 6, 29–31

**Chọn 2 đáp án.** Hai phép đo nào ảnh hưởng trực tiếp việc chọn kiến trúc?

- A. Thời gian và chi phí replay/backfill
- B. SLA freshness của kết quả
- C. Chỉ số commit của repo tài liệu
- D. Số dashboard dùng nền sáng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Thời gian và chi phí replay/backfill; B. SLA freshness của kết quả

**Giải thích:** Lựa chọn dựa vào độ trễ, khả năng dựng lại và độ phức tạp vận hành.

</details>

### Câu L09-39

Tình huống · Nguồn slide L09, tr. 8–11, 25, 31

BI cần kết quả chính thức mỗi ngày, live chỉ là một bản dẫn đường. Có thể công bố cả hai như thế nào?

- A. Dùng số lớn hơn làm bản chính thức
- B. Gộp hai bản rồi tính trung bình mặc định
- C. Ẩn phiên bản vì cùng chỉ số luôn bằng nhau
- D. Gắn nhãn provisional/final với mốc và quy tắc thay thế

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Gắn nhãn provisional/final với mốc và quy tắc thay thế

**Giải thích:** Người xem cần biết mức hoàn chỉnh. Batch và speed không phải hai mẫu độc lập để trung bình.

</details>

### Câu L09-40

Tình huống · Nguồn slide L09, tr. 20, 28–31

Sau một lần replay lớn, nhóm thấy dashboard live chậm dù worker tổng không lỗi. Cách kiểm nào thực tế?

- A. Đo tranh chấp compute/sink và tách tài nguyên hoặc giới hạn replay
- B. Đổi mốc ngày biểu đồ để che lag
- C. Đặt cùng priority và thêm replay khác
- D. Chỉ xem process còn sống rồi bỏ qua SLA

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Đo tranh chấp compute/sink và tách tài nguyên hoặc giới hạn replay

**Giải thích:** Replay chia sẻ tài nguyên có thể ảnh hưởng live. Đo lag và chi phí từng đường xử lý.

</details>

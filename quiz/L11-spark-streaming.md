# L11 - Spark Structured Streaming

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

### Câu L11-01

Kiến thức nền · Nguồn slide L11, tr. 7–8 · Chuyển thể từ [CS101 câu 1, tr. 2](../course-docs/README.md#cs101)

Trong Spark Streaming kiểu DStream, micro-batch được biểu diễn bằng gì?

- A. Một executor riêng cho từng dòng
- B. Một RDD trong chuỗi RDD theo thời gian
- C. Một snapshot bảng Iceberg
- D. Một DataFrame duy nhất cho toàn bộ lịch sử

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Một RDD trong chuỗi RDD theo thời gian

**Giải thích:** DStream là chuỗi RDD theo batch. Structured Streaming dùng mô hình truy vấn gia tăng trên bảng logic.

DStream gộp RDD theo micro-batch; DataFrame là mô hình của Structured Streaming, không phải RDD trong DStream.

</details>

### Câu L11-02

Kiến thức nền · Nguồn slide L11, tr. 12, 17

Structured Streaming mô hình hóa stream đầu vào như thế nào?

- A. Một tập tệp đóng và luôn có số dòng cố định
- B. Một nhóm executor thay đổi sau mỗi bản ghi
- C. Một bảng kết quả đã tổng hợp trước khi có truy vấn
- D. Một bảng không giới hạn nhận thêm dòng theo thời gian

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Một bảng không giới hạn nhận thêm dòng theo thời gian

**Giải thích:** Mỗi sự kiện đến có thể được hiểu như một dòng mới. Engine cập nhật kết quả truy vấn theo phần dữ liệu đến.

Bảng nguồn logic tăng dần; không cần nạp toàn bộ stream trước khi truy vấn.

</details>

### Câu L11-03

Kiến thức nền · Nguồn slide L11, tr. 15, 29

Ở Update mode, mỗi trigger xuất phần nào của bảng kết quả?

- A. Chỉ các hàng đầu vào thô, trước khi tổng hợp
- B. Mọi hàng của bảng kết quả trong mọi trigger
- C. Các hàng kết quả thay đổi từ trigger trước
- D. Chỉ những cửa sổ đã đóng, bất kể phép tính

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Các hàng kết quả thay đổi từ trigger trước

**Giải thích:** Update xuất phần kết quả thay đổi. Complete xuất toàn bộ bảng kết quả khi chế độ đó được hỗ trợ.

Complete xuất toàn bộ bảng kết quả. Append và Update phục vụ hợp đồng đầu ra khác nhau.

</details>

### Câu L11-04

Áp dụng · Nguồn slide L11, tr. 24–26

Một sự kiện xảy ra lúc 10:04, được đọc lúc 10:12. Dùng event time và tumbling window 10 phút thì sự kiện thuộc cửa sổ nào?

- A. [10:00, 10:10)
- B. [10:04, 10:14)
- C. [10:10, 10:20)
- D. [10:12, 10:22)

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. [10:00, 10:10)

**Giải thích:** Event time là thời điểm sự kiện xảy ra. Với cửa sổ rời nhau dài 10 phút, 10:04 nằm trong cửa sổ bắt đầu lúc 10:00.

10:12 là processing time trong tình huống, nên chọn theo thời điểm đó sẽ đẩy nhầm vào cửa sổ sau.

</details>

### Câu L11-05

Áp dụng · Nguồn slide L11, tr. 27–28

Hệ thống cần giữ trạng thái đủ lâu cho dữ liệu đến trễ nhưng muốn giới hạn tăng trưởng trạng thái. Cơ chế nào phù hợp?

- A. Tăng số nhóm consumer cùng đọc dữ liệu
- B. Watermark trên cột event time
- C. Sắp xếp toàn bộ stream trước khi đọc
- D. Chỉ giảm số executor

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Watermark trên cột event time

**Giải thích:** Watermark giúp ước lượng tiến độ event time, dựa trên thời điểm sự kiện đã quan sát và độ trễ cho phép. Engine dùng mốc này để dọn trạng thái cũ khi điều kiện áp dụng được.

Watermark áp dụng theo event time và điều kiện của toán tử có state, không đơn thuần là giới hạn bằng đồng hồ hiện tại.

</details>

### Câu L11-06

Áp dụng · Nguồn slide L11, tr. 15, 30

Dashboard chỉ nhận một hàng tổng hợp khi cửa sổ event time đã được xem là hoàn tất. Với phép tổng hợp cửa sổ có hỗ trợ, chọn cách xuất nào?

- A. Complete mode để mỗi trigger xuất toàn bộ
- B. Update mode để xuất sau từng thay đổi
- C. Append mode dựa trên đồng hồ hệ thống, không khai báo watermark
- D. Append mode cùng watermark phù hợp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Append mode cùng watermark phù hợp

**Giải thích:** Trong tổng hợp theo cửa sổ, Append kết hợp watermark cho phép chỉ xuất kết quả cuối khi engine không còn giữ cửa sổ để cập nhật.

Cơ chế này duy trì kết quả cuối từng cửa sổ; Update phù hợp khi chấp nhận phát các bản trung gian.

</details>

### Câu L11-07

Tình huống · Nguồn slide L11, tr. 31–34

Spark khôi phục từ checkpoint nhưng sink ghi từng lần thử bằng lệnh chèn không chống trùng. Tại sao vẫn có thể đếm trùng?

- A. Sink tự phục hồi mọi giao dịch đã thực hiện trước khi Spark dừng
- B. Checkpoint chỉ dành cho tệp tĩnh, không áp dụng cho stream
- C. Batch có thể được chạy lại và sink lặp hiệu ứng của lần ghi trước
- D. Checkpoint luôn thay đổi timestamp nguồn rồi chia mỗi bản ghi thành hai

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Batch có thể được chạy lại và sink lặp hiệu ứng của lần ghi trước

**Giải thích:** Checkpoint và nguồn replayable giúp dựng lại tiến độ. Sink cần hỗ trợ idempotency hoặc commit thích hợp để hiệu ứng bên ngoài chỉ xảy ra một lần.

Idempotency của sink giải quyết replay. Chỉ lưu checkpoint mà đích vẫn cộng lặp thì số liệu có thể sai.

</details>

### Câu L11-08

Tình huống · Nguồn slide L11, tr. 27–30

Dashboard mất một số sự kiện đến muộn sau khi nhóm giảm ngưỡng watermark từ 60 phút xuống 5 phút. Giả thuyết đầu tiên cần kiểm gì?

- A. Một số cửa sổ có thể bị dọn sớm hơn, cần so event time với watermark lúc xử lý
- B. Giảm ngưỡng tự tăng số partition của Kafka nên mọi sự kiện đổi cửa sổ
- C. Event time luôn tự đổi thành thời điểm ingest sau khi cấu hình watermark
- D. Giảm ngưỡng giữ trạng thái lâu hơn nên dữ liệu không thể bị bỏ vì watermark

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Một số cửa sổ có thể bị dọn sớm hơn, cần so event time với watermark lúc xử lý

**Giải thích:** Ngưỡng nhỏ hơn có thể dịch watermark tiến sớm hơn và thu hẹp khoảng thời gian giữ trạng thái. Dữ liệu quá trễ có thể không còn được áp dụng.

Nếu chỉnh ngưỡng, cần kiểm với bản ghi và mốc watermark thực tế, vì chỉ một ngưỡng không mô tả toàn bộ tiến độ.

</details>

## Trigger và chế độ đầu ra

### Câu L11-09

Kiến thức nền · Nguồn slide L11, tr. 5, 12

Trigger trong micro-batch quyết định trực tiếp điều gì?

- A. Cột được dùng làm event time
- B. Khóa nghiệp vụ dùng chống trùng
- C. Khi engine thử chạy một lần cập nhật kết quả
- D. Cách nguồn đánh lại offset khi restart

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Khi engine thử chạy một lần cập nhật kết quả

**Giải thích:** Trigger là nhịp thực thi. Event time, offset và khóa do cấu hình dữ liệu riêng.

</details>

### Câu L11-10

Áp dụng · Nguồn slide L11, tr. 12–15

**Chọn 2 đáp án.** Hai nhận định nào đúng về bảng kết quả và output mode?

- A. Bảng kết quả được cập nhật gia tăng khi dữ liệu tới
- B. Trigger tự xác định bản ghi đã đến trễ
- C. Output mode chọn phần của kết quả được ghi ra sink
- D. Complete chỉ ghi các dòng thay đổi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Bảng kết quả được cập nhật gia tăng khi dữ liệu tới; C. Output mode chọn phần của kết quả được ghi ra sink

**Giải thích:** Output mode mô tả phần xuất. Trigger không xác định event time và Complete xuất toàn bảng nếu được hỗ trợ.

</details>

### Câu L11-11

Đọc code hoặc tính tay · Nguồn slide L11, tr. 13–15

Trigger trước tạo tổng A=2, B=3. Trigger mới thêm A=1 và không thay B. Nếu dùng Update mode, đầu ra nào đúng?

- A. A=1
- B. A=3 và B=3
- C. Không có dòng nào vì chưa hết stream
- D. A=3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. A=3

**Giải thích:** Update phát hàng kết quả thay đổi, không phải delta số học của phép cộng. B không đổi nên không xuất.

</details>

### Câu L11-12

Áp dụng · Nguồn slide L11, tr. 13–15

Khi nào Complete mode hợp yêu cầu nhất nếu bảng kết quả nhỏ và sink hỗ trợ?

- A. Muốn chỉ xuất khi cửa sổ được xem là hoàn tất
- B. Cần ảnh toàn bộ bảng kết quả sau mỗi trigger
- C. Muốn cập nhật một hàng đã đổi mà bỏ các hàng còn lại
- D. Chỉ cần dòng mới của stream chưa biến đổi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Cần ảnh toàn bộ bảng kết quả sau mỗi trigger

**Giải thích:** Complete xuất toàn bảng; Update phù hợp phần đổi, Append phù hợp phần mới cuối cùng theo phép tính.

</details>

### Câu L11-13

Tình huống · Nguồn slide L11, tr. 15, 29–30

Append trên phép tổng hợp event-time window cần điều gì để biết hàng đã hoàn tất?

- A. Checkpoint trống ở mỗi trigger
- B. Gọi collect trên cả stream
- C. Mốc watermark phù hợp với phép tổng hợp được hỗ trợ
- D. Giảm retention Kafka sau mọi trigger

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Mốc watermark phù hợp với phép tổng hợp được hỗ trợ

**Giải thích:** Không có ranh giới hoàn tất, hàng có thể thay đổi mãi. Watermark tạo điều kiện đóng cửa sổ.

</details>

### Câu L11-14

Đọc code hoặc tính tay · Nguồn slide L11, tr. 16–17

Trong `spark.readStream.format("json").schema(s).load(path)`, khác biệt chính với `spark.read...load(path)` là gì?

- A. readStream tự viết sink ngay khi load
- B. Hai API đều chờ nguồn không sinh thêm dữ liệu
- C. read luôn tự giữ offset phục hồi
- D. Đầu vào là DataFrame streaming nhận dữ liệu mới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Đầu vào là DataFrame streaming nhận dữ liệu mới

**Giải thích:** Định nghĩa source chưa khởi động ghi, cần writeStream và start theo cấu hình.

</details>

### Câu L11-15

Áp dụng · Nguồn slide L11, tr. 17–18, 35

**Chọn 2 đáp án.** Hai thành phần nào cần cấu hình để truy vấn chạy và có đầu ra bền?

- A. Thuộc tính row order toàn Kafka topic
- B. Một lệnh collect trên tất cả stream
- C. Checkpoint có vị trí ổn định và riêng từng query
- D. Sink phù hợp với mode

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Checkpoint có vị trí ổn định và riêng từng query; D. Sink phù hợp với mode

**Giải thích:** Output mode phải tương thích với sink. Checkpoint bảo toàn tiến độ và state cần thiết khi khôi phục.

</details>

### Câu L11-16

Tình huống · Nguồn slide L11, tr. 12, 23

Mỗi micro-batch mất 20 giây trong khi trigger cấu hình 10 giây, backlog tăng. Giải thích nào đúng?

- A. Khoảng trigger ngắn không khiến xử lý hoàn tất nhanh hơn công suất hiện tại
- B. Trigger đảm bảo kết quả đúng mỗi 10 giây bất kể runtime
- C. Chuyển sang Complete mode chắc chắn giảm thời gian chạy
- D. Checkpoint tự nhân đôi tốc độ tính

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Khoảng trigger ngắn không khiến xử lý hoàn tất nhanh hơn công suất hiện tại

**Giải thích:** Nhịp yêu cầu không phải SLA thực tế. Cần đo công suất, input và chi phí toán tử.

</details>

## Event time, cửa sổ và trạng thái

### Câu L11-17

Kiến thức nền · Nguồn slide L11, tr. 24–26

Processing time và event time khác nhau ở điểm nào?

- A. Lúc hệ thống xử lý so với lúc sự kiện xảy ra
- B. Mốc checkpoint so với mốc Kafka retention
- C. Hai tên chỉ cùng một trường bắt buộc
- D. Một cột UTC, một cột luôn là giờ địa phương

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Lúc hệ thống xử lý so với lúc sự kiện xảy ra

**Giải thích:** Record có thể đến trễ; thời điểm xử lý có thể khác thời điểm nghiệp vụ.

</details>

### Câu L11-18

Đọc code hoặc tính tay · Nguồn slide L11, tr. 25–26

Cửa sổ tumbling 5 phút dạng [start,end). Sự kiện đúng 10:05:00 thuộc cửa sổ nào?

- A. [10:00, 10:05)
- B. [10:05, 10:10)
- C. Không cửa sổ nào
- D. Cả hai cửa sổ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. [10:05, 10:10)

**Giải thích:** Biên cuối mở nên 10:05 chỉ thuộc cửa sổ mới.

</details>

### Câu L11-19

Đọc code hoặc tính tay · Nguồn slide L11, tr. 26

**Chọn 2 đáp án.** Sliding window dài 10 phút, bước 5 phút, neo 10:00. Sự kiện 10:07 thuộc những cửa sổ nào?

- A. [10:00, 10:10)
- B. [10:10, 10:20)
- C. [09:55, 10:05)
- D. [10:05, 10:15)

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. [10:00, 10:10); D. [10:05, 10:15)

**Giải thích:** Hai khoảng đầu chứa 10:07. Các cửa sổ sliding có thể chồng nhau.

</details>

### Câu L11-20

Áp dụng · Nguồn slide L11, tr. 25–26

Khi nào dùng session window hợp lý hơn tumbling cho lượt hoạt động người dùng?

- A. Muốn bucket đồng hồ cố định theo giờ bất kể hành vi
- B. Chỉ muốn bỏ nhóm dữ liệu đến trễ
- C. Muốn nhóm thao tác liền nhau và đóng phiên sau một khoảng không hoạt động
- D. Mỗi sự kiện cần thuộc cùng một cửa sổ ngày đã định

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Muốn nhóm thao tác liền nhau và đóng phiên sau một khoảng không hoạt động

**Giải thích:** Session dựa vào khoảng nghỉ giữa sự kiện; tumbling định biên theo lịch cố định.

</details>

### Câu L11-21

Áp dụng · Nguồn slide L11, tr. 19–20, 25

**Chọn 2 đáp án.** Hai phép tính nào cần giữ thông tin giữa micro-batch?

- A. Tổng theo khóa được cập nhật từ nhiều batch
- B. Chọn một tập cột độc lập từng hàng
- C. Đếm sự kiện tích lũy trên một cửa sổ còn mở
- D. Đổi chữ thường cho mỗi trường không phụ thuộc hàng khác

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tổng theo khóa được cập nhật từ nhiều batch; C. Đếm sự kiện tích lũy trên một cửa sổ còn mở

**Giải thích:** Tổng hợp tích lũy cần state. Projection và biến đổi từng hàng có thể stateless.

</details>

### Câu L11-22

Đọc code hoặc tính tay · Nguồn slide L11, tr. 24–26

Event time là 10:02, 10:07, 10:11. Với tumbling 10 phút neo giờ tròn, số đếm [10:00,10:10) và [10:10,10:20) là bao nhiêu?

- A. 2 và 1
- B. 0 và 3
- C. 1 và 2
- D. 3 và 0

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 2 và 1

**Giải thích:** 10:02 và 10:07 trong cửa sổ đầu. 10:11 ở cửa sổ sau.

</details>

### Câu L11-23

Tình huống · Nguồn slide L11, tr. 20–21, 25

Tổng theo sensor_id không chia thời gian, số sensor tăng vô hạn. State có thể tăng vì sao?

- A. Mọi sensor chia sẻ duy nhất một bộ đếm
- B. State chỉ phụ thuộc số column đã chọn
- C. Trigger ngắn tự xóa khóa không hoạt động
- D. Mỗi khóa mới thêm trạng thái nếu không có cơ chế hạn chế

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Mỗi khóa mới thêm trạng thái nếu không có cơ chế hạn chế

**Giải thích:** Giới hạn state cần chính sách phù hợp với tính toán. Trigger không tự tạo thời hạn.

</details>

### Câu L11-24

Áp dụng · Nguồn slide L11, tr. 21

Stream sự kiện có station_id, bảng tĩnh có tọa độ. Cơ chế nào thêm tọa độ mà vẫn giữ dòng sự kiện không có trạm nếu cần kiểm tra?

- A. Đổi station_id thành offset rồi join
- B. Stream–static left join theo station_id
- C. Ghi tọa độ vào checkpoint thay source static
- D. Inner join rồi giả định giữ toàn bộ luồng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Stream–static left join theo station_id

**Giải thích:** Left join giữ hàng bên luồng và cho tọa độ null nếu không khớp, thuận lợi cho kiểm chất lượng.

</details>

## Watermark và dữ liệu đến trễ

### Câu L11-25

Đọc code hoặc tính tay · Nguồn slide L11, tr. 27–30

Cho event time lớn nhất đã xét là 10:30 và delay 10 phút. Bỏ qua trễ cập nhật watermark giữa batch, mốc là gì?

- A. 10:10
- B. 10:40
- C. 10:29
- D. 10:20

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 10:20

**Giải thích:** Mô hình tính max event time trừ delay, không cộng và không lấy theo đồng hồ hệ thống.

</details>

### Câu L11-26

Tình huống · Nguồn slide L11, tr. 27–28

Một lần đưa nhầm timestamp tương lai xa vào stream trước tính watermark. Rủi ro nào?

- A. Max event time tăng bất thường, có thể đóng sớm state của dữ liệu thật
- B. Watermark luôn bỏ số liệu tương lai mà không cần validate
- C. Delay tự tăng để giữ nguyên mọi cửa sổ
- D. Tất cả record được gán lại bằng processing time

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Max event time tăng bất thường, có thể đóng sớm state của dữ liệu thật

**Giải thích:** Watermark phụ thuộc max đã thấy. Cần validate timestamp trước toán tử có watermark.

</details>

### Câu L11-27

Áp dụng · Nguồn slide L11, tr. 27–29

**Chọn 2 đáp án.** Hai dấu hiệu nào giúp xác minh watermark gây mất cập nhật?

- A. Watermark và số dòng bị bỏ theo state của query
- B. Chỉ số phiên bản Python của driver
- C. Chỉ số số cột nullable của file
- D. Event time của các record nghi vấn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Watermark và số dòng bị bỏ theo state của query; D. Event time của các record nghi vấn

**Giải thích:** Đối chiếu tiến độ thời gian và bản ghi giải thích sự kiện bị xử lý quá trễ.

</details>

### Câu L11-28

Đọc code hoặc tính tay · Nguồn slide L11, tr. 27–30

Window [10:00,10:10), watermark hiệu lực 10:15 và state đã dọn. Record 10:08 đến sau. Có thể sửa aggregate đã đóng một cách mặc định không?

- A. Có; record đến là cửa sổ luôn được mở lại
- B. Có nếu record dùng cùng key
- C. Có nếu trigger dài hơn dù state đã dọn
- D. Không; record thuộc cửa sổ đã dọn, cần đường chỉnh riêng nếu nghiệp vụ yêu cầu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Không; record thuộc cửa sổ đã dọn, cần đường chỉnh riêng nếu nghiệp vụ yêu cầu

**Giải thích:** Giữ cùng key không tái tạo state đã bỏ. Chỉnh dữ liệu cần replay hoặc xử lý bổ sung theo thiết kế.

</details>

### Câu L11-29

Tình huống · Nguồn slide L11, tr. 27–30

**Chọn 2 đáp án.** Đổi delay từ 5 sang 60 phút cho cửa sổ ít trễ nhưng số khóa lớn. Hai hậu quả có thể có?

- A. Dữ liệu nguồn trở thành sorted theo toàn bộ event time
- B. Giữ state lâu hơn
- C. Ở Append, kết quả cuối có thể xuất muộn hơn
- D. State chắc chắn giảm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Giữ state lâu hơn; C. Ở Append, kết quả cuối có thể xuất muộn hơn

**Giải thích:** Delay lớn dành thêm thời gian cho dữ liệu đến trễ, đổi lại thời gian giữ và chờ kết quả cuối.

</details>

### Câu L11-30

Tình huống · Nguồn slide L11, tr. 27–28

Hai record cùng processing time nhưng event time 08:00 và 09:00. Việc đóng cửa sổ bằng watermark phù hợp nhằm phản ánh gì?

- A. Dữ liệu ở 08:00 có offset nhỏ hơn trong mọi partition
- B. Tiến độ thời gian nghiệp vụ, không phải lúc hai record tình cờ cùng được xử lý
- C. Tất cả record đến trong batch phải thuộc một event window
- D. Cùng mức freshness vì chạy cùng batch

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Tiến độ thời gian nghiệp vụ, không phải lúc hai record tình cờ cùng được xử lý

**Giải thích:** Batch nhóm việc xử lý. Event-time window vẫn theo timestamp của từng record.

</details>

### Câu L11-31

Tình huống · Nguồn slide L11, tr. 27–30

Hệ thống cần chốt bảng ngày sau 30 phút nhưng muốn thu hồi dữ liệu đến sau vài giờ. Phương án nào hợp lý?

- A. Đổi mọi event time đến muộn thành giờ hiện tại
- B. Tăng watermark vô hạn và vẫn hứa Append chốt sau 30 phút
- C. Giảm watermark về 0 để tự khôi phục muộn tốt hơn
- D. Dùng watermark cho đường thường và có backfill đối chiếu để sửa Gold

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Dùng watermark cho đường thường và có backfill đối chiếu để sửa Gold

**Giải thích:** Hai yêu cầu có độ trễ khác nhau. Backfill sửa dài hạn mà không tăng vô hạn state realtime.

</details>

### Câu L11-32

Áp dụng · Nguồn slide L11, tr. 27–29

Khi dùng Update, consumer có thể thấy phiên bản cửa sổ thay đổi. Để lưu trạng thái mới nhất, đích cần khóa theo gì?

- A. Khóa nhóm và khoảng cửa sổ
- B. Chỉ thời điểm consumer nhận
- C. Chỉ ID driver
- D. Thông lượng trung bình của trigger

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Khóa nhóm và khoảng cửa sổ

**Giải thích:** Cùng định danh aggregate phải được cập nhật. ID mỗi lần chạy chỉ tạo dòng bổ sung.

</details>

## Checkpoint, khôi phục và sink

### Câu L11-33

Kiến thức nền · Nguồn slide L11, tr. 31–33

Checkpoint streaming lưu thông tin gì quan trọng cho khởi động lại?

- A. Tiến độ nguồn và dữ liệu trạng thái/metadata cần thiết
- B. Bản sao backup của mọi file dữ liệu gốc
- C. Chỉ hình chụp dashboard gần nhất
- D. Mật khẩu nối Kafka của mọi producer

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tiến độ nguồn và dữ liệu trạng thái/metadata cần thiết

**Giải thích:** Metadata và state giúp khôi phục query; nguồn cần còn khả năng replay.

</details>

### Câu L11-34

Áp dụng · Nguồn slide L11, tr. 31–34

**Chọn 2 đáp án.** Hai điều kiện nào liên quan trực tiếp tới xử lý đúng một lần xuyên suốt?

- A. Nguồn có thể phát lại theo tiến độ
- B. Thêm một executor cho mỗi partition
- C. Trigger luôn dưới một giây
- D. Sink idempotent hoặc có giao thức commit phù hợp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Nguồn có thể phát lại theo tiến độ; D. Sink idempotent hoặc có giao thức commit phù hợp

**Giải thích:** Checkpoint hỗ trợ khôi phục phần xử lý; endpoint cần bảo đảm hiệu ứng thích hợp khi retry.

</details>

### Câu L11-35

Đọc code hoặc tính tay · Nguồn slide L11, tr. 32–34

Batch 12 ghi xong 8 sự kiện vào đích append rồi tiến trình chết trước khi ghi dấu hoàn tất. Replay ghi lại cả 8. Có thêm bao nhiêu dòng lặp nếu không chống trùng?

- A. 0
- B. 4
- C. 16
- D. 8

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 8

**Giải thích:** Mỗi record đã ghi một lần và được ghi thêm một lần. Tổng 16 dòng, số lặp thêm là 8.

</details>

### Câu L11-36

Tình huống · Nguồn slide L11, tr. 32–34

Nhóm muốn chuyển hướng thử nghiệm pipeline mà giữ checkpoint production. Việc tách gì phù hợp?

- A. Xóa checkpoint production rồi chạy thử
- B. Dùng checkpoint chung để hai query cùng ghi
- C. Dùng checkpoint và đích thử nghiệm riêng, cấu hình offset bắt đầu rõ
- D. Lấy bản log cũ và ghi chung với cùng trạng thái mà không kiểm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Dùng checkpoint và đích thử nghiệm riêng, cấu hình offset bắt đầu rõ

**Giải thích:** Checkpoint gắn với truy vấn và tiến độ riêng. Tách thử nghiệm tránh xung đột và hiệu ứng lặp ở đích live.

</details>

### Câu L11-37

Tình huống · Nguồn slide L11, tr. 32–34

Nguồn Kafka đã loại mất offset cần replay nhưng checkpoint còn đầy đủ. Có thể chỉ dựa vào checkpoint để dựng record bị xóa không?

- A. Không; checkpoint không lưu toàn bộ payload nguồn
- B. Có nếu tăng số worker rảnh
- C. Có nếu đổi tên checkpoint
- D. Có nếu bật Complete output mode

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Không; checkpoint không lưu toàn bộ payload nguồn

**Giải thích:** Cần dữ liệu nguồn còn tồn tại hoặc bản lưu khác. Offset không mã hóa payload.

</details>

### Câu L11-38

Áp dụng · Nguồn slide L11, tr. 31–34

**Chọn 2 đáp án.** Hai phép kiểm nào xác minh một lần restart không đếm trùng?

- A. Kiểm offset và tiến độ micro-batch được phục hồi
- B. So khóa và COUNT theo phạm vi đầu vào cố định trước/sau
- C. Chỉ mở trang dashboard thấy có dữ liệu
- D. Chỉ đếm số thư mục checkpoint

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Kiểm offset và tiến độ micro-batch được phục hồi; B. So khóa và COUNT theo phạm vi đầu vào cố định trước/sau

**Giải thích:** Kiểm kết quả và tiến độ chứng minh hành vi. Sự tồn tại của file không đủ.

</details>

### Câu L11-39

Tình huống · Nguồn slide L11, tr. 23, 34–35

Query chậm nhưng đọc nguồn nhanh, thời gian ghi sink tăng cao. Điều chỉnh nào nhắm đúng bottleneck?

- A. Đổi mode thành Complete mà vẫn ghi nhiều dữ liệu hơn
- B. Chỉ tăng số consumer nguồn
- C. Giảm event-time delay để bỏ record nhanh hơn vô điều kiện
- D. Đo và tối ưu ghi đích hoặc chia tải bảo toàn idempotency

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Đo và tối ưu ghi đích hoặc chia tải bảo toàn idempotency

**Giải thích:** Nghẽn sink cần chữa tại đường ghi. Tăng nguồn có thể làm backlog đích nặng hơn.

</details>

### Câu L11-40

Tình huống · Nguồn slide L11, tr. 31–35

Sau khi đổi phép tổng hợp stateful, nhóm muốn tái sử dụng checkpoint cũ. Bước an toàn?

- A. Xóa state nhưng giữ offset rồi coi kết quả đầy đủ
- B. Kiểm tương thích trạng thái và truy vấn; nếu không phù hợp, chạy replay vào đích riêng
- C. Chép checkpoint query khác bất kể logic
- D. Dùng lại mặc định vì mọi schema state giống nhau

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Kiểm tương thích trạng thái và truy vấn; nếu không phù hợp, chạy replay vào đích riêng

**Giải thích:** Offset giữ tiến độ nhưng state diễn tả quy tắc cũ. Kiểm tương thích hoặc dựng lại từ nguồn.

</details>

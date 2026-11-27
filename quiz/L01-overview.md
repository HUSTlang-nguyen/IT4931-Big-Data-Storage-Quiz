# L01 - Tổng quan Big Data

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

### Câu L01-01

Kiến thức nền · Nguồn slide L01, tr. 13–14

Trong mô hình 5V, chữ V nào nói về độ tin cậy và mức nhiễu của dữ liệu?

- A. Value
- B. Velocity
- C. Veracity
- D. Variety

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Veracity

**Giải thích:** Veracity nói về chất lượng và độ đáng tin. Variety nói về sự đa dạng của nguồn và định dạng.

Velocity mô tả nhịp dữ liệu, còn Value là lợi ích thu được khi đưa dữ liệu vào quyết định.

</details>

### Câu L01-02

Kiến thức nền · Nguồn slide L01, tr. 17–20

Trong mô hình bốn tầng của bài giảng, tầng nào giữ dữ liệu thô để các tác vụ có thể đọc lại?

- A. Tầng tích hợp và xử lý
- B. Tầng phân tích
- C. Tầng khai thác
- D. Tầng lưu trữ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Tầng lưu trữ

**Giải thích:** Tầng lưu trữ giữ dữ liệu bền vững để tầng tích hợp, xử lý và phân tích có thể đọc lại khi cần.

Phân tích tạo kết quả; khai thác đưa kết quả đến người dùng. Tích hợp và xử lý có thể đọc từ tầng lưu trữ.

</details>

### Câu L01-03

Kiến thức nền · Nguồn slide L01, tr. 22–23

Scale-out tăng khả năng lưu trữ bằng cách nào?

- A. Tăng RAM hoặc dung lượng đĩa của máy hiện tại
- B. Tăng số luồng đọc trên máy hiện tại
- C. Nén tệp để dùng ít đĩa hơn trên cùng một máy
- D. Thêm máy vào cụm để chia tải và dung lượng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Thêm máy vào cụm để chia tải và dung lượng

**Giải thích:** Scale-out mở rộng theo chiều ngang bằng cách thêm nút. Nâng cấu hình một nút là scale-up.

Nén hay tăng số luồng có thể cải thiện một máy nhưng không thêm nút cho cụm.

</details>

### Câu L01-04

Áp dụng · Nguồn slide L01, tr. 13–14, 28

Một hệ thống nhận CSV từ cảm biến, JSON từ API và văn bản tự do từ người dùng. V nào mô tả trực tiếp sự khác biệt giữa các đầu vào?

- A. Value
- B. Variety
- C. Volume
- D. Velocity

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Variety

**Giải thích:** Các đầu vào có cấu trúc khác nhau. Đây là Variety, ngay cả khi khối lượng và tốc độ đến của chúng giống nhau.

Volume liên quan dung lượng và Velocity liên quan tốc độ; ba định dạng khác nhau vẫn có Variety với cùng hai đại lượng đó.

</details>

### Câu L01-05

Áp dụng · Nguồn slide L01, tr. 30

Cùng một luồng đơn hàng, báo cáo doanh thu chạy mỗi đêm và cảnh báo gian lận cần trong vài giây. Cặp cách xử lý nào phù hợp?

- A. Stream cho báo cáo, batch mỗi đêm cho cảnh báo
- B. Batch mỗi đêm cho cả hai
- C. Batch cho báo cáo, stream cho cảnh báo
- D. Batch cho cảnh báo, snapshot thủ công cho báo cáo

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Batch cho báo cáo, stream cho cảnh báo

**Giải thích:** Báo cáo có thể gom dữ liệu theo kỳ. Cảnh báo có giới hạn độ trễ tính bằng giây nên cần xử lý sự kiện khi chúng đến.

Đảo hai cách xử lý khiến cảnh báo đợi hết ngày. Xử lý luồng cho báo cáo có thể làm được nhưng không cần để đáp ứng lịch mỗi đêm.

</details>

### Câu L01-06

Áp dụng · Nguồn slide L01, tr. 22

Người dùng vẫn cần đọc được dữ liệu khi một máy lưu trữ ngừng hoạt động. Yêu cầu nào được kiểm trực tiếp?

- A. Availability
- B. Variety
- C. Scalability
- D. Transparency

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Availability

**Giải thích:** Availability là khả năng tiếp tục phục vụ khi một phần hệ thống gặp sự cố. Transparency liên quan đến việc che giấu chi tiết hệ thống phân tán với người dùng.

Scalability nói về tăng tải; yêu cầu ở đây xảy ra ngay cả khi tải giữ nguyên.

</details>

### Câu L01-07

Tình huống · Nguồn slide L01, tr. 28, 37

Hai nguồn cùng gửi nhiệt độ, một nguồn dùng °C và nguồn kia dùng °F. Dashboard chỉ được xem một đường nhiệt độ. Nên làm gì trước khi hợp nhất?

- A. Lấy nguồn gửi nhanh hơn làm đơn vị chuẩn mà không đổi giá trị
- B. Giữ rõ đơn vị nguồn rồi đổi về cùng một đơn vị
- C. Đổi tên hai cột thành cùng tên rồi lấy trung bình trực tiếp
- D. Chuẩn hóa thời gian nhưng giữ nguyên giá trị và bỏ đơn vị

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Giữ rõ đơn vị nguồn rồi đổi về cùng một đơn vị

**Giải thích:** Đổi tên cột hoặc đổi định dạng không giải quyết khác biệt về ngữ nghĩa. Cần chuyển đổi đơn vị trước khi so sánh hoặc tổng hợp.

Nếu 20 °C được lưu với 68 °F rồi lấy trung bình 44, con số đó không có đơn vị chung và không biểu diễn nhiệt độ ban đầu.

</details>

### Câu L01-08

Tình huống · Nguồn slide L01, tr. 23–25, 37

Một cụm đọc được toàn bộ tệp trong SLA hiện tại, nhưng mỗi nguồn mã hóa mã trạm theo một bộ quy tắc. Thay đổi nào giải quyết trực tiếp việc ghép sai trạm?

- A. Định nghĩa bảng ánh xạ định danh và kiểm tra mã chưa ánh xạ
- B. Nén dữ liệu mạnh hơn trước khi nhập
- C. Tăng số worker đọc cùng một lô dữ liệu
- D. Tăng số bản sao của từng tệp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Định nghĩa bảng ánh xạ định danh và kiểm tra mã chưa ánh xạ

**Giải thích:** Vấn đề nằm ở tính tương thích của khóa ghép. Tăng tài nguyên hoặc bản sao không làm hai định danh khác quy ước trở nên tương đương.

Cần giữ mã gốc để đối chiếu và tách mã chưa nhận diện. Thêm worker chỉ làm phép ghép sai chạy nhanh hơn.

</details>

## Từ dữ liệu đến giá trị

### Câu L01-09

Kiến thức nền · Nguồn slide L01, tr. 10

Một tệp lớn vừa trên một ổ đĩa nhưng cần ghép và xử lý song song trên nhiều máy. Dấu hiệu nào phù hợp với định nghĩa trong môn?

- A. Yêu cầu xử lý phân tán
- B. Số cột vượt số hàng
- C. Nguồn sinh dữ liệu là web
- D. Phần mở rộng tệp là CSV

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Yêu cầu xử lý phân tán

**Giải thích:** Bài giảng dùng nhu cầu phân tán làm dấu hiệu về quy mô. Định dạng và nguồn không quyết định.

</details>

### Câu L01-10

Áp dụng · Nguồn slide L01, tr. 11–14

**Chọn 2 đáp án.** Camera tạo thêm gấp mười lần số GB mỗi giờ, schema và sai số không đổi. Hai V nào thay đổi trực tiếp?

- A. Volume
- B. Veracity
- C. Variety
- D. Velocity

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Volume; D. Velocity

**Giải thích:** Tổng lượng ở cùng một khoảng tăng và tốc độ sinh dữ liệu tăng. Schema và độ tin cậy giữ nguyên.

</details>

### Câu L01-11

Tình huống · Nguồn slide L01, tr. 14–15

Một triệu bản ghi bán hàng chứa nhiều giao dịch thử nghiệm được gắn nhầm là đã thanh toán. V nào cần ưu tiên kiểm chứng trước khi báo cáo?

- A. Veracity
- B. Volume
- C. Velocity
- D. Variety

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Veracity

**Giải thích:** Giá trị sai nằm trong dữ liệu nguồn. Tăng tốc hoặc lưu được nhiều hơn vẫn có thể cho doanh thu sai.

</details>

### Câu L01-12

Tình huống · Nguồn slide L01, tr. 11–14

Có dữ liệu vị trí rất sạch nhưng chưa có quyết định nghiệp vụ nào cần dùng. V nào chưa được chứng minh?

- A. Velocity
- B. Value
- C. Veracity
- D. Variety

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Value

**Giải thích:** Độ sạch hỗ trợ Veracity. Value cần một lợi ích hoặc quyết định cụ thể, không suy ra từ độ sạch.

</details>

### Câu L01-13

Đọc code hoặc tính tay · Nguồn slide L01, tr. 13–15

Luồng đều ở 2.000 sự kiện/giây. Giữ nguyên tốc độ, kéo thời gian lưu từ 1 lên 3 ngày. Điều gì xảy ra nếu mỗi sự kiện có cùng kích thước?

- A. Velocity gấp ba, Volume giữ nguyên
- B. Cả hai không đổi vì số nguồn không đổi
- C. Volume lưu xấp xỉ gấp ba, Velocity đầu vào giữ nguyên
- D. Volume và Velocity đều gấp ba

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Volume lưu xấp xỉ gấp ba, Velocity đầu vào giữ nguyên

**Giải thích:** Dung lượng lưu bằng tốc độ nhân thời gian. Kéo dài thời gian không làm thay đổi tốc độ nhập.

</details>

### Câu L01-14

Áp dụng · Nguồn slide L01, tr. 8, 42–43

Nhóm muốn thử giả thuyết trên kho mô phỏng và quan trắc đã thu thập. Hoạt động nào minh họa mô hình khoa học dựa trên dữ liệu?

- A. Đổi ổ đĩa nhưng không phân tích
- B. Khai thác tập dữ liệu để kiểm nghiệm giả thuyết
- C. Chỉ xóa dữ liệu không nén được
- D. Chỉ ghi giả thuyết mà không đo

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Khai thác tập dữ liệu để kiểm nghiệm giả thuyết

**Giải thích:** Vai trò của dữ liệu là cung cấp bằng chứng kiểm nghiệm, không chỉ tăng năng lực lưu.

</details>

### Câu L01-15

Áp dụng · Nguồn slide L01, tr. 15–16, 28

Ba nguồn là giao dịch ứng dụng, log IoT và API bên ngoài. Khi nào nhóm cần chuẩn bị bộ thu nhận khác nhau?

- A. Chỉ khi các nguồn chiếm dung lượng bằng nhau
- B. Chỉ khi tên cột đầu tiên khác nhau
- C. Khi giao diện, lịch cập nhật hoặc cách lấy dữ liệu khác nhau
- D. Khi cùng ghi vào một kho dữ liệu đích

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Khi giao diện, lịch cập nhật hoặc cách lấy dữ liệu khác nhau

**Giải thích:** Chuẩn hóa ở đích không làm giao diện và nhịp truy nhập nguồn giống nhau.

</details>

### Câu L01-16

Tình huống · Nguồn slide L01, tr. 12, 35, 43

Dashboard ghi 60 tỷ bản ghi nhưng nhóm vận hành cần biết trạm nào ngừng đo. Đo lường nào giúp sử dụng dữ liệu có giá trị hơn?

- A. Thời gian nhận bản ghi cuối theo trạm và ngưỡng cảnh báo
- B. Dung lượng lưu của toàn hệ thống
- C. Tổng số file kể từ khi triển khai
- D. Độ dài tên trạm dài nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Thời gian nhận bản ghi cuối theo trạm và ngưỡng cảnh báo

**Giải thích:** Độ mới theo trạm trả lời đúng quyết định vận hành. Số file hay dung lượng không chỉ ra trạm bị gián đoạn.

</details>

## Hạ tầng và yêu cầu lưu trữ

### Câu L01-17

Kiến thức nền · Nguồn slide L01, tr. 18–20

Trong kiến trúc bốn lớp, dự báo từ bảng đã chuẩn hóa thuộc tầng nào, còn dashboard trình bày dự báo thuộc tầng nào?

- A. Tích hợp, rồi lưu trữ
- B. Phân tích, rồi khai thác
- C. Khai thác, rồi phân tích
- D. Lưu trữ, rồi tích hợp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Phân tích, rồi khai thác

**Giải thích:** Mô hình tạo kết quả phân tích. Dashboard chuyển kết quả thành thông tin người dùng có thể sử dụng.

</details>

### Câu L01-18

Áp dụng · Nguồn slide L01, tr. 22

Client dùng cùng URI trước và sau khi dữ liệu chuyển sang nút khác. Thuộc tính nào thể hiện qua việc client không cần biết vị trí vật lý?

- A. Availability
- B. Scalability
- C. Transparency
- D. Accessibility

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Transparency

**Giải thích:** Transparency che giấu vị trí. Availability cần bằng chứng hệ thống vẫn phục vụ khi có sự cố.

</details>

### Câu L01-19

Tình huống · Nguồn slide L01, tr. 22, 24

Dữ liệu không bị mất khi hỏng đĩa nhưng đọc từng đợt mất nhiều giờ khi kích thước bảng tăng. Thuộc tính nào đang thiếu?

- A. Availability vì có bản sao
- B. Transparency vì URI không đổi
- C. Accessibility ở quy mô lớn
- D. Variety vì có nhiều tệp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Accessibility ở quy mô lớn

**Giải thích:** Bản sao liên quan tới khả dụng. Bài toán ở đây là I/O đọc đủ hiệu quả khi dữ liệu lớn.

</details>

### Câu L01-20

Áp dụng · Nguồn slide L01, tr. 22–23

**Chọn 2 đáp án.** Những thay đổi nào là scale-out?

- A. Thêm worker để xử lý song song
- B. Tăng RAM cho một nút hiện có
- C. Đổi HDD của một máy sang SSD
- D. Thêm nút lưu và phân phối lại partition

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Thêm worker để xử lý song song; D. Thêm nút lưu và phân phối lại partition

**Giải thích:** Scale-out tăng số nút. Nâng RAM hay đĩa của một nút thuộc scale-up.

</details>

### Câu L01-21

Đọc code hoặc tính tay · Nguồn slide L01, tr. 23–24

Bốn nút có công suất danh định 100 MB/s mỗi nút, nhưng cả cụm đi qua một liên kết tối đa 250 MB/s. Trần lý tưởng qua liên kết là bao nhiêu?

- A. 650 MB/s
- B. 100 MB/s
- C. 250 MB/s
- D. 400 MB/s

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 250 MB/s

**Giải thích:** Trần là min(4 × 100, 250). Không cộng công suất liên kết vào tổng công suất đọc.

</details>

### Câu L01-22

Tình huống · Nguồn slide L01, tr. 24–25

CPU còn rảnh, tất cả worker chờ đĩa trong khi quét bảng. Bước chẩn đoán nào phù hợp trước khi mua thêm CPU?

- A. Tăng số luồng CPU mà không đo thêm
- B. Chỉ đo dung lượng RAM tổng của cụm
- C. Đo thông lượng I/O và lượng dữ liệu đọc theo truy vấn
- D. Đo thời gian vẽ biểu đồ rồi bỏ mọi filter

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Đo thông lượng I/O và lượng dữ liệu đọc theo truy vấn

**Giải thích:** CPU nhàn không loại trừ nghẽn tài nguyên. Tín hiệu chờ đĩa cần đo tại đường đọc.

</details>

### Câu L01-23

Tình huống · Nguồn slide L01, tr. 23–25

Các worker nhận tải không đều vì phần lớn bản ghi ở một khóa. Vì sao thêm nút có thể không giúp tác vụ của khóa đó?

- A. Tải vẫn dồn vào một phần dữ liệu nếu giữ cách phân bố cũ
- B. Mọi scale-out đều giảm số nút xử lý
- C. Tất cả dữ liệu bắt buộc phải chuyển về client
- D. Cụm luôn chia mỗi khóa đồng đều theo số máy

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tải vẫn dồn vào một phần dữ liệu nếu giữ cách phân bố cũ

**Giải thích:** Thêm nút tăng năng lực tổng. Khóa nóng vẫn nghẽn nếu chiến lược phân vùng không đổi.

</details>

### Câu L01-24

Đọc code hoặc tính tay · Nguồn slide L01, tr. 6–7, 24

Đọc tuần tự 600 GB ở tốc độ thực 150 MB/s. Dùng hệ thập phân, thời gian gần nhất là bao nhiêu?

- A. 15 phút
- B. 67 phút
- C. 400 phút
- D. 4 phút

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 67 phút

**Giải thích:** 600 GB = 600.000 MB. Chia cho 150 được 4.000 giây, khoảng 67 phút.

</details>

## Tích hợp và xử lý

### Câu L01-25

Kiến thức nền · Nguồn slide L01, tr. 28

Khác biệt nào thuộc về schema thay vì định dạng tệp?

- A. JSON nén và JSON chưa nén
- B. Cùng JSON nhưng trường ID đổi từ chuỗi sang số
- C. Một tệp JSON, một tệp CSV
- D. Cùng schema nhưng truyền qua hai đường mạng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Cùng JSON nhưng trường ID đổi từ chuỗi sang số

**Giải thích:** Schema nói về trường và kiểu bên trong. JSON và CSV là cách biểu diễn dữ liệu.

</details>

### Câu L01-26

Áp dụng · Nguồn slide L01, tr. 28

**Chọn 2 đáp án.** Ngày 1 JSON có trường station_id. Ngày 2 nguồn đổi thành site_id với cùng ý nghĩa. Hai việc nào trực tiếp bảo vệ pipeline ghép dữ liệu?

- A. Ngừng ghi timestamp
- B. Tăng hệ số sao chép
- C. Ánh xạ hai tên về cột chuẩn
- D. Kiểm thử bản ghi trước và sau thay đổi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Ánh xạ hai tên về cột chuẩn; D. Kiểm thử bản ghi trước và sau thay đổi

**Giải thích:** Ánh xạ duy trì hợp đồng đầu ra. Kiểm thử phát hiện lệch schema; sao chép không sửa tên trường.

</details>

### Câu L01-27

Tình huống · Nguồn slide L01, tr. 28–29

**Chọn 2 đáp án.** Luồng API gửi sự kiện lặp và thứ tự khác với thời điểm xảy ra. Cặp thông tin nào cần giữ để xử lý đúng?

- A. Tên máy đang chạy dashboard
- B. Chỉ số thứ tự dòng trong file xuất
- C. ID sự kiện
- D. Thời điểm xảy ra tại nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. ID sự kiện; D. Thời điểm xảy ra tại nguồn

**Giải thích:** ID hỗ trợ chống trùng; thời điểm nguồn phục vụ sắp xếp theo thời gian nghiệp vụ.

</details>

### Câu L01-28

Kiến thức nền · Nguồn slide L01, tr. 29–30

Điểm khác biệt trực tiếp trong thiết kế batch và stream là gì?

- A. Mỗi sự kiện được lưu đúng một cột
- B. Nhóm triển khai viết Python hay SQL
- C. Dùng ký tự UTF-8 hay không
- D. Khi nào kết quả phải có và dữ liệu được xử lý theo đợt hay khi đến

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Khi nào kết quả phải có và dữ liệu được xử lý theo đợt hay khi đến

**Giải thích:** Cùng dữ liệu có thể phục vụ cả hai. Yêu cầu độ trễ và cách tiến dữ liệu quyết định phương thức.

</details>

### Câu L01-29

Đọc code hoặc tính tay · Nguồn slide L01, tr. 29–30

Job chạy hằng giờ, mất thêm 10 phút. Một sự kiện vừa đến sau mốc cắt cần đợi gần bao lâu để có kết quả?

- A. 70 phút
- B. 10 phút
- C. Không quá 60 phút
- D. 50 phút

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 70 phút

**Giải thích:** Chờ gần một giờ đến mốc kế tiếp rồi cộng 10 phút chạy. Runtime không phải độ trễ toàn phần.

</details>

### Câu L01-30

Tình huống · Nguồn slide L01, tr. 29–30, 43

Một KPI ban đầu cần cập nhật hằng ngày. Chủ nghiệp vụ đổi SLA thành dưới 30 giây. Điều gì cần xem lại trước tiên?

- A. Chỉ thêm bản sao dữ liệu thô
- B. Lịch và kiến trúc xử lý, đo độ trễ từ nguồn đến kết quả
- C. Tăng retention nhưng giữ nguyên thời điểm chạy job
- D. Chỉ đổi nhãn dashboard thành thời gian thực

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Lịch và kiến trúc xử lý, đo độ trễ từ nguồn đến kết quả

**Giải thích:** Đánh giá end-to-end từ ingest đến phục vụ. Retention và nhãn không làm job chạy sớm hơn.

</details>

### Câu L01-31

Áp dụng · Nguồn slide L01, tr. 28, 37

Bản ghi mới có hai kiểu mã trạm cùng tên nhưng khác hệ mã. Cách kiểm tra nào ngăn ghép nhầm nhất?

- A. Sắp xếp tên nguồn trước khi ghép
- B. Đối chiếu hệ mã cùng ID trước khi ánh xạ sang khóa chuẩn
- C. Bỏ hệ mã và ghép chỉ bằng chuỗi ID
- D. Ghép theo tổng số bản ghi từng nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Đối chiếu hệ mã cùng ID trước khi ánh xạ sang khóa chuẩn

**Giải thích:** Một ID chỉ duy nhất trong phạm vi hệ mã của nó. Sắp xếp và số lượng không giải quyết va chạm.

</details>

### Câu L01-32

Tình huống · Nguồn slide L01, tr. 28, 37

Dữ liệu có dấu thời gian địa phương không kèm timezone từ hai khu vực. Cần làm gì để chạy một cửa sổ UTC đáng tin cậy?

- A. Xác định timezone của từng nguồn rồi chuẩn hóa UTC, giữ timestamp gốc
- B. So sánh chuỗi timestamp rồi lấy giá trị nhỏ nhất
- C. Ép mọi timestamp sang UTC bằng cách gắn chữ Z trực tiếp
- D. Cắt phần giờ để tránh áp dụng timezone

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Xác định timezone của từng nguồn rồi chuẩn hóa UTC, giữ timestamp gốc

**Giải thích:** Gắn Z mà không chuyển đổi sẽ làm sai thời điểm thật. Giữ dữ liệu gốc giúp truy vết quy tắc chuẩn.

</details>

## Chất lượng, quyền riêng tư và khai thác

### Câu L01-33

Tình huống · Nguồn slide L01, tr. 35

Dashboard có hai tuần mất dữ liệu. Cách hiển thị nào phù hợp nếu 0 là giá trị đo hợp lệ?

- A. Giữ khoảng trống và ghi chú độ phủ theo kỳ
- B. Điền 0 rồi nối đường liên tục
- C. Đổi các ngày thiếu thành giá trị lớn nhất
- D. Ẩn toàn bộ trục thời gian

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Giữ khoảng trống và ghi chú độ phủ theo kỳ

**Giải thích:** Thiếu dữ liệu là chưa quan sát, khác quan sát bằng 0. Khoảng trống tránh tạo biến động giả.

</details>

### Câu L01-34

Áp dụng · Nguồn slide L01, tr. 36

**Chọn 2 đáp án.** Nhóm BI chỉ cần tổng theo vùng. Hai biện pháp nào giảm dữ liệu nhận diện mà nhà phân tích tiếp xúc?

- A. Loại định danh không phục vụ KPI khỏi bảng phân tích
- B. Dùng một khóa truy cập chung cho mọi nhóm
- C. Chỉ cấp quyền đọc bảng tổng hợp cần thiết
- D. Sao chép toàn bộ bản ghi nhận diện vào từng dashboard

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Loại định danh không phục vụ KPI khỏi bảng phân tích; C. Chỉ cấp quyền đọc bảng tổng hợp cần thiết

**Giải thích:** Giảm trường dữ liệu và giới hạn quyền truy cập thu hẹp mức lộ. Sao chép hoặc chia sẻ khóa làm rộng quyền.

</details>

### Câu L01-35

Tình huống · Nguồn slide L01, tr. 36

Bảng nguồn chứa thông tin cá nhân. Nhóm đề xuất hash mã người dùng để mọi bảng vẫn ghép được. Nhận định nào thận trọng nhất?

- A. Không cần quản lý thời gian lưu vì mã ngắn hơn
- B. Khả năng liên kết có thể còn; quyền truy cập và trường dữ liệu vẫn cần kiểm soát
- C. Hash tự động xóa hết rủi ro khi có bảng khác
- D. Mã đã hash cho phép chia sẻ mọi cột khác

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Khả năng liên kết có thể còn; quyền truy cập và trường dữ liệu vẫn cần kiểm soát

**Giải thích:** Mã ổn định còn cho phép nối giữa các bảng. Hash định danh không thay việc kiểm soát cả tập dữ liệu.

</details>

### Câu L01-36

Đọc code hoặc tính tay · Nguồn slide L01, tr. 37

Kỳ báo cáo chờ 24 giờ đo nhưng chỉ có 18 giờ hợp lệ. Độ phủ theo giờ là bao nhiêu?

- A. 90%
- B. 75%
- C. 25%
- D. 33,3%

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 75%

**Giải thích:** 18 ÷ 24 = 75%. 25% là phần thiếu chứ không phải độ phủ.

</details>

### Câu L01-37

Áp dụng · Nguồn slide L01, tr. 37, 43

Hai nguồn cập nhật độc lập. Kiểm tra nào trực tiếp phát hiện nguồn bị dừng dù tổng lưu lượng cả hệ thống vẫn cao?

- A. Độ mới theo từng nguồn và từng chỉ số
- B. Tổng số byte của toàn cụm
- C. Số bảng người dùng truy cập
- D. Kích thước file lớn nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Độ mới theo từng nguồn và từng chỉ số

**Giải thích:** Tổng lưu lượng có thể được nguồn khỏe bù. Độ mới theo nhóm làm lộ gián đoạn cụ thể.

</details>

### Câu L01-38

Áp dụng · Nguồn slide L01, tr. 35, 43

**Chọn 2 đáp án.** Một báo cáo so sánh hai trạm trong cùng tuần. Hai yếu tố nào cần kiểm trước khi đọc chênh lệch như khác nhau thật?

- A. Hai nguồn có cùng thời điểm được hệ thống nhập gần nhất
- B. Hai trạm có cùng số bản ghi, bất kể số bản ghi lặp
- C. Khoảng thời gian và độ phủ có thể so sánh
- D. Đơn vị và cách tổng hợp có tương thích

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Khoảng thời gian và độ phủ có thể so sánh; D. Đơn vị và cách tổng hợp có tương thích

**Giải thích:** So sánh cần đại lượng, thời gian và độ phủ tương xứng. Quy ước đặt tên không bảo đảm điều đó.

</details>

### Câu L01-39

Tình huống · Nguồn slide L01, tr. 39–43

Dự đoán nguy cơ nhằm ưu tiên kiểm tra nhưng nhãn thực tế chỉ có ở các mẫu từng được kiểm. Vì sao đánh giá trên mẫu có nhãn cần thận trọng?

- A. Chọn thêm RAM sẽ làm nhãn đại diện hơn
- B. Khối lượng dữ liệu nhỏ làm mất nhãn đã có
- C. Tập có nhãn có thể lệch so với nhóm chưa kiểm
- D. Định dạng cột buộc mọi mẫu có cùng nguy cơ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tập có nhãn có thể lệch so với nhóm chưa kiểm

**Giải thích:** Cách thu thập nhãn có thể tạo thiên lệch chọn mẫu. Kích thước và định dạng không tự sửa thiên lệch.

</details>

### Câu L01-40

Tình huống · Nguồn slide L01, tr. 12, 36–37, 43

Ứng dụng cần công bố dashboard công khai theo quận. Chiến lược nào tích hợp đúng chất lượng, quyền riêng tư và giá trị?

- A. Công bố dữ liệu nguồn rồi xóa kỳ thiếu quan sát
- B. Chuẩn hóa tên file rồi bỏ mọi kiểm soát truy cập
- C. Kiểm dữ liệu đầu vào, tổng hợp đúng đơn vị và chỉ công bố chỉ số phù hợp mục tiêu
- D. Tăng số người xem trước khi đối chiếu đơn vị

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Kiểm dữ liệu đầu vào, tổng hợp đúng đơn vị và chỉ công bố chỉ số phù hợp mục tiêu

**Giải thích:** Chất lượng bảo vệ cách tính; chỉ số tổng hợp phù hợp mục tiêu giảm độ chi tiết nhận diện. Đổi tên không sửa được phép tính.

</details>

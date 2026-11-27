# L07 - Presto và Trino

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

### Câu L07-01

Kiến thức nền · Nguồn slide L07, tr. 8–9, 15 · Chuyển thể từ [CS101 câu 31, tr. 7–8](../course-docs/README.md#cs101)

Presto/Trino đảm nhiệm vai trò nào trong một hệ thống phân tích?

- A. Hệ quản trị duy nhất phải nhập mọi bảng về đĩa riêng
- B. Broker trao đổi sự kiện và quản lý offset
- C. Engine SQL phân tán đọc từ các nguồn qua connector
- D. Kho lưu trữ đối tượng giữ dữ liệu bảng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Engine SQL phân tán đọc từ các nguồn qua connector

**Giải thích:** Trino thực thi truy vấn. Connector giúp nó đọc từ các hệ thống lưu trữ và cơ sở dữ liệu khác nhau.

Connector mở đường đọc dữ liệu nguồn; Presto/Trino không cần nhập mọi bảng vào kho riêng.

</details>

### Câu L07-02

Kiến thức nền · Nguồn slide L07, tr. 13–14, 20

Vai trò chính của coordinator trong một truy vấn là gì?

- A. Nhận truy vấn, lập kế hoạch và điều phối các worker
- B. Chạy tất cả task trong một tiến trình và chỉ giao worker việc đếm dòng
- C. Nén dữ liệu nguồn trước khi truy vấn được phân tích cú pháp
- D. Giữ mọi bản sao dữ liệu và phục vụ từng block

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Nhận truy vấn, lập kế hoạch và điều phối các worker

**Giải thích:** Coordinator phân tích và lập lịch truy vấn. Worker thực hiện các task đọc và xử lý dữ liệu theo kế hoạch.

Worker không chỉ đếm dòng. Nó chạy toán tử và task được phân công.

</details>

### Câu L07-03

Kiến thức nền · Nguồn slide L07, tr. 24, 28–29

Split biểu diễn gì trong mô hình thực thi Trino?

- A. Một phần công việc đọc đầu vào mà task có thể xử lý
- B. Một bản sao độc lập của coordinator
- C. Toàn bộ truy vấn SQL sau tối ưu
- D. Một máy vật lý dành riêng cho một catalog

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Một phần công việc đọc đầu vào mà task có thể xử lý

**Giải thích:** Connector cung cấp các split cho đầu vào. Các task trên worker xử lý những split được giao.

Split là đơn vị đọc do connector cung cấp. Stage, task và split mô tả ba mức khác nhau.

</details>

### Câu L07-04

Áp dụng · Nguồn slide L07, tr. 18, 23

Cần nối bảng Iceberg với bảng PostgreSQL trong một câu SQL. Thiết kế nào phù hợp?

- A. Chỉ cần hai schema trùng tên, không cần connector
- B. Đổi tên bảng PostgreSQL thành Iceberg rồi dùng một connector
- C. Gửi hai câu lệnh CREATE TABLE vào worker để lập một catalog tạm
- D. Tham chiếu hai catalog đã cấu hình connector tương ứng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Tham chiếu hai catalog đã cấu hình connector tương ứng

**Giải thích:** Tên có đủ catalog, schema và bảng cho phép phân biệt hai nguồn trong cùng truy vấn.

Schema trùng tên chưa xác định nguồn. Thành phần catalog phân giải connector và không gian tên tương ứng.

</details>

### Câu L07-05

Áp dụng · Nguồn slide L07, tr. 33–35

Connector hỗ trợ đẩy bộ lọc ngày xuống nguồn. Lợi ích trực tiếp là gì?

- A. Trino bảo đảm bảng nguồn được phân vùng lại theo ngày
- B. Coordinator không còn cần lập kế hoạch truy vấn
- C. Trino chuyển truy vấn thành job MapReduce
- D. Nhiều dòng hoặc tệp không liên quan được loại trước khi engine xử lý

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Nhiều dòng hoặc tệp không liên quan được loại trước khi engine xử lý

**Giải thích:** Predicate pushdown giúp giảm lượng dữ liệu đọc hoặc truyền khi nguồn có khả năng áp dụng điều kiện sớm.

Pushdown có thể giảm I/O; không tự sửa layout bảng hay bỏ việc lập kế hoạch.

</details>

### Câu L07-06

Áp dụng · Nguồn slide L07, tr. 24–25, 31 · Chuyển thể từ [CS101 câu 32, tr. 8](../course-docs/README.md#cs101)

Trong mô hình pipelined của bài giảng, stage sau có thể làm gì khi stage trước mới tạo một phần đầu ra?

- A. Thay thế toàn bộ task của stage trước
- B. Bắt đầu xử lý dữ liệu đã có theo pipeline
- C. Phải đợi stage trước ghi xong mọi đầu ra ra đĩa
- D. Sửa SQL gốc để bỏ kế hoạch đã lập

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Bắt đầu xử lý dữ liệu đã có theo pipeline

**Giải thích:** Pipeline cho phép stage tiêu thụ đầu ra khi dữ liệu tới, thay vì áp đặt một hàng rào vật hóa toàn bộ giữa mọi stage.

Truyền qua pipeline khác materialize toàn bộ kết quả giữa các stage như rào cản batch.

</details>

### Câu L07-07

Tình huống · Nguồn slide L07, tr. 33–35

Dashboard chậm vì quét nhiều partition và cột dù chỉ hiển thị một chỉ số của một ngày. Sửa hướng nào trước?

- A. Đọc toàn bộ bảng qua SELECT * rồi lọc ở dashboard
- B. Chuyển tất cả giá trị thành chuỗi trước khi xác định ngày
- C. Chọn đúng cột và lọc trực tiếp theo cột ngày phù hợp với layout
- D. Thêm ORDER BY trên tất cả cột trước khi lọc

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Chọn đúng cột và lọc trực tiếp theo cột ngày phù hợp với layout

**Giải thích:** Projection giúp giảm cột đọc, còn điều kiện lọc phù hợp giúp engine hoặc connector bỏ qua dữ liệu không cần.

Đưa filter xuống lớp dashboard đã quá muộn để tránh quét. Cần giữ biểu thức mà planner hoặc connector hiểu được.

</details>

### Câu L07-08

Tình huống · Nguồn slide L07, tr. 31, 40

Theo chế độ fail-fast minh họa trong bài, không bật cơ chế retry task và một worker mất giữa truy vấn. Ứng dụng nên dự kiến điều gì?

- A. Truy vấn tiếp tục với một nửa dữ liệu như thể thành công
- B. Truy vấn có thể thất bại và cần gửi lại
- C. Coordinator luôn phục hồi tự động mọi task từ đĩa như MapReduce
- D. Dữ liệu gốc phải được nhập lại chỉ vì truy vấn lỗi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Truy vấn có thể thất bại và cần gửi lại

**Giải thích:** Bài giảng mô tả chế độ pipelined fail-fast, trong đó lỗi task có thể làm cả truy vấn thất bại. Đề bài giới hạn ở chế độ này.

Kết luận này giới hạn ở mô hình fail-fast. Không suy ra mọi cấu hình Trino đều không có chiến lược khôi phục.

</details>

## Catalog, connector và vai trò

### Câu L07-09

Kiến thức nền · Nguồn slide L07, tr. 5, 11

Tên PrestoSQL liên hệ với Trino thế nào theo bài?

- A. Trino là codec nén của PrestoDB
- B. PrestoSQL là tên cũ của Iceberg
- C. Trino tiếp nối nhánh PrestoSQL
- D. Trino là catalog cục bộ của Hadoop

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Trino tiếp nối nhánh PrestoSQL

**Giải thích:** Trino là tên tiếp theo của nhánh PrestoSQL. PrestoDB là nhánh riêng; cả hai đều thuộc họ SQL engine phân tán.

</details>

### Câu L07-10

Áp dụng · Nguồn slide L07, tr. 8–9

Hệ có ba kho dữ liệu và cần truy vấn thống nhất theo SQL. Presto/Trino giúp trực tiếp điều gì?

- A. Tự chuyển quyền truy cập của mọi kho thành giống nhau
- B. Lưu độc quyền mọi byte nguồn
- C. Chạy truy vấn qua connector của các kho
- D. Bảo đảm giao dịch đồng thời xuyên ba kho

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Chạy truy vấn qua connector của các kho

**Giải thích:** Federation thống nhất truy vấn, không tự hợp nhất giao dịch hay quyền.

</details>

### Câu L07-11

Áp dụng · Nguồn slide L07, tr. 13–14, 20

**Chọn 2 đáp án.** Hai việc điển hình nào thuộc coordinator?

- A. Giữ mọi block nguồn trên đĩa cục bộ
- B. Phân tích SQL và lập kế hoạch
- C. Lập lịch phân công stage/task
- D. Thực thi từng split trên riêng một luồng duy nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Phân tích SQL và lập kế hoạch; C. Lập lịch phân công stage/task

**Giải thích:** Coordinator điều phối; worker thực thi. Dữ liệu vẫn thuộc tầng lưu trữ.

</details>

### Câu L07-12

Kiến thức nền · Nguồn slide L07, tr. 15–16

Phần metadata của connector chủ yếu cung cấp gì?

- A. Thông tin bảng, cột và khả năng truy cập để lập kế hoạch
- B. Payload tất cả dòng của mọi bảng ngay khi kết nối
- C. Biểu đồ hiển thị lời giải
- D. Tài nguyên CPU của Kafka broker

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Thông tin bảng, cột và khả năng truy cập để lập kế hoạch

**Giải thích:** Metadata mô tả nguồn; đọc payload thông qua đường truy cập riêng.

</details>

### Câu L07-13

Áp dụng · Nguồn slide L07, tr. 16, 29

API split khác page source ở điểm nào?

- A. Cả hai chỉ trả tên catalog
- B. Page source chỉ phân công worker và không đọc dữ liệu
- C. Split xác định phần việc đầu vào; page source trả dữ liệu từ phần đó
- D. Split luôn trả toàn bộ bảng đã materialize

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Split xác định phần việc đầu vào; page source trả dữ liệu từ phần đó

**Giải thích:** Split định danh phạm vi đọc. Page source thực hiện đọc và cung cấp trang dữ liệu.

</details>

### Câu L07-14

Đọc code hoặc tính tay · Nguồn slide L07, tr. 18

Trong `lake.sales.orders`, phần nào chọn catalog, schema và table?

- A. sales, lake, orders
- B. orders, sales, lake
- C. lake, orders, sales
- D. lake, sales, orders

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. lake, sales, orders

**Giải thích:** Tên đủ ba phần giúp phân biệt các bảng trùng tên giữa catalog.

</details>

### Câu L07-15

Tình huống · Nguồn slide L07, tr. 15–18, 23

Kết nối một bảng mới thành công nhưng truy vấn cột thiếu quyền ở hệ nguồn. Kết luận nào hợp lý?

- A. Cần đổi số worker vì quyền theo số core
- B. Connector bảo đảm bỏ qua toàn bộ quyền nguồn
- C. Đổi catalog alias là đủ quyền đọc
- D. Khả năng truy vấn còn phụ thuộc quyền của kết nối nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Khả năng truy vấn còn phụ thuộc quyền của kết nối nguồn

**Giải thích:** Connector cung cấp khả năng kết nối, không tự cấp quyền vượt tài khoản nguồn.

</details>

### Câu L07-16

Áp dụng · Nguồn slide L07, tr. 17–18, 23

Hai catalog đều có `sales.orders`. Cần làm gì để câu SQL luôn chọn đúng bảng?

- A. Dựa vào thứ tự tạo bảng
- B. Lọc ngày để chọn catalog
- C. Ghi đầy đủ catalog.schema.table hoặc cấu hình ngữ cảnh rõ
- D. Chọn catalog có tên ngắn hơn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Ghi đầy đủ catalog.schema.table hoặc cấu hình ngữ cảnh rõ

**Giải thích:** Tên hai phần phụ thuộc catalog hiện tại. Filter ngày không phân giải nguồn.

</details>

## Plans, stages, tasks và splits

### Câu L07-17

Kiến thức nền · Nguồn slide L07, tr. 20–22

Sau khi phân tích và tối ưu SQL, tại sao cần kế hoạch phân tán?

- A. Chỉ để đổi kiểu chữ của tên bảng
- B. Để xóa toàn bộ điều kiện lọc
- C. Để biến coordinator thành catalog
- D. Chỉ rõ cách chia công việc và trao đổi dữ liệu giữa worker

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Chỉ rõ cách chia công việc và trao đổi dữ liệu giữa worker

**Giải thích:** Kế hoạch phân tán mô tả stage và exchange; điều đó khác cấu trúc SQL ban đầu.

</details>

### Câu L07-18

Kiến thức nền · Nguồn slide L07, tr. 24, 27–29

Quan hệ nào phù hợp giữa stage và task?

- A. Một task luôn bao toàn bộ mọi stage
- B. Stage và task chỉ khác tên ở client
- C. Stage là một hàng dữ liệu; task là một cột
- D. Một stage có thể được thực thi bằng nhiều task ở các worker

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Một stage có thể được thực thi bằng nhiều task ở các worker

**Giải thích:** Stage là mảnh kế hoạch. Task là thể hiện thực thi phân tán.

</details>

### Câu L07-19

Áp dụng · Nguồn slide L07, tr. 24–29

**Chọn 2 đáp án.** Hai dấu hiệu nào giúp lần theo từ logic đến thực thi vật lý?

- A. Chỉ xem tên catalog đã chọn
- B. Chỉ xem logical plan và suy số task bằng số bảng
- C. Đọc task/split được phân cho worker
- D. Quan sát ranh giới exchange giữa stage

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Đọc task/split được phân cho worker; D. Quan sát ranh giới exchange giữa stage

**Giải thích:** Phân bố tài nguyên và exchange thể hiện cách truy vấn chạy thực tế.

</details>

### Câu L07-20

Đọc code hoặc tính tay · Nguồn slide L07, tr. 28–29

Một stage có 12 split giống nhau. 3 worker chia đều và mỗi worker xử lý nối tiếp. Mỗi worker có bao nhiêu split?

- A. 4
- B. 12
- C. 3
- D. 36

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 4

**Giải thích:** 12 chia 3 bằng 4. Bài thực tế có thể chia lệch theo kích thước/độ rảnh.

</details>

### Câu L07-21

Tình huống · Nguồn slide L07, tr. 25, 28–29

Mỗi worker được 4 split nhưng một worker chậm gấp bốn. Tín hiệu nào kiểm xem dữ liệu skew thay vì chỉ thiếu số worker?

- A. So byte và thời gian thực của split/task theo từng worker
- B. Chỉ xem kích thước trung bình của toàn bảng
- C. Chỉ xem tên worker đang chạy lâu
- D. Chỉ đếm số split, vì mỗi split luôn bằng byte

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. So byte và thời gian thực của split/task theo từng worker

**Giải thích:** Số split bằng nhau không bảo đảm khối lượng hoặc độ chọn lọc bằng nhau.

</details>

### Câu L07-22

Áp dụng · Nguồn slide L07, tr. 21, 24–25, 31

**Chọn 2 đáp án.** Hai tính chất nào đúng với pipelining trong mô hình bài giảng?

- A. Không cần rào cản ghi trung gian toàn bộ như MapReduce cổ điển
- B. Stage phải chờ đầy đủ mọi byte trước khi bắt đầu
- C. Mọi query ngốn đúng cùng RAM
- D. Stage nhận có thể bắt đầu trên dữ liệu đầu ra đã tới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Không cần rào cản ghi trung gian toàn bộ như MapReduce cổ điển; D. Stage nhận có thể bắt đầu trên dữ liệu đầu ra đã tới

**Giải thích:** Streaming exchange tạo chồng lấp; giới hạn bộ nhớ vẫn phụ thuộc toán tử.

</details>

### Câu L07-23

Tình huống · Nguồn slide L07, tr. 24–25, 31

Phép ORDER BY toàn cục vẫn cần nhìn dữ liệu đủ rộng. Điều nào bác bỏ suy luận “pipeline thì mọi stage luôn trả dòng ngay”?

- A. Pipelining cho phép mọi kết quả xuất ngay không điều kiện
- B. ORDER BY thực chất chỉ lọc partition
- C. Exchange loại bỏ nhu cầu sắp xếp
- D. Một số toán tử có phụ thuộc trạng thái hoặc dữ liệu trước khi xuất kết quả

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Một số toán tử có phụ thuộc trạng thái hoặc dữ liệu trước khi xuất kết quả

**Giải thích:** Pipelining mô tả trao đổi giữa stage. Tính blocking còn tùy toán tử và kế hoạch.

</details>

### Câu L07-24

Tình huống · Nguồn slide L07, tr. 23–25, 28–29

Join hai bảng lớn và thấy dữ liệu chuyển nhiều giữa worker. Nguồn chi phí hợp lý nhất là gì?

- A. Mỗi worker tự nhìn mọi dòng mà không đọc qua mạng
- B. Split chỉ là metadata nên không có đường truyền dữ liệu
- C. Catalog chỉ gửi tên bảng nhiều lần, không có dữ liệu chuyển
- D. Exchange phân phối hàng theo khóa join nếu kế hoạch yêu cầu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Exchange phân phối hàng theo khóa join nếu kế hoạch yêu cầu

**Giải thích:** Distributed join có thể repartition hai đầu vào; phân phối hàng theo khóa làm tăng mạng.

</details>

## Pushdown và đo hiệu năng

### Câu L07-25

Kiến thức nền · Nguồn slide L07, tr. 33–35

Projection pushdown và predicate pushdown giảm phần nào tương ứng?

- A. Partition Kafka và offset đã commit
- B. Số chữ SQL và số user
- C. Cột cần đọc và hàng/phần dữ liệu cần xét
- D. Số bản sao đĩa và số bộ lọc UI

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Cột cần đọc và hàng/phần dữ liệu cần xét

**Giải thích:** Projection chọn cột; predicate chọn dòng hoặc phạm vi. Cả hai có thể giảm I/O.

</details>

### Câu L07-26

Áp dụng · Nguồn slide L07, tr. 34

Khi connector chỉ áp được filter ngày và engine còn điều kiện phức tạp khác, quy trình đúng?

- A. Connector giảm theo ngày, engine thực thi phần điều kiện còn lại
- B. Bắt connector xử lý tất cả dù không hỗ trợ
- C. Bỏ điều kiện còn lại để tận dụng pushdown
- D. Áp điều kiện còn lại chỉ cho kết quả cuối sau LIMIT bất kể thứ tự

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Connector giảm theo ngày, engine thực thi phần điều kiện còn lại

**Giải thích:** Phần predicate dư vẫn cần áp để giữ semantics. Pushdown không đổi điều kiện cần thỏa.

</details>

### Câu L07-27

Đọc code hoặc tính tay · Nguồn slide L07, tr. 33–34

Một bảng có 20 ngày × 8 file, filter chọn 2 ngày, pruning hoàn hảo. Còn bao nhiêu file ứng viên?

- A. 80
- B. 2
- C. 160
- D. 16

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 16

**Giải thích:** 2 × 8 = 16. Chưa dùng thống kê file hay filter theo cột khác.

</details>

### Câu L07-28

Áp dụng · Nguồn slide L07, tr. 33–35

**Chọn 2 đáp án.** Hai thay đổi nào trực tiếp giảm đọc khi format và connector hỗ trợ?

- A. Chỉ SELECT cột cần
- B. Thêm ORDER BY không cần thiết
- C. Dùng filter biểu diễn được trên trường phân vùng
- D. Đổi alias của tất cả bảng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Chỉ SELECT cột cần; C. Dùng filter biểu diễn được trên trường phân vùng

**Giải thích:** Projection giảm cột đọc; pruning giảm phạm vi dữ liệu. Alias và ORDER BY không phục vụ mục tiêu đó.

</details>

### Câu L07-29

Tình huống · Nguồn slide L07, tr. 34

Filter dùng hàm tùy chỉnh trên timestamp khiến source không hiểu biểu thức. Thử thay đổi gì nếu tương đương ngữ nghĩa?

- A. Dùng khoảng thời gian trực tiếp trên timestamp rồi kiểm kế hoạch
- B. Đưa toàn bộ filter sang BI
- C. Tăng số cột SELECT để giúp connector
- D. Xóa giới hạn ngày và dựa vào LIMIT để đúng dữ liệu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Dùng khoảng thời gian trực tiếp trên timestamp rồi kiểm kế hoạch

**Giải thích:** Predicate dạng khoảng có thể push tốt hơn. Kiểm cả biên và kế hoạch, không đánh đổi độ đúng.

</details>

### Câu L07-30

Tình huống · Nguồn slide L07, tr. 33–35

Sau đổi query, byte quét giảm 80% nhưng độ trễ tăng. Chẩn đoán nào phù hợp?

- A. Tách thời gian scan, exchange, queue và CPU của operator
- B. Đổi bảng thành KV trước khi đo thêm
- C. Kết luận chắc chắn pushdown làm chậm mọi query
- D. Chỉ nhìn byte quét và bỏ qua độ trễ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tách thời gian scan, exchange, queue và CPU của operator

**Giải thích:** Byte đọc chỉ là một thành phần. Queue, shuffle hoặc toán tử có thể chi phối.

</details>

### Câu L07-31

Đọc code hoặc tính tay · Nguồn slide L07, tr. 33–35

Hai lần chạy đọc 1,2 TB và 0,3 TB cùng dữ liệu. Tỷ lệ giảm byte là bao nhiêu?

- A. 4%
- B. 90%
- C. 25%
- D. 75%

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 75%

**Giải thích:** (1,2 − 0,3) / 1,2 = 0,75. Tỷ số 4 lần khác phần trăm giảm.

</details>

### Câu L07-32

Áp dụng · Nguồn slide L07, tr. 34–35

Số liệu nào kiểm tốt nhất rằng tối ưu thực sự giảm chi phí đọc?

- A. Số input rows/bytes và phạm vi file với cùng câu hỏi nghiệp vụ
- B. Thời gian gõ truy vấn
- C. Số chữ trong alias đã đổi
- D. Mã lỗi của một query khác

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Số input rows/bytes và phạm vi file với cùng câu hỏi nghiệp vụ

**Giải thích:** Cần theo dõi dữ liệu đọc để kiểm cơ chế, không chỉ nhìn thay đổi văn bản.

</details>

## Chọn engine và chẩn đoán lỗi

### Câu L07-33

Tình huống · Nguồn slide L07, tr. 31, 40

Dashboard truy vấn trực tiếp cần trả nhanh, batch dài có thể chạy lại. Mặt nào cần ghi trong so sánh với MapReduce?

- A. Nếu SQL ngắn thì mọi thất bại tự phục hồi
- B. MapReduce không thể lưu kết quả trung gian
- C. Pipeline đảm bảo mọi query hoàn thành dưới cùng độ trễ
- D. Pipelining giảm chờ vật hóa, đổi lại lỗi task có thể làm hỏng query trong chế độ fail-fast

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Pipelining giảm chờ vật hóa, đổi lại lỗi task có thể làm hỏng query trong chế độ fail-fast

**Giải thích:** Cần so latency và recovery theo cấu hình, không quy thành thuộc tính tuyệt đối.

</details>

### Câu L07-34

Tình huống · Nguồn slide L07, tr. 31

Query bị lỗi bộ nhớ ở aggregation có quá nhiều nhóm theo thiết kế minh họa. Hành động đầu tiên?

- A. Chỉ kiểm replication HDFS
- B. Đổi trạm đo sang tên ngắn mà giữ mọi khóa
- C. Đo cardinality và thu hẹp hoặc chia tổng hợp theo mục tiêu
- D. Thêm tên schema vào SQL rồi chạy lại y nguyên

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Đo cardinality và thu hẹp hoặc chia tổng hợp theo mục tiêu

**Giải thích:** Aggregate giữ state theo nhóm; giảm tập dữ liệu hoặc xem cấu hình bộ nhớ xử lý đúng nguyên nhân.

</details>

### Câu L07-35

Tình huống · Nguồn slide L07, tr. 23, 40

Cùng query liên hệ nhiều nguồn, nguồn xa thường phản hồi chậm. Khi nào materialize kết quả định kỳ có ích?

- A. Khi không có quyền ghi mà yêu cầu lập bảng ngay
- B. Khi dữ liệu cho phép độ trễ cập nhật và nhiều truy vấn lặp lại
- C. Khi phải đọc mọi thay đổi ngay lập tức bất kể cache
- D. Khi nguồn đã nhanh và mỗi query chỉ dùng một lần

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Khi dữ liệu cho phép độ trễ cập nhật và nhiều truy vấn lặp lại

**Giải thích:** Materialization đổi freshness và dung lượng lấy chi phí truy vấn thấp hơn; cần phù hợp SLA.

</details>

### Câu L07-36

Áp dụng · Nguồn slide L07, tr. 8–9, 40

**Chọn 2 đáp án.** Hai workload nào phù hợp với SQL phân tán theo ví dụ bài?

- A. Dashboard phân tích đọc bảng đã tổng hợp
- B. Khám phá dữ liệu giữa nhiều bảng lake
- C. Cập nhật từng khóa tài khoản với khóa giao dịch nghiêm ngặt
- D. Giữ lâu dài bản sao block thay HDFS

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Dashboard phân tích đọc bảng đã tổng hợp; B. Khám phá dữ liệu giữa nhiều bảng lake

**Giải thích:** Engine tập trung vào query phân tích, không thay OLTP hoặc lớp storage.

</details>

### Câu L07-37

Tình huống · Nguồn slide L07, tr. 20, 28–31

Một lỗi xảy ngay sau parse. Chỉ số task cho biết không worker nào chạy. Nên kiểm gì trước?

- A. Số replica của partition Kafka không được đọc
- B. Dung lượng Arrow ở dashboard
- C. Phân giải catalog/schema, lỗi SQL và kế hoạch coordinator
- D. Bandwidth shuffle giữa hai worker chưa chạy

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Phân giải catalog/schema, lỗi SQL và kế hoạch coordinator

**Giải thích:** Khi chưa có task, tìm nguyên nhân điều phối/metadata trước khi đổ cho tài nguyên worker.

</details>

### Câu L07-38

Tình huống · Nguồn slide L07, tr. 24–25, 31

**Chọn 2 đáp án.** Query hoàn thành chậm do một task cuối có 40% byte scan. Hai hướng sửa có căn cứ?

- A. Kiểm độ lệch partition/split bằng thống kê thực thi
- B. Đổi tiêu đề dashboard rồi coi bottleneck đã mất
- C. Chọn lại layout/filter để giảm lượng dữ liệu đọc
- D. Tắt log coordinator để tăng tốc chắc chắn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Kiểm độ lệch partition/split bằng thống kê thực thi; C. Chọn lại layout/filter để giảm lượng dữ liệu đọc

**Giải thích:** Pruning giảm phạm vi; kiểm skew giúp phân biệt tình trạng tải không đều với lỗi chung.

</details>

### Câu L07-39

Tình huống · Nguồn slide L07, tr. 18, 23, 40

JOIN qua hai catalog chạy đúng cú pháp nhưng một nguồn cập nhật giữa truy vấn. Giả định nào không thể mặc định?

- A. Connector tham gia lấy dữ liệu
- B. Hai nguồn được đọc từ một snapshot giao dịch toàn cục
- C. Worker có thể ghép dữ liệu đã nhận
- D. Tên catalog phân biệt được nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Hai nguồn được đọc từ một snapshot giao dịch toàn cục

**Giải thích:** Một query SQL không tự cung cấp cùng snapshot xuyên hệ nguồn; phải xem guarantees riêng.

</details>

### Câu L07-40

Tình huống · Nguồn slide L07, tr. 20, 24–25, 31, 40

**Chọn 2 đáp án.** Trước khi kết luận engine A nhanh hơn B, hai điều nào cần giữ tương đương trong thử nghiệm?

- A. Logic truy vấn và dữ liệu/snapshot
- B. Luôn dùng mặc định của từng engine dù mức tài nguyên khác nhau
- C. Phạm vi cache hoặc điều kiện chạy đã ghi rõ
- D. Chỉ lấy lần chạy nhanh nhất của mỗi engine

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Logic truy vấn và dữ liệu/snapshot; C. Phạm vi cache hoặc điều kiện chạy đã ghi rõ

**Giải thích:** So công bằng cần cùng đầu vào và kiểm điều kiện nhiệt cache/tài nguyên. Một phép đo đơn lẻ dễ nhiễu.

</details>

# IT4931 - Ngân hàng câu hỏi Big Data Storage

**112 câu · 14 bài giảng · 8 câu mỗi bài**

Mỗi bài gồm 3 câu kiến thức nền, 3 câu áp dụng và 2 câu tình huống. Chọn một đáp án A–D rồi mở **Hiện đáp án và giải thích** để tự kiểm tra. Số trang tính theo thứ tự trang trong PDF, bắt đầu từ 1. [Đối chiếu và chỉ mục nguồn](course-docs/README.md).

## Mục lục

- [L01 - Tổng quan Big Data](#l01)
- [L02 - Hadoop Ecosystem](#l02)
- [L03 - HDFS](#l03)
- [L04 - Data Lakehouse và Iceberg](#l04)
- [L05 - NoSQL và CAP](#l05)
- [L06 - Dynamo và DynamoDB](#l06)
- [L07 - Presto và Trino](#l07)
- [L08 - Apache Kafka](#l08)
- [L09 - Kiến trúc Lambda và Kappa](#l09)
- [L10 - Spark Batch](#l10)
- [L11 - Spark Structured Streaming](#l11)
- [L12 - Apache Flink Internals](#l12)
- [L13 - Spark ML](#l13)
- [L14 - Pipeline Lakehouse đầu cuối](#l14)

## L01

**Tổng quan Big Data**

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

</details>

## L02

**Hadoop Ecosystem**

### Câu L02-01

Kiến thức nền · Nguồn slide L02, tr. 6–8 · Chuyển thể từ [CS101 câu 20, tr. 5](course-docs/README.md#cs101)

Bộ ba nào mô tả đúng vai trò của các thành phần chính trong bài Hadoop?

- A. HDFS xử lý batch, YARN lưu trữ, MapReduce cấp tài nguyên
- B. HDFS cấp tài nguyên, YARN xử lý batch, MapReduce lưu trữ
- C. HDFS lưu trữ, YARN cấp tài nguyên, MapReduce xử lý batch
- D. HDFS lưu trữ, YARN xử lý truy vấn SQL, MapReduce quản lý phân quyền

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. HDFS lưu trữ, YARN cấp tài nguyên, MapReduce xử lý batch

**Giải thích:** HDFS, YARN và MapReduce lần lượt đảm nhiệm lưu trữ phân tán, quản lý tài nguyên và thực thi xử lý theo mô hình map/reduce.

</details>

### Câu L02-02

Kiến thức nền · Nguồn slide L02, tr. 30–31 · Chuyển thể từ [SCAN câu 32, tr. 5](course-docs/README.md#scan)

Trong Hadoop 1.x, TaskTracker báo trạng thái và nhận công việc từ thành phần nào?

- A. ApplicationMaster
- B. JobTracker
- C. NameNode
- D. ResourceManager

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. JobTracker

**Giải thích:** JobTracker và TaskTracker thuộc MR1. ResourceManager và ApplicationMaster là các vai trò của mô hình YARN ở Hadoop 2 trở đi.

</details>

### Câu L02-03

Kiến thức nền · Nguồn slide L02, tr. 22–24

Shuffle và sort làm gì trước reduce?

- A. Gom các giá trị theo máy đã chạy mapper mà không theo khóa
- B. Đưa các giá trị của cùng khóa đến cùng reducer và sắp theo khóa
- C. Đọc đầu vào từ HDFS trước khi mapper sinh cặp khóa–giá trị
- D. Chọn số bản sao của các block đầu ra

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Đưa các giá trị của cùng khóa đến cùng reducer và sắp theo khóa

**Giải thích:** Shuffle phân phối đầu ra map theo khóa. Sort giúp reducer xử lý lần lượt từng nhóm khóa.

</details>

### Câu L02-04

Áp dụng · Nguồn slide L02, tr. 26

Một mapper thấy chuỗi `a b a` và mapper khác thấy `b c`. WordCount trả về tổng nào?

- A. a = 2, b = 2, c = 1
- B. a = 2, b = 2, c = 2
- C. a = 1, b = 2, c = 1
- D. a = 2, b = 1, c = 1

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. a = 2, b = 2, c = 1

**Giải thích:** Mỗi lần gặp từ, mapper phát `(từ, 1)`. Reducer cộng tất cả số 1 của cùng một từ qua các mapper.

</details>

### Câu L02-05

Áp dụng · Nguồn slide L02, tr. 35–36 · Chuyển thể từ [CS101 câu 34, tr. 8](course-docs/README.md#cs101)

Nhóm muốn viết truy vấn tổng hợp dữ liệu Hadoop bằng cú pháp giống SQL thay vì script Pig Latin. Chọn công cụ nào?

- A. Hive
- B. Sqoop
- C. ZooKeeper
- D. Pig

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Hive

**Giải thích:** Hive cung cấp HiveQL gần với SQL. Pig dùng Pig Latin, Sqoop trao đổi dữ liệu với hệ quản trị quan hệ và ZooKeeper phục vụ điều phối.

</details>

### Câu L02-06

Áp dụng · Nguồn slide L02, tr. 19, 29

Hai máy cùng còn tài nguyên để chạy map task. Máy X có block đầu vào trên đĩa cục bộ, máy Y phải đọc block qua mạng. Để ưu tiên data locality, chọn máy nào?

- A. Hai máy như nhau, vì vị trí block chỉ tác động reducer
- B. Máy Y, để ưu tiên các máy không giữ dữ liệu gốc
- C. Máy X, vì có thể đọc block cục bộ
- D. Máy Y, vì đọc qua mạng luôn giúp tăng locality

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Máy X, vì có thể đọc block cục bộ

**Giải thích:** Đặt tính toán gần dữ liệu giúp tránh truyền đầu vào qua mạng nếu điều kiện lập lịch cho phép.

</details>

### Câu L02-07

Tình huống · Nguồn slide L02, tr. 21–24

Muốn tính doanh thu theo từng cửa hàng từ các bản ghi có cả mã cửa hàng và mã sản phẩm. Mapper và reducer nên làm gì?

- A. Map phát số tiền làm khóa và cửa hàng làm giá trị, reduce đếm theo khóa
- B. Map phát sản phẩm làm khóa và số tiền làm giá trị, reduce cộng theo khóa
- C. Map phát cửa hàng làm khóa và mã sản phẩm làm giá trị, reduce đếm theo khóa
- D. Map phát cửa hàng làm khóa và số tiền làm giá trị, reduce cộng theo khóa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Map phát cửa hàng làm khóa và số tiền làm giá trị, reduce cộng theo khóa

**Giải thích:** Khóa quyết định nhóm được tổng hợp. Khóa cửa hàng và giá trị số tiền tạo đúng tổng doanh thu theo cửa hàng.

</details>

### Câu L02-08

Tình huống · Nguồn slide L02, tr. 9–10, 19

Một worker mất giữa lúc chạy job, nhưng bản sao block đầu vào vẫn còn ở worker khác. Cụm có thể khôi phục công việc bằng cách nào?

- A. Chỉ tăng hệ số replication sau khi job kết thúc
- B. Thay đổi khóa của mapper để không cần block bị mất
- C. Chạy lại trên worker đã mất trước khi chuyển block
- D. Chạy lại task bị mất ở worker còn sống và đọc bản sao block

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Chạy lại task bị mất ở worker còn sống và đọc bản sao block

**Giải thích:** Cụm dùng hai cơ chế bổ trợ. Dữ liệu có bản sao để đọc lại, còn tác vụ tính toán có thể được lập lịch lại.

</details>

## L03

**HDFS**

### Câu L03-01

Kiến thức nền · Nguồn slide L03, tr. 9, 12–13 · Chuyển thể từ [CS101 câu 16, tr. 4](course-docs/README.md#cs101)

Ai gửi heartbeat định kỳ để báo rằng DataNode vẫn hoạt động?

- A. Client ghi gửi cho NameNode thay DataNode
- B. NameNode gửi cho từng DataNode để nhận block
- C. NameNode dự phòng gửi cho client thay DataNode
- D. DataNode gửi cho NameNode

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. DataNode gửi cho NameNode

**Giải thích:** DataNode chủ động gửi heartbeat. NameNode dùng thông tin đó để theo dõi trạng thái của các DataNode.

</details>

### Câu L03-02

Kiến thức nền · Nguồn slide L03, tr. 15–16 · Chuyển thể từ [SCAN câu 3, tr. 1](course-docs/README.md#scan)

Rack awareness dựa trực tiếp vào thông tin nào?

- A. Ánh xạ tên tệp với quyền truy cập UNIX
- B. Ánh xạ DataNode với rack mà nó thuộc về
- C. Ánh xạ DataNode với số reducer còn rảnh
- D. Ánh xạ tên block với khóa của một truy vấn SQL

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Ánh xạ DataNode với rack mà nó thuộc về

**Giải thích:** Biết vị trí rack giúp NameNode bố trí bản sao theo miền lỗi thay vì chỉ chọn các máy khác nhau trong cùng rack.

</details>

### Câu L03-03

Kiến thức nền · Nguồn slide L03, tr. 9

Secondary NameNode trong mô hình HDFS cổ điển đảm nhiệm việc gì?

- A. Nhận dữ liệu tệp từ client thay DataNode
- B. Duy trì một bản sao của mọi block đầu vào
- C. Hợp nhất FsImage và EditLog để tạo checkpoint
- D. Tự chuyển thành Active NameNode khi NameNode lỗi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Hợp nhất FsImage và EditLog để tạo checkpoint

**Giải thích:** Checkpoint giúp quản lý ảnh namespace và nhật ký thay đổi. Vai trò này khác với Standby NameNode trong cấu hình HA.

</details>

### Câu L03-04

Áp dụng · Nguồn slide L03, tr. 18 · Chuyển thể từ [CS101 câu 25, tr. 6](course-docs/README.md#cs101)

Một client cần đọc tệp HDFS. Trình tự nào mô tả đúng đường đọc?

- A. Hỏi NameNode vị trí block, rồi đọc dữ liệu từ DataNode
- B. Yêu cầu NameNode đọc và chuyển tiếp toàn bộ byte về client
- C. Hỏi DataNode quản lý namespace, rồi đọc byte từ NameNode
- D. Lấy tất cả block từ YARN mà không hỏi vị trí

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Hỏi NameNode vị trí block, rồi đọc dữ liệu từ DataNode

**Giải thích:** NameNode trả metadata vị trí block. Dữ liệu thực đi từ DataNode đến client.

</details>

### Câu L03-05

Áp dụng · Nguồn slide L03, tr. 14–15

Tệp 260 MiB được chia block 128 MiB, replication factor bằng 3. Khi đủ bản sao, có bao nhiêu bản sao block trên cụm?

- A. 3
- B. 9
- C. 6
- D. 12

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 9

**Giải thích:** Tệp có ba block logic, gồm hai block 128 MiB và một block 4 MiB. Mỗi block có ba bản sao.

</details>

### Câu L03-06

Áp dụng · Nguồn slide L03, tr. 28–29, 32

Bảng nhật ký có nhiều cột nhưng truy vấn thường chỉ đọc thời gian và mã trạm. Định dạng nào phù hợp nhất với mẫu đọc này?

- A. Parquet, lưu theo cột
- B. JSON Lines, một đối tượng mỗi dòng
- C. Avro, lưu theo từng bản ghi
- D. CSV, đọc dạng văn bản theo dòng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Parquet, lưu theo cột

**Giải thích:** Định dạng cột như Parquet cho phép hệ thống truy vấn đọc các cột cần thiết thay vì giải mã toàn bộ bản ghi.

</details>

### Câu L03-07

Tình huống · Nguồn slide L03, tr. 15–16

Cụm đặt mọi bản sao của một block trên các máy khác nhau nhưng cùng một rack. Rủi ro nào vẫn còn cao?

- A. Tệp không thể đọc tuần tự ngay cả khi mọi máy khỏe
- B. Client không thể xác định tệp có bao nhiêu block
- C. Chỉ một máy hỏng sẽ luôn làm mất tất cả bản sao
- D. Một sự cố chung của rack có thể làm mọi bản sao cùng mất khả dụng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Một sự cố chung của rack có thể làm mọi bản sao cùng mất khả dụng

**Giải thích:** Nhiều máy trong cùng rack có thể cùng mất kết nối hoặc nguồn điện. Rack awareness dùng vị trí rack để giảm rủi ro cùng miền lỗi.

</details>

### Câu L03-08

Tình huống · Nguồn slide L03, tr. 18–19

Khi ghi một block vào pipeline có ba DataNode, cơ chế nào tránh việc client gửi cùng block riêng lẻ ba lần?

- A. Client đợi cả ba DataNode xác nhận metadata rồi gửi riêng toàn bộ block cho từng máy
- B. Client ghi cả block vào NameNode, NameNode đọc lại để phát từng bản sao
- C. Client truyền vào DataNode đầu, các DataNode chuyển tiếp và ACK đi ngược chuỗi
- D. Mỗi DataNode tự kéo một phần block từ client và giữ duy nhất phần đó

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Client truyền vào DataNode đầu, các DataNode chuyển tiếp và ACK đi ngược chuỗi

**Giải thích:** Client gửi dữ liệu vào đầu pipeline. Dữ liệu được chuyển tiếp đến các DataNode kế tiếp, còn xác nhận đi ngược về client.

</details>

## L04

**Data Lakehouse và Iceberg**

### Câu L04-01

Kiến thức nền · Nguồn slide L04, tr. 6–7, 11

Lakehouse kết hợp hai lợi ích nào?

- A. Lưu trữ linh hoạt kiểu data lake và quản lý bảng tin cậy kiểu warehouse
- B. Thực thi mọi truy vấn trong RAM và lưu toàn bộ dữ liệu ở một máy
- C. Quản lý topic Kafka và tránh dùng metadata bảng
- D. Các khóa giao dịch của OLTP và chỉ mục đồ thị bắt buộc

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Lưu trữ linh hoạt kiểu data lake và quản lý bảng tin cậy kiểu warehouse

**Giải thích:** Lakehouse giữ dữ liệu trên tầng lưu trữ linh hoạt và bổ sung các đặc tính bảng như giao dịch, schema và phiên bản.

</details>

### Câu L04-02

Kiến thức nền · Nguồn slide L04, tr. 12, 14

Trong Iceberg, snapshot và manifest dùng để làm gì?

- A. Đồng bộ thời gian hệ thống giữa các engine
- B. Chuyển tất cả bản ghi sang RAM của engine
- C. Chứa toàn bộ bản ghi thay cho tệp dữ liệu
- D. Xác định trạng thái bảng và các tệp dữ liệu thuộc trạng thái đó

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Xác định trạng thái bảng và các tệp dữ liệu thuộc trạng thái đó

**Giải thích:** Snapshot mô tả một trạng thái của bảng. Cấu trúc manifest giúp xác định tập tệp mà lần đọc ở trạng thái đó cần xét.

</details>

### Câu L04-03

Kiến thức nền · Nguồn slide L04, tr. 15

Hidden partitioning có lợi gì cho người viết truy vấn?

- A. Chỉ có thể lọc theo tên thư mục do engine sinh ra
- B. Có thể lọc theo cột dữ liệu, engine suy ra điều kiện partition khi áp dụng được
- C. Phải tính và viết thủ công đường dẫn của từng partition
- D. Loại bỏ hoàn toàn nhu cầu chọn cách phân vùng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Có thể lọc theo cột dữ liệu, engine suy ra điều kiện partition khi áp dụng được

**Giải thích:** Bảng quản lý phép biến đổi partition. Người dùng có thể viết bộ lọc trên cột gốc thay vì phải tự lặp lại logic tạo partition.

</details>

### Câu L04-04

Áp dụng · Nguồn slide L04, tr. 17

Kết quả báo cáo thay đổi sau một commit. Muốn đối chiếu bảng đúng theo phiên bản trước commit, nên dùng tính năng nào?

- A. Time travel đến snapshot trước commit
- B. Tạo thêm một partition theo thời gian hiện tại
- C. Chạy lại truy vấn trên snapshot mới nhất bằng nhiều worker hơn
- D. Tắt bộ nhớ đệm của truy vấn rồi đọc lại snapshot mới nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Time travel đến snapshot trước commit

**Giải thích:** Time travel cho phép truy vấn trạng thái cũ nếu snapshot và các tệp liên quan vẫn được giữ lại.

</details>

### Câu L04-05

Áp dụng · Nguồn slide L04, tr. 16

Bảng đang chia partition theo tháng, dữ liệu mới cần chia theo ngày. Tính năng nào cho phép giữ tệp cũ và áp dụng layout mới cho ghi mới?

- A. Schema evolution để đổi kiểu cột
- B. Partition evolution
- C. Time travel đến phiên bản mới nhất
- D. Compaction để chỉ gộp tệp nhỏ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Partition evolution

**Giải thích:** Iceberg lưu đặc tả phân vùng trong metadata và có thể dùng nhiều đặc tả cho các tệp khác nhau của một bảng.

</details>

### Câu L04-06

Áp dụng · Nguồn slide L04, tr. 20

Bản ghi nguồn cần chuẩn hóa đơn vị và loại trùng trước khi tính tổng ngày. Nên giao làm sạch và chống trùng cho lớp nào?

- A. Gold
- B. Lớp dashboard
- C. Silver
- D. Bronze

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Silver

**Giải thích:** Bronze giữ bản ghi gần nguồn. Silver làm sạch và chuẩn hóa để Gold có thể tổng hợp từ dữ liệu đáng tin cậy.

</details>

### Câu L04-07

Tình huống · Nguồn slide L04, tr. 14, 17

Một lần ghi tạo xong vài tệp dữ liệu nhưng thất bại trước khi cập nhật snapshot của bảng. Truy vấn Iceberg đã ghim snapshot trước đó sẽ thấy gì?

- A. Tất cả tệp mới vì engine tự liệt kê toàn bộ thư mục
- B. Một nửa số bản ghi mới, theo số tệp đã được ghi
- C. Tập tệp đã thuộc snapshot trước đó, không gồm các tệp chưa commit
- D. Chỉ các tệp mới vì snapshot tự tiến theo đường dẫn lưu trữ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tập tệp đã thuộc snapshot trước đó, không gồm các tệp chưa commit

**Giải thích:** Truy vấn Iceberg đọc theo metadata snapshot. Tệp mới chưa được commit không trở thành dữ liệu của snapshot mà truy vấn đang đọc.

</details>

### Câu L04-08

Tình huống · Nguồn slide L04, tr. 12, 14–15

Spark ghi một bảng Iceberg, nhóm BI đọc qua engine tương thích. Để hai engine nhận cùng trạng thái bảng đã commit, nên cấu hình thế nào?

- A. Sao chép tên cột sang cấu hình BI rồi đọc tệp mới nhất theo tên
- B. Dùng hai catalog độc lập cùng tên bảng và tự liệt kê tệp Parquet
- C. Chia sẻ bucket nhưng đọc bằng wildcard qua mọi thư mục
- D. Cùng trỏ vào bảng và metadata Iceberg qua catalog tương thích

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Cùng trỏ vào bảng và metadata Iceberg qua catalog tương thích

**Giải thích:** Tệp dữ liệu chỉ là một phần của bảng. Catalog và metadata chung giúp các engine đọc nhất quán theo các snapshot đã commit.

</details>

## L05

**NoSQL và CAP**

### Câu L05-01

Kiến thức nền · Nguồn slide L05, tr. 19, 21–22 · Chuyển thể từ [CS101 câu 30, tr. 7](course-docs/README.md#cs101)

Đặc điểm chính của mô hình key-value là gì?

- A. Dùng khóa để tra một giá trị liên kết với khóa đó
- B. Duyệt cạnh để tìm các đỉnh liên thông
- C. Thực hiện truy vấn bắt buộc qua nhiều bảng chuẩn hóa
- D. Lưu ô theo hàng, họ cột và dấu thời gian

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Dùng khóa để tra một giá trị liên kết với khóa đó

**Giải thích:** Mô hình key-value tập trung vào các thao tác như get và put theo khóa. Một giá trị có thể được xem như một đơn vị truy xuất.

</details>

### Câu L05-02

Kiến thức nền · Nguồn slide L05, tr. 33–36 · Chuyển thể từ [CS101 câu 33, tr. 8](course-docs/README.md#cs101)

Document store hỗ trợ trực tiếp dạng dữ liệu nào?

- A. Mỗi giá trị chỉ được chứa một số nguyên
- B. Chỉ các cạnh có cùng kiểu giữa hai đỉnh
- C. Tài liệu có trường, mảng và tài liệu con lồng nhau
- D. Chỉ các bảng có số cột cố định và khóa ngoại

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tài liệu có trường, mảng và tài liệu con lồng nhau

**Giải thích:** Document store như MongoDB lưu tài liệu có cấu trúc lồng nhau, phù hợp khi các phần dữ liệu liên quan thường được đọc cùng nhau.

</details>

### Câu L05-03

Kiến thức nền · Nguồn slide L05, tr. 42–44 · Chuyển thể từ [CS101 câu 36, tr. 8–10](course-docs/README.md#cs101)

Khi mạng phân vùng, CAP nói gì về hai bảo đảm consistency và availability theo định nghĩa của định lý?

- A. Mọi hệ thống đều buộc phải ưu tiên consistency
- B. Không thể đồng thời bảo đảm cả hai trong mọi trường hợp
- C. Mọi hệ thống đều buộc phải ưu tiên availability
- D. Có thể bảo đảm cả hai bằng cách thêm bản sao ở mỗi bên

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Không thể đồng thời bảo đảm cả hai trong mọi trường hợp

**Giải thích:** Hai phía bị cô lập không thể đồng bộ trạng thái. Muốn giữ nhất quán mạnh có thể phải từ chối hoặc trì hoãn yêu cầu ở một phía.

</details>

### Câu L05-04

Áp dụng · Nguồn slide L05, tr. 26–28

Cần lưu dữ liệu thưa, mỗi thực thể có các cột khác nhau và thường đọc theo khóa hàng. Mô hình nào khớp nhất?

- A. Đồ thị thuộc tính
- B. Column-family
- C. Kho tệp tuần tự
- D. Chỉ mục vector

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Column-family

**Giải thích:** Column-family cho phép các hàng có tập cột khác nhau. Khóa hàng và họ cột tổ chức truy cập các ô thưa.

</details>

### Câu L05-05

Áp dụng · Nguồn slide L05, tr. 29–32

Yêu cầu phổ biến nhất là tìm chuỗi quan hệ bạn của bạn qua nhiều bước. Chọn mô hình nào để biểu diễn trực tiếp quan hệ này?

- A. Kho key-value chỉ hỗ trợ get theo khóa
- B. Kho cột với truy vấn chỉ theo khóa hàng
- C. Kho tài liệu lưu từng hồ sơ độc lập
- D. Cơ sở dữ liệu đồ thị

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Cơ sở dữ liệu đồ thị

**Giải thích:** Các đỉnh và cạnh biểu diễn người và quan hệ. Truy vấn nhiều bước trở thành phép duyệt đồ thị.

</details>

### Câu L05-06

Áp dụng · Nguồn slide L05, tr. 52–54

Một replica trả kết quả cũ ngay sau cập nhật, nhưng các bản sao hội tụ nếu không có ghi mới. Đây là gì?

- A. Snapshot cũ được ghim vĩnh viễn
- B. Read-your-own-writes
- C. Eventual consistency
- D. Khóa độc quyền trên toàn bộ cụm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Eventual consistency

**Giải thích:** Eventual consistency cho phép độ trễ lan truyền. Điều kiện hội tụ là không còn cập nhật mới và hệ thống có thể đồng bộ.

</details>

### Câu L05-07

Tình huống · Nguồn slide L05, tr. 44–45

Hai replica mất liên lạc. Hệ thống vẫn cho cả hai bên đọc và ghi, sau đó hòa giải giá trị. Đánh đổi chính trong thời gian phân vùng là gì?

- A. Hy sinh nhất quán mạnh giữa hai bên để tiếp tục phục vụ
- B. Tăng nhất quán mạnh nhờ mỗi bên xử lý nhanh hơn
- C. Hy sinh availability vì mọi yêu cầu bị từ chối
- D. Loại bỏ phân vùng mạng vì các bản sao đều ghi được

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Hy sinh nhất quán mạnh giữa hai bên để tiếp tục phục vụ

**Giải thích:** Mỗi phía có thể chấp nhận một phiên bản mà phía kia chưa biết. Dữ liệu cần hòa giải sau khi kết nối được phục hồi.

</details>

### Câu L05-08

Tình huống · Nguồn slide L05, tr. 54–55

Một người dùng cập nhật hồ sơ rồi tải lại từ replica chưa bắt kịp. Bảo đảm nào cần bổ sung để người đó thấy lần ghi của chính mình?

- A. Chia shard theo thời gian truy cập
- B. Chỉ cam kết eventual consistency
- C. Atomicity của từng lần ghi cục bộ
- D. Read-your-own-writes

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Read-your-own-writes

**Giải thích:** Read-your-own-writes bảo đảm lần đọc sau trong phạm vi phiên hoặc client thấy ghi của chính nó. Hội tụ về sau không đủ cho yêu cầu này.

</details>

## L06

**Dynamo và DynamoDB**

### Câu L06-01

Kiến thức nền · Nguồn slide L06, tr. 13–16

Consistent hashing trong thiết kế Dynamo giảm chi phí nào khi thêm nút vào vòng băm?

- A. Số lần đọc cần cho mọi cấu hình quorum
- B. Số byte của mỗi bản ghi trước khi nén
- C. Lượng khóa phải chuyển vị trí
- D. Số bản sao vật lý trên mọi khóa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Lượng khóa phải chuyển vị trí

**Giải thích:** Khi thành viên thay đổi, các dải khóa liên quan được chuyển cho nút mới. Cách này tránh phân phối lại hầu hết các khóa.

</details>

### Câu L06-02

Kiến thức nền · Nguồn slide L06, tr. 19–21 · Chuyển thể từ [CS101 câu 28, tr. 7](course-docs/README.md#cs101)

Trong mô hình quorum với cùng tập N replica cố định, bất đẳng thức nào buộc tập đọc và tập ghi giao nhau?

- A. R × W > N
- B. R + W > N
- C. R + W = N
- D. R + W < N

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. R + W > N

**Giải thích:** Nếu R + W lớn hơn số replica, hai tập không thể rời nhau. Điều kiện này chỉ nói về giao nhau trong mô hình đã nêu.

</details>

### Câu L06-03

Kiến thức nền · Nguồn slide L06, tr. 29–31

Vector clock giúp nhận biết điều gì về hai phiên bản cùng khóa?

- A. Khoảng cách vật lý giữa các replica
- B. Số bản sao đã hết hạn lưu trữ
- C. Mã băm của toàn bộ bảng
- D. Quan hệ xảy ra trước hoặc khả năng hai cập nhật đồng thời

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Quan hệ xảy ra trước hoặc khả năng hai cập nhật đồng thời

**Giải thích:** Vector clock theo dõi tiến trình của từng thành phần. Hai vector không cái nào chi phối cái kia có thể biểu thị các cập nhật đồng thời.

</details>

### Câu L06-04

Áp dụng · Nguồn slide L06, tr. 19–21

Cho N = 5 và R = 2. Giá trị W nhỏ nhất để mọi tập đọc và ghi đều giao nhau là bao nhiêu?

- A. 3
- B. 4
- C. 5
- D. 2

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 4

**Giải thích:** Cần 2 + W > 5 nên W tối thiểu là 4. Với W = 3, hai tập vẫn có thể rời nhau.

</details>

### Câu L06-05

Áp dụng · Nguồn slide L06, tr. 16

Các máy trong cụm có năng lực khác nhau. Cách dùng virtual node nào giúp chia tải theo năng lực?

- A. Cấp toàn bộ khóa lớn cho máy vừa khởi động
- B. Đặt mọi virtual node của tất cả máy vào cùng một điểm băm
- C. Giảm số virtual node của máy mạnh để tăng số khóa máy nhận
- D. Cấp nhiều vị trí trên vòng hơn cho máy mạnh hơn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Cấp nhiều vị trí trên vòng hơn cho máy mạnh hơn

**Giải thích:** Một máy vật lý có thể giữ nhiều virtual node. Điều chỉnh số vị trí giúp phân bổ dải khóa phù hợp hơn với năng lực.

</details>

### Câu L06-06

Áp dụng · Nguồn slide L06, tr. 26–27

Hai replica muốn tìm phần dữ liệu lệch trước khi truyền bản ghi sửa. Nên làm gì với Merkle tree?

- A. So sánh hash từ gốc xuống các nhánh khác nhau
- B. So sánh thứ tự vật lý của mọi tệp cục bộ
- C. Gửi toàn bộ bản ghi rồi mới băm để kiểm tra
- D. So sánh duy nhất số dòng của hai replica

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. So sánh hash từ gốc xuống các nhánh khác nhau

**Giải thích:** Hash giống nhau cho phép bỏ qua một nhánh, còn hash khác nhau chỉ ra khu vực cần kiểm tra sâu hơn.

</details>

### Câu L06-07

Tình huống · Nguồn slide L06, tr. 24–25

Replica ưu tiên tạm thời mất kết nối. Một nút thay thế giữ bản ghi với thông tin đích và bàn giao lại khi replica phục hồi. Đây là cơ chế nào?

- A. Read repair bằng cách giảm R về 0
- B. Vector clock dùng để thay đổi vị trí nút trên vòng băm
- C. Hinted handoff đi cùng sloppy quorum
- D. Partition evolution đi cùng compaction

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Hinted handoff đi cùng sloppy quorum

**Giải thích:** Sloppy quorum tìm nút còn truy cập được để nhận ghi. Hint ghi lại đích cần nhận dữ liệu khi nút đó quay lại.

</details>

### Câu L06-08

Tình huống · Nguồn slide L06, tr. 29–31

Hai bản của một khóa có vector theo thứ tự nút A, B là (2, 1) và (1, 2). Nên suy ra gì?

- A. Không bản nào chi phối bản kia, cần xử lý như hai cập nhật đồng thời
- B. Bản (1, 2) luôn mới hơn vì phần tử cuối lớn hơn
- C. Hai bản nhất thiết có nội dung giống nhau vì tổng bằng nhau
- D. Bản (2, 1) luôn mới hơn vì phần tử đầu lớn hơn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Không bản nào chi phối bản kia, cần xử lý như hai cập nhật đồng thời

**Giải thích:** So sánh từng thành phần. Mỗi vector lớn hơn vector còn lại đúng ở một thành phần nên không suy được thứ tự nhân quả.

</details>

## L07

**Presto và Trino**

### Câu L07-01

Kiến thức nền · Nguồn slide L07, tr. 8–9, 15 · Chuyển thể từ [CS101 câu 31, tr. 7–8](course-docs/README.md#cs101)

Presto/Trino đảm nhiệm vai trò nào trong một hệ thống phân tích?

- A. Hệ quản trị duy nhất phải nhập mọi bảng về đĩa riêng
- B. Broker trao đổi sự kiện và quản lý offset
- C. Engine SQL phân tán đọc từ các nguồn qua connector
- D. Kho lưu trữ đối tượng giữ dữ liệu bảng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Engine SQL phân tán đọc từ các nguồn qua connector

**Giải thích:** Trino thực thi truy vấn. Connector giúp nó đọc từ các hệ thống lưu trữ và cơ sở dữ liệu khác nhau.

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

</details>

### Câu L07-06

Áp dụng · Nguồn slide L07, tr. 24–25, 31 · Chuyển thể từ [CS101 câu 32, tr. 8](course-docs/README.md#cs101)

Trong mô hình pipelined của bài giảng, stage sau có thể làm gì khi stage trước mới tạo một phần đầu ra?

- A. Thay thế toàn bộ task của stage trước
- B. Bắt đầu xử lý dữ liệu đã có theo pipeline
- C. Phải đợi stage trước ghi xong mọi đầu ra ra đĩa
- D. Sửa SQL gốc để bỏ kế hoạch đã lập

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Bắt đầu xử lý dữ liệu đã có theo pipeline

**Giải thích:** Pipeline cho phép stage tiêu thụ đầu ra khi dữ liệu tới, thay vì áp đặt một hàng rào vật hóa toàn bộ giữa mọi stage.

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

</details>

## L08

**Apache Kafka**

### Câu L08-01

Kiến thức nền · Nguồn slide L08, tr. 15–16, 21 · Chuyển thể từ [CS101 câu 24, tr. 6](course-docs/README.md#cs101)

Kafka bảo đảm thứ tự của các bản ghi theo phạm vi nào?

- A. Trong từng partition của topic
- B. Toàn bộ broker chứa nhiều topic
- C. Theo thời gian hệ thống của mọi producer
- D. Toàn bộ topic bất kể partition

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Trong từng partition của topic

**Giải thích:** Offset chỉ định thứ tự trong một partition. Không có một offset chung để suy ra thứ tự của tất cả partition.

</details>

### Câu L08-02

Kiến thức nền · Nguồn slide L08, tr. 18–19

ISR của một partition là gì?

- A. Nhóm producer có cùng khóa partition
- B. Nhóm replica đang theo kịp leader theo tiêu chí Kafka
- C. Số partition còn trống trong một topic
- D. Nhóm consumer đã commit offset gần nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Nhóm replica đang theo kịp leader theo tiêu chí Kafka

**Giải thích:** ISR là in-sync replicas. Các replica theo kịp leader làm cơ sở cho cơ chế sao chép và bảo đảm ghi.

</details>

### Câu L08-03

Kiến thức nền · Nguồn slide L08, tr. 30–32

Committed offset của consumer group giúp làm gì?

- A. Đặt lại offset của tất cả group khác
- B. Đổi khóa partition của bản ghi đã ghi
- C. Xóa bản ghi đã đọc khỏi log
- D. Ghi nhớ vị trí đọc để group có thể tiếp tục

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Ghi nhớ vị trí đọc để group có thể tiếp tục

**Giải thích:** Mỗi group giữ vị trí đọc riêng. Commit offset lưu tiến độ cho lần khởi động hoặc phân công lại tiếp theo.

</details>

### Câu L08-04

Áp dụng · Nguồn slide L08, tr. 31–34 · Chuyển thể từ [CS101 câu 29, tr. 7](course-docs/README.md#cs101)

Một group thông thường có 5 consumer và chỉ đọc một topic có 3 partition. Tối đa bao nhiêu consumer được giao partition cùng lúc?

- A. 5
- B. 15
- C. 3
- D. 2

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 3

**Giải thích:** Trong cùng group, mỗi partition được giao cho tối đa một consumer tại một thời điểm. Với ba partition, ít nhất hai consumer sẽ rảnh.

</details>

### Câu L08-05

Áp dụng · Nguồn slide L08, tr. 22, 28

Group A đã đọc xong bản ghi. Group B bắt đầu từ offset cũ còn trong thời gian lưu giữ. Group B có thể làm gì?

- A. Đọc lại bản ghi độc lập với group A
- B. Chỉ có thể đọc bản ghi nếu cùng group ID với A
- C. Phải chờ producer gửi lại bản ghi
- D. Chỉ đọc được nếu A chưa commit offset

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Đọc lại bản ghi độc lập với group A

**Giải thích:** Tiêu thụ không trực tiếp xóa bản ghi khỏi log. Group B có vị trí đọc riêng và có thể đọc dữ liệu được giữ lại.

</details>

### Câu L08-06

Áp dụng · Nguồn slide L08, tr. 26, 37

Mọi thay đổi trạng thái của cùng một đơn hàng cần vào cùng partition trong cấu hình phân vùng ổn định. Producer nên dùng khóa nào?

- A. Số lượng mặt hàng của từng sự kiện
- B. Thời điểm gửi chính xác của từng sự kiện
- C. Mã ngẫu nhiên cho từng sự kiện
- D. Mã đơn hàng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Mã đơn hàng

**Giải thích:** Partitioner theo khóa đưa các sự kiện có cùng mã đơn hàng vào cùng partition khi cấu hình ổn định, giúp giữ thứ tự theo đơn hàng.

</details>

### Câu L08-07

Tình huống · Nguồn slide L08, tr. 35–36

Consumer ghi xuống cơ sở dữ liệu rồi bị dừng trước khi commit offset. Sau khi chạy lại có thể gặp gì và nên xử lý thế nào?

- A. Kafka tự hủy ghi đã hoàn thành trong mọi cơ sở dữ liệu
- B. Bản ghi có thể được đọc lại, nên ghi đích có tính idempotent
- C. Bản ghi chắc chắn mất, nên commit sớm hơn mà không cần kiểm tra kết quả ghi
- D. Tăng số broker bảo đảm đích không ghi trùng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Bản ghi có thể được đọc lại, nên ghi đích có tính idempotent

**Giải thích:** Lỗi giữa ghi và commit tạo khe hở cho xử lý lại. Ghi idempotent theo định danh sự kiện giúp lần xử lý lại không nhân đôi hiệu ứng.

</details>

### Câu L08-08

Tình huống · Nguồn slide L08, tr. 27, 36

Producer đặt `acks=all`. Nhóm kết luận mọi cập nhật ở cơ sở dữ liệu bên ngoài sẽ xảy ra đúng một lần. Kết luận nào phù hợp?

- A. Đúng nếu topic có ít nhất hai partition, bất kể cách ghi đích
- B. Đúng nếu consumer dùng cùng client ID với producer
- C. Chưa đủ, cần cơ chế commit hoặc chống lặp ở phía xử lý và sink
- D. Đúng, vì ACK đã bao gồm giao dịch của mọi sink

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Chưa đủ, cần cơ chế commit hoặc chống lặp ở phía xử lý và sink

**Giải thích:** ACK mô tả xác nhận ghi vào Kafka. Tính đúng một lần xuyên suốt còn phụ thuộc cách consumer ghi và phục hồi tại hệ thống đích.

</details>

## L09

**Kiến trúc Lambda và Kappa**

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

</details>

## L10

**Spark Batch**

### Câu L10-01

Kiến thức nền · Nguồn slide L10, tr. 15

RDD trong Spark là gì?

- A. Một tiến trình riêng chạy truy vấn SQL
- B. Một bảng bắt buộc phải được lưu bền trong Hive
- C. Một kiểu file chỉ đọc được từ HDFS
- D. Tập dữ liệu phân tán, bất biến và chia thành các partition

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Tập dữ liệu phân tán, bất biến và chia thành các partition

**Giải thích:** RDD là một đơn vị trừu tượng cho dữ liệu chia partition. Spark có thể dùng lineage để tính lại phần bị mất.

</details>

### Câu L10-02

Kiến thức nền · Nguồn slide L10, tr. 17–19

Cặp nào lần lượt là transformation và action trên RDD?

- A. filter và collect
- B. collect và filter
- C. count và map
- D. take và flatMap

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. filter và collect

**Giải thích:** filter mô tả một RDD mới và được thực thi lười. collect yêu cầu kết quả nên kích hoạt thực thi.

</details>

### Câu L10-03

Kiến thức nền · Nguồn slide L10, tr. 12

Driver và executor có vai trò tương ứng nào?

- A. Driver giữ mọi block, executor thay NameNode phân vùng HDFS
- B. Driver chỉ chạy task, executor lập kế hoạch toàn bộ ứng dụng
- C. Driver điều phối job, executor chạy task
- D. Driver cấp phát partition Kafka, executor tạo topic

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Driver điều phối job, executor chạy task

**Giải thích:** Driver điều phối ứng dụng Spark. Executor chạy các task được giao trên cụm.

</details>

### Câu L10-04

Áp dụng · Nguồn slide L10, tr. 17–20 · Chuyển thể từ [CS101 câu 15, tr. 4](course-docs/README.md#cs101)

Muốn biến mỗi dòng chứa nhiều từ ngăn bằng tab thành chuỗi các từ riêng trong một RDD. Chọn phép biến đổi nào?

- A. flatMap với hàm tách theo tab
- B. filter giữ dòng có tab
- C. collect rồi trả nguyên các dòng
- D. map với hàm tách theo tab nhưng giữ mỗi danh sách là một phần tử

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. flatMap với hàm tách theo tab

**Giải thích:** flatMap vừa tách từng dòng, vừa trải các phần tử con thành một luồng phần tử. map với cùng hàm giữ danh sách từ trong từng phần tử.

</details>

### Câu L10-05

Áp dụng · Nguồn slide L10, tr. 23, 27–28

Pipeline `map → filter → reduceByKey` phải chuyển các khóa trùng về chung partition. Ranh giới stage do bước nào tạo?

- A. filter
- B. reduceByKey
- C. Không bước nào
- D. map

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. reduceByKey

**Giải thích:** Khi cần đổi phân vùng theo khóa, reduceByKey là wide dependency có shuffle. Hai phép trước thường có thể chạy chung stage.

</details>

### Câu L10-06

Áp dụng · Nguồn slide L10, tr. 31, 33–36 · Chuyển thể từ [CS101 câu 39, tr. 11–12](course-docs/README.md#cs101)

Đã có DataFrame `df` với một bản ghi chuyến bay mỗi dòng. Muốn đếm tổng số chuyến bay, gọi thao tác nào?

- A. df.printSchema()
- B. df.select("flight_id")
- C. df.createOrReplaceTempView("flights")
- D. df.count()

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. df.count()

**Giải thích:** count là action trả số dòng. Các lệnh xem schema, chiếu cột hoặc đăng ký view không trả tổng số dòng.

</details>

### Câu L10-07

Tình huống · Nguồn slide L10, tr. 24, 26

Chi phí tính một RDD cao và ba action liên tiếp dùng lại cùng một RDD. Giải pháp nào giảm tính lại khi đủ bộ nhớ hoặc dung lượng lưu cache?

- A. collect toàn bộ dữ liệu về driver trước mọi action
- B. Đổi mọi action sang map để tính kết quả ngay
- C. Cache hoặc persist RDD và giữ nó qua các action
- D. Gọi repartition độc lập trước từng action để bỏ lineage

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Cache hoặc persist RDD và giữ nó qua các action

**Giải thích:** Sau khi action đầu vật hóa các partition được cache, action sau có thể đọc lại chúng. Cache không thay thế nguồn hoặc lineage cho phần bị mất.

</details>

### Câu L10-08

Tình huống · Nguồn slide L10, tr. 25–26

Một executor mất làm mất một partition chưa được lưu bền. Nếu đầu vào và lineage vẫn khả dụng, Spark có thể làm gì?

- A. Bỏ partition và trả kết quả thiếu như thể đã thành công
- B. Tính lại partition từ các bước và phụ thuộc của nó
- C. Bắt buộc chạy lại toàn bộ ứng dụng từ đầu trong mọi trường hợp
- D. Dùng một partition khác thay thế dù chứa bản ghi khác

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Tính lại partition từ các bước và phụ thuộc của nó

**Giải thích:** Lineage mô tả cách tạo dữ liệu. Spark lên lịch lại phần công việc cần thiết để khôi phục partition và các phụ thuộc bị mất.

</details>

## L11

**Spark Structured Streaming**

### Câu L11-01

Kiến thức nền · Nguồn slide L11, tr. 7–8 · Chuyển thể từ [CS101 câu 1, tr. 2](course-docs/README.md#cs101)

Trong Spark Streaming kiểu DStream, micro-batch được biểu diễn bằng gì?

- A. Một executor riêng cho từng dòng
- B. Một RDD trong chuỗi RDD theo thời gian
- C. Một snapshot bảng Iceberg
- D. Một DataFrame duy nhất cho toàn bộ lịch sử

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Một RDD trong chuỗi RDD theo thời gian

**Giải thích:** DStream là chuỗi RDD theo batch. Structured Streaming dùng mô hình truy vấn gia tăng trên bảng logic.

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

</details>

## L12

**Apache Flink Internals**

### Câu L12-01

Kiến thức nền · Nguồn slide L12, tr. 10, 13–14, 19–20

Biểu diễn nào mô tả topology xử lý logic của job Flink trước khi lập lịch các subtask vật lý?

- A. StreamGraph
- B. Checkpoint
- C. ExecutionGraph
- D. Watermark

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. StreamGraph

**Giải thích:** StreamGraph biểu diễn các phép biến đổi và kết nối logic. ExecutionGraph triển khai cách thực thi với các subtask.

</details>

### Câu L12-02

Kiến thức nền · Nguồn slide L12, tr. 23, 27

Keyed state được tổ chức theo đơn vị nào?

- A. Theo toàn bộ cluster dùng một bản sao chung
- B. Theo mọi bản ghi đọc cùng một lần từ sink
- C. Theo key trong luồng đã keyBy
- D. Theo tên máy nhận yêu cầu HTTP gần nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Theo key trong luồng đã keyBy

**Giải thích:** keyBy phân phối các bản ghi cùng key về cùng nhóm xử lý. Toán tử có thể đọc và cập nhật trạng thái của key đang xử lý.

</details>

### Câu L12-03

Kiến thức nền · Nguồn slide L12, tr. 28–29, 39

Checkpoint và savepoint có mục đích điển hình nào?

- A. Checkpoint chỉ phục vụ nâng cấp thủ công, savepoint chỉ tự xóa sau mỗi bản ghi
- B. Cả hai chỉ lưu cấu hình topic, không liên quan trạng thái job
- C. Cả hai chỉ lưu số lượng worker hiện có
- D. Checkpoint phục vụ phục hồi tự động, savepoint phục vụ thao tác vận hành theo chủ đích

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Checkpoint phục vụ phục hồi tự động, savepoint phục vụ thao tác vận hành theo chủ đích

**Giải thích:** Cả hai có thể chứa ảnh trạng thái, nhưng savepoint thường được tạo có chủ đích để dừng, nâng cấp hoặc di chuyển job.

</details>

### Câu L12-04

Áp dụng · Nguồn slide L12, tr. 15–17

Hai toán tử có cùng parallelism, nối bằng forward và thỏa các điều kiện chaining. Gộp chúng giúp giảm gì?

- A. Chi phí chuyển bản ghi qua ranh giới task và tuần tự hóa trong trường hợp phù hợp
- B. Mọi yêu cầu lưu trạng thái của job
- C. Số toán tử logic bắt buộc trong truy vấn nguồn
- D. Số key cần xử lý trong dữ liệu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Chi phí chuyển bản ghi qua ranh giới task và tuần tự hóa trong trường hợp phù hợp

**Giải thích:** Chaining đưa các toán tử tương thích vào cùng task. Việc truyền dữ liệu có thể diễn ra cục bộ thay cho một ranh giới thực thi riêng.

</details>

### Câu L12-05

Áp dụng · Nguồn slide L12, tr. 17–18, 27

Cần cộng doanh thu theo mã cửa hàng để các bản ghi cùng cửa hàng cập nhật cùng trạng thái. Đặt phép nào trước phép cộng có trạng thái?

- A. keyBy theo timestamp gửi thay vì mã cửa hàng
- B. keyBy theo mã cửa hàng
- C. broadcast mọi bản ghi rồi cộng ở từng worker độc lập
- D. forward theo thứ tự đọc ngẫu nhiên

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. keyBy theo mã cửa hàng

**Giải thích:** keyBy nhóm mọi bản ghi của một cửa hàng theo cùng khóa xử lý, dù chúng đến từ nhiều partition đầu vào.

</details>

### Câu L12-06

Áp dụng · Nguồn slide L12, tr. 45–46, 49–52

Cửa sổ và timer cần phản ánh lúc đơn được đặt, dù broker giao muộn. Cặp khái niệm nào nên dùng?

- A. Processing time và tốc độ CPU
- B. Commit time của sink và số broker
- C. Ingestion time và số slot
- D. Event time và watermark

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Event time và watermark

**Giải thích:** Event time giữ ý nghĩa thời điểm nghiệp vụ. Watermark báo tiến độ thời gian đó để toán tử quyết định khi nào xử lý hoặc đóng cửa sổ.

</details>

### Câu L12-07

Tình huống · Nguồn slide L12, tr. 35–37

Barrier ở một input đến muộn khiến aligned checkpoint chậm khi job bị backpressure. Unaligned checkpoint đổi chác điều gì?

- A. Buộc mọi input đợi lâu hơn để đồng hồ hệ thống đồng bộ
- B. Cấm replay để người vận hành phải khởi động từ dữ liệu mới
- C. Chụp cả dữ liệu đang trên đường để giảm chờ alignment, có thể tăng kích thước checkpoint
- D. Bỏ mọi trạng thái để checkpoint luôn có kích thước bằng 0

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Chụp cả dữ liệu đang trên đường để giảm chờ alignment, có thể tăng kích thước checkpoint

**Giải thích:** Unaligned checkpoint có thể đưa dữ liệu đang truyền vào ảnh checkpoint. Cách đó giảm phụ thuộc vào thời gian căn chỉnh barrier nhưng lưu thêm dữ liệu.

</details>

### Câu L12-08

Tình huống · Nguồn slide L12, tr. 40–43

Job phục hồi state đúng một lần nhưng ghi vào hệ thống bên ngoài bằng API có tác dụng phụ lặp được. Cần bổ sung gì để đạt đúng một lần ở đầu ra?

- A. Chỉ thêm một toán tử stateless sau nguồn
- B. Sink có cơ chế giao dịch gắn với checkpoint hoặc chống lặp phù hợp
- C. Chỉ tăng số task slot
- D. Chỉ đổi heap sang RocksDB

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Sink có cơ chế giao dịch gắn với checkpoint hoặc chống lặp phù hợp

**Giải thích:** Bảo đảm của engine không tự mở rộng sang tác dụng phụ bên ngoài. Sink phải xử lý việc commit hoặc lặp lại một cách nhất quán.

</details>

## L13

**Spark ML**

### Câu L13-01

Kiến thức nền · Nguồn slide L13, tr. 7

Gói nào cung cấp API Pipeline dựa trên DataFrame cho Spark ML?

- A. spark.ml
- B. spark.streaming dựa trên DStream
- C. spark.mllib dựa trên RDD
- D. spark.graphx

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. spark.ml

**Giải thích:** Bài giảng dùng spark.ml và biến thể PySpark là pyspark.ml. API spark.mllib dựa trên RDD được trình bày để phân biệt.

</details>

### Câu L13-02

Kiến thức nền · Nguồn slide L13, tr. 8, 17 · Chuyển thể từ [CS101 câu 12, tr. 4](course-docs/README.md#cs101)

Trong LogisticRegression, featuresCol và labelCol lần lượt chỉ gì?

- A. Cột dự đoán và cột xác suất
- B. Cột định danh và cột dự đoán sau biến đổi
- C. Cột vector đầu vào và cột nhãn thật dùng để học
- D. Cột nhãn thật và cột vector đầu vào

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Cột vector đầu vào và cột nhãn thật dùng để học

**Giải thích:** featuresCol chỉ vector mô tả mẫu. labelCol là mục tiêu có sẵn trong dữ liệu huấn luyện, còn prediction là đầu ra của mô hình.

</details>

### Câu L13-03

Kiến thức nền · Nguồn slide L13, tr. 9, 12–14

Gọi fit trên một Estimator trong spark.ml tạo ra gì?

- A. Một evaluator luôn trả RMSE
- B. Một mô hình có thể dùng như Transformer
- C. Một DataFrame đã bỏ toàn bộ cột nhãn
- D. Một ParamGridBuilder chưa có tham số

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Một mô hình có thể dùng như Transformer

**Giải thích:** fit học tham số từ dữ liệu. Mô hình thu được có transform để tạo cột hoặc dự đoán cho đầu vào mới.

</details>

### Câu L13-04

Áp dụng · Nguồn slide L13, tr. 17

Dữ liệu có ba cột số rời và thuật toán muốn nhận một cột vector. Dùng gì để ghép ba cột?

- A. RegressionEvaluator để ghép dữ liệu khi tính sai số
- B. StandardScaler trên từng cột để trực tiếp tạo một nhãn
- C. CrossValidator để tự nối các cột theo tên
- D. VectorAssembler

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. VectorAssembler

**Giải thích:** VectorAssembler biến các cột đầu vào được chọn thành một vector đặc trưng. Scaler có thể biến đổi vector ở bước sau.

</details>

### Câu L13-05

Áp dụng · Nguồn slide L13, tr. 21

Mô hình dự báo nồng độ PM2.5 dạng số liên tục. Cặp evaluator và metric nào phù hợp để đo sai số?

- A. ClusteringEvaluator với silhouette
- B. MulticlassClassificationEvaluator với accuracy
- C. BinaryClassificationEvaluator với ROC-AUC
- D. RegressionEvaluator với MAE

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. RegressionEvaluator với MAE

**Giải thích:** MAE là trung bình độ lớn sai số dự đoán cho biến liên tục và giữ cùng đơn vị với nồng độ.

</details>

### Câu L13-06

Áp dụng · Nguồn slide L13, tr. 22–23

Cần thử nhanh một lưới tham số bằng một lần chia train/validation, do chạy K-fold quá tốn. Dùng công cụ nào?

- A. CrossValidator với K-fold
- B. PipelineModel.load
- C. TrainValidationSplit
- D. VectorAssembler

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. TrainValidationSplit

**Giải thích:** TrainValidationSplit đánh giá các cấu hình trên một lần chia train/validation nên cần ít lượt fit hơn K-fold.

</details>

### Câu L13-07

Tình huống · Nguồn slide L13, tr. 17, 25, 27 · Chuyển thể từ [CS101 câu 11, tr. 3](course-docs/README.md#cs101)

Nhóm fit StandardScaler trên toàn bộ dữ liệu rồi mới chia train/test. Cách sửa nào giúp tránh rò rỉ dữ liệu?

- A. Fit một scaler riêng trên tập test rồi dùng nó để chấm
- B. Chia trước, fit pipeline có scaler bằng tập train, rồi transform tập test
- C. Đưa nhãn thật của tập test vào cột đặc trưng để ổn định scaler
- D. Giữ scaler đã fit toàn bộ, chỉ đổi seed khi chia tập

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Chia trước, fit pipeline có scaler bằng tập train, rồi transform tập test

**Giải thích:** Scaler học thống kê từ dữ liệu. Fit trước khi chia khiến thống kê của tập test ảnh hưởng quá trình học.

</details>

### Câu L13-08

Tình huống · Nguồn slide L13, tr. 14, 24–25

Nhóm cần chấm dữ liệu mới bằng đúng các bước tạo đặc trưng và mô hình đã kiểm thử. Nên lưu và tải đối tượng nào?

- A. PipelineModel đã fit chứa toàn bộ các stage cần để transform
- B. Riêng ParamGridBuilder chứa các cấu hình thử
- C. Chỉ evaluator và con số MAE của lần đo trước
- D. Pipeline chưa fit rồi học lại trên lô cần chấm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. PipelineModel đã fit chứa toàn bộ các stage cần để transform

**Giải thích:** Lưu PipelineModel giúp tái dùng cùng các bước tiền xử lý đã fit và cùng bộ tham số dự đoán.

</details>

## L14

**Pipeline Lakehouse đầu cuối**

### Câu L14-01

Kiến thức nền · Nguồn slide L14, tr. 6–8

Trong kiến trúc tham chiếu, công cụ nào nhận và lưu luồng sự kiện, công cụ nào giữ các bảng lakehouse?

- A. Airflow chứa sự kiện, Great Expectations chứa bảng
- B. dbt giữ log sự kiện, Spark giữ bảng bằng RAM
- C. Kafka nhận sự kiện, Iceberg quản lý bảng trên object storage
- D. Iceberg nhận sự kiện, Kafka quản lý snapshot của bảng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Kafka nhận sự kiện, Iceberg quản lý bảng trên object storage

**Giải thích:** Kafka là log đầu vào để các job đọc và xử lý. Iceberg quy định metadata và trạng thái bảng trên tầng lưu trữ.

</details>

### Câu L14-02

Kiến thức nền · Nguồn slide L14, tr. 19

Vì sao Bronze giữ payload gốc kèm partition, offset và thời điểm ingest?

- A. Để loại bỏ nhu cầu lưu metadata của bảng
- B. Truy xuất nguồn gốc và tái xử lý khi logic phía sau thay đổi
- C. Để dashboard đọc dữ liệu thô thay cho chỉ số đã xác nhận
- D. Thay thế mọi quy tắc chất lượng ở Silver

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Truy xuất nguồn gốc và tái xử lý khi logic phía sau thay đổi

**Giải thích:** Giữ payload và dấu vết nhập giúp biết hệ thống đã nhận gì và từ đâu. Các lớp sau có thể diễn giải hoặc sửa bằng một lần xử lý lại.

</details>

### Câu L14-03

Kiến thức nền · Nguồn slide L14, tr. 34–35

Airflow đóng vai trò gì khi pipeline có Spark, dbt và Great Expectations?

- A. Là định dạng bảng dùng để quản lý snapshot
- B. Trực tiếp xử lý mọi bản ghi thay các engine
- C. Thay các kiểm tra chất lượng bằng log của broker
- D. Lập lịch, xác định thứ tự phụ thuộc và theo dõi các tác vụ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Lập lịch, xác định thứ tự phụ thuộc và theo dõi các tác vụ

**Giải thích:** Airflow điều phối và theo dõi job. Spark, dbt và Great Expectations thực hiện các tác vụ tính toán, biến đổi hoặc kiểm tra.

</details>

### Câu L14-04

Áp dụng · Nguồn slide L14, tr. 21–26

Nhóm BI xây bảng KPI từ các bảng đã chuẩn hóa, muốn quản lý SQL, kiểm thử và tài liệu cùng nhau. Nên dùng gì ở bước tạo mart?

- A. dbt
- B. Flink savepoint để lưu trạng thái job
- C. Kafka Connect chỉ để di chuyển sự kiện
- D. Iceberg compaction chỉ để gộp tệp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. dbt

**Giải thích:** dbt phù hợp với các mart SQL có kiểm thử và tài liệu phiên bản hóa. Iceberg vẫn có thể là định dạng lưu kết quả.

</details>

### Câu L14-05

Áp dụng · Nguồn slide L14, tr. 29–32

Cần kiểm tra cột khóa của mart dbt không có giá trị NULL và không trùng. Dùng gì sát nhất với ví dụ trong bài?

- A. Khai báo test not_null và unique trên model dbt
- B. Dùng Iceberg time travel rồi luôn bỏ qua kết quả
- C. Tạo Airflow sensor chỉ đợi tệp tồn tại
- D. Chỉ kiểm tra Kafka consumer lag

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Khai báo test not_null và unique trên model dbt

**Giải thích:** Hai test kiểm trực tiếp ràng buộc đã nêu. Sensor chờ dữ liệu đến không xác nhận tính hợp lệ của khóa.

</details>

### Câu L14-06

Áp dụng · Nguồn slide L14, tr. 30–32

Cần theo dõi phân phối của chỉ số ở nhiều lô Bronze và lưu báo cáo chất lượng có thể đọc. Công cụ nào phù hợp trong kiến trúc bài giảng?

- A. Iceberg partition evolution để tạo chỉ mục phân phối
- B. Great Expectations với bộ expectation và Data Docs
- C. Kafka consumer group để tự đánh giá các mẫu dữ liệu
- D. Airflow retry mà không chạy quy tắc kiểm tra nào

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Great Expectations với bộ expectation và Data Docs

**Giải thích:** Great Expectations có bộ kiểm tra tái dùng và báo cáo kết quả. Đây là dạng kiểm tra sâu hơn các ràng buộc khóa đơn giản ở mart.

</details>

### Câu L14-07

Tình huống · Nguồn slide L14, tr. 32, 35, 39

Gold đã được tạo nhưng kiểm thử chất lượng thất bại ngay trước bước publish. DAG theo fail-closed phải làm gì?

- A. Đánh dấu kiểm thử đạt rồi xóa lịch sử lỗi
- B. Đổi dashboard sang đọc thẳng Bronze
- C. Chặn publish phiên bản lỗi và phát cảnh báo
- D. Vẫn publish vì job tính Gold không lỗi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Chặn publish phiên bản lỗi và phát cảnh báo

**Giải thích:** Điều kiện publish bao gồm kiểm thử đạt. Chặn quảng bá phiên bản lỗi giúp downstream tránh coi kết quả chưa đạt chuẩn là dữ liệu chính thức.

</details>

### Câu L14-08

Tình huống · Nguồn slide L14, tr. 37, 39–42

Cùng một hệ thống cần dashboard vận hành cập nhật trong vài phút và mart đối soát cuối ngày. Chọn cách nào giữ chung hợp đồng dữ liệu?

- A. Cho dashboard truy vấn thẳng payload Kafka, bỏ mọi kiểm tra
- B. Dùng cùng một job batch mỗi đêm cho cả hai yêu cầu độ mới
- C. Khởi động lại stream mỗi khi DAG tạo mart cuối ngày
- D. Dùng stream và Gold nhẹ cho vận hành, chạy batch cho mart nặng trên cùng lakehouse

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Dùng stream và Gold nhẹ cho vận hành, chạy batch cho mart nặng trên cùng lakehouse

**Giải thích:** Dùng hai đường phục vụ theo SLA, đồng thời giữ các bảng trên cùng hợp đồng Iceberg. Job stream chạy dài hạn có thể được giám sát riêng với lịch batch.

</details>

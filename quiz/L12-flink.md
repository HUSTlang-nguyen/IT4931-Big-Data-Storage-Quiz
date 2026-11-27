# L12 - Apache Flink Internals

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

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

StreamGraph là logic; JobGraph nhóm chain thành vertex, còn ExecutionGraph khai triển theo parallelism và subtask.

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

Operator state gắn subtask, không tự chia từng key như keyed state.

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

Savepoint thường phát sinh theo chủ đích vận hành, còn checkpoint định kỳ phục vụ recovery.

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

Chaining không xóa toán tử logic hoặc trạng thái; nó giảm ranh giới chi phí khi điều kiện tương thích.

</details>

### Câu L12-05

Áp dụng · Nguồn slide L12, tr. 17–18, 27

Kafka đang partition theo device_id. Một cửa hàng có nhiều thiết bị, mỗi thiết bị ở một partition khác nhau. Muốn phát đúng một tổng cập nhật cho mỗi cửa hàng, đặt bước nào trước toán tử cộng có state?

- A. keyBy(device_id) rồi công bố mỗi tổng thiết bị với tên cửa hàng
- B. keyBy(store_id) để mọi sự kiện cùng cửa hàng dùng chung keyed state
- C. forward đầu vào và cộng theo store_id riêng ở từng subtask
- D. broadcast toàn bộ đầu vào rồi công bố kết quả từ mọi subtask

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. keyBy(store_id) để mọi sự kiện cùng cửa hàng dùng chung keyed state

**Giải thích:** keyBy(store_id) đưa các thiết bị của cùng cửa hàng về cùng nhóm trạng thái. Tổng theo device hoặc forward có thể để lại nhiều tổng từng phần. Broadcast rồi ghi từ mọi subtask làm lặp phép tính hoặc đầu ra.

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

Processing time phù hợp yêu cầu theo đồng hồ xử lý, không đại diện lúc đặt đơn trong đề bài.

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

Giảm chờ barrier phải đánh đổi ghi dữ liệu đang truyền, đặc biệt khi backlog lớn.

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

Thêm slot hoặc đổi backend có thể tác động hiệu năng, không sửa semantics side effect ở hệ đích.

</details>

## Từ API tới execution

### Câu L12-09

Kiến thức nền · Nguồn slide L12, tr. 10–12

Gọi các phép biến đổi DataStream trước execute đang tạo gì?

- A. Gán toàn bộ nguồn vào một TCP connection
- B. Tạo savepoint mới sau mỗi map
- C. Chạy xong tất cả task vật lý ngay
- D. Mô tả các transformations và phụ thuộc cho planner

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Mô tả các transformations và phụ thuộc cho planner

**Giải thích:** API mô tả đồ thị xử lý; triển khai task là bước sau.

</details>

### Câu L12-10

Kiến thức nền · Nguồn slide L12, tr. 10, 13–20

Thứ tự lập kế hoạch nào đúng?

- A. Savepoint → JobGraph → StreamGraph
- B. ExecutionGraph → StreamGraph → JobGraph
- C. StreamGraph → JobGraph → ExecutionGraph
- D. JobGraph → ExecutionGraph → StreamGraph

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. StreamGraph → JobGraph → ExecutionGraph

**Giải thích:** Đồ thị logic được chuyển thành job vertex có chaining, sau đó khai triển thành task thực thi.

</details>

### Câu L12-11

Đọc code hoặc tính tay · Nguồn slide L12, tr. 15, 19–20

Một JobVertex có parallelism 4 và vertex kế tiếp parallelism 2. Có bao nhiêu execution subtask tính riêng hai vertex?

- A. 4
- B. 8
- C. 2
- D. 6

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 6

**Giải thích:** Parallelism cho số bản sao thực thi của mỗi vertex. Cộng 4 + 2.

</details>

### Câu L12-12

Áp dụng · Nguồn slide L12, tr. 15–17

**Chọn 2 đáp án.** Hai điều kiện nào trong ví dụ hỗ trợ chain hai toán tử?

- A. Cạnh hash shuffle theo keyBy
- B. Mọi toán tử luôn nằm khác TaskManager
- C. Cạnh kiểu forward phù hợp
- D. Parallelism bằng nhau

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Cạnh kiểu forward phù hợp; D. Parallelism bằng nhau

**Giải thích:** Forward và cùng parallelism cho phép dữ liệu đi cục bộ trong chain; không phải mọi cạnh đều chain.

</details>

### Câu L12-13

Tình huống · Nguồn slide L12, tr. 16–18

Source parallelism 2, map parallelism 2 nối forward; sau đó keyBy sang window parallelism 4. Ranh giới nào bắt buộc phân phối lại ở ví dụ?

- A. Map → window qua keyBy
- B. Mọi cạnh luôn là TCP giữa hai TaskManager
- C. Source → map dù cùng forward
- D. Không có, vì cả hai dùng Flink API

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Map → window qua keyBy

**Giải thích:** KeyBy phân phối theo hash và đổi parallelism; forward trước đó không có yêu cầu đó.

</details>

### Câu L12-14

Áp dụng · Nguồn slide L12, tr. 17–18

Cạnh forward và cạnh hash shuffle xử lý bản ghi khác nhau thế nào?

- A. Hash shuffle giữ mọi record trên cùng subtask gửi
- B. Forward sắp toàn bộ dữ liệu theo timestamp
- C. Cả hai broadcast mọi record
- D. Forward giữ kết nối tương ứng; hash shuffle chọn đích theo key

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Forward giữ kết nối tương ứng; hash shuffle chọn đích theo key

**Giải thích:** Forward không tái phân vùng; hash shuffle đưa key tới subtask tương ứng.

</details>

### Câu L12-15

Tình huống · Nguồn slide L12, tr. 19–21

Đồ thị logic giữ nguyên nhưng tăng parallelism của một vertex. Điều gì thay đổi trực tiếp nhất?

- A. Mỗi record tự được sao chép vào mọi bảng
- B. Khóa nghiệp vụ của event bị viết lại
- C. Số lượng execution subtasks và có thể đổi đường kết nối
- D. Mọi điều kiện filter tự đổi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Số lượng execution subtasks và có thể đổi đường kết nối

**Giải thích:** Parallelism là kế hoạch vật lý. Logic toán tử vẫn có thể giữ nguyên.

</details>

### Câu L12-16

Tình huống · Nguồn slide L12, tr. 15–21

Một task chain vừa nhận record vừa thực thi map CPU nặng. Khi throughput thấp, kiểm điều gì trước khi phá chain?

- A. Thời gian từng toán tử và overhead nếu thêm ranh giới truyền dữ liệu
- B. Tách chain luôn làm throughput tăng không cần đo
- C. Chỉ tăng số log dù đã nghẽn CPU
- D. Chỉ số savepoint mới nhất rồi đổi toàn bộ model

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Thời gian từng toán tử và overhead nếu thêm ranh giới truyền dữ liệu

**Giải thích:** Chain tiết kiệm truyền bản ghi; tách có thể tăng cơ hội song song nhưng thêm overhead.

</details>

## State, backend và checkpoint

### Câu L12-17

Kiến thức nền · Nguồn slide L12, tr. 23–25

Cặp nào phân biệt đúng phép có state với phép stateless?

- A. Cộng theo cửa sổ cần state, đổi chữ hoa từng dòng có thể stateless
- B. State chỉ dùng khi đọc Parquet
- C. Map độc lập cần state nhưng tổng cửa sổ không cần
- D. Cả hai phải giữ toàn bộ lịch sử nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Cộng theo cửa sổ cần state, đổi chữ hoa từng dòng có thể stateless

**Giải thích:** Tổng cửa sổ phụ thuộc các record trước. Biến đổi từng dòng có thể chỉ cần dữ liệu hiện tại.

</details>

### Câu L12-18

Áp dụng · Nguồn slide L12, tr. 25–26

**Chọn 2 đáp án.** Hai tiêu chí nào hữu ích khi chọn heap state hay RocksDB?

- A. Số chữ số của checkpoint ID
- B. Chi phí truy cập, tuần tự hóa/checkpoint
- C. Tên operator dài hay ngắn
- D. Kích thước state dự kiến và bộ nhớ có thể dùng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Chi phí truy cập, tuần tự hóa/checkpoint; D. Kích thước state dự kiến và bộ nhớ có thể dùng

**Giải thích:** Backend quyết định đường truy cập và dung lượng. RocksDB mở rộng state ngoài heap với chi phí truy cập khác.

</details>

### Câu L12-19

Kiến thức nền · Nguồn slide L12, tr. 27

Ví dụ nào phù hợp operator state thay vì keyed state?

- A. Danh sách source split một subtask đang quản lý
- B. Bộ đếm lỗi riêng theo ID sensor đã keyBy
- C. Giỏ hàng riêng của từng account key
- D. Tổng doanh thu riêng từng cửa hàng sau keyBy

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Danh sách source split một subtask đang quản lý

**Giải thích:** Operator state thuộc subtask. Các ví dụ khác được truy cập theo key hiện tại.

</details>

### Câu L12-20

Áp dụng · Nguồn slide L12, tr. 27, 39

Khi rescale keyed operator cần theo dõi gì để giữ dữ liệu của key?

- A. Xóa mọi key group để đổi đường đọc
- B. Chuyển keyed state thành broadcast ngẫu nhiên
- C. Phân phối lại key groups vào subtasks với cấu hình tương thích
- D. Giữ nguyên ánh xạ máy vật lý bất chấp parallelism mới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Phân phối lại key groups vào subtasks với cấu hình tương thích

**Giải thích:** State được gán lại theo phạm vi key groups; cần tương thích snapshot và cấu hình.

</details>

### Câu L12-21

Áp dụng · Nguồn slide L12, tr. 28–34

**Chọn 2 đáp án.** Hai thành phần nào cùng làm checkpoint hữu ích cho replay nhất quán?

- A. State của toán tử tại mốc checkpoint
- B. Tiến độ nguồn tương ứng
- C. Chỉ commit ID cuối ở downstream không biết nguồn
- D. Số worker ghi trong tên file

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. State của toán tử tại mốc checkpoint; B. Tiến độ nguồn tương ứng

**Giải thích:** State và tiến độ phải mô tả một mốc nhất quán. Nguồn phát lại từ đó.

</details>

### Câu L12-22

Tình huống · Nguồn slide L12, tr. 29–35

Aligned checkpoint nhận barrier sớm từ một kênh và muộn từ kênh khác. Xử lý điển hình?

- A. Tái bắt đầu tất cả source từ offset đầu topic
- B. Đổi event time của kênh muộn thành 0
- C. Chụp state chỉ dựa kênh nhanh rồi bỏ kênh muộn
- D. Tạm chờ kênh nhanh tại barrier cho đến khi căn chỉnh đủ input

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Tạm chờ kênh nhanh tại barrier cho đến khi căn chỉnh đủ input

**Giải thích:** Alignment chọn lát cắt giữa pre-/post-barrier nhất quán, đổi lại có thể bị chậm.

</details>

### Câu L12-23

Tình huống · Nguồn slide L12, tr. 38

State rất lớn nhưng mỗi kỳ chỉ sửa một phần nhỏ. Tại sao incremental checkpoint hấp dẫn với backend phù hợp?

- A. Touch một key buộc rewrite mọi state toàn cụm
- B. Luôn lưu toàn bộ state qua mạng nhanh hơn
- C. Có thể tái dùng thành phần không đổi và lưu phần thay đổi
- D. Bỏ hẳn tiến độ nguồn để giảm file

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Có thể tái dùng thành phần không đổi và lưu phần thay đổi

**Giải thích:** Lợi ích đến từ tránh gửi lại state không đổi. Recovery vẫn cần tập dữ liệu checkpoint đầy đủ.

</details>

### Câu L12-24

Tình huống · Nguồn slide L12, tr. 39–43

**Chọn 2 đáp án.** Cần nâng cấp job có state và tính toán giữ được tương thích. Hai việc nào thích hợp?

- A. Chỉ đổi số slot rồi coi state đã sao lưu
- B. Kiểm restore trên định dạng/state tương thích
- C. Xóa checkpoint và mặc định đầu ra không lặp
- D. Tạo savepoint có chủ đích trước thay đổi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Kiểm restore trên định dạng/state tương thích; D. Tạo savepoint có chủ đích trước thay đổi

**Giải thích:** Savepoint hỗ trợ thao tác chủ động; tương thích và hiệu ứng sink vẫn cần xác minh.

</details>

## Thời gian, watermark và phát hiện trễ

### Câu L12-25

Kiến thức nền · Nguồn slide L12, tr. 45–46

Ingestion time là gì trong ba mốc thời gian của bài?

- A. Thời điểm tệp đích được compact
- B. Thời điểm hệ xử lý nhận dữ liệu vào đường ingest
- C. Thời điểm tự nhiên sự kiện xảy ra
- D. Thời điểm toán tử bất kỳ xử lý sau queue

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Thời điểm hệ xử lý nhận dữ liệu vào đường ingest

**Giải thích:** Ingestion time gắn lúc nhận, khác event time và processing time của toán tử.

</details>

### Câu L12-26

Tình huống · Nguồn slide L12, tr. 47–50

Hai nguồn gửi lộn thứ tự. Tại sao không đóng window ngay sau khi thấy một record ở sau biên thời gian?

- A. Window end tự báo mọi source đã hết dữ liệu
- B. Event time của mọi record luôn tăng đơn điệu
- C. Có thể còn record cũ hơn đang trên đường
- D. Checkpoint không thể lưu trong window

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Có thể còn record cũ hơn đang trên đường

**Giải thích:** Watermark là tín hiệu tiến độ có chính sách, thay cho suy luận từ một record riêng.

</details>

### Câu L12-27

Đọc code hoặc tính tay · Nguồn slide L12, tr. 49–51

Giả sử chiến lược watermark dùng max event time trừ 8 giây. Max đã thấy 12:00:40, mốc mô hình gần nhất?

- A. 12:00:40
- B. 12:00:32
- C. 12:00:08
- D. 12:00:48

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 12:00:32

**Giải thích:** Trừ phần cho phép lệch khỏi event time cao nhất. Giả định đề bỏ quy ước làm tròn/đơn vị triển khai.

</details>

### Câu L12-28

Đọc code hoặc tính tay · Nguồn slide L12, tr. 49–51

Một toán tử nhận hai input với watermark 12:03 và 12:00, cả hai còn active. Mốc hợp nhất an toàn theo quy tắc min?

- A. 12:03
- B. 12:01:30
- C. 12:06
- D. 12:00

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 12:00

**Giải thích:** Input chậm hơn có thể còn gửi record sớm. Mốc chung là min, không lấy trung bình.

</details>

### Câu L12-29

Tình huống · Nguồn slide L12, tr. 50–51

Một partition không còn record, watermark của toàn toán tử đứng lại dù partition khác chạy. Chọn hướng chẩn đoán?

- A. Tăng ngưỡng delay vô hạn rồi đợi nước rút
- B. Chỉ tắt state backend
- C. Đổi khóa nghiệp vụ cho tất cả record đã đến
- D. Kiểm watermark từng input và xác định input nào chưa phát tín hiệu tiến độ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Kiểm watermark từng input và xác định input nào chưa phát tín hiệu tiến độ

**Giải thích:** Watermark chung lấy mốc nhỏ nhất từ các input đang xét. Đọc nhanh ở kênh khỏe không làm kênh còn lại tiến; đo từng kênh để tìm nguyên nhân.

</details>

### Câu L12-30

Áp dụng · Nguồn slide L12, tr. 49–52

**Chọn 2 đáp án.** Những nhận định nào đúng về event-time timer?

- A. Tự đổi event time của record đến trễ
- B. Có thể chạy muộn hơn thời gian đồng hồ hiển thị trên máy
- C. Được kích hoạt đúng đồng hồ vật lý như processing-time timer trong mọi trường hợp
- D. Có thể phát khi watermark vượt/đạt mốc theo semantics timer

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Có thể chạy muộn hơn thời gian đồng hồ hiển thị trên máy; D. Có thể phát khi watermark vượt/đạt mốc theo semantics timer

**Giải thích:** Timer theo tiến độ event time, không phải đồng hồ của máy đang chạy.

</details>

### Câu L12-31

Tình huống · Nguồn slide L12, tr. 49–52

Ứng dụng phát nhắc dựa trên 5 phút đồng hồ sau khi xử lý một tác vụ, không dựa vào timestamp nguồn. Dùng gì?

- A. Kafka log high watermark
- B. Event-time timer với watermark từ timestamp cũ
- C. Savepoint theo lịch checkpoint thay timer
- D. Processing-time timer

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Processing-time timer

**Giải thích:** Yêu cầu đo thời gian thực thi kể từ lúc ứng dụng xử lý, không đo thời điểm nghiệp vụ.

</details>

### Câu L12-32

Tình huống · Nguồn slide L12, tr. 45–51

Nguồn gửi timestamp đã sai múi giờ khiến các window không khớp. Sửa điểm nào trước khi tăng allowed lateness?

- A. Chuẩn hóa timestamp đầu vào và kiểm lại phân bố event time
- B. Chỉ tăng số slot để tự đổi timezone
- C. Đưa mọi sự kiện tới cửa sổ đầu tiên
- D. Dùng checkpoint để bù offset timestamp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Chuẩn hóa timestamp đầu vào và kiểm lại phân bố event time

**Giải thích:** Allowed lateness không sửa dữ liệu timestamp sai. Cần chỉnh ngữ nghĩa thời gian ngay tại ingest.

</details>

## Runtime, mạng và đích ghi

### Câu L12-33

Kiến thức nền · Nguồn slide L12, tr. 54–57

Vai trò nào thuộc JobManager trong sơ đồ runtime?

- A. Thực thi mọi user operator trên đúng một task slot
- B. Điều phối job, lập lịch và theo dõi thực thi
- C. Là định dạng lưu keyed state duy nhất
- D. Giữ tất cả log event làm broker

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Điều phối job, lập lịch và theo dõi thực thi

**Giải thích:** JobManager thuộc control plane. TaskManager chạy task của job.

</details>

### Câu L12-34

Áp dụng · Nguồn slide L12, tr. 60–63

**Chọn 2 đáp án.** Hai nhận định nào phân biệt slot với core?

- A. Slot sharing có thể cho nhiều task tương thích cùng slot
- B. Mỗi slot bảo đảm một core dành tuyệt đối trong mọi cấu hình
- C. Nút có 4 slot luôn chỉ chạy 4 toán tử logic toàn cụm
- D. Slot cung cấp đơn vị tài nguyên cho lập lịch

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Slot sharing có thể cho nhiều task tương thích cùng slot; D. Slot cung cấp đơn vị tài nguyên cho lập lịch

**Giải thích:** Slot là abstraction của runtime, không mặc định khóa một CPU core hay một operator.

</details>

### Câu L12-35

Đọc code hoặc tính tay · Nguồn slide L12, tr. 54, 60–62

Có 3 TaskManager, mỗi máy 2 slot. Tổng số slot cấu hình là?

- A. 6
- B. 3
- C. 2
- D. 9

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 6

**Giải thích:** 3 × 2 = 6. Số subtask chạy còn tùy quy tắc slot sharing và tài nguyên.

</details>

### Câu L12-36

Tình huống · Nguồn slide L12, tr. 65–67

State RocksDB dùng nhiều bộ nhớ ngoài heap. Chỉ theo dõi JVM heap có hạn chế nào?

- A. Có thể bỏ sót bộ nhớ managed/native hoặc network của tiến trình
- B. RocksDB không dùng bộ nhớ nào ngoài đĩa
- C. TaskManager chỉ dùng memory ở JobManager
- D. Phản ánh chính xác toàn bộ RSS trong mọi trường hợp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Có thể bỏ sót bộ nhớ managed/native hoặc network của tiến trình

**Giải thích:** Tổng bộ nhớ tiến trình gồm nhiều phần. Cần nhìn giới hạn và chỉ số backend tương ứng.

</details>

### Câu L12-37

Tình huống · Nguồn slide L12, tr. 69–72

Sink chậm, buffer tích lại và upstream bị chặn. Cơ chế control flow nhằm làm gì?

- A. Nhân đôi queue vô hạn đến khi sink tự khỏe
- B. Bắt buộc bỏ record chưa ghi để luôn hết lag
- C. Hạ mọi watermark xuống zero tự động
- D. Hạn chế gửi vượt khả năng nhận, truyền backpressure lên đường xử lý

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Hạn chế gửi vượt khả năng nhận, truyền backpressure lên đường xử lý

**Giải thích:** Credit/buffer điều tiết tốc độ. Không tự tăng công suất của bottleneck.

</details>

### Câu L12-38

Áp dụng · Nguồn slide L12, tr. 42–43, 74–77

**Chọn 2 đáp án.** Hai điều nào đúng khi chọn giữa DataStream và Table/SQL?

- A. DataStream thuận tiện khi cần state/timer tùy chỉnh
- B. SQL thuận tiện với phép quan hệ biểu diễn được
- C. DataStream không có khả năng xử lý event time
- D. SQL tự bảo đảm mọi sink ngoài giao dịch

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. DataStream thuận tiện khi cần state/timer tùy chỉnh; B. SQL thuận tiện với phép quan hệ biểu diễn được

**Giải thích:** Hai API phục vụ mức trừu tượng khác nhau trên cùng engine; sink guarantee còn do tích hợp.

</details>

### Câu L12-39

Tình huống · Nguồn slide L12, tr. 40–43

Sink phát email khi nhận record. Job khôi phục state và replay. Thiết kế nào sát bảo đảm đúng một hiệu ứng?

- A. Chỉ giữ checkpoint nhiều bản hơn
- B. Tăng số TaskManager để mỗi email chạy nhanh hơn
- C. Bật unaligned và gọi API gửi mail lại vô điều kiện
- D. Dùng khóa nghiệp vụ và cơ chế ghi/dispatch có chống lặp đáng tin cậy

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Dùng khóa nghiệp vụ và cơ chế ghi/dispatch có chống lặp đáng tin cậy

**Giải thích:** Email là side effect bên ngoài; checkpoint state không tự hủy email đã gửi.

</details>

### Câu L12-40

Tình huống · Nguồn slide L12, tr. 78–79

Nhóm chọn Flink cho độ trễ thấp. Điều nào phải đánh giá ngoài bản thân engine?

- A. Chỉ phiên bản PySpark cài trên laptop
- B. Chỉ số lượng API khi đọc tài liệu
- C. Nguồn, phép state, sink, backpressure và SLA toàn tuyến
- D. Chỉ định dạng file README

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Nguồn, phép state, sink, backpressure và SLA toàn tuyến

**Giải thích:** Latency đo end-to-end và phụ thuộc tuyến chậm nhất; kiến trúc runtime không tự đáp ứng mọi SLA.

</details>

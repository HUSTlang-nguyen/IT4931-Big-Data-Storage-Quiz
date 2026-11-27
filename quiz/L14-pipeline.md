# L14 - Pipeline Lakehouse đầu cuối

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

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

Kafka giữ event log; Iceberg không thực thi ingest. Spark hoặc Flink có thể đọc từ log và ghi bảng.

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

Không dùng raw như chỉ số đã xác nhận. Metadata nguồn hỗ trợ lần theo bản ghi từ Silver về Bronze.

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

Orchestrator nắm lịch/phụ thuộc; không cần nhúng toàn bộ logic SQL hoặc phép tính vào DAG.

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

Mart dbt vẫn ghi lên table format phù hợp. Compaction chỉ thay layout, không tạo công thức KPI.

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

not_null bắt NULL, unique bắt trùng. Nếu cần cấm chuỗi rỗng, thêm kiểm tra riêng.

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

Lag chỉ nói tiến độ đọc. Data Docs và kết quả suite nói về chất lượng dữ liệu và phân phối.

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

Đã ghi vật lý không có nghĩa phiên bản đó được công bố. Giữ bản đạt trước cho downstream nếu hợp đồng cho phép.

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

Dùng nhiều nhịp xử lý trên cùng hợp đồng bảng, tránh tạo hai định nghĩa không thống nhất cho cùng chỉ tiêu.

</details>

## Kiến trúc tham chiếu và hợp đồng dữ liệu

### Câu L14-09

Kiến thức nền · Nguồn slide L14, tr. 6–8

Cặp nào phân biệt data plane và control plane trong ví dụ?

- A. Iceberg chạy mọi timer; dbt giữ toàn bộ log nguồn
- B. Airflow lưu tất cả payload; Kafka lập lịch dbt
- C. Trino quản lý CPU worker thay toàn bộ cluster manager
- D. Kafka/Spark truyền và xử lý dữ liệu; Airflow điều phối tác vụ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Kafka/Spark truyền và xử lý dữ liệu; Airflow điều phối tác vụ

**Giải thích:** Control plane chọn khi nào, phụ thuộc và trạng thái. Compute/data storage thực hiện đường dữ liệu.

</details>

### Câu L14-10

Áp dụng · Nguồn slide L14, tr. 7–9

**Chọn 2 đáp án.** Hai lợi ích nào của cùng một hợp đồng bảng Iceberg giữa các engine?

- A. Mọi query tự nhìn cùng phiên bản mà không cần chọn thời điểm
- B. Mọi sink tự phục hồi đúng một lần
- C. BI và ML có thể đọc trạng thái đã commit qua catalog hỗ trợ
- D. Batch và stream có định nghĩa chung cho các bảng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. BI và ML có thể đọc trạng thái đã commit qua catalog hỗ trợ; D. Batch và stream có định nghĩa chung cho các bảng

**Giải thích:** Hợp đồng bảng giúp chia sẻ dữ liệu. End-to-end recovery và snapshot ghim vẫn cần thiết kế.

</details>

### Câu L14-11

Áp dụng · Nguồn slide L14, tr. 12–14

Đầu ra nào đúng vai trò Silver?

- A. Bảng đơn hàng đã chuẩn kiểu, chống trùng và có business key
- B. KPI doanh thu cuối tuần đã duyệt ở mart
- C. Bản Kafka chưa parse kèm offset
- D. Chỉ một bảng metadata của catalog

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Bảng đơn hàng đã chuẩn kiểu, chống trùng và có business key

**Giải thích:** Silver tạo dữ liệu chuẩn hóa dùng lại. Raw nằm Bronze và KPI phục vụ nằm Gold.

</details>

### Câu L14-12

Tình huống · Nguồn slide L14, tr. 12, 14

Một bảng tên gold.orders_raw thực tế chỉ giữ JSON nguyên nguồn. Cách cải thiện hợp đồng?

- A. Cấm ghi header để giống một mart
- B. Giữ tên Gold vì mọi bảng raw đều phù hợp BI
- C. Đưa vào vùng Bronze với mô tả raw, rồi công bố bảng Gold theo nhu cầu người dùng
- D. Bỏ tên bảng để người dùng đoán schema

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Đưa vào vùng Bronze với mô tả raw, rồi công bố bảng Gold theo nhu cầu người dùng

**Giải thích:** Tên vùng nên phản ánh trách nhiệm và hợp đồng. Payload raw khác dữ liệu đã chuẩn và duyệt.

</details>

### Câu L14-13

Áp dụng · Nguồn slide L14, tr. 12–14, 39

**Chọn 2 đáp án.** Hai người dùng tiêu biểu của Gold trong sơ đồ?

- A. NameNode dùng Gold để theo dõi heartbeat
- B. Producer dùng Gold để phân phối offset gốc
- C. ML qua bảng đặc trưng hoặc dữ liệu đã chuẩn cho nhu cầu
- D. BI qua SQL engine

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. ML qua bảng đặc trưng hoặc dữ liệu đã chuẩn cho nhu cầu; D. BI qua SQL engine

**Giải thích:** Gold là dữ liệu phục vụ phân tích và ML. Hạ tầng nguồn không phải người đọc mục tiêu.

</details>

### Câu L14-14

Kiến thức nền · Nguồn slide L14, tr. 13, 39

Catalog dùng để làm gì khi Trino truy vấn bảng Gold?

- A. Trực tiếp đặt lịch cập nhật model mỗi giờ
- B. Phân giải bảng đến metadata, snapshot và tệp cần đọc
- C. Giữ mọi bản ghi vào RAM rồi tự render biểu đồ
- D. Đổi mọi truy vấn thành Kafka connector

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Phân giải bảng đến metadata, snapshot và tệp cần đọc

**Giải thích:** Catalog điều phối định danh và metadata. Engine đọc file qua tầng lưu trữ.

</details>

### Câu L14-15

Tình huống · Nguồn slide L14, tr. 9, 40–42

Hai nhóm tính doanh thu ngày từ cùng Silver, một nhóm ghép giá trả lại theo quy tắc khác. Giảm rủi ro nào trước khi phục vụ hai đường xử lý?

- A. Đổi tên hai cột giống nhau rồi giả định cùng giá trị
- B. Công bố mọi giá trị chênh lệch nhưng bỏ phiên bản logic
- C. Thống nhất định nghĩa KPI và kiểm chéo phần giao phạm vi
- D. Chọn kết quả có nhiều dòng hơn không cần test

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Thống nhất định nghĩa KPI và kiểm chéo phần giao phạm vi

**Giải thích:** Cùng bảng nguồn chưa đủ. Hợp đồng chỉ số và ranh giới dữ liệu giúp so đúng.

</details>

### Câu L14-16

Tình huống · Nguồn slide L14, tr. 8, 12–14

Nhóm muốn tránh kéo mỗi table về một kho riêng cho SQL. Kiểm gì để triển khai dùng chung đúng?

- A. Khả năng connector đọc table format, catalog và quyền hợp lệ
- B. Tất cả dashboard trùng title
- C. Mỗi catalog có một thư mục cache cục bộ
- D. Tên worker Spark giống tên server BI

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Khả năng connector đọc table format, catalog và quyền hợp lệ

**Giải thích:** Chia sẻ phụ thuộc giao thức và quyền. Tên server không ảnh hưởng semantics bảng.

</details>

## Ingest, Bronze và chuẩn hóa Silver

### Câu L14-17

Kiến thức nền · Nguồn slide L14, tr. 16–19

Landing job làm gì ở đường Kafka → Bronze?

- A. Xóa offset sau khi tạo dashboard
- B. Thay Kafka quản lý ISR và election
- C. Đọc log, ghi payload gần nguồn kèm metadata ingest
- D. Tổng hợp KPI tài chính và loại mọi payload gốc

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Đọc log, ghi payload gần nguồn kèm metadata ingest

**Giải thích:** Landing ưu tiên giữ chứng cứ nguồn để phát lại và điều tra.

</details>

### Câu L14-18

Áp dụng · Nguồn slide L14, tr. 17–19

**Chọn 2 đáp án.** Hai trường nào giúp truy vết bản ghi từ Bronze về đúng vị trí log?

- A. Partition
- B. ID mô hình Gold
- C. Giá trị KPI cuối ngày
- D. Offset cùng định danh topic

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Partition; D. Offset cùng định danh topic

**Giải thích:** Offset chỉ có nghĩa theo partition/topic. Nó xác định vị trí trong log, không phải khóa metric.

</details>

### Câu L14-19

Tình huống · Nguồn slide L14, tr. 19

Exporter phát payload lỗi schema nhưng kiểm toán cần chứng cứ. Chiến lược nào đúng qua các vùng?

- A. Tạo một KPI riêng cho từng payload rồi coi hợp lệ
- B. Giữ bản raw và ghi lý do từ chối khi kiểm/chuẩn hóa, không đưa bản lỗi vào Gold
- C. Xóa vĩnh viễn Bronze để số liệu sạch
- D. Chuyển mọi lỗi thành NULL và ghi thẳng Gold

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Giữ bản raw và ghi lý do từ chối khi kiểm/chuẩn hóa, không đưa bản lỗi vào Gold

**Giải thích:** Có thể lưu raw để điều tra mà vẫn ngăn dữ liệu lỗi vào đầu ra.

</details>

### Câu L14-20

Đọc code hoặc tính tay · Nguồn slide L14, tr. 12, 19, 32

Trong 1.000 event Bronze có 50 lỗi validate và 30 bản lặp trong 950 event hợp lệ. Sau loại lỗi và dedup, Silver có bao nhiêu hàng giả sử mỗi bản lặp loại đúng một hàng?

- A. 920
- B. 950
- C. 1.000
- D. 970

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 920

**Giải thích:** 1.000 − 50 − 30 = 920. Tách rejected và duplicate giúp đối chiếu nguồn.

</details>

### Câu L14-21

Tình huống · Nguồn slide L14, tr. 12, 17–19

API gửi lại cùng đo của một trạm, nhưng record thứ hai có ingest time mới. Silver nên phân biệt gì?

- A. Mọi bản ingest khác giờ bắt buộc là sự kiện nghiệp vụ mới
- B. Khóa nghiệp vụ của phép đo và chính sách chọn phiên bản theo metadata
- C. Cứ chọn bản nào rơi vào file lớn hơn
- D. Chỉ dùng giá trị đo làm khóa, bỏ trạm và thời gian

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Khóa nghiệp vụ của phép đo và chính sách chọn phiên bản theo metadata

**Giải thích:** Ingest time nói lúc nhận. Kiểm trùng/cập nhật cần khóa theo thực thể và khoảng đo.

</details>

### Câu L14-22

Áp dụng · Nguồn slide L14, tr. 12, 19

**Chọn 2 đáp án.** Hai việc nào thường hợp ở Silver hơn Bronze raw?

- A. Đổi payload trước khi giữ chứng cứ nguyên trạng
- B. Tạo dashboard cuối cho người dùng
- C. Giải quyết bản trùng theo quy tắc nghiệp vụ
- D. Chuẩn đơn vị và kiểu dữ liệu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Giải quyết bản trùng theo quy tắc nghiệp vụ; D. Chuẩn đơn vị và kiểu dữ liệu

**Giải thích:** Silver là lớp diễn giải và chuẩn hóa. Bronze lưu dữ liệu đủ để giải thích quyết định đó.

</details>

### Câu L14-23

Tình huống · Nguồn slide L14, tr. 16–19, 37

Kafka retention chỉ còn vài ngày, cần backfill hơn một tháng. Giải pháp nào nếu Bronze lưu đủ lịch sử?

- A. Khởi động lại producer để tự suy ra tháng trước
- B. Chỉ đổi group ID rồi đọc lại offset đã hết hạn
- C. Tái tạo Silver từ số tổng Gold mà không giữ bản ghi
- D. Replay từ Bronze được lưu cho thời đoạn thiếu vào quy trình chuẩn hóa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Replay từ Bronze được lưu cho thời đoạn thiếu vào quy trình chuẩn hóa

**Giải thích:** Tái xử lý cần raw đủ độ chi tiết. Offset đã hết hạn không trả payload.

</details>

### Câu L14-24

Tình huống · Nguồn slide L14, tr. 17–19, 26

Biến đổi nhiều bản ghi thành feature cửa sổ gần realtime và cần state. Thành phần nào hợp vai trò nhất?

- A. Spark Structured Streaming hoặc Flink thực hiện phép stateful
- B. Airflow sensor tự tổng hợp mọi record
- C. Catalog trả trực tiếp feature chưa tính
- D. dbt chỉ khai báo tên bảng mà không chạy engine

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Spark Structured Streaming hoặc Flink thực hiện phép stateful

**Giải thích:** Phép stateful cần một engine xử lý stream. Điều phối và catalog không thực hiện feature engineering.

</details>

## Chất lượng và điều phối

### Câu L14-25

Áp dụng · Nguồn slide L14, tr. 21–26

**Chọn 2 đáp án.** Hai công việc nào thường ưu tiên Spark hoặc Flink trong kiến trúc bài giảng?

- A. Tính feature cửa sổ có state trên stream
- B. Chỉ khai báo not_null cho một schema mart
- C. Mart SQL đã chuẩn hóa, trọng tâm docs và test đơn giản
- D. Join có shuffle rất lớn hoặc UDF tùy chỉnh nặng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tính feature cửa sổ có state trên stream; D. Join có shuffle rất lớn hoặc UDF tùy chỉnh nặng

**Giải thích:** Compute lớn và trạng thái streaming phù hợp engine; dbt tổ chức mart và contract SQL.

</details>

### Câu L14-26

Kiến thức nền · Nguồn slide L14, tr. 22–25

Thứ tự lớp model thường dùng trong dbt ở ví dụ là gì?

- A. Staging → intermediate → marts
- B. Gold → checkpoint → split
- C. Marts → staging → raw không qua nguồn
- D. Intermediate → marts → source metadata

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Staging → intermediate → marts

**Giải thích:** Staging chuẩn hóa đầu vào, intermediate ghép/biến đổi, mart phục vụ đầu ra.

</details>

### Câu L14-27

Áp dụng · Nguồn slide L14, tr. 29–32

Kiểm nào phát hiện khóa ngoại khách hàng không tồn tại trong dimension?

- A. Kiểm relationships giữa fact và dimension
- B. Chỉ unique trên khóa fact
- C. Chỉ freshness trên Bronze
- D. Chỉ not_null trên khóa fact

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Kiểm relationships giữa fact và dimension

**Giải thích:** Khóa có thể khác NULL và duy nhất nhưng vẫn không trỏ tới bản ghi cha. Relationships kiểm quan hệ đó.

</details>

### Câu L14-28

Tình huống · Nguồn slide L14, tr. 28–32

Freshness qua ngưỡng, dữ liệu mới chỉ đủ 12/24 giờ. Quality gate nên kiểm thêm gì?

- A. Độ phủ theo khoảng thời gian/trạm ngoài thời điểm bản mới nhất
- B. Kết quả SQL có tiêu đề cột
- C. Chỉ cột trạm có tên không rỗng
- D. Chỉ số CPU thấp ở Airflow

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Độ phủ theo khoảng thời gian/trạm ngoài thời điểm bản mới nhất

**Giải thích:** Một record gần đây có thể làm freshness đạt dù nhiều khoảng bị thiếu.

</details>

### Câu L14-29

Áp dụng · Nguồn slide L14, tr. 29–32

**Chọn 2 đáp án.** Hai kiểm thử nào phù hợp trước publish Gold?

- A. Giá trị metric trong phạm vi nghiệp vụ mong đợi
- B. Unique trên khóa được công bố
- C. Chỉ kiểm giá trị trung bình của bảng, bỏ qua các hàng vi phạm
- D. Chỉ đếm số worker của Kafka

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Giá trị metric trong phạm vi nghiệp vụ mong đợi; B. Unique trên khóa được công bố

**Giải thích:** Hợp đồng dữ liệu phải kiểm khóa và giá trị. Số worker không cho biết dữ liệu đúng.

</details>

### Câu L14-30

Kiến thức nền · Nguồn slide L14, tr. 34–35

DAG thể hiện điều gì ngoài lịch chạy?

- A. Cách partition SQL của từng file không cần metadata
- B. Nội dung tất cả phiên bản snapshot
- C. Phụ thuộc giữa các task và trạng thái thực thi
- D. Mọi dữ liệu lưu trực tiếp trong scheduler

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Phụ thuộc giữa các task và trạng thái thực thi

**Giải thích:** Phụ thuộc mô tả task nào phải hoàn thành trước. DAG quan sát kết quả, không thay nơi lưu dữ liệu.

</details>

### Câu L14-31

Tình huống · Nguồn slide L14, tr. 35–37

Task tạo bảng thành công, task test lỗi tạm thời. Khi retry, ưu tiên gì để không chạy lặp hiệu ứng nghiệp vụ?

- A. Đặt publish chạy trước kiểm thử để tránh retry
- B. Retry task kiểm thử hoặc dùng bước ghi idempotent khi phải chạy lại
- C. Luôn tạo thêm dòng Gold cho mỗi attempt
- D. Bỏ retry và bỏ log lần lỗi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Retry task kiểm thử hoặc dùng bước ghi idempotent khi phải chạy lại

**Giải thích:** Retry cần tách tác vụ và thiết kế ghi lại an toàn. Publish phụ thuộc kiểm thử đạt.

</details>

### Câu L14-32

Áp dụng · Nguồn slide L14, tr. 37

**Chọn 2 đáp án.** Hai cách vận hành đúng với stream chạy dài hạn và batch cuối ngày?

- A. Ngắt stream mỗi lần DAG chạy dù khỏe
- B. Giám sát health cho stream, chỉ restart khi có lý do
- C. Lên lịch batch theo nhu cầu
- D. Tạo một stream mới cùng checkpoint ở mọi lịch

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Giám sát health cho stream, chỉ restart khi có lý do; C. Lên lịch batch theo nhu cầu

**Giải thích:** Stream có vòng đời dài; batch được gọi theo lịch. Hai instance dùng cùng checkpoint dễ xung đột.

</details>

## Phục vụ, đo tác động và hồi phục

### Câu L14-33

Kiến thức nền · Nguồn slide L14, tr. 39–42

SLO chính của dashboard vận hành gần thời gian thực thường là gì trong ví dụ?

- A. Mọi bảng luôn được compact đúng một file
- B. Độ mới/độ trễ dữ liệu nhìn thấy đối với sự kiện nguồn
- C. Câu SQL ngắn nhất tính ký tự
- D. Phải giữ toàn bộ mọi bản raw trong RAM

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Độ mới/độ trễ dữ liệu nhìn thấy đối với sự kiện nguồn

**Giải thích:** SLO phục vụ đo thời gian bản ghi từ nguồn đến kết quả, không chỉ layout.

</details>

### Câu L14-34

Áp dụng · Nguồn slide L14, tr. 39–42

**Chọn 2 đáp án.** Hai đầu ra nào có thể cùng tồn tại trong một lakehouse?

- A. Dữ liệu không nguồn gốc dùng chung một tên với mart
- B. Gold nhẹ cập nhật cho dashboard vận hành
- C. Mart batch đã kiểm thử cho đối soát ngày
- D. UI đọc Bronze để tự áp quy tắc bí mật

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Gold nhẹ cập nhật cho dashboard vận hành; C. Mart batch đã kiểm thử cho đối soát ngày

**Giải thích:** Đường phục vụ khác độ mới nhưng dùng chung nền dữ liệu và hợp đồng đo.

</details>

### Câu L14-35

Đọc code hoặc tính tay · Nguồn slide L14, tr. 39–40

Sự kiện xảy ra 10:00, nhận 10:04, xử lý xong 10:06, dashboard nhìn thấy 10:10. Độ trễ cuối-cuối tính từ event time?

- A. 6 phút
- B. 2 phút
- C. 4 phút
- D. 10 phút

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 10 phút

**Giải thích:** 10:10 − 10:00 = 10 phút. Các giá trị khác chỉ một giai đoạn.

</details>

### Câu L14-36

Tình huống · Nguồn slide L14, tr. 32, 39–43

Dashboard ghi "live" nhưng số liệu đang phát lại lịch sử cho demo. Cách biểu diễn nào tránh nhầm?

- A. Gộp replay với live mà bỏ mode nguồn
- B. Đổi event time thành giờ hiện tại để giao diện có vẻ live
- C. Gắn rõ replay, hiển thị event time và thời điểm nhập/xử lý
- D. So độ trễ replay với cảm biến thời gian thực như nhau

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Gắn rõ replay, hiển thị event time và thời điểm nhập/xử lý

**Giải thích:** Giữ mốc nguồn cho đúng ngữ nghĩa. Mode replay bảo vệ cách diễn giải và kiểm SLA.

</details>

### Câu L14-37

Tình huống · Nguồn slide L14, tr. 13, 37, 39

Sau publish Gold, phát hiện logic join sai. Muốn khôi phục bản hợp lệ nhanh nhưng giữ chứng cứ. Chọn gì?

- A. Upload lại file bất kỳ có tên gần nhất
- B. Đổi schema nói rằng kết quả giống cũ
- C. Xóa toàn bộ Bronze và không ghi lại thời điểm lỗi
- D. Trỏ về bản/snapshot đã duyệt, điều tra và dựng bản sửa riêng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Trỏ về bản/snapshot đã duyệt, điều tra và dựng bản sửa riêng

**Giải thích:** Bản đã duyệt trợ phục hồi phục vụ. Giữ raw, metadata và lịch sử giúp điều tra.

</details>

### Câu L14-38

Áp dụng · Nguồn slide L14, tr. 32, 39–43

**Chọn 2 đáp án.** Hai phép đối chiếu nào cần có khi nhận báo cáo KPI giảm đột ngột?

- A. Tăng số vCPU rồi coi KPI sẽ trở lại
- B. So mẫu và số đếm Bronze → Silver → Gold theo cùng khoảng
- C. Xem độ mới và kết quả kiểm tra chất lượng nguồn
- D. Chỉ so tổng Gold hiện tại với tháng trước, không giữ cùng phạm vi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. So mẫu và số đếm Bronze → Silver → Gold theo cùng khoảng; C. Xem độ mới và kết quả kiểm tra chất lượng nguồn

**Giải thích:** Cần phân biệt biến động thật với thiếu dữ liệu hoặc lỗi xử lý; số liệu từng lớp định vị chỗ lệch.

</details>

### Câu L14-39

Tình huống · Nguồn slide L14, tr. 39–45

BI dùng score của một mô hình vào báo cáo theo kỳ. Muốn audit sáu tháng sau cần lưu gì cạnh chỉ số?

- A. Chỉ ID tiến trình Trino không còn chạy
- B. Chỉ tên biểu đồ và theme
- C. Chỉ số dòng hiện tại của một bảng không liên quan
- D. Mốc dữ liệu hoặc snapshot, model version, thời điểm scoring và logic KPI liên quan

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Mốc dữ liệu hoặc snapshot, model version, thời điểm scoring và logic KPI liên quan

**Giải thích:** Tái lập cần biết phiên bản đầu vào và phép tính. Tên hiển thị không thay lineage.

</details>

### Câu L14-40

Tình huống · Nguồn slide L14, tr. 35–44

Cả mart batch và dashboard live cần dữ liệu chung, nhưng báo cáo live thiếu một phần đến muộn. Chính sách nào phù hợp?

- A. Đổi giá trị thiếu thành 0 rồi coi đã đủ
- B. Gộp mọi số live và final bằng phép cộng
- C. Ghi mức độ bao phủ bản live, đối chiếu và cập nhật bản chính thức sau backfill
- D. Tắt mọi kiểm thử để tăng tốc publish

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Ghi mức độ bao phủ bản live, đối chiếu và cập nhật bản chính thức sau backfill

**Giải thích:** Bản tạm và bản chính thức khác độ hoàn chỉnh. Quy tắc thay thế phải có thể kiểm và giải thích.

</details>

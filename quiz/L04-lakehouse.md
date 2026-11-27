# L04 - Data Lakehouse và Iceberg

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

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

Lakehouse thêm tính chất bảng trên các tệp phân tích; không bắt mọi truy vấn chạy trong RAM hay lưu ở một máy.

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

Manifest là metadata trỏ đến tệp và không chứa toàn bộ giá trị từng dòng.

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

Đường dẫn vật lý hữu ích khi debug, nhưng truy vấn nghiệp vụ viết trên cột gốc; hidden partition không tự chọn layout tối ưu.

</details>

### Câu L04-04

Áp dụng · Nguồn slide L04, tr. 14, 17

Dashboard đang đọc snapshot S73 sau hai commit sửa và xóa số liệu. Nhóm cần chạy lại đúng báo cáo từ S71 mà dashboard vẫn đọc S73 trong lúc đối chiếu. Cách nào phù hợp nhất?

- A. Đọc as-of S71 trong truy vấn đối chiếu
- B. Rollback toàn bảng về S71 rồi truy vấn
- C. Đọc S73 và lọc ingest_ts trước mốc S71
- D. Đọc mọi file trong thư mục được tạo trước S73

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Đọc as-of S71 trong truy vấn đối chiếu

**Giải thích:** Đọc as-of S71 dùng đúng tập tệp của S71 mà không thay snapshot hiện hành. Rollback đổi trạng thái phục vụ. Lọc thời gian trên S73 không phục hồi hàng đã xóa hoặc giá trị đã sửa. Tên và mốc tạo file không xác định file thuộc snapshot nào.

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

Schema evolution đổi cấu trúc cột; compaction chủ yếu đổi cách gom file. Cả hai không có cùng mục tiêu với đổi partition spec.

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

Giữ bản gốc ở Bronze cho phép replay và đối chiếu. Nếu chỉ bỏ trùng khi tổng hợp Gold, nhiều consumer có thể xử lý lặp theo cách khác nhau.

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

Các file chưa commit có thể tồn tại vật lý. Liệt kê mọi đường dẫn đọc nhiều hơn tập tệp mà snapshot công nhận.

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

Hai catalog độc lập có thể trỏ tới lịch sử khác nhau. Cùng bucket chưa bảo đảm đọc cùng bảng.

</details>

## Lake, warehouse và hợp đồng bảng

### Câu L04-09

Kiến thức nền · Nguồn slide L04, tr. 5–7

Hạn chế nào của kho tệp đơn thuần được open table format giải quyết trực tiếp?

- A. Thay hoàn toàn chính sách phân quyền
- B. Quản lý phiên bản bảng và cập nhật tập tệp một cách nhất quán
- C. Gán CPU cho từng Spark executor
- D. Tăng băng thông vật lý của NIC

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Quản lý phiên bản bảng và cập nhật tập tệp một cách nhất quán

**Giải thích:** Metadata bảng quản lý trạng thái logic. Hạ tầng mạng, cấp CPU và phân quyền thuộc lớp khác.

</details>

### Câu L04-10

Áp dụng · Nguồn slide L04, tr. 6–9

Dữ liệu huấn luyện và BI cùng đọc bản ghi đã chuẩn hóa. Lựa chọn nào giảm sao chép và tránh lệch phiên bản?

- A. Chép mọi file qua ổ cục bộ của người dùng
- B. Xuất riêng CSV cho mỗi truy vấn
- C. Cho hai engine dùng chung bảng đã commit với hợp đồng mở
- D. Ghi hai bảng độc lập rồi đối chiếu theo tên tùy ý

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Cho hai engine dùng chung bảng đã commit với hợp đồng mở

**Giải thích:** Chia sẻ hợp đồng bảng giúp gặp cùng trạng thái khi dùng cùng snapshot. Export tạo thêm bản sao phải quản lý.

</details>

### Câu L04-11

Kiến thức nền · Nguồn slide L04, tr. 8, 11–12

Cặp nào phân biệt đúng Parquet và Iceberg?

- A. Parquet là định dạng file, Iceberg là định dạng bảng quản lý tập file
- B. Cả hai là cùng một định dạng chỉ khác phần mở rộng
- C. Iceberg là codec trong từng cột Parquet
- D. Parquet là catalog quản lý nhiều Iceberg namespace

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Parquet là định dạng file, Iceberg là định dạng bảng quản lý tập file

**Giải thích:** File và bảng thuộc hai mức. Một bảng Iceberg có thể dùng nhiều file Parquet.

</details>

### Câu L04-12

Áp dụng · Nguồn slide L04, tr. 8, 11–12

**Chọn 2 đáp án.** Hai thành phần nào thuộc hợp đồng bảng trong slide?

- A. IP tĩnh của từng người truy vấn
- B. Trạng thái hoặc phiên bản bảng
- C. Số thread của BI client
- D. Schema có metadata

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Trạng thái hoặc phiên bản bảng; D. Schema có metadata

**Giải thích:** Hợp đồng thuộc dữ liệu và cách đọc. Cấu hình từng client không xác định trạng thái bảng.

</details>

### Câu L04-13

Tình huống · Nguồn slide L04, tr. 6–9

Một nhóm đã có warehouse cho báo cáo ổn định và muốn thêm dữ liệu log lớn để phân tích linh hoạt. Bài giảng cho phép phương án nào?

- A. Buộc chuyển toàn bộ warehouse thành CSV trước
- B. Cùng tồn tại warehouse và lakehouse theo nhu cầu tải
- C. Chỉ giữ dashboard, bỏ lưu dữ liệu dài hạn
- D. Thay pipeline mọi ứng dụng bằng cùng một job

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Cùng tồn tại warehouse và lakehouse theo nhu cầu tải

**Giải thích:** Các mô hình có thể bổ trợ; điểm chọn là workload và yêu cầu quản trị.

</details>

### Câu L04-14

Tình huống · Nguồn slide L04, tr. 11–12

Hai job ghi dữ liệu và người đọc cần thấy trạng thái nhất quán. Cần đọc qua lớp nào thay vì wildcard mọi file?

- A. Danh sách file sắp theo kích thước
- B. Snapshot/metadata của open table format
- C. Cột ingest_ts tự suy ra file nào thuộc bảng
- D. Dùng checksum tên file làm schema

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Snapshot/metadata của open table format

**Giải thích:** Trạng thái commit do giao thức bảng xác định. Dấu thời gian và tên file không xác định snapshot.

</details>

### Câu L04-15

Áp dụng · Nguồn slide L04, tr. 7, 12, 14

Engine SQL đổi phiên bản nhưng vẫn đọc được metadata và file của bảng. Điều nào cần giữ để không đổi hợp đồng dữ liệu?

- A. Cấu hình bộ nhớ từng lần chạy
- B. Số worker phải giống lần trước
- C. Tên thư mục cục bộ của executor
- D. Tên/kiểu cột được công bố và snapshot mục tiêu khi tái lập kết quả

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Tên/kiểu cột được công bố và snapshot mục tiêu khi tái lập kết quả

**Giải thích:** Tái lập phụ thuộc dữ liệu và schema. Tài nguyên thực thi có thể thay đổi.

</details>

### Câu L04-16

Tình huống · Nguồn slide L04, tr. 6, 11–12

Chuyển từ file đơn sang bảng lakehouse nhưng giữ nguyên filter. Điều nào chưa thể cam kết nếu chưa đo?

- A. Có thể mô tả phiên bản bảng bằng metadata
- B. Các tệp dữ liệu vẫn được lưu ở tầng file
- C. Mọi truy vấn sẽ nhanh hơn trong mọi cấu hình
- D. Có thể dùng engine tương thích để đọc qua hợp đồng bảng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Mọi truy vấn sẽ nhanh hơn trong mọi cấu hình

**Giải thích:** Độ nhanh còn do layout, truy vấn, file size và engine. Metadata không đảm bảo tăng tốc vô điều kiện.

</details>

## Snapshot, commit và time travel

### Câu L04-17

Kiến thức nền · Nguồn slide L04, tr. 14, 17

Snapshot ID chọn đối tượng nào khi time travel?

- A. Một partition vật lý duy nhất
- B. Trạng thái của bảng tại một commit
- C. Một process ID của Spark
- D. Một nhóm row trong đúng một file

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Trạng thái của bảng tại một commit

**Giải thích:** Snapshot bao quát trạng thái bảng. Một snapshot có thể tham chiếu nhiều file và partition.

</details>

### Câu L04-18

Đọc code hoặc tính tay · Nguồn slide L04, tr. 14, 17

S1 có F1, F2. Commit S2 thay F2 bằng F3 và giữ F1. Đọc as-of S1 và as-of S2 lần lượt dùng tập file nào?

- A. S1: F1/F3; S2: F1/F2
- B. S1: F2; S2: F3
- C. S1: F1/F2; S2: F1/F3
- D. Cả hai: F1/F2/F3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. S1: F1/F2; S2: F1/F3

**Giải thích:** Mỗi snapshot dùng đúng file được tham chiếu. File dùng chung F1 không biến mất khỏi snapshot mới.

</details>

### Câu L04-19

Áp dụng · Nguồn slide L04, tr. 14, 17

**Chọn 2 đáp án.** Để tái lập lời giải một báo cáo, hai thông tin nào hữu ích nhất?

- A. Số thread của trình duyệt
- B. Kích thước của file mới nhất chưa commit
- C. ID snapshot đã đọc
- D. Phiên bản câu SQL hoặc tham số báo cáo

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. ID snapshot đã đọc; D. Phiên bản câu SQL hoặc tham số báo cáo

**Giải thích:** Cùng dữ liệu và logic truy vấn là hai điều kiện khác nhau. Tệp mới ngoài snapshot không liên quan.

</details>

### Câu L04-20

Tình huống · Nguồn slide L04, tr. 14, 17

S1 được tạo trước khi UPDATE một hàng. Cần thấy giá trị trước sửa mà dashboard khác vẫn đọc hiện tại. Cách nào đúng?

- A. Đọc file ghi sau UPDATE và giả định giá trị cũ còn đó
- B. Tạo filter ingest_ts trên snapshot hiện tại để khôi phục mọi bản xóa
- C. Rollback bảng rồi công bố lại
- D. Chạy truy vấn riêng as-of S1

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Chạy truy vấn riêng as-of S1

**Giải thích:** As-of đọc riêng lịch sử. Rollback có thể đổi hiện tại; filter hiện tại không khôi phục giá trị đã mất khỏi snapshot đó.

</details>

### Câu L04-21

Tình huống · Nguồn slide L04, tr. 17

Một báo cáo lưu ID S9; sau lịch dọn dẹp S9 không còn được catalog giữ. Cần điều gì nếu phải phục dựng lâu dài?

- A. Chính sách giữ snapshot/file hoặc bản lưu độc lập phù hợp thời hạn
- B. Gắn timestamp cũ vào commit mới
- C. Tăng số reader và truy vấn lại ID cũ
- D. Đổi số partition của bảng hiện tại

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Chính sách giữ snapshot/file hoặc bản lưu độc lập phù hợp thời hạn

**Giải thích:** ID không chứa payload và chỉ hữu ích khi metadata và dữ liệu tương ứng còn đọc được.

</details>

### Câu L04-22

Tình huống · Nguồn slide L04, tr. 14, 17

**Chọn 2 đáp án.** Thấy file mới trong bucket nhưng SELECT bảng chưa thấy hàng. Hai kiểm tra nào chẩn đoán đúng tầng?

- A. Reader đã dùng buộc refresh cache của tất cả dashboard chưa
- B. Reader đang ghim snapshot nào
- C. Số tệp mới có đúng bằng số tác vụ ghi hay không
- D. Job đã commit snapshot thành công chưa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Reader đang ghim snapshot nào; D. Job đã commit snapshot thành công chưa

**Giải thích:** Tồn tại vật lý không đồng nghĩa với hiện diện trong snapshot được đọc.

</details>

### Câu L04-23

Áp dụng · Nguồn slide L04, tr. 14, 17

Một commit thêm nhiều file. Cho người đọc biết commit theo cách nào để họ nhìn cùng một tập file?

- A. Thông báo thứ tự file upload và cho tự ghép
- B. Cho đọc theo snapshot đã commit
- C. Gửi danh sách tên file đã chạy thử, bỏ thông tin snapshot
- D. Xóa metadata để buộc reader tự tìm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Cho đọc theo snapshot đã commit

**Giải thích:** Snapshot tập hợp file nhất quán khi commit, tránh reader chọn file theo tiến độ vật lý.

</details>

### Câu L04-24

Đọc code hoặc tính tay · Nguồn slide L04, tr. 14, 17

Tệp vật lý P1, P2, P3 tồn tại. Snapshot được query chỉ trỏ P1 và P3; P2 có 500 dòng. P2 đóng góp bao nhiêu dòng?

- A. 0
- B. Một phần tùy partition vật lý
- C. 500
- D. 500 nếu query dùng SELECT *

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 0

**Giải thích:** Projection ảnh hưởng cột, không đổi tập file theo snapshot. P2 không nằm trong tập đọc.

</details>

## Hidden partitioning và evolution

### Câu L04-25

Kiến thức nền · Nguồn slide L04, tr. 15–16

Iceberg hỗ trợ partition từ timestamp bằng transform. Cột partition cần xuất hiện thế nào trong filter nghiệp vụ?

- A. Chỉ lọc được chuỗi tên file
- B. Tắt metadata để query tự suy ra từ file
- C. Lọc timestamp gốc, engine có thể ánh xạ theo spec
- D. Bắt buộc ghi đúng tên folder ngày

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Lọc timestamp gốc, engine có thể ánh xạ theo spec

**Giải thích:** Hidden partition cho phép planner suy ra partition từ điều kiện trên cột.

</details>

### Câu L04-26

Áp dụng · Nguồn slide L04, tr. 15–16

Bảng partition theo ngày, truy vấn lọc từ 10:00 đến 11:00 ngày 3/4. Điều nào đúng?

- A. Phải quét cả lịch sử vì lọc không đặt tên folder
- B. Có thể bỏ partition ngày khác, vẫn cần áp filter giờ trong ngày phù hợp
- C. Mọi bản ghi của ngày 3/4 đều phù hợp
- D. Partition theo ngày thay thế lọc chính xác theo giờ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Có thể bỏ partition ngày khác, vẫn cần áp filter giờ trong ngày phù hợp

**Giải thích:** Partition pruning giảm phạm vi. Bộ lọc dòng vẫn xác định giờ chính xác.

</details>

### Câu L04-27

Đọc code hoặc tính tay · Nguồn slide L04, tr. 15–16

Có 30 partition ngày, mỗi ngày 10 file. Filter ba ngày, pruning hoàn hảo theo ngày. Tối đa bao nhiêu file trong các partition ứng viên trước pruning file?

- A. 270
- B. 3
- C. 30
- D. 300

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 30

**Giải thích:** Ba ngày nhân mười file mỗi ngày. Thống kê file có thể giảm thêm sau bước này.

</details>

### Câu L04-28

Áp dụng · Nguồn slide L04, tr. 16

**Chọn 2 đáp án.** Hai thay đổi nào là schema evolution chứ không phải partition evolution?

- A. Thêm cột mới
- B. Đổi transform từ month sang day
- C. Đổi tên cột và theo dõi ID ổn định
- D. Chuyển phân vùng từ timestamp sang region

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Thêm cột mới; C. Đổi tên cột và theo dõi ID ổn định

**Giải thích:** Schema quản lý trường và định danh. Spec partition quản lý layout.

</details>

### Câu L04-29

Tình huống · Nguồn slide L04, tr. 16

Một cột được đổi tên nhưng file cũ vẫn chứa dữ liệu cho cột đó. Metadata nào giúp ánh xạ đúng trường qua các phiên bản?

- A. Timestamp của job đọc
- B. Tên thư mục chứa file
- C. Số index của dòng đầu tiên
- D. ID cột ổn định

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. ID cột ổn định

**Giải thích:** ID ổn định giúp nhận đúng cột qua đổi tên; vị trí vật lý không đủ làm định danh.

</details>

### Câu L04-30

Tình huống · Nguồn slide L04, tr. 15–16

Bảng cũ theo tháng, file mới theo ngày. Khi đọc cả hai giai đoạn, planner cần làm gì?

- A. Dùng filter theo tên thư mục mới và bỏ metadata
- B. Ép tất cả file cũ có layout ngày mà không rewrite
- C. Áp pruning theo spec tương ứng của từng nhóm file
- D. Bỏ dữ liệu tháng vì spec chỉ hỗ trợ một loại

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Áp pruning theo spec tương ứng của từng nhóm file

**Giải thích:** Các spec có thể cùng tồn tại; từng file được đánh giá theo layout của chính nó.

</details>

### Câu L04-31

Tình huống · Nguồn slide L04, tr. 15–16

Cần vừa có lookup theo khách hàng vừa tổng hợp theo ngày. Có nên chọn mỗi khách hàng một partition chỉ vì ID rất chi tiết?

- A. Luôn chọn partition theo trường nhiều giá trị nhất
- B. Dùng partition cho mọi cột mà không đo I/O
- C. Luôn chọn partition theo trường có ít ký tự nhất
- D. Cân nhắc cardinality, file nhỏ và mẫu truy vấn trước khi chọn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Cân nhắc cardinality, file nhỏ và mẫu truy vấn trước khi chọn

**Giải thích:** Layout tối ưu cân bằng khả năng bỏ qua dữ liệu và chi phí quá nhiều partition hoặc file.

</details>

### Câu L04-32

Áp dụng · Nguồn slide L04, tr. 14–16

**Chọn 2 đáp án.** Hai dấu hiệu nào trực tiếp chứng minh filter đã giảm đọc I/O?

- A. Số byte dữ liệu đọc giảm với cùng dữ liệu và projection
- B. Số file ứng viên giảm
- C. Tên partition có thêm tiền tố
- D. Số cột schema thay đổi vì đổi tên

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Số byte dữ liệu đọc giảm với cùng dữ liệu và projection; B. Số file ứng viên giảm

**Giải thích:** Đo phạm vi và khối lượng đọc phản ánh hiệu quả thực tế. Tên/cấu trúc không đủ.

</details>

## Medallion và quyết định triển khai

### Câu L04-33

Kiến thức nền · Nguồn slide L04, tr. 19

Điểm giống nhau quan trọng của Iceberg, Delta và Hudi trong bài?

- A. Chỉ lưu được dữ liệu trong cơ sở dữ liệu cục bộ
- B. Mọi tính năng và giao thức tương thích byte-for-byte
- C. Bổ sung quản lý bảng có metadata trên dữ liệu hồ
- D. Cả ba chỉ là công cụ lập lịch công việc

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Bổ sung quản lý bảng có metadata trên dữ liệu hồ

**Giải thích:** Các format giải quyết lớp bảng tương tự nhưng có cơ chế và hệ sinh thái riêng.

</details>

### Câu L04-34

Tình huống · Nguồn slide L04, tr. 19

Muốn dùng nhiều engine với một table format. Tiêu chí chọn nào phải kiểm thực tế trước?

- A. Các engine cần dùng hỗ trợ đúng thao tác đọc/ghi và metadata của format
- B. Chỉ xem codec nén của một file mẫu
- C. Tất cả các format chắc chắn hỗ trợ mọi engine giống nhau
- D. Mọi engine có đọc được tệp Parquet độc lập với catalog không

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Các engine cần dùng hỗ trợ đúng thao tác đọc/ghi và metadata của format

**Giải thích:** Cùng có table format không đảm bảo cùng ma trận tính năng ở từng engine.

</details>

### Câu L04-35

Áp dụng · Nguồn slide L04, tr. 20

**Chọn 2 đáp án.** Cặp đầu ra nào phù hợp nhất với Gold?

- A. Nhật ký ingest nguyên trạng
- B. Payload Kafka chưa parse
- C. Tổng doanh thu ngày
- D. Bảng đặc trưng phục vụ mô hình

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tổng doanh thu ngày; D. Bảng đặc trưng phục vụ mô hình

**Giải thích:** Gold là hợp đồng phục vụ phân tích/ML. Hai đầu ra thô thuộc Bronze.

</details>

### Câu L04-36

Tình huống · Nguồn slide L04, tr. 20

Cần sửa chuẩn hóa đơn vị từ Bronze và chạy lại một tháng với logic mới. Bắt đầu ở đâu để giữ khả năng đối chiếu?

- A. Xóa dấu thời gian ingest ở mọi lớp
- B. Replay dữ liệu Bronze sang Silver đã sửa rồi tạo Gold mới
- C. Chỉ nhân hệ số trên mọi hàng Gold không xem nguồn
- D. Ghi đè payload nguồn theo quy tắc mới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Replay dữ liệu Bronze sang Silver đã sửa rồi tạo Gold mới

**Giải thích:** Giữ nguyên đầu vào giúp so kết quả giữa các phiên bản quy tắc và tránh sửa sai lịch sử.

</details>

### Câu L04-37

Tình huống · Nguồn slide L04, tr. 20–21

Dashboard vô tình đọc Bronze và đếm nhiều lần các sự kiện lặp. Sửa trực tiếp ở thiết kế nào?

- A. Thêm snapshot mỗi phút nhưng giữ truy vấn Bronze
- B. Nén payload theo codec khác
- C. Tăng replication của object
- D. Dùng bảng Silver đã chuẩn hóa để xây chỉ số Gold và cấp cho dashboard

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Dùng bảng Silver đã chuẩn hóa để xây chỉ số Gold và cấp cho dashboard

**Giải thích:** Chống trùng là quy tắc logic của lớp chuẩn hóa; layout và tần số commit không đổi phép đếm.

</details>

### Câu L04-38

Áp dụng · Nguồn slide L04, tr. 12, 14, 20

**Chọn 2 đáp án.** Nhóm muốn so KPI chỉ theo phạm vi được phê duyệt. Hai metadata đầu ra nào giúp kiểm tra?

- A. Snapshot hoặc lần xuất bản Gold
- B. ID process ngẫu nhiên của một reader
- C. Định nghĩa chỉ tiêu và kỳ tổng hợp
- D. Tên máy gắn đĩa tạm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Snapshot hoặc lần xuất bản Gold; C. Định nghĩa chỉ tiêu và kỳ tổng hợp

**Giải thích:** Phiên bản và ngữ nghĩa KPI giúp đối chiếu cùng trạng thái và cách tính.

</details>

### Câu L04-39

Tình huống · Nguồn slide L04, tr. 14, 17, 20

Job tạo Gold mới nhưng kiểm thử chưa xong. Quyết định nào giữ kết quả ổn định cho người dùng?

- A. Giữ bản đang phục vụ, chỉ chuyển đầu đọc sau khi bản mới đạt kiểm thử
- B. Buộc dashboard đọc bản đầu tiên có timestamp mới
- C. Đổi tên Gold cũ thành Bronze để người xem tự chọn
- D. Xóa mọi phiên bản trước rồi chạy kiểm thử

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Giữ bản đang phục vụ, chỉ chuyển đầu đọc sau khi bản mới đạt kiểm thử

**Giải thích:** Tách bước tạo và phát hành giúp người dùng vẫn thấy bản đã được kiểm tra.

</details>

### Câu L04-40

Tình huống · Nguồn slide L04, tr. 14–17, 20

Muốn gộp file nhỏ nhưng bảo toàn dữ liệu và so trước/sau. Phép kiểm nào mạnh hơn chỉ so số file?

- A. So snapshot của hai ngày có khối lượng khác nhau
- B. Chỉ xem file mới có tên khác
- C. So bản ghi hoặc aggregate hợp lệ của hai snapshot cùng dữ liệu, đồng thời đo số file
- D. Chỉ đo thời gian upload

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. So bản ghi hoặc aggregate hợp lệ của hai snapshot cùng dữ liệu, đồng thời đo số file

**Giải thích:** Số file đo layout, còn đối chiếu nội dung xác nhận thay đổi vật lý không đổi kết quả logic.

</details>

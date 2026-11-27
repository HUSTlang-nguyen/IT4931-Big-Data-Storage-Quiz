# L03 - Hadoop Distributed File System

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

### Câu L03-01

Kiến thức nền · Nguồn slide L03, tr. 9, 12–13 · Chuyển thể từ [CS101 câu 16, tr. 4](../course-docs/README.md#cs101)

Ai gửi heartbeat định kỳ để báo rằng DataNode vẫn hoạt động?

- A. Client ghi gửi cho NameNode thay DataNode
- B. NameNode gửi cho từng DataNode để nhận block
- C. NameNode dự phòng gửi cho client thay DataNode
- D. DataNode gửi cho NameNode

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. DataNode gửi cho NameNode

**Giải thích:** DataNode chủ động gửi heartbeat. NameNode dùng thông tin đó để theo dõi trạng thái của các DataNode.

Đảo chiều heartbeat sẽ nhầm với cơ chế NameNode chủ động thăm dò; DataNode gửi heartbeat và block report với vai trò khác nhau.

</details>

### Câu L03-02

Kiến thức nền · Nguồn slide L03, tr. 15–16 · Chuyển thể từ [SCAN câu 3, tr. 1](../course-docs/README.md#scan)

Rack awareness dựa trực tiếp vào thông tin nào?

- A. Ánh xạ tên tệp với quyền truy cập UNIX
- B. Ánh xạ DataNode với rack mà nó thuộc về
- C. Ánh xạ DataNode với số reducer còn rảnh
- D. Ánh xạ tên block với khóa của một truy vấn SQL

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Ánh xạ DataNode với rack mà nó thuộc về

**Giải thích:** Biết vị trí rack giúp NameNode bố trí bản sao theo miền lỗi thay vì chỉ chọn các máy khác nhau trong cùng rack.

Giá trị của ánh xạ nút–rack là phân biệt các bản sao độc lập với các bản sao cùng miền lỗi.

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

Điểm dễ nhầm là chữ Secondary không chỉ vai trò Standby của HA, vốn dùng để chuyển tiếp phục vụ.

</details>

### Câu L03-04

Áp dụng · Nguồn slide L03, tr. 18 · Chuyển thể từ [CS101 câu 25, tr. 6](../course-docs/README.md#cs101)

Một client cần đọc tệp HDFS. Trình tự nào mô tả đúng đường đọc?

- A. Hỏi NameNode vị trí block, rồi đọc dữ liệu từ DataNode
- B. Yêu cầu NameNode đọc và chuyển tiếp toàn bộ byte về client
- C. Hỏi DataNode quản lý namespace, rồi đọc byte từ NameNode
- D. Lấy tất cả block từ YARN mà không hỏi vị trí

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Hỏi NameNode vị trí block, rồi đọc dữ liệu từ DataNode

**Giải thích:** NameNode trả metadata vị trí block. Dữ liệu thực đi từ DataNode đến client.

NameNode trả vị trí; đưa mọi byte qua nó sẽ biến metadata server thành nút nghẽn đường đọc.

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

128 × 2 = 256 MiB còn dư 4 MiB. Sáu bản sao chỉ là của hai block đầy.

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

Row formats thuận lợi hơn khi thường đọc cả bản ghi. Chúng không cung cấp lợi ích chiếu cột tương đương.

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

Mất một máy trong rack có thể vẫn đọc được; mất chung rack mới là rủi ro mà phân bố bản sao tránh được.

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

NameNode tham gia cấp block nhưng không chuyển tiếp payload. ACK từ sau về trước phản ánh tiến độ toàn chuỗi.

</details>

## Block, metadata và vai trò

### Câu L03-09

Kiến thức nền · Nguồn slide L03, tr. 5–7

HDFS che giấu vị trí lưu các phần của tệp cho client bằng cách nào?

- A. Cung cấp namespace chung và phân giải tệp sang các block
- B. Nhân đôi tên tệp ở client theo số nút
- C. Buộc người dùng chỉ định đường dẫn đĩa của từng DataNode
- D. Ghép mọi block vào RAM của NameNode

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Cung cấp namespace chung và phân giải tệp sang các block

**Giải thích:** Client mở tệp bằng đường dẫn logic; NameNode trả thông tin để tìm các block vật lý.

</details>

### Câu L03-10

Áp dụng · Nguồn slide L03, tr. 9–13

**Chọn 2 đáp án.** Những dữ liệu nào do NameNode trực tiếp quản lý?

- A. Mã thực thi của tất cả Spark task
- B. Ánh xạ tệp tới ID block
- C. Cây thư mục và quyền truy cập
- D. Nội dung byte của mọi tệp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Ánh xạ tệp tới ID block; C. Cây thư mục và quyền truy cập

**Giải thích:** NameNode chịu trách nhiệm metadata. DataNode giữ byte và engine tính toán giữ mã task.

</details>

### Câu L03-11

Đọc code hoặc tính tay · Nguồn slide L03, tr. 12–14

Tệp 70 MiB có block size 128 MiB và RF=3. Bỏ qua checksum/metadata, các bản sao chiếm khoảng bao nhiêu đĩa?

- A. 128 MiB
- B. 210 MiB
- C. 384 MiB
- D. 70 MiB

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 210 MiB

**Giải thích:** Block cuối chỉ chiếm byte thực. Ba bản sao của 70 MiB chiếm 210 MiB, không cần làm đầy 128 MiB.

</details>

### Câu L03-12

Tình huống · Nguồn slide L03, tr. 12–14

Lưu một triệu file 1 KiB khiến heap của NameNode tăng nhanh dù tổng byte thấp. Vì sao?

- A. Dữ liệu gốc của cả triệu file được đưa vào heap NameNode
- B. Hệ thống bắt buộc tạo một NameNode mỗi file
- C. Mỗi file và block vẫn cần mục metadata
- D. Một file nhỏ luôn tốn nguyên 128 MiB trên đĩa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Mỗi file và block vẫn cần mục metadata

**Giải thích:** Nhiều đối tượng namespace làm phình metadata; dung lượng payload không phản ánh số mục.

</details>

### Câu L03-13

Áp dụng · Nguồn slide L03, tr. 9, 13

Block report và heartbeat trả lời hai câu hỏi khác nhau như thế nào?

- A. Cả hai phân phối quyền cấp container
- B. Block report báo nút có block gì, heartbeat báo nút còn liên lạc
- C. Heartbeat mang toàn bộ byte của mỗi block đến NameNode
- D. Block report thay client ghi tệp vào DataNode

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Block report báo nút có block gì, heartbeat báo nút còn liên lạc

**Giải thích:** Hai tín hiệu giúp quản lý tồn kho và tình trạng nút; chúng không vận chuyển payload đọc.

</details>

### Câu L03-14

Tình huống · Nguồn slide L03, tr. 9, 12

Nếu máy chứa NameNode cổ điển dừng đột ngột dù mọi DataNode còn sống, điều gì bị ảnh hưởng trực tiếp?

- A. Tra cứu và thao tác namespace
- B. Hệ số replication đã cấu hình tự tăng
- C. Khả năng giữ byte hiện có trên từng đĩa
- D. Schema trong footer Parquet tự chuyển thành JSON

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tra cứu và thao tác namespace

**Giải thích:** DataNode vẫn có thể giữ block, nhưng client cần metadata/truy cập namespace để mở tệp bình thường.

</details>

### Câu L03-15

Áp dụng · Nguồn slide L03, tr. 9, 12

**Chọn 2 đáp án.** Hai mục nào được hợp nhất để checkpoint metadata trong mô hình cổ điển?

- A. Toàn bộ payload DataNode
- B. EditLog
- C. Bộ nhớ đệm Spark
- D. FsImage

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. EditLog; D. FsImage

**Giải thích:** FsImage là ảnh namespace; EditLog mô tả các thay đổi để tái dựng trạng thái mới.

</details>

### Câu L03-16

Đọc code hoặc tính tay · Nguồn slide L03, tr. 13–14

Một tệp 33 MiB và một tệp 65 MiB dùng block size 64 MiB. Có bao nhiêu block logic?

- A. 98
- B. 2
- C. 4
- D. 3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 3

**Giải thích:** Tệp đầu có một block, tệp sau hai block. Block logic không gộp byte từ hai tệp khác nhau.

</details>

## Replication và đường đọc ghi

### Câu L03-17

Đọc code hoặc tính tay · Nguồn slide L03, tr. 15–16

Block A có bản sao trên rack R1, R2, R2. Mất toàn bộ R2, còn bao nhiêu bản sao khả dụng nếu R1 khỏe?

- A. 2
- B. 1
- C. 3
- D. 0

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 1

**Giải thích:** Hai bản sao cùng R2 cùng bị ảnh hưởng. Replica ở R1 vẫn còn.

</details>

### Câu L03-18

Áp dụng · Nguồn slide L03, tr. 15–16

Với RF=3, chính sách điển hình trong slide đặt bản sao khác rack như thế nào?

- A. Mỗi bản phải ở một data center riêng
- B. Bắt buộc ba rack khác nhau cho mọi block
- C. Một bản ở rack writer nếu áp dụng được, hai nút khác trên rack còn lại
- D. Ba bản trên cùng host để giảm ghi qua mạng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Một bản ở rack writer nếu áp dụng được, hai nút khác trên rack còn lại

**Giải thích:** Slide mô tả hai rack thường gặp, với hai bản ở rack thứ hai trên hai nút.

</details>

### Câu L03-19

Tình huống · Nguồn slide L03, tr. 16, 18

Khi đọc, replica gần nhất lỗi giữa chừng nhưng bản sao cùng block ở rack khác còn tốt. Client nên làm gì?

- A. Đổi block size của tệp trước khi tiếp tục
- B. Ghi đè bản sao lành bằng dữ liệu chưa đọc xong
- C. Thử đọc lại từ bản sao khỏe
- D. Yêu cầu NameNode tự dựng lại mọi byte

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Thử đọc lại từ bản sao khỏe

**Giải thích:** Bản sao khác chứa cùng block logic. Failover đường đọc không cần đổi cấu hình tệp.

</details>

### Câu L03-20

Áp dụng · Nguồn slide L03, tr. 18–19

**Chọn 2 đáp án.** Những bước nào nằm trên đường ghi một block?

- A. Client đẩy packet tới DataNode đầu pipeline
- B. Từng DataNode tự tạo namespace con cho file
- C. Client gửi payload vào NameNode trước mọi DataNode
- D. NameNode cấp vị trí pipeline DataNode

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Client đẩy packet tới DataNode đầu pipeline; D. NameNode cấp vị trí pipeline DataNode

**Giải thích:** NameNode sắp xếp vị trí; payload truyền trực tiếp giữa client và các DataNode.

</details>

### Câu L03-21

Tình huống · Nguồn slide L03, tr. 19

Một packet đã được DataNode đầu ghi, nhưng nút cuối chưa ACK. Điều gì chưa thể kết luận?

- A. Tệp có block logic
- B. Có thông tin về vị trí pipeline
- C. Client từng gửi packet đến nút đầu
- D. Packet đã được xác nhận đầy đủ qua toàn pipeline

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Packet đã được xác nhận đầy đủ qua toàn pipeline

**Giải thích:** ACK đi ngược từ cuối chuỗi. Thành công cục bộ đầu pipeline chưa đủ.

</details>

### Câu L03-22

Đọc code hoặc tính tay · Nguồn slide L03, tr. 14–16

Hai file có lần lượt 3 và 2 block, RF lần lượt 3 và 2. Tổng số bản sao block khi đủ RF?

- A. 15
- B. 5
- C. 13
- D. 10

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 13

**Giải thích:** 3 × 3 + 2 × 2 = 13. Năm chỉ là số block logic.

</details>

### Câu L03-23

Tình huống · Nguồn slide L03, tr. 12, 15, 18

Sau sự cố, HDFS vẫn đọc được phần lớn file nhưng một block không có replica khỏe. Hệ quả cho file chứa block đó?

- A. Replicate cùng metadata sẽ tái tạo đúng dữ liệu
- B. Không đọc đủ nội dung từ HDFS cho đến khi khôi phục được block
- C. HDFS lấy byte từ block tiếp theo thay thế luôn
- D. NameNode có thể tái tạo byte từ tên block

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Không đọc đủ nội dung từ HDFS cho đến khi khôi phục được block

**Giải thích:** Metadata chỉ có ánh xạ, không mã hóa payload. Cần replica hoặc bản sao lưu bên ngoài còn đọc được.

</details>

### Câu L03-24

Tình huống · Nguồn slide L03, tr. 15–16, 25

Cụm hay hỏng cả rack và quá tải đường liên rack. Xem chỉ số nào để điều chỉnh chính sách sao chép?

- A. Chỉ số CPU tại dashboard
- B. Số folder có tên trùng nhau
- C. Chỉ số cột JSON dài nhất
- D. Phân bố replica theo rack và số byte truyền liên rack

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Phân bố replica theo rack và số byte truyền liên rack

**Giải thích:** Cần cả khả năng chịu lỗi theo miền và chi phí sao chép qua mạng.

</details>

## Namespace và thao tác thực hành

### Câu L03-25

Kiến thức nền · Nguồn slide L03, tr. 20–21

Công cụ nào thường dùng để kiểm tra danh sách tệp trong một thư mục HDFS từ terminal?

- A. hdfs dfs -cat
- B. hdfs dfs -put
- C. hdfs dfs -mkdir
- D. hdfs dfs -ls

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. hdfs dfs -ls

**Giải thích:** ls liệt kê mục. put tải lên, cat đọc nội dung và mkdir tạo thư mục.

</details>

### Câu L03-26

Áp dụng · Nguồn slide L03, tr. 21

**Chọn 2 đáp án.** Hai lệnh nào phù hợp để tải dữ liệu qua ranh giới local ↔ HDFS?

- A. hdfs dfs -get để kéo về local
- B. hdfs dfs -cat để đổi URI mặc định
- C. hdfs dfs -ls để chuyển file
- D. hdfs dfs -put để tải lên HDFS

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. hdfs dfs -get để kéo về local; D. hdfs dfs -put để tải lên HDFS

**Giải thích:** put và get có hướng ngược nhau. ls và cat chỉ xem thông tin hoặc nội dung.

</details>

### Câu L03-27

Áp dụng · Nguồn slide L03, tr. 20–21

Muốn kiểm tra vài dòng trong tệp văn bản trên HDFS nhanh trước khi xử lý. Cách nào phù hợp hơn tải cả thư mục?

- A. Chép cả thư mục chứa dữ liệu về local mỗi lần
- B. Đọc tệp đích qua lệnh xem nội dung rồi giới hạn đầu ra
- C. Tạo namespace mới cho toàn cụm
- D. Sửa replication factor để nhìn dòng đầu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Đọc tệp đích qua lệnh xem nội dung rồi giới hạn đầu ra

**Giải thích:** Đọc có mục tiêu giảm thao tác ngoài phạm vi. Replication không phải thao tác kiểm nội dung.

</details>

### Câu L03-28

Tình huống · Nguồn slide L03, tr. 20, 31

Nguồn gửi 30.000 file log nhỏ mỗi ngày. Cách bố trí nào giúp giảm áp lực metadata và số lần mở file khi phân tích?

- A. Tách mỗi dòng thành một file riêng
- B. Giảm block size của từng file để tạo nhiều mục hơn
- C. Đổi tên folder nhưng giữ số file
- D. Gom hợp lý theo kỳ thành các file lớn hơn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Gom hợp lý theo kỳ thành các file lớn hơn

**Giải thích:** Gom giảm số tệp/block nhỏ cần quản lý; cân bằng kích thước với khả năng song song.

</details>

### Câu L03-29

Kiến thức nền · Nguồn slide L03, tr. 12–13, 20

Tên tệp HDFS và tên file cục bộ chứa block liên hệ thế nào?

- A. Tên file cục bộ quyết định quyền truy cập tệp logic
- B. Mỗi DataNode lưu toàn bộ đường dẫn logic trong tên block
- C. Namespace ánh xạ tệp logic đến các block được DataNode lưu
- D. Chúng phải giống hệt từng ký tự

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Namespace ánh xạ tệp logic đến các block được DataNode lưu

**Giải thích:** NameNode giữ ánh xạ và quyền logic. File block ở DataNode là chi tiết lưu trữ.

</details>

### Câu L03-30

Tình huống · Nguồn slide L03, tr. 12, 18, 21

Lệnh -ls thành công nhưng lệnh đọc tệp lỗi ở một block. Kết luận nào có căn cứ nhất?

- A. CSV chắc chắn sai schema dù chưa đọc byte
- B. NameNode đã đọc đủ mọi byte khi liệt kê
- C. Namespace truy cập được nhưng đường đọc byte vẫn có thể lỗi
- D. Tệp chắc chắn đủ replica vì liệt kê được

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Namespace truy cập được nhưng đường đọc byte vẫn có thể lỗi

**Giải thích:** Listing hoạt động ở metadata. Đọc cần kết nối DataNode khỏe và block khả dụng.

</details>

### Câu L03-31

Tình huống · Nguồn slide L03, tr. 9, 12, 18

Ứng dụng cần phục vụ liên tục khi mất Active NameNode. Phương án nào nên đánh giá thay cho chỉ tăng RF của block?

- A. Giảm kích thước mỗi file
- B. Cấu hình HA cho lớp NameNode
- C. Tăng số mapper đọc cùng một block
- D. Đổi codec nén sang Snappy

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Cấu hình HA cho lớp NameNode

**Giải thích:** Replication dữ liệu không loại bỏ điểm lỗi ở metadata. HA giải quyết vai trò Active/Standby.

</details>

### Câu L03-32

Áp dụng · Nguồn slide L03, tr. 7, 18, 34

**Chọn 2 đáp án.** Khi chuyển sang object storage, nhóm cần kiểm lại hai giả định nào của app đang dùng HDFS?

- A. Chi phí đường đọc qua mạng thay cho data locality HDFS
- B. Semantics thao tác với đường dẫn và tệp
- C. Bắt buộc giữ heartbeat DataNode để đọc object
- D. Số cột của schema luôn bị chia đôi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Chi phí đường đọc qua mạng thay cho data locality HDFS; B. Semantics thao tác với đường dẫn và tệp

**Giải thích:** API và locality có thể đổi; dữ liệu logic không tự thay đổi số cột.

</details>

## Định dạng, phân cột và thống kê

### Câu L03-33

Áp dụng · Nguồn slide L03, tr. 25–26

Muốn trao đổi sự kiện theo bản ghi có schema giữa các hệ thống. Loại nào phù hợp với mô tả đó nhất?

- A. Avro
- B. Tệp văn bản không phân định bản ghi
- C. ORC được chọn chỉ vì tên ngắn
- D. CSV không có quy ước schema

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Avro

**Giải thích:** Avro là row format kèm schema; columnar phù hợp hơn cho quét phân tích chọn cột.

</details>

### Câu L03-34

Kiến thức nền · Nguồn slide L03, tr. 27–30

**Chọn 2 đáp án.** Hai định dạng nào trong bài là columnar?

- A. JSON Lines
- B. ORC
- C. Avro
- D. Parquet

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. ORC; D. Parquet

**Giải thích:** Parquet/ORC nhóm dữ liệu theo cột. Avro và JSON Lines định hướng từng bản ghi.

</details>

### Câu L03-35

Tình huống · Nguồn slide L03, tr. 28–32

Muốn thường xuyên đọc ba cột trên bảng 100 cột, nhưng nhóm đang dùng CSV. Thay đổi nào giúp nhất với phép đọc đó?

- A. Nén CSV rồi luôn giải mã tất cả cột
- B. Dùng columnar và chỉ yêu cầu ba cột
- C. Chuyển CSV sang JSON với đủ mọi trường
- D. Tăng RF từ 3 lên 5

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Dùng columnar và chỉ yêu cầu ba cột

**Giải thích:** Projection giảm byte đọc và giải mã khi format hỗ trợ. RF tác động số bản sao.

</details>

### Câu L03-36

Đọc code hoặc tính tay · Nguồn slide L03, tr. 28, 31

Giả sử 12 cột bằng kích thước và overhead bằng 0. Truy vấn columnar chỉ đọc 3 cột. Phần trăm byte payload lý tưởng cần đọc?

- A. 75%
- B. 100%
- C. 25%
- D. 33%

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 25%

**Giải thích:** 3 ÷ 12 = 0,25. Thực tế có thêm metadata và nén khác nhau giữa các cột.

</details>

### Câu L03-37

Tình huống · Nguồn slide L03, tr. 31

Một file lớn nén bằng codec không hỗ trợ chia để đọc từ giữa. Thêm nhiều worker có thể không giúp bao nhiêu vì sao?

- A. Mỗi worker sẽ tự giải nén được một đoạn tùy ý
- B. Nén tạo một block metadata bắt buộc trên NameNode mỗi byte
- C. Mọi file nén phải vào cache SQL trước
- D. Một file có thể không chia độc lập được cho nhiều reader

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Một file có thể không chia độc lập được cho nhiều reader

**Giải thích:** Khả năng song song phụ thuộc splittability của format/codec, không chỉ số worker.

</details>

### Câu L03-38

Áp dụng · Nguồn slide L03, tr. 25–26, 32

**Chọn 2 đáp án.** Hai ưu điểm nào thuận lợi khi dùng định dạng văn bản nhỏ để debug?

- A. Hiệu quả column pruning như Parquet trong mọi engine
- B. Dễ trao đổi giữa các công cụ
- C. Luôn có schema nhúng và tương thích tự động
- D. Dễ đọc trực tiếp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Dễ trao đổi giữa các công cụ; D. Dễ đọc trực tiếp

**Giải thích:** Văn bản dễ kiểm tra thủ công; khả năng truy vấn chọn cột và schema phụ thuộc format/công cụ.

</details>

### Câu L03-39

Tình huống · Nguồn slide L03, tr. 28–30

Truy vấn đọc đủ mọi cột cho từng sự kiện, nhưng workload khác chủ yếu lọc và lấy vài cột. Cách chọn sáng suốt?

- A. Dùng CSV cho cả hai vì mặc định nhanh hơn mọi columnar
- B. Chọn format theo mẫu truy cập từng lớp, cân nhắc row ở intake và columnar khi phân tích
- C. Buộc mọi lớp dùng đúng một format do số bản sao giống nhau
- D. Dùng Parquet chỉ để thay đổi quyền truy cập

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Chọn format theo mẫu truy cập từng lớp, cân nhắc row ở intake và columnar khi phân tích

**Giải thích:** Bản ghi đầy đủ và quét tập con cột có chi phí khác nhau. Tách lớp cho phép tối ưu mỗi mẫu tải.

</details>

### Câu L03-40

Tình huống · Nguồn slide L03, tr. 31–34

Cần cải thiện job quét chậm. Tệp đầu vào gồm nhiều file nhỏ, columnar, filter chọn ít dữ liệu. Thử nghiệm nào tách bạch được lợi ích gom file?

- A. Tăng số bản sao rồi lấy tốc độ ghi làm bằng chứng đọc
- B. So cùng truy vấn và dữ liệu trước/sau gom, đo số file mở và byte đọc
- C. Đổi đồng thời format, query và tài nguyên rồi quy tất cả cho gom file
- D. Đo số file đầu ra nhưng không chạy truy vấn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. So cùng truy vấn và dữ liệu trước/sau gom, đo số file mở và byte đọc

**Giải thích:** Giữ truy vấn và dữ liệu cố định giúp cô lập hiệu ứng mở file, đồng thời phát hiện thay đổi byte đọc.

</details>

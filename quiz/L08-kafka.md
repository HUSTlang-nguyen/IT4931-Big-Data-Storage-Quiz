# L08 - Apache Kafka

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

### Câu L08-01

Kiến thức nền · Nguồn slide L08, tr. 15–16, 21 · Chuyển thể từ [CS101 câu 24, tr. 6](../course-docs/README.md#cs101)

Kafka bảo đảm thứ tự của các bản ghi theo phạm vi nào?

- A. Trong từng partition của topic
- B. Toàn bộ broker chứa nhiều topic
- C. Theo thời gian hệ thống của mọi producer
- D. Toàn bộ topic bất kể partition

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Trong từng partition của topic

**Giải thích:** Offset chỉ định thứ tự trong một partition. Không có một offset chung để suy ra thứ tự của tất cả partition.

Offset ở hai partition có thể bằng nhau mà vẫn là hai bản ghi khác. Thứ tự không mở rộng ra toàn topic.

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

ISR nói về trạng thái replica sao chép; consumer commit offset theo một cơ chế khác.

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

Commit không xóa dữ liệu. Những nhóm khác vẫn có thể đọc theo retention.

</details>

### Câu L08-04

Áp dụng · Nguồn slide L08, tr. 31–34 · Chuyển thể từ [CS101 câu 29, tr. 7](../course-docs/README.md#cs101)

Một group thông thường có 5 consumer và chỉ đọc một topic có 3 partition. Tối đa bao nhiêu consumer được giao partition cùng lúc?

- A. 5
- B. 15
- C. 3
- D. 2

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 3

**Giải thích:** Trong cùng group, mỗi partition được giao cho tối đa một consumer tại một thời điểm. Với ba partition, ít nhất hai consumer sẽ rảnh.

Consumer thừa có thể thuộc group nhưng không nhận partition. Đây là giới hạn mức song song, không phải giới hạn số thành viên.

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

Đọc lại phụ thuộc vị trí bắt đầu và bản ghi còn được giữ, không phụ thuộc group A đã commit chưa.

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

Timestamp hoặc mã ngẫu nhiên có thể đổi partition giữa các sự kiện của cùng đơn. Cần khóa ổn định cả khi cân nhắc tăng partition.

</details>

### Câu L08-07

Tình huống · Nguồn slide L08, tr. 30, 35–36

Group đã commit vị trí đọc kế tiếp là 41. DB đã cộng hai giao dịch ở offset 41 và 42 thì consumer chết trước khi commit 43. Cần thay gì để replay không cộng lặp và crash trước ghi không bỏ sót?

- A. Commit 43 trước khi ghi DB để restart luôn bỏ 41 và 42
- B. Lưu ID sự kiện cùng giao dịch cộng doanh thu rồi commit tiến độ sau ghi đích
- C. Giữ nguyên phép cộng và commit 43 sau mỗi lần retry
- D. Đổi sang acks=all nhưng không đổi cách ghi đích

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Lưu ID sự kiện cùng giao dịch cộng doanh thu rồi commit tiến độ sau ghi đích

**Giải thích:** Restart có thể đọc lại 41 và 42. Lưu ID và cập nhật tổng trong cùng giao dịch DB giúp lần lặp không cộng thêm. Commit trước ghi có thể mất hiệu ứng khi crash. Commit sau retry chỉ ghi tiến độ, còn acks điều khiển ghi vào log Kafka chứ không sửa giao dịch ở DB.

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

ACK gắn với log Kafka; mức đúng một lần ở DB ngoài cần hành vi giao dịch hoặc chống lặp của ứng dụng.

</details>

## Log, khóa và phân vùng

### Câu L08-09

Kiến thức nền · Nguồn slide L08, tr. 5–6, 11

Kafka tách producer và consumer bằng cách nào?

- A. Lưu đúng một sự kiện cuối cho mọi topic
- B. Lưu sự kiện vào log để họ đọc/ghi theo tiến độ riêng
- C. Buộc producer chờ mọi consumer xử lý xong
- D. Mỗi consumer trực tiếp gọi lại producer để lấy dữ liệu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Lưu sự kiện vào log để họ đọc/ghi theo tiến độ riêng

**Giải thích:** Producer append vào log; consumer theo offset. Retention giới hạn khả năng tách lâu dài.

</details>

### Câu L08-10

Áp dụng · Nguồn slide L08, tr. 12, 15–17

**Chọn 2 đáp án.** Hai trường nào định danh vị trí một record trong một topic xác định?

- A. Offset
- B. Số replica đang online
- C. Partition
- D. Thời gian xử lý của consumer

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Offset; C. Partition

**Giải thích:** Offset chỉ duy nhất trong partition. Timestamp và replica không xác định vị trí log.

</details>

### Câu L08-11

Đọc code hoặc tính tay · Nguồn slide L08, tr. 15–17

Topic có P0 offset 3–7 và P1 offset 3–6. Các đoạn liên tục, tính cả hai đầu. Có tổng bao nhiêu record?

- A. 9
- B. 7
- C. 8
- D. 5

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 9

**Giải thích:** P0 có 5 vị trí, P1 có 4. Offset trùng giữa partition không gộp record.

</details>

### Câu L08-12

Tình huống · Nguồn slide L08, tr. 15–16, 21

P0 có offset 10, P1 offset 8. Có thể kết luận record nào xuất hiện trước trên toàn topic không?

- A. P1 luôn trước vì 8 < 10
- B. P0 luôn trước vì ID partition nhỏ hơn
- C. Không từ hai offset; chúng thuộc hai log độc lập
- D. Hai record chắc chắn cùng event time

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Không từ hai offset; chúng thuộc hai log độc lập

**Giải thích:** Offset là thứ tự cục bộ. So offset giữa hai partition không tạo thứ tự toàn cục.

</details>

### Câu L08-13

Tình huống · Nguồn slide L08, tr. 21, 26

Ứng dụng muốn cùng account giữ thứ tự nhưng tải bị dồn vào một account rất lớn. Đánh đổi chính khi tách account đó thành nhiều key?

- A. Giảm skew nhưng mất thứ tự chung theo account nếu không thiết kế lại
- B. Offset của partition khác chuyển thành event time
- C. Acks tự trở thành all cho các key mới
- D. Vẫn có thứ tự toàn account vì broker tự merge mọi partition

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Giảm skew nhưng mất thứ tự chung theo account nếu không thiết kế lại

**Giải thích:** Order gắn partition. Chia một nhóm ra nhiều log cần thêm cơ chế trật tự nếu nghiệp vụ đòi.

</details>

### Câu L08-14

Áp dụng · Nguồn slide L08, tr. 15–16, 26

**Chọn 2 đáp án.** Những lựa chọn nào tăng khả năng xử lý song song giữa các đơn độc lập?

- A. Bổ sung consumer trong group đến giới hạn partition được giao
- B. Dùng cùng một key cố định cho mọi record
- C. Phân bố khóa đơn trên nhiều partition
- D. Giảm về một partition để tăng số consumer hữu dụng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Bổ sung consumer trong group đến giới hạn partition được giao; C. Phân bố khóa đơn trên nhiều partition

**Giải thích:** Muốn song song phải có nhiều partition có tải và consumer xử lý. Key cố định dễ tạo hot partition.

</details>

### Câu L08-15

Tình huống · Nguồn slide L08, tr. 22

Log time retention 48 giờ và dịch vụ ngừng 72 giờ. Nhận định nào đúng khi resume?

- A. Kafka chắc chắn giữ record đến khi mọi group đọc
- B. Một phần log cần đọc có thể hết hạn, cần nguồn backfill nếu thiếu
- C. Commit offset tự tạo lại log đã hết hạn
- D. Tăng partition sau khi restart hồi sinh record đã xóa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Một phần log cần đọc có thể hết hạn, cần nguồn backfill nếu thiếu

**Giải thích:** Retention không chờ tiến độ group. Khi dữ liệu hết hạn, offset chỉ là vị trí không còn phục vụ được.

</details>

### Câu L08-16

Áp dụng · Nguồn slide L08, tr. 22

Topic compact theo key được dùng để phục hồi trạng thái hiện tại. Giới hạn quan trọng so với log đầy đủ?

- A. Không thể dựa vào nó để đảm bảo còn mọi bản thay đổi trung gian
- B. Không thể đọc trạng thái mới nhất theo key
- C. Compaction xóa ngay mọi record một consumer đã đọc
- D. Compaction sắp thứ tự event time toàn topic

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Không thể dựa vào nó để đảm bảo còn mọi bản thay đổi trung gian

**Giải thích:** Compaction hướng tới giữ giá trị gần nhất theo key. Lịch sử trung gian có thể biến mất.

</details>

## Replication, ACK và điều phối

### Câu L08-17

Kiến thức nền · Nguồn slide L08, tr. 14

KRaft thay chức năng nào của kiến trúc Kafka dùng ZooKeeper trong slide?

- A. Thực thi query SQL trên dữ liệu ngoài
- B. Lưu payload thay mọi broker
- C. Điều phối metadata của cụm qua quorum điều khiển
- D. Thay partition log bằng định dạng Parquet

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Điều phối metadata của cụm qua quorum điều khiển

**Giải thích:** KRaft liên quan control plane. Topic data vẫn ở broker/partition.

</details>

### Câu L08-18

Kiến thức nền · Nguồn slide L08, tr. 18–20

Vai trò leader và follower của một partition là gì?

- A. Follower độc lập chọn offset cho từng nhóm khi ghi
- B. Leader phục vụ append; follower sao chép log
- C. Mọi broker nhận ghi riêng cho cùng partition như các log không liên hệ
- D. Leader giữ schema còn follower giữ hàng SQL

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Leader phục vụ append; follower sao chép log

**Giải thích:** Leader điều phối ghi log và follower theo kịp để hỗ trợ failover.

</details>

### Câu L08-19

Đọc code hoặc tính tay · Nguồn slide L08, tr. 18–20

Topic có 6 partition, RF=3. Tổng số replica partition là bao nhiêu, tính cả leader?

- A. 12
- B. 6
- C. 3
- D. 18

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 18

**Giải thích:** Mỗi partition có ba replica. 12 chỉ là số follower nếu có một leader mỗi partition.

</details>

### Câu L08-20

Áp dụng · Nguồn slide L08, tr. 18, 21, 27

**Chọn 2 đáp án.** Cặp điều nào cùng ảnh hưởng mức bền của ghi Kafka?

- A. Số ISR tối thiểu cần cho ghi an toàn trong cấu hình liên quan
- B. Tên consumer group
- C. Cấu hình acks phía producer
- D. Thời gian consumer poll sau khi record đã được ACK

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Số ISR tối thiểu cần cho ghi an toàn trong cấu hình liên quan; C. Cấu hình acks phía producer

**Giải thích:** Acks và min.insync.replicas chi phối ghi vào log; group ID không thay cam kết producer.

</details>

### Câu L08-21

Kiến thức nền · Nguồn slide L08, tr. 27

Với `acks=1`, producer nhận xác nhận từ đâu theo slide?

- A. Leader của partition
- B. Mọi consumer group
- C. Mọi replica kể cả replica đã rời ISR
- D. ZooKeeper sau khi payload tới mọi rack

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Leader của partition

**Giải thích:** acks=1 xác nhận ở leader; không cần đợi toàn ISR.

</details>

### Câu L08-22

Tình huống · Nguồn slide L08, tr. 18–19, 27

RF=3, min.insync.replicas=2, producer dùng `acks=all`. ISR chỉ còn một nút. Theo cấu hình này nên kỳ vọng gì?

- A. Kafka âm thầm hạ min ISR về 1
- B. Một consumer thứ hai tự trở thành replica
- C. Ghi có thể bị từ chối do không đủ ISR
- D. Ghi luôn ACK vì đã tồn tại ba replica vật lý

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Ghi có thể bị từ chối do không đủ ISR

**Giải thích:** Cấu hình đánh đổi khả dụng ghi để tránh ACK khi quá ít replica đồng bộ.

</details>

### Câu L08-23

Áp dụng · Nguồn slide L08, tr. 23, 27

High watermark trong mô hình log replication giúp phân biệt gì?

- A. Partition được đánh giá có kích thước nhỏ
- B. Tiến độ dữ liệu đã sao chép đủ theo cơ chế Kafka với phần mới ở leader
- C. Offset đã commit riêng của group B
- D. Event time muộn tối đa của Spark window

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Tiến độ dữ liệu đã sao chép đủ theo cơ chế Kafka với phần mới ở leader

**Giải thích:** Đây là mốc log replication, không phải watermark thời gian sự kiện hay offset của từng group.

</details>

### Câu L08-24

Tình huống · Nguồn slide L08, tr. 26–27

Cần tăng throughput bằng batching nhưng SLA phản hồi producer chặt. Đánh đổi nào cần đo?

- A. Batching tự nén state của consumer
- B. Batching tăng số replica mà không ảnh hưởng độ trễ
- C. Batching đảm bảo offset liên tục xuyên partition
- D. Gom batch giảm overhead mỗi record nhưng có thể tăng thời gian chờ gom

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Gom batch giảm overhead mỗi record nhưng có thể tăng thời gian chờ gom

**Giải thích:** Gom ít lần gửi hơn, đổi lại record có thể phải đợi trước khi được gửi.

</details>

## Group, lag và replay

### Câu L08-25

Kiến thức nền · Nguồn slide L08, tr. 30–34

Hai group A và B cùng subscribe một topic. Tiến độ đọc của chúng liên hệ thế nào?

- A. Một group phải luôn đọc sau group kia
- B. Các group chỉ đọc được những partition khác nhau
- C. A commit thì B tự nhảy tới offset đó
- D. Mỗi group duy trì offset riêng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Mỗi group duy trì offset riêng

**Giải thích:** Consumer group tách subscription logic. Cùng record có thể được nhiều group đọc.

</details>

### Câu L08-26

Đọc code hoặc tính tay · Nguồn slide L08, tr. 32–34

Một group có 2 consumer và 6 partition, giả sử phân đều. Mỗi consumer nhận mấy partition?

- A. 2
- B. 12
- C. 6
- D. 3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 3

**Giải thích:** Mỗi partition giao một consumer; chia đều là 6/2.

</details>

### Câu L08-27

Tình huống · Nguồn slide L08, tr. 33–34

Consumer xử lý chậm giữa batch rồi bị thay thành viên. Cần chú ý gì trước khi chạy lại?

- A. Consumer rời group xóa toàn bộ topic
- B. Rebalance đổi quyền đọc, record chưa commit có thể được xử lý lại
- C. Partition mới tự bảo đảm không trùng dù epoch đổi
- D. DataNode quyết định offset thay Kafka

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Rebalance đổi quyền đọc, record chưa commit có thể được xử lý lại

**Giải thích:** Phân công và tiến độ commit là hai việc. Offset có thể ở trước phần xử lý xong.

</details>

### Câu L08-28

Đọc code hoặc tính tay · Nguồn slide L08, tr. 28, 30

Vị trí ghi kế tiếp là 120, group sẽ đọc kế tiếp từ 109. Giả sử offset liền mạch. Còn bao nhiêu record backlog?

- A. 10
- B. 229
- C. 12
- D. 11

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 11

**Giải thích:** Những record từ 109 đến 119 có 11. Offset 120 là vị trí ghi kế tiếp.

</details>

### Câu L08-29

Áp dụng · Nguồn slide L08, tr. 30, 33–36

**Chọn 2 đáp án.** Hai cách nào hỗ trợ xử lý lại mà không nhân đôi hiệu ứng ở DB?

- A. Ghi danh sách ID đã áp dụng cùng giao dịch đích
- B. Commit offset trước khi thử ghi DB
- C. Cộng thêm vào KPI sau mọi retry không có khóa
- D. Upsert bằng khóa sự kiện với giá trị xác định

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Ghi danh sách ID đã áp dụng cùng giao dịch đích; D. Upsert bằng khóa sự kiện với giá trị xác định

**Giải thích:** Hai cách đầu cho phép phát hiện hoặc vô hại hóa replay. Commit sớm có nguy cơ mất hiệu ứng.

</details>

### Câu L08-30

Tình huống · Nguồn slide L08, tr. 22, 30

Muốn group thử nghiệm đọc lịch sử mà không đổi tiến độ production. Chiến lược nào phù hợp?

- A. Dùng group ID riêng và vị trí bắt đầu rõ ràng trên phần log còn giữ
- B. Reset production group để dùng chung tiến độ
- C. Xóa topic rồi recreate vì offset vẫn còn
- D. Đổi acks của producer để tua tiến độ production

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Dùng group ID riêng và vị trí bắt đầu rõ ràng trên phần log còn giữ

**Giải thích:** Nhóm riêng cô lập offset. Retention vẫn quyết định phạm vi thử được.

</details>

### Câu L08-31

Tình huống · Nguồn slide L08, tr. 30–34

Lag cao ở một partition trong khi các partition khác đã bắt kịp. Cần phân biệt gì?

- A. Chỉ độ dài tên topic
- B. Chỉ số replication vật lý không liên quan tải
- C. Tốc độ đến và tốc độ xử lý riêng partition đó, kể cả key skew
- D. Chỉ số consumer toàn cụm, vì lag bắt buộc đồng đều

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tốc độ đến và tốc độ xử lý riêng partition đó, kể cả key skew

**Giải thích:** Dữ liệu theo partition cho biết nơi nghẽn. Thêm consumer có thể không giúp partition đã có người xử lý.

</details>

### Câu L08-32

Áp dụng · Nguồn slide L08, tr. 35–36

**Chọn 2 đáp án.** Hai điều nào đúng về một lần crash sau commit offset nhưng trước ghi đích?

- A. Idempotency của đích tự khôi phục record không còn được đọc
- B. Cần phối hợp tiến độ và ghi đích nếu muốn tránh khoảng mất này
- C. Retry theo offset có thể không đọc lại record đã bỏ qua
- D. Tăng RF của Kafka biến thao tác đích thành giao dịch

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Cần phối hợp tiến độ và ghi đích nếu muốn tránh khoảng mất này; C. Retry theo offset có thể không đọc lại record đã bỏ qua

**Giải thích:** Chống lặp không tự chống bỏ sót. Cần chọn thứ tự và giao thức phù hợp.

</details>

## Connect, CDC và quan sát pipeline

### Câu L08-33

Kiến thức nền · Nguồn slide L08, tr. 39–42

Kafka Connect cung cấp gì cho pipeline?

- A. Thực thi mọi SQL JOIN tùy ý
- B. Thay log broker bằng bộ nhớ state của Spark
- C. Quản lý snapshot Iceberg theo mặc định của mọi connector
- D. Framework dùng connector để chuyển dữ liệu vào/ra Kafka

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Framework dùng connector để chuyển dữ liệu vào/ra Kafka

**Giải thích:** Connect chuẩn hóa tích hợp nguồn/đích. Semantics cụ thể tùy connector.

</details>

### Câu L08-34

Áp dụng · Nguồn slide L08, tr. 42–44

Source connector và sink connector chuyển dữ liệu theo hướng nào?

- A. Cả hai chỉ chuyển giữa các broker trong một partition
- B. Source từ Kafka; sink vào Kafka
- C. Cả hai luôn ghi vào cùng bảng local
- D. Source vào Kafka; sink từ Kafka sang hệ đích

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Source vào Kafka; sink từ Kafka sang hệ đích

**Giải thích:** Tên source/sink nhìn từ pipeline Kafka. Source phát record, sink tiêu thụ và chuyển tiếp.

</details>

### Câu L08-35

Tình huống · Nguồn slide L08, tr. 43–45

Cần cập nhật bản sao tìm kiếm theo thay đổi DB thay vì quét toàn bảng mỗi phút. Chọn hướng nào?

- A. CDC đưa sự kiện insert/update/delete qua log để consumer áp thay đổi
- B. Đọc folder không có thông tin xóa rồi coi như đầy đủ
- C. Đổi số broker để DB tự gửi dữ liệu
- D. Chỉ xuất snapshot một lần và không đọc cập nhật

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. CDC đưa sự kiện insert/update/delete qua log để consumer áp thay đổi

**Giải thích:** CDC truyền thay đổi. Sink phải hiểu khóa và thao tác, đặc biệt delete.

</details>

### Câu L08-36

Áp dụng · Nguồn slide L08, tr. 43–45

**Chọn 2 đáp án.** Hai thông tin nào cần giữ khi đồng bộ trạng thái từ CDC?

- A. Khóa bản ghi nguồn
- B. Loại thay đổi hoặc thông tin xóa
- C. Chỉ số CPU của dashboard
- D. Số lần sink đã kết nối lại tới DB

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Khóa bản ghi nguồn; B. Loại thay đổi hoặc thông tin xóa

**Giải thích:** Khóa xác định mục đích; thao tác quyết định upsert hay delete.

</details>

### Câu L08-37

Áp dụng · Nguồn slide L08, tr. 46–50

Bài toán nào khớp ví dụ ksqlDB trong slide?

- A. Sao chép metadata KRaft ra file log
- B. Giữ các snapshot của Iceberg trong Kafka SQL engine
- C. Lọc luồng đơn hàng hợp lệ bằng SQL streaming
- D. Điều chỉnh RAM vật lý của broker bằng SELECT

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Lọc luồng đơn hàng hợp lệ bằng SQL streaming

**Giải thích:** ksqlDB xử lý dữ liệu luồng. Nó không thay công cụ quản trị hạ tầng.

</details>

### Câu L08-38

Tình huống · Nguồn slide L08, tr. 49–52

Join sự kiện với dữ liệu trạng thái để tạo thông tin làm giàu. Cần kiểm gì để kết quả có nghĩa?

- A. Chỉ đảm bảo hai topic viết hoa giống nhau
- B. Tăng RF thì mọi bản ghi tự có khóa chung
- C. Bỏ timestamp để tránh khác giờ
- D. Khóa join và mốc thời gian/phạm vi cập nhật trạng thái phù hợp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Khóa join và mốc thời gian/phạm vi cập nhật trạng thái phù hợp

**Giải thích:** Join đòi quan hệ khóa đúng và semantics thời gian phù hợp, không được bảo đảm bởi replication.

</details>

### Câu L08-39

Áp dụng · Nguồn slide L08, tr. 42, 54

**Chọn 2 đáp án.** Hai chỉ số nào phân biệt backlog đang tăng với lỗi chất lượng đầu ra?

- A. Lag theo partition
- B. Độ dài tên group
- C. Số thư mục trong source repo
- D. Số record lỗi hoặc bị từ chối ở sink

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Lag theo partition; D. Số record lỗi hoặc bị từ chối ở sink

**Giải thích:** Lag nói về tiến độ. Record lỗi cho thấy xử lý/ghi thất bại dù reader có thể đọc nhanh.

</details>

### Câu L08-40

Tình huống · Nguồn slide L08, tr. 36, 42–44

Sink DB ghi chậm, topic vẫn đủ retention. Điều gì cho phép khôi phục mà không chạy lại producer?

- A. Tăng năng lực xử lý sink rồi tiếp tục từ offset đã lưu
- B. Tắt retention và lập bảng mới trong DB mà bỏ log
- C. Giảm RF để luôn tránh duplicate
- D. Producer tự xóa commit group sau mỗi ACK

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tăng năng lực xử lý sink rồi tiếp tục từ offset đã lưu

**Giải thích:** Log giữ dữ liệu làm vùng đệm. Sau phục hồi, đọc tiếp vẫn cần kiểm retry và trùng.

</details>

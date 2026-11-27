# Ôn tập liên chương

[Về mục lục](../IT4931_study.md)

## Kho log và xử lý phân tán

### Câu MIX-01

Đọc code hoặc tính tay · Nguồn slide L02 tr. 19, 29; L03 tr. 14–18

File log 640 MiB chia block 128 MiB, RF=3. Giả sử mỗi block logic thành một map task, có bao nhiêu vị trí replica và bao nhiêu task logic?

- A. 15 vị trí replica, 5 task
- B. 5 vị trí replica, 15 task
- C. 15 vị trí replica, 15 task
- D. 5 vị trí replica, 5 task

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 15 vị trí replica, 5 task

**Giải thích:** 640/128 = 5 block. Sao chép tạo 15 vị trí nhưng bản sao không biến thành phần đầu vào mới.

</details>

### Câu MIX-02

Tình huống · Nguồn slide L02 tr. 19, 29–32; L03 tr. 15–18

**Chọn 2 đáp án.** Worker chạy map bị mất. HDFS còn bản khác trong rack khác và nút đó đang có container trống. Hai hành động nào phối hợp phục hồi tốt?

- A. Lập lịch lại map task thất bại
- B. Ghi lại toàn bộ block lên NameNode
- C. Đọc bản sao khỏe, ưu tiên locality nếu phù hợp
- D. Đếm cả output của attempt thất bại và attempt mới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Lập lịch lại map task thất bại; C. Đọc bản sao khỏe, ưu tiên locality nếu phù hợp

**Giải thích:** Bản sao xử lý lỗi dữ liệu; lập lịch lại xử lý mất tính toán. Một task logic chỉ góp một kết quả hợp lệ.

</details>

### Câu MIX-03

Đọc code hoặc tính tay · Nguồn slide L01 tr. 22–24; L03 tr. 28–32; L07 tr. 33–35

Bảng 20 ngày × 10 file, mỗi file có 12 cột bằng byte. Query đọc 2 ngày và 3 cột. Pruning và projection lý tưởng cùng loại bao nhiêu % payload?

- A. 97,5%
- B. 75%
- C. 90%
- D. 2,5%

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 97,5%

**Giải thích:** Còn 2/20 × 3/12 = 2,5% byte, nên loại 97,5%. Không cộng trực tiếp tỷ lệ giảm theo hai chiều.

</details>

### Câu MIX-04

Đọc code hoặc tính tay · Nguồn slide L02 tr. 20–26; L10 tr. 17, 27–28

Spark đọc hàng (A,2), (B,4), (A,6). Muốn trung bình theo khóa qua combiner, giá trị mapper nào đúng?

- A. Mỗi map trả x; reducer trung bình các trung bình không trọng số
- B. Phát (sum=x, count=1); cộng từng thành phần rồi chia sum/count
- C. Map phát (count=x, sum=1), rồi chia sum/count
- D. Map phát mỗi khóa đúng một lần và bỏ bản ghi còn lại

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Phát (sum=x, count=1); cộng từng thành phần rồi chia sum/count

**Giải thích:** Cộng tổng và số mẫu là kết hợp được trước shuffle. A phải có tổng 8 và count 2, trung bình 4.

</details>

### Câu MIX-05

Tình huống · Nguồn slide L03 tr. 12–14, 31; L04 tr. 14–17

Tệp nhỏ làm HDFS tốn metadata; nhóm chuyển bảng phân tích sang Iceberg nhưng mỗi commit vẫn thêm hàng nghìn tệp nhỏ. Hướng nào phù hợp?

- A. Tăng partition tới mỗi hàng một partition
- B. Chỉ đổi table format rồi coi vấn đề file nhỏ biến mất
- C. Gom tệp theo layout có ích và kiểm dữ liệu giữ nguyên giữa snapshot
- D. Đọc bằng wildcard để bỏ qua metadata bảng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Gom tệp theo layout có ích và kiểm dữ liệu giữ nguyên giữa snapshot

**Giải thích:** Table format quản lý file chứ không tự gom mọi file. Compaction cần giữ semantics đọc.

</details>

### Câu MIX-06

Tình huống · Nguồn slide L01 tr. 22–25; L10 tr. 23–28

Job batch có 100 task, chỉ một task giữ khóa nóng và chậm 20 lần. Thêm 10 worker giảm ít thời gian. Cần xếp ưu tiên gì?

- A. Đổi tên file nguồn, giữ nguyên partitioner
- B. Chuyển toàn bộ kết quả về driver để tránh ghi shuffle
- C. Tăng thêm node không giới hạn mà giữ nguyên một partition nóng
- D. Đo skew và đổi phân phối/cách tổng hợp nếu giữ đúng logic

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Đo skew và đổi phân phối/cách tổng hợp nếu giữ đúng logic

**Giải thích:** Thời gian stage bị task đuôi chi phối; scale-out không tách partition nóng tự động.

</details>

### Câu MIX-07

Áp dụng · Nguồn slide L03 tr. 28–32; L10 tr. 31–36

**Chọn 2 đáp án.** Hai cấu hình nào phối hợp tốt khi chỉ phân tích ba cột của file lớn?

- A. Lưu bản phân tích bằng định dạng cột như Parquet
- B. DataFrame select đúng ba cột trước khi ghi/collect
- C. Chuyển trước toàn bảng về pandas trên driver
- D. Dùng RF lớn rồi đọc tất cả cột

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Lưu bản phân tích bằng định dạng cột như Parquet; B. DataFrame select đúng ba cột trước khi ghi/collect

**Giải thích:** Format hỗ trợ chỉ đọc phần cột; query phải yêu cầu projection. Replica không thay projection.

</details>

### Câu MIX-08

Tình huống · Nguồn slide L02 tr. 11–12, 43–46; L03 tr. 18, 34; L10 tr. 12–13

**Chọn 2 đáp án.** Chuyển compute từ máy đồng vị trí HDFS sang cụm Spark tách storage. Hai giả định nào cần đo lại?

- A. Dữ liệu chắc chắn thay đổi vì engine đổi tên
- B. Mọi phép tổng hợp phải chạy tại NameNode
- C. Băng thông và độ trễ đọc qua mạng
- D. Cách nguồn chia phần đọc song song

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Băng thông và độ trễ đọc qua mạng; D. Cách nguồn chia phần đọc song song

**Giải thích:** Tách compute/storage đổi chi phí I/O và locality. Logic không buộc đổi nếu dữ liệu và phép tính tương đương.

</details>

## Nhất quán, phân vùng và truy vấn nhiều nguồn

### Câu MIX-09

Tình huống · Nguồn slide L05 tr. 42–45; L06 tr. 19–22

N=5, hai vùng mất liên lạc, một phía còn 2 replica cùng key. Ghi yêu cầu W=3 trên tập cố định, không dùng replica thay thế. Điều gì xảy ra phía đó?

- A. Một lần ghi làm W tự hạ còn 2
- B. Vẫn ghi thành công vì tất cả server của phía đó còn sống
- C. Không thể ACK ghi theo cấu hình, chấp nhận mất khả dụng ở phía này
- D. Số replica phía kia tự được tính như đã phản hồi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Không thể ACK ghi theo cấu hình, chấp nhận mất khả dụng ở phía này

**Giải thích:** Có hai phản hồi tối đa, ít hơn W. Đây là đánh đổi lúc phân vùng, không phải lỗi kiểu dữ liệu.

</details>

### Câu MIX-10

Áp dụng · Nguồn slide L05 tr. 43–45, 52–55; L06 tr. 24–25, 29–31

**Chọn 2 đáp án.** Hai bảo đảm nào không tự có chỉ vì Dynamo chấp nhận ghi tạm bằng sloppy quorum?

- A. Hai cập nhật đồng thời được hòa giải đúng nghiệp vụ tự động
- B. Có thể tiếp tục chấp nhận ghi nếu đủ nút thay thế hoạt động
- C. Hint có thể chỉ replica đích cần bàn giao
- D. Mọi client đọc lập tức thấy phiên bản mới nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Hai cập nhật đồng thời được hòa giải đúng nghiệp vụ tự động; D. Mọi client đọc lập tức thấy phiên bản mới nhất

**Giải thích:** Khả dụng ghi và hinted handoff không giải quyết strong read hoặc merge nghiệp vụ mặc định.

</details>

### Câu MIX-11

Đọc code hoặc tính tay · Nguồn slide L05 tr. 40–45; L06 tr. 19–21

Một reviewer nói “N=6,R=3,W=3 buộc giao”. Ví dụ nào bác bỏ ngay trong cùng tập cố định?

- A. Đọc {2,3,4}, ghi {1,4,6}
- B. Đọc {1,2,3}, ghi {1,2,3}
- C. Đọc {1,2,3}, ghi {3,4,5}
- D. Đọc {1,2,3}, ghi {4,5,6}

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Đọc {1,2,3}, ghi {4,5,6}

**Giải thích:** R + W = N vẫn có cặp tập rời nhau. Ba ví dụ kia chỉ cho thấy giao nhau có thể xảy ra.

</details>

### Câu MIX-12

Tình huống · Nguồn slide L05 tr. 40, 52–55; L07 tr. 15–18, 23

Dashboard join customer profile đọc replica trễ với orders đọc từ kho dữ liệu vừa ingest. Người dùng vừa sửa email và reload nhưng thấy email cũ. Kiểm gì trước?

- A. Thêm worker Trino để pipeline đợi email mới được đồng bộ
- B. Đổi thứ tự FROM/JOIN để SQL tự nâng nhất quán của replica
- C. Đổi tên cột email rồi xem như đã hỗ trợ nhất quán
- D. Replica/profile connector có bảo đảm read-your-own-writes cho phiên đó không

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Replica/profile connector có bảo đảm read-your-own-writes cho phiên đó không

**Giải thích:** Số worker và SQL chung không thay độ mới của nguồn. Cần kiểm đường đọc hồ sơ và hợp đồng phiên.

</details>

### Câu MIX-13

Áp dụng · Nguồn slide L05 tr. 19, 25–32; L07 tr. 15–18

**Chọn 2 đáp án.** Một ứng dụng cần lookup tương tác theo customer_id và phân tích join lịch sử rộng. Hai thành phần nào có vai trò riêng rõ ràng?

- A. SQL engine với connector phù hợp phân tích nhiều bảng
- B. KV phù hợp đường lookup theo khóa
- C. Vector search thay kiểm số dư chính xác
- D. Coordinator Trino lưu khóa nghiệp vụ thay tất cả nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. SQL engine với connector phù hợp phân tích nhiều bảng; B. KV phù hợp đường lookup theo khóa

**Giải thích:** Hệ thống chuyên tải có thể phục vụ đường tương tác và phân tích riêng, giữ hợp đồng phiên bản giữa hai bên.

</details>

### Câu MIX-14

Tình huống · Nguồn slide L05 tr. 46–49; L06 tr. 19–21

Một nhóm dùng quorum đọc/ghi chồng nhau để thay yêu cầu commit nguyên tử hai shard. Tại sao bước thay không đủ?

- A. Quorum R/W và 2PC luôn cùng một giao thức
- B. Chỉ tăng R đủ làm các shard commit đồng thời
- C. Giao nhau liên quan replica của một khóa; không tạo quyết định commit chung qua hai shard
- D. 2PC chỉ dành cho hệ file không có shard

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Giao nhau liên quan replica của một khóa; không tạo quyết định commit chung qua hai shard

**Giải thích:** Hai khái niệm giải quyết phạm vi khác nhau. Atomic commit cần phối hợp mọi participant.

</details>

### Câu MIX-15

Tình huống · Nguồn slide L06 tr. 24–31; L07 tr. 18, 23

Join qua hệ đọc blob từ hai replica đang có divergent versions. Cần làm gì để SQL trả đúng bản nghiệp vụ?

- A. Dùng tên catalog để quyết định bản nào mới
- B. Vì SQL hỗ trợ JOIN nên phiên bản tự được hòa giải
- C. Áp quy tắc chọn/hòa giải phiên bản tại nguồn hoặc khi chuẩn hóa trước join
- D. Gộp tất cả phiên bản và cộng chúng như transaction độc lập

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Áp quy tắc chọn/hòa giải phiên bản tại nguồn hoặc khi chuẩn hóa trước join

**Giải thích:** Một join chỉ theo điều kiện cung cấp. Siblings cần xử lý theo nhân quả và ngữ nghĩa nghiệp vụ.

</details>

### Câu MIX-16

Tình huống · Nguồn slide L05 tr. 40–45, 52–56; L06 tr. 26–31

**Chọn 2 đáp án.** Sau khi phân vùng, độ sẵn sàng đã trở lại nhưng chênh giá trị vẫn còn. Hai phép kiểm nào cần làm?

- A. Kiểm quy tắc hòa giải phiên bản đồng thời cho khóa nghi vấn
- B. Tăng số vCPU để ép mọi counter giống nhau
- C. Chỉ đếm các nút đang bật
- D. Kiểm đồng bộ/anti-entropy đã tìm và sửa vùng lệch

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Kiểm quy tắc hòa giải phiên bản đồng thời cho khóa nghi vấn; D. Kiểm đồng bộ/anti-entropy đã tìm và sửa vùng lệch

**Giải thích:** Khôi phục liên lạc là điều kiện, không phải bằng chứng đã hội tụ hay hòa giải đúng.

</details>

## Streaming, trễ và sự cố ghi

### Câu MIX-17

Đọc code hoặc tính tay · Nguồn slide L08 tr. 30, 35–36; L11 tr. 31–34; L12 tr. 40–43

Group đã lưu vị trí đọc kế tiếp là 41. Sink cộng doanh thu của record 41 giá 10 và record 42 giá 20 rồi crash trước lưu tiến độ. Replay lại cả hai. Tổng cộng thêm so với đúng là bao nhiêu nếu sink không chống lặp?

- A. 10
- B. 60
- C. 20
- D. 30

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 30

**Giải thích:** Ba mươi là giá trị của hai record được cộng lần hai. Sáu mươi là tổng hai lượt ghi, không phải phần thừa.

</details>

### Câu MIX-18

Tình huống · Nguồn slide L08 tr. 15–16, 21; L11 tr. 24–28

Các record trong một partition có offset tăng nhưng event time giảm ở một đoạn. Cần kết luận gì?

- A. Kafka vi phạm thứ tự partition vì timestamp giảm
- B. Offset lớn hơn luôn thuộc cửa sổ mới hơn
- C. Thứ tự append không đảm bảo thứ tự thời điểm nghiệp vụ, nên dùng event time cho cửa sổ
- D. Đổi retention để bắt broker tự sort event time

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Thứ tự append không đảm bảo thứ tự thời điểm nghiệp vụ, nên dùng event time cho cửa sổ

**Giải thích:** Offset sắp theo lưu log. Sự kiện có thể trễ hoặc nguồn có nhịp khác nhau.

</details>

### Câu MIX-19

Áp dụng · Nguồn slide L08 tr. 23; L11 tr. 27–30; L12 tr. 49–51

**Chọn 2 đáp án.** Hai nhận định nào phân biệt ba khái niệm watermark?

- A. Spark/Flink event-time watermark mô tả tiến độ thời gian sự kiện
- B. Ba mốc đều là offset cùng đơn vị trên topic
- C. Tất cả luôn bằng thời điểm đồng hồ hiện tại
- D. Kafka high watermark biểu thị tiến độ log replication

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Spark/Flink event-time watermark mô tả tiến độ thời gian sự kiện; D. Kafka high watermark biểu thị tiến độ log replication

**Giải thích:** High watermark Kafka là mốc log; streaming watermark là mốc thời gian cho tính toán.

</details>

### Câu MIX-20

Tình huống · Nguồn slide L08 tr. 22, 30; L09 tr. 25, 28–30; L11 tr. 32–34

Pipeline dừng 8 ngày, log giữ 7, checkpoint yêu cầu đọc ngày đã hết hạn. Cần lấy đầu vào nào để khôi phục chính xác?

- A. Chọn latest và tuyên bố vẫn đủ lịch sử
- B. State checkpoint tự chứa mọi payload chưa xử lý
- C. Đổi số partition để sinh lại offset
- D. Kho raw hoặc bản lưu còn bao phủ phạm vi thiếu rồi ghép ranh giới với log

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Kho raw hoặc bản lưu còn bao phủ phạm vi thiếu rồi ghép ranh giới với log

**Giải thích:** Có checkpoint chưa đủ phục hồi payload đã hết retention. Phần thiếu phải lấy từ nơi còn dữ liệu.

</details>

### Câu MIX-21

Tình huống · Nguồn slide L08 tr. 31–34; L11 tr. 19–20, 25; L12 tr. 17–18, 27

Các sự kiện cùng store_id nằm nhiều Kafka partition vì key cũ khác. Để tính tổng đúng theo cửa hàng với Flink cần bước nào?

- A. Phân vùng lại theo store_id trước khi cập nhật keyed state
- B. Dựa vào consumer group để gom cùng cửa hàng tự động
- C. Forward mọi partition rồi tính được tổng toàn cục ở từng subtask
- D. Chia store_id thêm theo offset nhưng không gộp kết quả

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Phân vùng lại theo store_id trước khi cập nhật keyed state

**Giải thích:** Phân công partition ở Kafka không phải phân nhóm nghiệp vụ. keyBy hợp nhất đường cập nhật của cùng khóa.

</details>

### Câu MIX-22

Áp dụng · Nguồn slide L08 tr. 30, 35–36; L11 tr. 34; L12 tr. 42–43

**Chọn 2 đáp án.** Hai phương án nào giảm lặp hiệu ứng đích khi nguồn Kafka được replay?

- A. Ghi theo khóa sự kiện và upsert xác định
- B. Chỉ tăng RF topic
- C. Khử trùng trong cùng giao dịch tạo hiệu ứng ở đích
- D. Chỉ tăng checkpoint interval nhưng giữ thao tác cộng tự do

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Ghi theo khóa sự kiện và upsert xác định; C. Khử trùng trong cùng giao dịch tạo hiệu ứng ở đích

**Giải thích:** Đúng một lần phụ thuộc sink. Replication và chu kỳ checkpoint không thay ngữ nghĩa ghi.

</details>

### Câu MIX-23

Đọc code hoặc tính tay · Nguồn slide L11 tr. 24–30; L12 tr. 45–52

Hai thiết kế dùng tumbling [10:00,10:10). Có event times 10:03, 10:09, 10:10. Hai mốc đầu đến trước khi state đóng; mốc cuối đúng biên. Count cửa sổ đầu?

- A. 0
- B. 2
- C. 1
- D. 3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 2

**Giải thích:** Biên cuối mở. 10:10 vào cửa sổ sau dù thứ tự nhận giống nhau.

</details>

### Câu MIX-24

Tình huống · Nguồn slide L08 tr. 33–36; L11 tr. 23, 32–35; L12 tr. 69–72

Lag tăng, worker nguồn đọc khỏe nhưng downstream báo ghi chậm và backpressure. Sửa nào có căn cứ trước?

- A. Giảm retention để không thấy backlog
- B. Bỏ checkpoint để luôn có throughput cao
- C. Thêm consumer bất chấp sink đã nghẽn
- D. Đo công suất và thời gian sink, tối ưu ghi hoặc giới hạn tốc độ tại ranh giới phù hợp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Đo công suất và thời gian sink, tối ưu ghi hoặc giới hạn tốc độ tại ranh giới phù hợp

**Giải thích:** Đường chậm nhất quyết định công suất toàn tuyến. Bỏ lịch sử/khôi phục không giải quyết nghẽn.

</details>

## Iceberg, Trino và xuất bản dữ liệu

### Câu MIX-25

Áp dụng · Nguồn slide L03 tr. 27–29; L04 tr. 12, 14; L07 tr. 15–18

**Chọn 2 đáp án.** Hai khẳng định nào đúng khi Trino truy vấn bảng Iceberg lưu Parquet?

- A. Trino trở thành nơi giữ bền mọi payload sau SELECT
- B. Catalog/connector phân giải trạng thái bảng
- C. Các cột cần thiết được đọc từ tệp Parquet theo kế hoạch
- D. Parquet tự chọn snapshot commit

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Catalog/connector phân giải trạng thái bảng; C. Các cột cần thiết được đọc từ tệp Parquet theo kế hoạch

**Giải thích:** Bảng định nghĩa trạng thái qua metadata. File định dạng cột giữ dữ liệu.

</details>

### Câu MIX-26

Tình huống · Nguồn slide L04 tr. 14–17; L07 tr. 33–35

Mới đổi spec từ tháng sang ngày, file cũ vẫn giữ. Query Trino lọc một ngày lịch sử trước khi đổi spec. Điều nào đúng?

- A. Spec mới làm snapshot lịch sử không đọc được mặc định
- B. Planner dùng spec cũ cho file cũ và vẫn cần lọc chính xác ngày trong tháng
- C. Tất cả file cũ đã tự rewrite theo day
- D. Query luôn lọc file cũ bằng tên thư mục ngày mới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Planner dùng spec cũ cho file cũ và vẫn cần lọc chính xác ngày trong tháng

**Giải thích:** Evolution cho nhiều spec cùng tồn tại; đọc phải tôn trọng layout từng nhóm.

</details>

### Câu MIX-27

Tình huống · Nguồn slide L04 tr. 17, 20; L07 tr. 18, 23; L14 tr. 39

**Chọn 2 đáp án.** Hai analyst dùng cùng SQL và bảng Gold nhưng chạy trước và sau một commit. Kết quả khác. Hai thứ nên ghim để so lại?

- A. Số tab trình duyệt đang mở
- B. SQL và tham số của truy vấn
- C. Tên người review
- D. Snapshot phù hợp trên từng bảng liên quan

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. SQL và tham số của truy vấn; D. Snapshot phù hợp trên từng bảng liên quan

**Giải thích:** Cùng tên bảng không cố định phiên bản. Snapshot và logic xác định phép đọc.

</details>

### Câu MIX-28

Tình huống · Nguồn slide L04 tr. 14–17; L14 tr. 32, 35, 39

File của Gold mới đã ghi và bảng ứng viên đã commit, nhưng test khóa duy nhất lỗi. BI cần tiếp tục xem bản cũ. Chọn thiết kế?

- A. Cho BI wildcard toàn bucket để tự bỏ bản lỗi
- B. Công bố qua điểm đọc trỏ bản đạt, chỉ chuyển sau test thành công
- C. Chuyển view ngay rồi mới test
- D. Xóa bản cũ trước khi biết kết quả kiểm thử

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Công bố qua điểm đọc trỏ bản đạt, chỉ chuyển sau test thành công

**Giải thích:** Snapshot commit và publish nghiệp vụ là hai mốc. Điểm đọc ổn định cho phép giữ bản hợp lệ.

</details>

### Câu MIX-29

Đọc code hoặc tính tay · Nguồn slide L04 tr. 20; L09 tr. 14, 19; L14 tr. 40–42

Gold batch có doanh thu 100 theo mốc đến 12:00. Bảng live báo 35 và đã chứa 10 của cùng kỳ batch. Số phục vụ đúng nếu loại chính xác chồng lấn?

- A. 90
- B. 145
- C. 125
- D. 135

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 125

**Giải thích:** 100 + 35 − 10 = 125. Phân tách view không tự loại record xuất hiện hai lần.

</details>

### Câu MIX-30

Áp dụng · Nguồn slide L04 tr. 14, 17; L07 tr. 33–35; L14 tr. 19, 37

**Chọn 2 đáp án.** Hai tiêu chí nào xác minh compaction không đổi nội dung nhưng cải thiện bố trí?

- A. Yêu cầu mọi benchmark phải nhanh hơn cùng tỷ lệ ở tất cả truy vấn
- B. Chỉ nhìn timestamp file mới
- C. So số file mở và byte/thời gian scan với cùng truy vấn
- D. So hàng hoặc checksum logic ở phạm vi snapshot tương đương

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. So số file mở và byte/thời gian scan với cùng truy vấn; D. So hàng hoặc checksum logic ở phạm vi snapshot tương đương

**Giải thích:** Compaction đổi file vật lý. Cần kiểm parity nội dung và đo ảnh hưởng theo workload.

</details>

### Câu MIX-31

Tình huống · Nguồn slide L04 tr. 17; L09 tr. 17–18; L14 tr. 35–39

Phát hiện pipeline sai một tuần, BI đang có KPI sai. Cần xử lý song song việc phục vụ và sửa lịch sử thế nào?

- A. Chạy lại từ Silver bằng logic cũ rồi coi kết quả mới đã được kiểm
- B. Xóa lịch sử đã lưu để giảm dung lượng
- C. Giữ hoặc quay về bản đã xác nhận, sửa/replay dữ liệu tuần lỗi vào bản riêng rồi kiểm và publish
- D. Ghi nhiều bản sửa trực tiếp vào báo cáo mà không ghi phiên bản

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Giữ hoặc quay về bản đã xác nhận, sửa/replay dữ liệu tuần lỗi vào bản riêng rồi kiểm và publish

**Giải thích:** Có bản đã duyệt giúp phục hồi nhanh. Replay có kiểm tra mới thay nguồn kết quả an toàn.

</details>

### Câu MIX-32

Tình huống · Nguồn slide L07 tr. 33–35; L10 tr. 27, 31–36; L14 tr. 21, 26

Trino dashboard đọc một mart chậm vì vừa join lớn vừa quét rộng. Cách phân công nào hợp lý?

- A. Chuyển join sang browser để không tạo stage ở Trino
- B. Đưa mọi bảng về một Kafka topic rồi SELECT không filter
- C. Tính join nặng từ Spark/ELT khi SLA cho phép, Trino đọc mart có projection và filter
- D. Giữ cùng query và chỉ tăng chu kỳ refresh cho nhanh hơn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tính join nặng từ Spark/ELT khi SLA cho phép, Trino đọc mart có projection và filter

**Giải thích:** Compute chuẩn bị giúp giảm việc lặp và scan rộng trong BI. Mart có giá phải trả là độ trễ cập nhật.

</details>

## Bài tổng hợp dữ liệu quan trắc và ML

### Câu MIX-33

Đọc code hoặc tính tay · Nguồn slide L01 tr. 28, 35–37; L14 tr. 12, 19, 32

Một trạm có 24 mốc giờ, nhận 18 mốc hợp lệ và hai record trùng thêm. Tính độ phủ dùng khóa trạm/giờ và không thay missing bằng 0?

- A. 75%
- B. 83,3%
- C. 100%
- D. 25%

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 75%

**Giải thích:** Đếm 18 timestamp phân biệt hợp lệ. Hai bản trùng không tăng độ phủ; sáu giờ thiếu là 25%.

</details>

### Câu MIX-34

Áp dụng · Nguồn slide L08 tr. 26, 30; L11 tr. 24–28; L14 tr. 12, 17–19

**Chọn 2 đáp án.** Hai trường nào cần giữ để phát hiện đo đến muộn và không bị ghi lặp khi ingest lại?

- A. ID đo ổn định hoặc khóa nghiệp vụ tương đương
- B. Thời điểm/khoảng đo nguồn để xác định event time
- C. Chỉ giờ ingestion hiện tại dùng làm mọi định danh
- D. Chỉ offset của một group không lưu thông tin topic/partition

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. ID đo ổn định hoặc khóa nghiệp vụ tương đương; B. Thời điểm/khoảng đo nguồn để xác định event time

**Giải thích:** Mốc đo dùng phân cửa sổ; khóa nghiệp vụ hỗ trợ chống lặp giữa các lần ingest khác offset.

</details>

### Câu MIX-35

Tình huống · Nguồn slide L04 tr. 17, 20; L13 tr. 24–25; L14 tr. 39

Muốn tái lập đánh giá model sau khi Silver đã sửa dữ liệu lịch sử. Cần dùng gì?

- A. Chỉ dữ liệu mới nhất vì schema không đổi
- B. Chỉ giữ metric làm thay mô hình
- C. Snapshot/tập dữ liệu đánh giá đã dùng, PipelineModel và định nghĩa feature tương ứng
- D. Đọc Bronze rồi chọn dữ liệu gần đúng theo tên file

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Snapshot/tập dữ liệu đánh giá đã dùng, PipelineModel và định nghĩa feature tương ứng

**Giải thích:** Đánh giá cần cả dữ liệu và model/feature đúng phiên bản. Schema giống chưa đủ.

</details>

### Câu MIX-36

Tình huống · Nguồn slide L01 tr. 35–37; L11 tr. 27–30; L14 tr. 32, 40

Dashboard chỉ có dữ liệu đến gần hiện tại nhưng một trạm bị thiếu nhiều giờ; sự kiện rất muộn có thể đã qua watermark. Báo cáo cần hiển thị và xử lý gì?

- A. Chỉ tăng số broker rồi suy ra dữ liệu đã đủ
- B. Khoảng thiếu và độ phủ theo trạm, giữ đường backfill để cập nhật bản chính thức
- C. Điền 0 mọi khoảng trống, rồi gọi đó là nồng độ đã đo
- D. Ẩn trục thời gian để không thấy chỗ thiếu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Khoảng thiếu và độ phủ theo trạm, giữ đường backfill để cập nhật bản chính thức

**Giải thích:** Độ mới của một record không xác nhận độ phủ. Dữ liệu muộn cần đối chiếu riêng sau khi cửa sổ đã đóng.

</details>

### Câu MIX-37

Tình huống · Nguồn slide L10 tr. 33–36; L13 tr. 8, 17, 25

Dùng hàm lag hàng trước theo station_id, có mốc 10:00 và 13:00 thì feature lag một giờ của 13:00 phải xử lý sao?

- A. Gán giá trị 10:00 và coi là đúng một giờ
- B. Dùng record 14:00 nếu có để gần 13:00 hơn
- C. Đánh dấu thiếu vì không có mốc 12:00, hoặc dùng quy tắc thiếu đã định
- D. Bỏ phân nhóm theo station_id để luôn tìm đủ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Đánh dấu thiếu vì không có mốc 12:00, hoặc dùng quy tắc thiếu đã định

**Giải thích:** Lag theo vị trí không nhất thiết bằng lag theo thời gian. Dùng tương lai gây leakage.

</details>

### Câu MIX-38

Đọc code hoặc tính tay · Nguồn slide L13 tr. 21–25; L14 tr. 39

**Chọn 2 đáp án.** Bốn giờ test có absolute error RF [3,3,3,3], persistence [0,0,0,8]. Hai kết luận nào đúng?

- A. RF RMSE thấp hơn
- B. Cả hai RMSE bằng 3
- C. Persistence MAE thấp hơn
- D. RF MAE thấp hơn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. RF RMSE thấp hơn; C. Persistence MAE thấp hơn

**Giải thích:** MAE RF=3, persistence=2; RMSE RF=3, persistence=4. Chọn metric theo chi phí lỗi lớn.

</details>

### Câu MIX-39

Tình huống · Nguồn slide L09 tr. 25, 28–30; L13 tr. 25, 27; L14 tr. 37, 40

Replay lịch sử cho điểm forecast cao, nhưng input giờ nào cũng có ngay trong dữ liệu replay; lúc live input có thể đến trễ. Cần tách hai kết luận thế nào?

- A. Loại hết ingest time để thời điểm sẵn có không còn ảnh hưởng
- B. Replay và live luôn tương đương nếu dùng cùng feature names
- C. Gọi mọi forecast replay là forecast live để tăng số mẫu
- D. Điểm backtest theo snapshot khác chất lượng vận hành, cần kiểm dữ liệu có sẵn lúc phát dự báo

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Điểm backtest theo snapshot khác chất lượng vận hành, cần kiểm dữ liệu có sẵn lúc phát dự báo

**Giải thích:** Timestamp xảy ra và lúc quan trắc sẵn có có thể khác. Đánh giá live cần quy tắc point-in-time.

</details>

### Câu MIX-40

Áp dụng · Nguồn slide L11 tr. 27–34; L13 tr. 21, 24–25; L14 tr. 32, 39–43

**Chọn 2 đáp án.** Khi đưa forecast mỗi giờ vào dashboard, hai điều nào cần kiểm để người xem hiểu đúng đồ thị?

- A. Thay giá trị forecast cũ bằng actual ngay khi có để điểm luôn thấp
- B. Ghi nhãn forecast và actual chung một danh nghĩa để dễ nối đường
- C. Ghi phiên bản model và trạng thái dữ liệu đến muộn/thiếu
- D. Tách mốc dự báo được phát, mốc cần dự báo và giá trị thực cập nhật sau

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Ghi phiên bản model và trạng thái dữ liệu đến muộn/thiếu; D. Tách mốc dự báo được phát, mốc cần dự báo và giá trị thực cập nhật sau

**Giải thích:** Dự báo và actual là các series khác nhau. Giữ thời điểm và version giúp audit sai số thực tế.

</details>

# L02 - Hadoop Ecosystem

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

### Câu L02-01

Kiến thức nền · Nguồn slide L02, tr. 6–8 · Chuyển thể từ [CS101 câu 20, tr. 5](../course-docs/README.md#cs101)

Bộ ba nào mô tả đúng vai trò của các thành phần chính trong bài Hadoop?

- A. HDFS xử lý batch, YARN lưu trữ, MapReduce cấp tài nguyên
- B. HDFS cấp tài nguyên, YARN xử lý batch, MapReduce lưu trữ
- C. HDFS lưu trữ, YARN cấp tài nguyên, MapReduce xử lý batch
- D. HDFS lưu trữ, YARN xử lý truy vấn SQL, MapReduce quản lý phân quyền

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. HDFS lưu trữ, YARN cấp tài nguyên, MapReduce xử lý batch

**Giải thích:** HDFS, YARN và MapReduce lần lượt đảm nhiệm lưu trữ phân tán, quản lý tài nguyên và thực thi xử lý theo mô hình map/reduce.

ZooKeeper và Sqoop thuộc hệ sinh thái bổ trợ. Chúng không thay cho ba vai trò cốt lõi nêu trong câu hỏi.

</details>

### Câu L02-02

Kiến thức nền · Nguồn slide L02, tr. 30–31 · Chuyển thể từ [SCAN câu 32, tr. 5](../course-docs/README.md#scan)

Trong Hadoop 1.x, TaskTracker báo trạng thái và nhận công việc từ thành phần nào?

- A. ApplicationMaster
- B. JobTracker
- C. NameNode
- D. ResourceManager

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. JobTracker

**Giải thích:** JobTracker và TaskTracker thuộc MR1. ResourceManager và ApplicationMaster là các vai trò của mô hình YARN ở Hadoop 2 trở đi.

NameNode xử lý metadata HDFS. Hai vai trò YARN xuất hiện ở mô hình kế tiếp, không nhận việc theo giao thức MR1.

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

Tổ chức theo máy nguồn sẽ chia một khóa thành nhiều nhóm sai. Chọn bản sao block là việc của HDFS.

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

Từ b xuất hiện một lần ở mỗi mapper; kết quả chỉ tính b = 1 sẽ bỏ đầu ra của một mapper.

</details>

### Câu L02-05

Áp dụng · Nguồn slide L02, tr. 35–36 · Chuyển thể từ [CS101 câu 34, tr. 8](../course-docs/README.md#cs101)

Nhóm muốn viết truy vấn tổng hợp dữ liệu Hadoop bằng cú pháp giống SQL thay vì script Pig Latin. Chọn công cụ nào?

- A. Hive
- B. Sqoop
- C. ZooKeeper
- D. Pig

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Hive

**Giải thích:** Hive cung cấp HiveQL gần với SQL. Pig dùng Pig Latin, Sqoop trao đổi dữ liệu với hệ quản trị quan hệ và ZooKeeper phục vụ điều phối.

Sqoop có thể chuyển dữ liệu vào hệ thống nhưng không thay engine chạy phép tổng hợp SQL.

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

Nếu cả hai máy đều có container rảnh, chuyển block qua mạng làm tăng chi phí đọc mà không tăng locality.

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

Map theo sản phẩm sẽ trả doanh thu từng sản phẩm, còn dùng giá trị 1 chỉ tạo số giao dịch.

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

HDFS đảm bảo còn dữ liệu đọc; scheduler mới là bộ phận cần lập lịch lại task.

</details>

## Thành phần và cách mở rộng Hadoop

### Câu L02-09

Kiến thức nền · Nguồn slide L02, tr. 6–8

Tại sao YARN giúp một cụm Hadoop vừa chạy MapReduce vừa chạy ứng dụng tính toán khác?

- A. Tách cấp tài nguyên khỏi logic của từng engine
- B. Lưu mọi đầu ra trong RAM của ResourceManager
- C. Buộc mọi ứng dụng gọi reducer giống nhau
- D. Thay NameNode bằng một worker cho mỗi ứng dụng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tách cấp tài nguyên khỏi logic của từng engine

**Giải thích:** YARN điều phối tài nguyên chung. Các ứng dụng vẫn tự tổ chức cách xử lý.

</details>

### Câu L02-10

Áp dụng · Nguồn slide L02, tr. 8–10

**Chọn 2 đáp án.** Khối lượng tệp tăng dài hạn. Hai cơ chế Hadoop nào hỗ trợ mở rộng và chịu lỗi?

- A. Chia dữ liệu để lưu trên nhiều nút
- B. Sao chép block sang nút khác
- C. Tập trung mọi block vào NameNode
- D. Buộc mọi map task chạy trên một máy

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Chia dữ liệu để lưu trên nhiều nút; B. Sao chép block sang nút khác

**Giải thích:** Chia phân tán cho phép tăng dung lượng; replication hỗ trợ mất nút. NameNode quản lý metadata.

</details>

### Câu L02-11

Tình huống · Nguồn slide L02, tr. 9–10

Cluster mất một worker đang lưu block và chạy map. Phân biệt hai phản ứng cần thiết nhất?

- A. Chọn bản sao block còn sống và chạy lại task bị mất
- B. Chỉ chạy lại task trên worker đã chết
- C. Chỉ tạo replication mà không tái lập lịch
- D. Chuyển namespace sang file đầu ra của mapper

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Chọn bản sao block còn sống và chạy lại task bị mất

**Giải thích:** Dữ liệu và tác vụ có hai vòng đời chịu lỗi khác nhau. Có bản sao chưa đủ để hoàn thành task.

</details>

### Câu L02-12

Áp dụng · Nguồn slide L02, tr. 11–12

Nền tảng mới đặt dữ liệu lên object storage và chạy Spark quản lý sẵn. Bài học nào từ Hadoop vẫn dùng được?

- A. Phải giữ JobTracker để Spark nhận task
- B. Tất cả truy vấn cần viết MapReduce Java
- C. Phân tán lưu trữ và xử lý, chia tác vụ, thiết kế phục hồi
- D. Mọi tệp phải chuyển sang layout HDFS

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Phân tán lưu trữ và xử lý, chia tác vụ, thiết kế phục hồi

**Giải thích:** Các nguyên tắc không phụ thuộc việc giữ mọi thành phần Hadoop cổ điển.

</details>

### Câu L02-13

Kiến thức nền · Nguồn slide L02, tr. 14–17

HDFS ưu tiên kiểu tải nào hơn cơ sở dữ liệu cập nhật từng hàng thường xuyên?

- A. Giao dịch nhiều bảng với độ trễ thấp
- B. Đọc tuần tự tệp lớn với thông lượng cao
- C. Đọc một ô qua chỉ mục theo mili giây
- D. Cập nhật ngẫu nhiên một byte giữa tệp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Đọc tuần tự tệp lớn với thông lượng cao

**Giải thích:** HDFS tối ưu streaming I/O trên tệp lớn; việc sửa ngẫu nhiên không phải mục tiêu thiết kế.

</details>

### Câu L02-14

Áp dụng · Nguồn slide L02, tr. 15–17

**Chọn 2 đáp án.** Hai việc nào thuộc tầng lưu trữ của Hadoop?

- A. Trả vị trí bản sao block cho client
- B. Sắp xếp khóa trung gian của job
- C. Duy trì bản sao block theo cấu hình
- D. Cấp container cho ApplicationMaster

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Trả vị trí bản sao block cho client; C. Duy trì bản sao block theo cấu hình

**Giải thích:** Block và vị trí thuộc HDFS. Sort thuộc MapReduce; cấp container thuộc YARN.

</details>

### Câu L02-15

Đọc code hoặc tính tay · Nguồn slide L02, tr. 9, 16–19

Có 240 block đầu vào và tối đa 30 map task đồng thời. Giả sử một task mỗi block và thời gian như nhau. Tối thiểu bao nhiêu lượt map?

- A. 240
- B. 30
- C. 4
- D. 8

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 8

**Giải thích:** Mỗi lượt xử lý 30 block. 240 ÷ 30 = 8, chưa tính tranh chấp tài nguyên.

</details>

### Câu L02-16

Tình huống · Nguồn slide L02, tr. 10, 17

Ba bản sao một block đều nằm trên cùng worker. Thiết kế này không chịu được lỗi nào?

- A. Lỗi cú pháp trong công thức reducer
- B. Mọi worker đều quá tải CPU cùng lúc
- C. Mất worker đang chứa cả ba bản sao
- D. Đổi schema của nguồn gần đây

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Mất worker đang chứa cả ba bản sao

**Giải thích:** Replication cần tách miền lỗi. Lỗi nghiệp vụ hoặc quá tải đòi hỏi cơ chế khác.

</details>

## Map, shuffle và reduce

### Câu L02-17

Kiến thức nền · Nguồn slide L02, tr. 18–22

Đầu ra mapper trong mô hình MapReduce thường có dạng gì?

- A. Chỉ một file đầu ra cuối cho cả job
- B. Nhiều cặp khóa–giá trị trung gian
- C. Danh sách các replica của block
- D. Tên worker và ID container duy nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Nhiều cặp khóa–giá trị trung gian

**Giải thích:** Mapper biến đổi bản ghi nhập thành cặp trung gian cho giai đoạn nhóm và reduce.

</details>

### Câu L02-18

Đọc code hoặc tính tay · Nguồn slide L02, tr. 20–25

Map phát (HN, 9), (DN, 4), (HN, 7), (DN, 3). Reduce cộng theo khóa cho kết quả nào?

- A. HN = 7, DN = 3
- B. HN = 9, DN = 4
- C. HN = 23, DN = 23
- D. HN = 16, DN = 7

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. HN = 16, DN = 7

**Giải thích:** Mỗi khóa được cấp nhóm giá trị riêng. 9 + 7 và 4 + 3 là hai tổng độc lập.

</details>

### Câu L02-19

Áp dụng · Nguồn slide L02, tr. 21–24

Để lấy giao dịch lớn nhất từng cửa hàng, mapper cần phát gì và reducer làm gì?

- A. Phát số tiền và mã cửa hàng; lấy max theo số tiền
- B. Phát mã cửa hàng và 1; cộng số 1
- C. Phát timestamp và mã cửa hàng; đếm theo thời điểm
- D. Phát mã cửa hàng và số tiền; lấy max theo cửa hàng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Phát mã cửa hàng và số tiền; lấy max theo cửa hàng

**Giải thích:** Khóa là chiều nhóm, số tiền cần ở phía giá trị để reducer chọn cực đại.

</details>

### Câu L02-20

Tình huống · Nguồn slide L02, tr. 23–25

Hai mapper cùng phát khóa x. Điều kiện nào đảm bảo reducer tổng hợp đủ dữ liệu cho x?

- A. Reducer chỉ nhận cặp từ mapper chạy trên cùng máy
- B. Mỗi mapper tự chọn ngẫu nhiên reducer cho từng bản ghi
- C. Sắp giá trị theo thời gian trước khi gửi
- D. Partitioner gửi tất cả cặp mang khóa x về cùng reducer

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Partitioner gửi tất cả cặp mang khóa x về cùng reducer

**Giải thích:** Sorting không thay quy tắc phân vùng; cùng khóa cần hội tụ tại cùng phân vùng reduce.

</details>

### Câu L02-21

Áp dụng · Nguồn slide L02, tr. 23–25

**Chọn 2 đáp án.** Sau khi phân phối đầu ra map, hai việc nào diễn ra trước khi gọi logic reduce theo nhóm?

- A. Dữ liệu trung gian được đưa đến reducer được phân công
- B. Tất cả reducer nạp chung một bản sao mọi khóa
- C. Các cặp được sắp và nhóm theo khóa
- D. Kết quả reduce được ghi lên HDFS trước

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Dữ liệu trung gian được đưa đến reducer được phân công; C. Các cặp được sắp và nhóm theo khóa

**Giải thích:** Shuffle trao đổi dữ liệu và sort chuẩn bị nhóm; ghi kết quả xảy ra sau reduce.

</details>

### Câu L02-22

Đọc code hoặc tính tay · Nguồn slide L02, tr. 21–26

Hai mapper lần lượt phát (x, 1), (x, 1) và (x, 1), (y, 1). Nếu mỗi mapper tổng hợp cục bộ bằng phép cộng, mạng cần chuyển bao nhiêu cặp?

- A. 3
- B. 2
- C. 4
- D. 5

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 3

**Giải thích:** Mapper đầu còn (x, 2). Mapper sau giữ (x, 1) và (y, 1); reducer mới tính được tổng x.

</details>

### Câu L02-23

Tình huống · Nguồn slide L02, tr. 20–24

Mỗi mapper trả trung bình giá trị của mình rồi reducer lấy trung bình không trọng số của các kết quả. Khi nào phép tính có thể sai?

- A. Một mapper có đúng cùng số mẫu với các mapper khác
- B. Các mapper có số mẫu khác nhau
- C. Dữ liệu chỉ có một giá trị giống nhau
- D. Reducer dùng cả tổng và số mẫu từng mapper

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Các mapper có số mẫu khác nhau

**Giải thích:** Trung bình tổng quát cần tổng số tiền chia tổng số mẫu; trung bình trung gian cần trọng số.

</details>

### Câu L02-24

Tình huống · Nguồn slide L02, tr. 19, 23, 29

Một khóa chiếm 90% đầu ra map. Khi thêm reducer nhưng giữ nguyên khóa, vì sao job vẫn chậm?

- A. Tăng reducer làm YARN giảm bản sao
- B. Khóa vẫn dồn về một reducer, gây skew
- C. Các reducer mới đều giữ 90% bản sao HDFS
- D. Shuffle luôn chia đều mọi giá trị của cùng khóa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Khóa vẫn dồn về một reducer, gây skew

**Giải thích:** Cùng khóa cần cùng nhóm. Nhiều reducer chỉ giúp phần tải có thể phân phối.

</details>

## Vận hành cụm và YARN

### Câu L02-25

Kiến thức nền · Nguồn slide L02, tr. 29–32

Thành phần nào quản lý tài nguyên toàn cụm trong YARN?

- A. Reducer
- B. Secondary NameNode
- C. DataNode
- D. ResourceManager

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. ResourceManager

**Giải thích:** ResourceManager phân phối tài nguyên toàn cụm. Các tiến trình HDFS không cấp container.

</details>

### Câu L02-26

Kiến thức nền · Nguồn slide L02, tr. 30–32

Trong mô hình MR1 lịch sử và YARN, cặp tên nào phân biệt đúng?

- A. Cả hai dùng DataNode làm scheduler toàn cụm
- B. Cả hai dùng NameNode lập lịch ứng dụng
- C. MR1 có JobTracker; YARN có ResourceManager và ApplicationMaster
- D. MR1 có ApplicationMaster; YARN chỉ có TaskTracker

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. MR1 có JobTracker; YARN có ResourceManager và ApplicationMaster

**Giải thích:** MR1 gộp nhiều nhiệm vụ vào JobTracker. YARN tách quy hoạch tài nguyên và điều phối từng ứng dụng.

</details>

### Câu L02-27

Áp dụng · Nguồn slide L02, tr. 31–32

**Chọn 2 đáp án.** Trong YARN, hai chức năng nào cần phân biệt?

- A. ApplicationMaster điều phối công việc của ứng dụng
- B. ApplicationMaster lưu namespace HDFS
- C. ResourceManager cấp tài nguyên cụm
- D. ResourceManager thực thi mọi reducer trong một tiến trình

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. ApplicationMaster điều phối công việc của ứng dụng; C. ResourceManager cấp tài nguyên cụm

**Giải thích:** Điều phối và cấp tài nguyên khác thực thi task và quản lý metadata.

</details>

### Câu L02-28

Đọc code hoặc tính tay · Nguồn slide L02, tr. 31–32

YARN còn 12 vCore và 16 GiB. Mỗi container yêu cầu 2 vCore và 4 GiB. Tối đa cấp bao nhiêu container nếu tài nguyên đã gộp vừa đủ trên các nút?

- A. 4
- B. 6
- C. 12
- D. 8

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 4

**Giải thích:** Giới hạn CPU là 6; giới hạn RAM là 4. Số container không vượt giới hạn nhỏ hơn.

</details>

### Câu L02-29

Tình huống · Nguồn slide L02, tr. 19, 29–32

Chỉ còn container rảnh trên máy khác rack. Việc chờ một container cục bộ có đánh đổi nào?

- A. Chờ luôn tốt hơn vì đi xa không thể truyền dữ liệu
- B. Chờ lâu hơn có thể giảm đọc qua mạng nếu node cục bộ giải phóng sớm
- C. Chờ làm tăng số bản sao block tự động
- D. Chạy từ xa đảm bảo giảm byte mạng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Chờ lâu hơn có thể giảm đọc qua mạng nếu node cục bộ giải phóng sớm

**Giải thích:** Locality và thời gian chờ là hai chi phí. Không phải lúc nào nút cục bộ cũng nên được ưu tiên vô hạn.

</details>

### Câu L02-30

Áp dụng · Nguồn slide L02, tr. 29–32

Một task thất bại nhưng ứng dụng vẫn có tài nguyên. Cần xem sự kiện nào để biết việc tính gặp lỗi hay cấp tài nguyên gặp lỗi?

- A. Trạng thái task/attempt và trạng thái cấp container
- B. Chỉ số replication của tệp hoàn chỉnh
- C. Tên bucket đích
- D. Số lượng bảng Hive

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Trạng thái task/attempt và trạng thái cấp container

**Giải thích:** Task đã khởi chạy rồi lỗi khác với việc không được cấp container. Cần phân biệt hai trạng thái.

</details>

### Câu L02-31

Đọc code hoặc tính tay · Nguồn slide L02, tr. 19, 29–32

Job có 100 task, 96 hoàn tất, 4 attempt thất bại. Lần chạy lại thành công cả 4. Bao nhiêu task logic cần tính vào kết quả cuối?

- A. 104
- B. 4
- C. 100
- D. 96

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 100

**Giải thích:** Attempt là lần thử chạy một task. Job cần 100 kết quả logic, không cộng lại số attempt.

</details>

### Câu L02-32

Tình huống · Nguồn slide L02, tr. 10, 29–32

Job thất bại lặp lại đúng ở cùng bản ghi với lỗi parse, dù attempt được chuyển qua worker khác. Biện pháp hợp lý nhất?

- A. Đổi số reducer nhưng giữ nguyên parser
- B. Sửa hoặc xử lý đầu vào không hợp lệ và chạy lại với chính sách rõ
- C. Đặt tất cả replica ở cùng rack
- D. Thêm worker để kỳ vọng parse khác

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Sửa hoặc xử lý đầu vào không hợp lệ và chạy lại với chính sách rõ

**Giải thích:** Retry hữu ích với lỗi tạm thời. Lỗi dữ liệu tái hiện được cần kiểm và xử lý đầu vào.

</details>

## Công cụ hệ sinh thái và triển khai

### Câu L02-33

Kiến thức nền · Nguồn slide L02, tr. 33–38

Công cụ nào trong bài giảng phục vụ truy cập đọc/ghi theo row key thay vì chỉ đọc tệp tuần tự?

- A. Sqoop
- B. HBase
- C. Oozie
- D. Hive

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. HBase

**Giải thích:** HBase cung cấp mô hình truy cập theo hàng. Hive là lớp SQL, Sqoop là nhập/xuất, Oozie điều phối.

</details>

### Câu L02-34

Áp dụng · Nguồn slide L02, tr. 38–39

Trong ngữ cảnh hệ sinh thái Hadoop cổ điển, muốn chuyển bảng từ CSDL quan hệ vào Hadoop theo đợt, chọn gì?

- A. HBase RegionServer
- B. Sqoop
- C. ZooKeeper
- D. Hive Metastore

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Sqoop

**Giải thích:** Sqoop được trình bày theo vai trò trao đổi dữ liệu quan hệ. Đây là câu về hệ sinh thái cổ điển.

</details>

### Câu L02-35

Kiến thức nền · Nguồn slide L02, tr. 40–41

Ghép vai trò nào đúng cho Oozie và ZooKeeper?

- A. Oozie điều phối workflow; ZooKeeper hỗ trợ điều phối phân tán
- B. Oozie phân vùng topic; ZooKeeper thay client ghi tệp
- C. Oozie tự nén Parquet; ZooKeeper phát biểu đồ
- D. Oozie lưu block; ZooKeeper tính tổng theo khóa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Oozie điều phối workflow; ZooKeeper hỗ trợ điều phối phân tán

**Giải thích:** Workflow batch khác điều phối trạng thái giữa các tiến trình phân tán.

</details>

### Câu L02-36

Áp dụng · Nguồn slide L02, tr. 35–39

Công việc nào phù hợp trực tiếp với Hive trong bài giảng?

- A. Viết truy vấn nhóm và tổng hợp bằng HiveQL trên dữ liệu đã lưu
- B. Phân phối các khóa leader giữa worker
- C. Gửi offset của consumer về Kafka
- D. Đọc/ghi giá trị theo row key với độ trễ thấp

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Viết truy vấn nhóm và tổng hợp bằng HiveQL trên dữ liệu đã lưu

**Giải thích:** Hive phục vụ truy vấn kiểu SQL; truy cập row key thuộc HBase, offset là trách nhiệm hệ Kafka.

</details>

### Câu L02-37

Áp dụng · Nguồn slide L02, tr. 34–41

**Chọn 2 đáp án.** Những cặp công cụ và nhiệm vụ nào đúng theo sơ đồ hệ sinh thái?

- A. Oozie – truy vấn từng row key
- B. Hive – SQL phân tích
- C. Kafka – dòng sự kiện
- D. Sqoop – lưu metadata của mọi block HDFS

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Hive – SQL phân tích; C. Kafka – dòng sự kiện

**Giải thích:** Hai công cụ đầu phù hợp vai trò. Metadata block thuộc NameNode; HBase phục vụ row key.

</details>

### Câu L02-38

Tình huống · Nguồn slide L02, tr. 43, 45–46

Nhóm giữ dữ liệu trên object storage và dừng cụm tính toán sau mỗi job. Lợi ích chính của mô hình này?

- A. Mọi đầu ra của job đều tự khôi phục sau lỗi logic
- B. Compute và storage có thể co giãn độc lập
- C. Không còn cần chia tác vụ
- D. Mọi phép đọc tự động trở thành đọc local

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Compute và storage có thể co giãn độc lập

**Giải thích:** Tách vòng đời giúp tắt tài nguyên tính toán mà vẫn giữ dữ liệu. Network I/O và phục hồi vẫn cần thiết kế.

</details>

### Câu L02-39

Tình huống · Nguồn slide L02, tr. 39–41

Pipeline cần cả truyền sự kiện giữa hai dịch vụ và lên lịch báo cáo hằng đêm. Phân công nào phù hợp trong ngữ cảnh bài?

- A. Kafka giữ dòng sự kiện; workflow scheduler lên lịch báo cáo
- B. HBase tự đổi lịch đọc cho cả hai dịch vụ
- C. Scheduler thay log sự kiện; Kafka tự viết báo cáo
- D. ZooKeeper tính tổng; HDFS đưa email theo lịch

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Kafka giữ dòng sự kiện; workflow scheduler lên lịch báo cáo

**Giải thích:** Broker và scheduler xử lý hai vấn đề khác nhau. Có event log không tự sinh lịch batch.

</details>

### Câu L02-40

Tình huống · Nguồn slide L02, tr. 36, 43–47

Một nhóm dùng HDFS giữ Parquet và muốn đổi engine từ MapReduce sang Spark. Lựa chọn nào giảm phần dữ liệu phải chuyển đổi?

- A. Giữ cả kết quả của mọi attempt làm đầu vào
- B. Chuyển mọi tệp thành thông báo JobTracker
- C. Giữ định dạng chia sẻ được và cho Spark đọc lại từ tầng lưu trữ
- D. Tải tất cả bản ghi về driver rồi mới ghi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Giữ định dạng chia sẻ được và cho Spark đọc lại từ tầng lưu trữ

**Giải thích:** Tầng dữ liệu có thể giữ độc lập với engine nếu Spark đọc được định dạng và vị trí đó.

</details>

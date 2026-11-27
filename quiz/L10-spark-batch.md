# L10 - Spark Batch

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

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

Bất biến nghĩa là phép biến đổi tạo RDD mới; engine có thể dựng lại partition từ lineage thay vì sửa RDD gốc.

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

Nhóm map, flatMap và filter đều mô tả biến đổi. Count và take giống collect ở vai trò action.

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

Executor chạy task; cluster manager quản lý tài nguyên nên không đồng nhất nó với driver hoặc executor.

</details>

### Câu L10-04

Áp dụng · Nguồn slide L10, tr. 17–20 · Chuyển thể từ [CS101 câu 15, tr. 4](../course-docs/README.md#cs101)

Muốn biến mỗi dòng chứa nhiều từ ngăn bằng tab thành chuỗi các từ riêng trong một RDD. Chọn phép biến đổi nào?

- A. flatMap với hàm tách theo tab
- B. filter giữ dòng có tab
- C. collect rồi trả nguyên các dòng
- D. map với hàm tách theo tab nhưng giữ mỗi danh sách là một phần tử

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. flatMap với hàm tách theo tab

**Giải thích:** flatMap vừa tách từng dòng, vừa trải các phần tử con thành một luồng phần tử. map với cùng hàm giữ danh sách từ trong từng phần tử.

Nếu chỉ dùng map(split), dữ liệu trở thành mỗi dòng một list. Bài cần một record cho mỗi từ.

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

Không phải mọi transformation tạo stage mới. Shuffle là ranh giới trong pipeline này.

</details>

### Câu L10-06

Áp dụng · Nguồn slide L10, tr. 31, 33–36 · Chuyển thể từ [CS101 câu 39, tr. 11–12](../course-docs/README.md#cs101)

Đã có DataFrame `df` với một bản ghi chuyến bay mỗi dòng. Muốn đếm tổng số chuyến bay, gọi thao tác nào?

- A. df.printSchema()
- B. df.select("flight_id")
- C. df.createOrReplaceTempView("flights")
- D. df.count()

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. df.count()

**Giải thích:** count là action trả số dòng. Các lệnh xem schema, chiếu cột hoặc đăng ký view không trả tổng số dòng.

Select trả DataFrame mới; printSchema chỉ mô tả schema; tạo view đặt tên truy vấn.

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

Collect đưa dữ liệu về driver, không thay việc cache phân tán của nhiều action.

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

Đầu vào và lineage phục hồi phần mất. Không suy ra executor hỏng làm toàn bộ driver và cả ứng dụng chắc chắn khởi động lại.

</details>

## RDD và đọc code

### Câu L10-09

Kiến thức nền · Nguồn slide L10, tr. 15–17

Tại sao `rdd.map(f)` không sửa các phần tử của `rdd` gốc?

- A. Map luôn thực thi tại driver lên object gốc
- B. Spark tự ghi đè đầu vào để giảm trùng
- C. RDD bất biến; map mô tả RDD mới
- D. Mọi RDD là một bảng mutable của Hive

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. RDD bất biến; map mô tả RDD mới

**Giải thích:** Transformation tạo lineage mới. Trạng thái Python bên ngoài không biến RDD thành cấu trúc mutable chung.

</details>

### Câu L10-10

Đọc code hoặc tính tay · Nguồn slide L10, tr. 17–20

`sc.parallelize([1,2,3,4]).map(lambda x: x*2).filter(lambda x: x>4).collect()` trả gì?

- A. [4,6,8]
- B. [6,8]
- C. [3,4]
- D. [2,4,6,8]

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. [6,8]

**Giải thích:** Map tạo 2,4,6,8; filter với > loại 4, còn 6 và 8.

</details>

### Câu L10-11

Đọc code hoặc tính tay · Nguồn slide L10, tr. 17–20

`sc.parallelize(["a b","b"]).flatMap(str.split).count()` trả gì?

- A. 1
- B. 3
- C. 2
- D. 0

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 3

**Giải thích:** FlatMap tạo a, b, b. Count đếm số lần xuất hiện chứ không đếm giá trị phân biệt.

</details>

### Câu L10-12

Áp dụng · Nguồn slide L10, tr. 17–20

**Chọn 2 đáp án.** Hai thao tác nào là action trên RDD?

- A. count()
- B. filter(f)
- C. take(3)
- D. map(f)

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. count(); C. take(3)

**Giải thích:** Take và count yêu cầu kết quả. Filter và map chỉ tạo lineage.

</details>

### Câu L10-13

Tình huống · Nguồn slide L10, tr. 17–22

`filtered = rdd.filter(f)` tạo xong nhưng lỗi trong f chỉ xuất hiện lúc count. Giải thích?

- A. Filter thực thi lười; action mới kích hoạt việc chạy f trên dữ liệu
- B. RDD ở driver nên worker không liên quan
- C. Filter đã chạy hết nhưng count luôn ẩn mọi lỗi nhập
- D. Count sửa mã nguồn của f

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Filter thực thi lười; action mới kích hoạt việc chạy f trên dữ liệu

**Giải thích:** Lỗi trong closure có thể xuất hiện lúc worker chạy action; mô tả lineage chưa cần tính.

</details>

### Câu L10-14

Áp dụng · Nguồn slide L10, tr. 16–20

Dữ liệu lớn đã ở kho phân tán. Cách đọc nào tránh tạo một danh sách lớn tại driver trước khi chia?

- A. Đọc nguồn trực tiếp bằng API Spark
- B. Giữ mọi đầu vào trong biến đếm Python
- C. Tải hết file vào list local rồi parallelize
- D. Collect trước rồi mới đọc nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Đọc nguồn trực tiếp bằng API Spark

**Giải thích:** API nguồn chia đường đọc; parallelize một list lớn yêu cầu dữ liệu đã nằm tại driver.

</details>

### Câu L10-15

Đọc code hoặc tính tay · Nguồn slide L10, tr. 17–20, 25

`rdd.map(lambda x: (x,1)).reduceByKey(lambda a,b:a+b)` trên ["a","b","a","c","b","a"] cho giá trị khóa b?

- A. 1
- B. 2
- C. 6
- D. 3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 2

**Giải thích:** ReduceByKey cộng các giá trị 1 theo khóa b. Nó không cộng tổng tất cả cặp.

</details>

### Câu L10-16

Tình huống · Nguồn slide L10, tr. 18–20, 25

**Chọn 2 đáp án.** `rdd.collect()` gặp lỗi bộ nhớ driver dù worker khỏe. Hai lựa chọn phù hợp khi chỉ cần số dòng và mẫu nhỏ?

- A. Tải mọi partition vào cùng một Python list qua nhiều lần
- B. Collect lại rồi lọc phía driver
- C. count() để lấy số dòng
- D. take(k) với k nhỏ để xem mẫu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. count() để lấy số dòng; D. take(k) với k nhỏ để xem mẫu

**Giải thích:** Action trả kết quả nhỏ giảm dữ liệu tập trung về driver.

</details>

## Driver, executors và các stage

### Câu L10-17

Kiến thức nền · Nguồn slide L10, tr. 12–13

Cluster manager cấp tài nguyên, còn Spark driver đảm nhiệm việc nào?

- A. Chỉ chạy câu lệnh print kết quả
- B. Sao chép Kafka leader sang ISR
- C. Lưu bản sao vật lý của mọi file nguồn
- D. Điều phối ứng dụng, lập lịch job và task trên executor

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Điều phối ứng dụng, lập lịch job và task trên executor

**Giải thích:** Driver tạo và theo dõi kế hoạch thực thi; cluster manager quản lý tài nguyên nhiều ứng dụng.

</details>

### Câu L10-18

Đọc code hoặc tính tay · Nguồn slide L10, tr. 12, 25

Một stage có 18 partition, có 6 slot task đồng thời và task cùng thời gian. Tối thiểu bao nhiêu đợt?

- A. 6
- B. 2
- C. 3
- D. 18

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 3

**Giải thích:** Mỗi task xử lý một partition trong stage. 18 chia 6 bằng 3.

</details>

### Câu L10-19

Kiến thức nền · Nguồn slide L10, tr. 22–23, 28–29

Thứ tự phân cấp nào đúng trong Spark execution?

- A. Job gồm stage, stage gồm task
- B. Task gồm job, job gồm stage
- C. Stage gồm nhiều application, application gồm task
- D. Partition gồm driver, driver gồm task

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Job gồm stage, stage gồm task

**Giải thích:** Action có thể sinh job; mỗi job chia stage, mỗi stage chạy các task.

</details>

### Câu L10-20

Áp dụng · Nguồn slide L10, tr. 23, 27–28

**Chọn 2 đáp án.** Hai phép nào thường có thể nối trong một stage nếu không đổi partition?

- A. map
- B. repartition tăng partition
- C. filter
- D. groupByKey đòi shuffle

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. map; C. filter

**Giải thích:** Map và filter hẹp. Tái phân phối theo khóa hoặc tăng partition có exchange.

</details>

### Câu L10-21

Tình huống · Nguồn slide L10, tr. 22–23, 27

Khi thêm join theo khóa vào pipeline, số stage có thể tăng vì sao?

- A. Có thể cần shuffle để đưa hàng cùng khóa về bên xử lý phù hợp
- B. Mọi join bắt buộc gọi collect
- C. Join luôn nhân đôi số driver
- D. Spark buộc lưu mỗi dòng ở một executor mới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Có thể cần shuffle để đưa hàng cùng khóa về bên xử lý phù hợp

**Giải thích:** Không phải mọi join đều shuffle như nhau; rộng hay hẹp phụ thuộc kế hoạch và phân bố.

</details>

### Câu L10-22

Tình huống · Nguồn slide L10, tr. 25, 27–28

Một task stage cuối chậm hơn tất cả vì giữ khóa chiếm 70% dữ liệu. Dấu hiệu phù hợp nhất?

- A. Số replica HDFS chắc chắn bị giảm
- B. Executor nào cũng nghẽn bằng nhau ở driver
- C. Actions chạy lười nên không task nào chạy
- D. Skew theo khóa ở shuffle, cần xem kích thước partition

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Skew theo khóa ở shuffle, cần xem kích thước partition

**Giải thích:** Một task chậm bất thường gợi ý lệch tải. Xem byte partition/record để kiểm giả thuyết.

</details>

### Câu L10-23

Đọc code hoặc tính tay · Nguồn slide L10, tr. 25–28

Sau shuffle, có 12 partition kết quả. Stage tiếp chạy một task mỗi partition. Bao nhiêu task logic?

- A. 24 vì shuffle dùng cả đọc và ghi
- B. 1 vì chỉ một stage
- C. Bằng số máy vật lý bất kể partition
- D. 12

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 12

**Giải thích:** Task count của stage theo partition đầu vào logic của nó, không gấp đôi vì hai chiều trao đổi.

</details>

### Câu L10-24

Tình huống · Nguồn slide L10, tr. 19, 22–24

Chạy hai action trên cùng DataFrame/RDD không cache. Rủi ro hiệu năng là gì?

- A. Phép tính/phép đọc trước đó có thể lặp lại
- B. Action đầu tiên xóa sạch lineage khỏi job
- C. Số action tự tăng tài nguyên cluster
- D. Spark luôn tự lưu vĩnh viễn mọi đầu ra

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Phép tính/phép đọc trước đó có thể lặp lại

**Giải thích:** Mỗi action kích hoạt thực thi. Không có vật hóa giữ lại thì việc tái tính có thể xảy ra.

</details>

## Cache, shuffle và phục hồi

### Câu L10-25

Kiến thức nền · Nguồn slide L10, tr. 5–11

Tải lặp qua cùng dữ liệu hưởng lợi từ Spark khi nào?

- A. Bắt buộc collect mọi vòng lặp
- B. Chạy tất cả công việc trên driver
- C. Có thể tái dùng dữ liệu đã vật hóa và giảm I/O trung gian
- D. Mọi phép biến đổi buộc ghi toàn bộ về HDFS

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Có thể tái dùng dữ liệu đã vật hóa và giảm I/O trung gian

**Giải thích:** Tái dùng dữ liệu giảm đọc/ghi lặp. Không suy ra mọi tác vụ đều nhanh hơn MapReduce.

</details>

### Câu L10-26

Áp dụng · Nguồn slide L10, tr. 24

**Chọn 2 đáp án.** Hai điều nào đúng về cache/persist?

- A. Có thể lưu theo mức bộ nhớ/đĩa tùy lựa chọn persist
- B. Mọi partition đều có sẵn ngay trước action
- C. Gọi cache tự dùng file đích làm snapshot vĩnh viễn
- D. Vật hóa khi action chạm phần đã đánh dấu cache

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Có thể lưu theo mức bộ nhớ/đĩa tùy lựa chọn persist; D. Vật hóa khi action chạm phần đã đánh dấu cache

**Giải thích:** Cache là chính sách thực thi; persistence lâu dài của dataset cần ghi riêng.

</details>

### Câu L10-27

Tình huống · Nguồn slide L10, tr. 24, 26

Cache thiếu chỗ và một partition bị đẩy ra, lineage còn. Action sau cần partition đó sẽ làm gì?

- A. Luôn trả dòng thiếu
- B. Mỗi lần mất cache phải xóa dataset nguồn
- C. Cache là checkpoint bảo mật bắt buộc nên không thể mất
- D. Có thể tính lại hoặc lấy từ tầng lưu phù hợp mức persist

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Có thể tính lại hoặc lấy từ tầng lưu phù hợp mức persist

**Giải thích:** Cache có thể bị evict. Tính lại theo lineage khác mất dữ liệu logic.

</details>

### Câu L10-28

Kiến thức nền · Nguồn slide L10, tr. 26

Lineage chứa thông tin gì giúp phục hồi?

- A. Kết quả đã hiển thị trên dashboard
- B. Mật khẩu của mọi DataNode
- C. Toàn bộ bản sao byte của mọi kết quả
- D. Các phép biến đổi và phụ thuộc dùng để dựng lại dữ liệu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Các phép biến đổi và phụ thuộc dùng để dựng lại dữ liệu

**Giải thích:** Lineage là mô tả cách tính. Nó cần input còn khả dụng, không phải một bản backup vật lý.

</details>

### Câu L10-29

Áp dụng · Nguồn slide L10, tr. 27–28

Muốn tính tổng theo khóa, vì sao reduceByKey có thể giảm dữ liệu chuyển so với groupByKey rồi sum?

- A. GroupByKey tự bỏ mọi giá trị trùng
- B. ReduceByKey tập trung payload tại driver trước
- C. Luôn không có shuffle dù khóa phân tán
- D. Có thể cộng cục bộ trước shuffle

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Có thể cộng cục bộ trước shuffle

**Giải thích:** Phép cộng gộp được, giảm giá trị gửi. Vẫn cần đưa cùng khóa về cùng nhóm.

</details>

### Câu L10-30

Đọc code hoặc tính tay · Nguồn slide L10, tr. 27–28

Ba partition lần lượt có 10, 6, 4 bản ghi cho cùng khóa. Nếu cộng cục bộ hoàn hảo, có thể chỉ gửi bao nhiêu tổng cục bộ cho khóa?

- A. 10
- B. 1
- C. 20
- D. 3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 3

**Giải thích:** Mỗi partition đưa một tổng. Chỉ reducer mới thu đủ ba để ra tổng cuối.

</details>

### Câu L10-31

Tình huống · Nguồn slide L10, tr. 22, 24, 26

Một phép biến đổi không xác định dùng số ngẫu nhiên không seed. Vì sao mất cache có thể gây lệch khi tái tính?

- A. Lineage chạy lại phép biến đổi nhưng không bảo đảm cùng giá trị ngẫu nhiên
- B. Executor thất bại luôn làm mọi giá trị thành null
- C. Caching biến mọi phép toán thành tập cố định vĩnh viễn
- D. RDD immutable tự khóa PRNG giống nhau trong mọi lần

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Lineage chạy lại phép biến đổi nhưng không bảo đảm cùng giá trị ngẫu nhiên

**Giải thích:** Tái lập cần logic và seed ổn định hoặc vật hóa đầu ra. Bất biến không đảm bảo determinism.

</details>

### Câu L10-32

Tình huống · Nguồn slide L10, tr. 24, 26–28

**Chọn 2 đáp án.** Cache DataFrame chỉ dùng một lần nhưng làm executor thiếu RAM. Hai việc có ích trước tối ưu tiếp?

- A. Chỉ tăng số tên partition trong code
- B. Kiểm số lần tái sử dụng và thời gian tính lại
- C. Bỏ cache hoặc chọn mức storage phù hợp rồi đo
- D. Cache mọi DataFrame vì lazy

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Kiểm số lần tái sử dụng và thời gian tính lại; C. Bỏ cache hoặc chọn mức storage phù hợp rồi đo

**Giải thích:** Cache có lợi khi tái dùng đủ nhiều. Nếu chiếm RAM mà không tránh tính lại, có thể gây hại.

</details>

## DataFrame, Spark SQL và chất lượng thực thi

### Câu L10-33

Kiến thức nền · Nguồn slide L10, tr. 31–33

Vì sao dùng DataFrame cung cấp thêm ngữ cảnh cho engine so với RDD chứa object tùy ý?

- A. Không cần đặt tên hoặc kiểu cột
- B. Có schema và biểu thức có cấu trúc để tối ưu
- C. Mọi DataFrame tự chạy ngay khi định nghĩa
- D. Mọi phép toán DataFrame không cần bộ nhớ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Có schema và biểu thức có cấu trúc để tối ưu

**Giải thích:** Schema/biểu thức giúp tối ưu projection, filter và kế hoạch; vẫn thực thi lười.

</details>

### Câu L10-34

Đọc code hoặc tính tay · Nguồn slide L10, tr. 33–34

Bảng có x = [1,2,3,4]. `df.filter("x >= 2").selectExpr("x * 2 AS y").count()` trả gì?

- A. 18
- B. 3
- C. 4
- D. 6

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 3

**Giải thích:** Filter giữ ba hàng. Select thay giá trị/cột nhưng count chỉ đếm hàng sau lọc.

</details>

### Câu L10-35

Áp dụng · Nguồn slide L10, tr. 33–36

**Chọn 2 đáp án.** Hai thao tác nào có thể mô tả cùng một phép lọc nếu dữ liệu và ngữ cảnh giống nhau?

- A. df.count()
- B. df.printSchema()
- C. SELECT * FROM t WHERE value > 10 với t là view của df
- D. df.filter("value > 10")

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. SELECT * FROM t WHERE value > 10 với t là view của df; D. df.filter("value > 10")

**Giải thích:** SQL và DataFrame dùng mô hình cùng bảng. Count và printSchema không trả bảng lọc.

</details>

### Câu L10-36

Tình huống · Nguồn slide L10, tr. 32, 35

CSV đọc được nhưng mọi cột số thành chuỗi, join mất nhiều kết quả do khóa có khoảng trắng. Sửa gì trước?

- A. Khai báo hoặc chuẩn hóa kiểu và ký tự khóa trước join
- B. Tăng số executor để chuỗi tự thành số
- C. Lấy chỉ các cột có tên ngắn
- D. Giảm partition để join tự bỏ khoảng trắng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Khai báo hoặc chuẩn hóa kiểu và ký tự khóa trước join

**Giải thích:** Schema và chuẩn hóa khóa quyết định phép ghép đúng, khác tối ưu năng lực xử lý.

</details>

### Câu L10-37

Áp dụng · Nguồn slide L10, tr. 33–36

Sau `df.createOrReplaceTempView("events")`, có gì mới?

- A. Tên view dùng trong ngữ cảnh Spark SQL tương ứng
- B. Một bản copy dữ liệu bị collect tại driver
- C. Một file CSV tự được lưu
- D. Bảng bền vững mới trên mọi cluster

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tên view dùng trong ngữ cảnh Spark SQL tương ứng

**Giải thích:** Temp view đăng ký tên logic; không phải thao tác ghi bền.

</details>

### Câu L10-38

Đọc code hoặc tính tay · Nguồn slide L10, tr. 33–34

DataFrame có hàng [("A",2),("A",4),("B",8)]. Group theo key rồi lấy trung bình value của A bằng bao nhiêu?

- A. 2
- B. 3
- C. 4
- D. 14/3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 3

**Giải thích:** A có mẫu 2 và 4. Toàn bảng có thêm B, không nằm trong nhóm A.

</details>

### Câu L10-39

Tình huống · Nguồn slide L10, tr. 33–36

Bảng phân cột có 100 cột. Cần năm cột cho query nhưng code gọi pandas ở driver trước khi lọc. Nên thay thế?

- A. Collect đầy đủ một lần mỗi query
- B. Chuyển sang pandas trước rồi repartition Spark
- C. Đổi alias mọi cột để pandas hiểu Parquet
- D. Lọc và select trên Spark, chỉ chuyển mẫu/kết quả nhỏ nếu cần

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Lọc và select trên Spark, chỉ chuyển mẫu/kết quả nhỏ nếu cần

**Giải thích:** Giữ xử lý phân tán trước khi chuyển giảm dữ liệu và rủi ro bộ nhớ driver.

</details>

### Câu L10-40

Tình huống · Nguồn slide L10, tr. 22–29, 33–36

**Chọn 2 đáp án.** Hai bản chỉnh sửa trả cùng kết quả, một ETL nhanh hơn trong một lần. Hai phép kiểm nào cần trước kết luận?

- A. So hai query ở hai bộ dữ liệu khác kích thước mà không kiểm lại
- B. Chỉ so tên nhánh Git
- C. So physical plan, shuffle và byte đọc
- D. Đo lặp với cùng snapshot và điều kiện cache

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. So physical plan, shuffle và byte đọc; D. Đo lặp với cùng snapshot và điều kiện cache

**Giải thích:** Hiệu năng có nhiều biến. Đối chiếu kết quả và kiểm điều kiện chạy làm phép so có nghĩa.

</details>

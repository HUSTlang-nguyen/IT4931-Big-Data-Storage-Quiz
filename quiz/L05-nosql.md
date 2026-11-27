# L05 - NoSQL và CAP

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

### Câu L05-01

Kiến thức nền · Nguồn slide L05, tr. 19, 21–22 · Chuyển thể từ [CS101 câu 30, tr. 7](../course-docs/README.md#cs101)

Đặc điểm chính của mô hình key-value là gì?

- A. Dùng khóa để tra một giá trị liên kết với khóa đó
- B. Duyệt cạnh để tìm các đỉnh liên thông
- C. Thực hiện truy vấn bắt buộc qua nhiều bảng chuẩn hóa
- D. Lưu ô theo hàng, họ cột và dấu thời gian

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Dùng khóa để tra một giá trị liên kết với khóa đó

**Giải thích:** Mô hình key-value tập trung vào các thao tác như get và put theo khóa. Một giá trị có thể được xem như một đơn vị truy xuất.

Mô hình document cho phép thao tác theo trường; column-family và đồ thị tổ chức dữ liệu theo cách khác.

</details>

### Câu L05-02

Kiến thức nền · Nguồn slide L05, tr. 33–36 · Chuyển thể từ [CS101 câu 33, tr. 8](../course-docs/README.md#cs101)

Document store hỗ trợ trực tiếp dạng dữ liệu nào?

- A. Mỗi giá trị chỉ được chứa một số nguyên
- B. Chỉ các cạnh có cùng kiểu giữa hai đỉnh
- C. Tài liệu có trường, mảng và tài liệu con lồng nhau
- D. Chỉ các bảng có số cột cố định và khóa ngoại

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tài liệu có trường, mảng và tài liệu con lồng nhau

**Giải thích:** Document store như MongoDB lưu tài liệu có cấu trúc lồng nhau, phù hợp khi các phần dữ liệu liên quan thường được đọc cùng nhau.

Mảng và tài liệu con là đặc trưng được hỏi, không phải mọi document store đều dùng schema giống nhau.

</details>

### Câu L05-03

Kiến thức nền · Nguồn slide L05, tr. 42–44 · Chuyển thể từ [CS101 câu 36, tr. 8–10](../course-docs/README.md#cs101)

Khi mạng phân vùng, CAP nói gì về hai bảo đảm consistency và availability theo định nghĩa của định lý?

- A. Mọi hệ thống đều buộc phải ưu tiên consistency
- B. Không thể đồng thời bảo đảm cả hai trong mọi trường hợp
- C. Mọi hệ thống đều buộc phải ưu tiên availability
- D. Có thể bảo đảm cả hai bằng cách thêm bản sao ở mỗi bên

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Không thể đồng thời bảo đảm cả hai trong mọi trường hợp

**Giải thích:** Hai phía bị cô lập không thể đồng bộ trạng thái. Muốn giữ nhất quán mạnh có thể phải từ chối hoặc trì hoãn yêu cầu ở một phía.

Chỉ xét yêu cầu khi có phân vùng mạng; tăng số bản sao không nối lại hai phía bị cô lập.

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

Dữ liệu thưa vẫn dùng khóa hàng; đồ thị phù hợp khi đường đi giữa thực thể là truy vấn chính.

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

Một hồ sơ riêng có thể dùng document, nhưng đường nhiều bước cần biết và duyệt cạnh giữa nhiều hồ sơ.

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

Read-your-own-writes ràng buộc hành vi của một client ngay sau khi ghi, khác hội tụ về sau.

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

Availability trong CAP không đồng nghĩa luôn bật máy. Nó nói về mọi yêu cầu gửi tới nút không lỗi phải nhận phản hồi.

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

Atomicity của một ghi không buộc lần đọc ở replica khác thấy ghi đó.

</details>

## Mô hình dữ liệu và mẫu truy cập

### Câu L05-09

Áp dụng · Nguồn slide L05, tr. 8–10

Đơn hàng phải cập nhật từng giao dịch và báo cáo cần quét nhiều tháng. Ghép mẫu tải nào hợp lý?

- A. OLTP chỉ làm dashboard
- B. OLAP cập nhật giỏ hàng, OLTP quét mọi chiều
- C. Cả hai bắt buộc dùng đúng một truy vấn
- D. OLTP xử lý giao dịch, OLAP tổng hợp lịch sử

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. OLTP xử lý giao dịch, OLAP tổng hợp lịch sử

**Giải thích:** OLTP tối ưu giao dịch chi tiết; OLAP tối ưu đọc và tổng hợp.

</details>

### Câu L05-10

Kiến thức nền · Nguồn slide L05, tr. 10

Trong star schema, bảng nào thường chứa số tiền của từng giao dịch?

- A. Dimension cửa hàng
- B. Dimension thời gian
- C. Bảng quyền truy cập
- D. Fact

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Fact

**Giải thích:** Fact giữ sự kiện và số đo. Dimension mô tả chiều phân tích.

</details>

### Câu L05-11

Áp dụng · Nguồn slide L05, tr. 19–24

Phiên đăng nhập được lấy theo session_id, ít truy vấn theo trường con. Loại nào đơn giản nhất?

- A. Column-family thiên về quét họ cột
- B. Đồ thị
- C. Key-value
- D. Kho vector

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Key-value

**Giải thích:** Truy vấn chủ đạo là get theo khóa, không cần duyệt cạnh hoặc tìm tương đồng.

</details>

### Câu L05-12

Kiến thức nền · Nguồn slide L05, tr. 25–28

Trong mô hình column-family ở bài, họ cột có tác dụng gì?

- A. Nhóm các cột liên quan trong dữ liệu thưa
- B. Gán quyền từ cạnh đồ thị
- C. Thay row key bằng tên file
- D. Sắp độ tương đồng vector

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Nhóm các cột liên quan trong dữ liệu thưa

**Giải thích:** Họ cột cấu trúc nhóm ô; định danh hàng và cột khác chức năng.

</details>

### Câu L05-13

Tình huống · Nguồn slide L05, tr. 33–37

Hồ sơ thường đọc cùng địa chỉ và tùy chọn. Khi nào nhúng các trường này vào document hợp lý?

- A. Khi chúng thường đọc cùng hồ sơ và kích thước tăng có giới hạn
- B. Khi mục chính là duyệt quan hệ nhiều bước
- C. Khi buộc giữ mỗi field trên một máy khác
- D. Khi danh sách tăng vô hạn và cần sửa độc lập

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Khi chúng thường đọc cùng hồ sơ và kích thước tăng có giới hạn

**Giải thích:** Nhúng giảm truy vấn ghép trên đường đọc phổ biến; danh sách lớn hoặc dùng chung cần cân nhắc tham chiếu.

</details>

### Câu L05-14

Áp dụng · Nguồn slide L05, tr. 29–35

**Chọn 2 đáp án.** Hai truy vấn nào ưu tiên mô hình đồ thị so với document hồ sơ độc lập?

- A. Đọc nguyên tài liệu cấu hình
- B. Tìm bạn của bạn qua hai cạnh
- C. Tìm đường đi giữa hai tài khoản
- D. Lấy hồ sơ theo ID duy nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Tìm bạn của bạn qua hai cạnh; C. Tìm đường đi giữa hai tài khoản

**Giải thích:** Hai truy vấn đầu đặt quan hệ và đường đi làm đơn vị xử lý chính.

</details>

### Câu L05-15

Tình huống · Nguồn slide L05, tr. 19, 33–36

Hai loại thực thể có nhiều trường khác nhau, nhưng nhóm muốn khai thác nội dung bằng điều kiện trên trường lồng. Cần phân biệt gì với KV chỉ có get?

- A. KV luôn có chỉ mục cho mọi trường JSON
- B. Document store biết cấu trúc trường; KV đơn giản đối xử giá trị như một khối
- C. Document bắt buộc chuẩn hóa mọi trường thành bảng
- D. Cả hai chỉ hỗ trợ đường đi đồ thị

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Document store biết cấu trúc trường; KV đơn giản đối xử giá trị như một khối

**Giải thích:** Giá trị có thể được mã hóa JSON trong KV; khả năng truy vấn trường là khác biệt.

</details>

### Câu L05-16

Kiến thức nền · Nguồn slide L05, tr. 17–19, 28, 36

**Chọn 2 đáp án.** Hai cặp nào ghép đúng hệ thống và họ dữ liệu theo slide?

- A. Neo4j – key-value thuần
- B. HBase – column-family
- C. Cassandra – graph
- D. MongoDB – document

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. HBase – column-family; D. MongoDB – document

**Giải thích:** HBase và Cassandra thuộc nhóm column-family; Neo4j minh họa đồ thị.

</details>

## Shard, replica và CAP

### Câu L05-17

Áp dụng · Nguồn slide L05, tr. 37, 40

Chia bảng theo khu vực để mỗi nút giữ phần khác nhau là gì?

- A. Vector search
- B. Sharding
- C. Replication đầy đủ
- D. 2PC

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Sharding

**Giải thích:** Shard chia dữ liệu thành phần; replica lặp lại một phần để tăng khả dụng hoặc phục vụ đọc.

</details>

### Câu L05-18

Đọc code hoặc tính tay · Nguồn slide L05, tr. 40–41

Bảng có 6 shard, mỗi shard có 3 bản sao tính cả bản chính. Có bao nhiêu vị trí lưu shard logic?

- A. 18
- B. 9
- C. 3
- D. 6

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 18

**Giải thích:** Mỗi shard có ba vị trí, 6 × 3 = 18. Sáu là số shard phân biệt.

</details>

### Câu L05-19

Áp dụng · Nguồn slide L05, tr. 40–41

**Chọn 2 đáp án.** Hai lợi ích nào có thể đến từ replication?

- A. Còn dữ liệu từ bản sao khi một nút lỗi
- B. Có thể phân phối một số tải đọc sang bản sao
- C. Tự chia khóa nóng thành nhiều giá trị khác nhau
- D. Mọi lần đọc tự có nhất quán mạnh

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Còn dữ liệu từ bản sao khi một nút lỗi; B. Có thể phân phối một số tải đọc sang bản sao

**Giải thích:** Bản sao tăng lựa chọn đọc và khả năng phục hồi. Độ mới còn do giao thức.

</details>

### Câu L05-20

Kiến thức nền · Nguồn slide L05, tr. 42–44

Partition trong định lý CAP là gì?

- A. Một số nút không trao đổi thông điệp được qua mạng
- B. Hai truy vấn chạy cùng lúc trên một core
- C. Bảng được chia theo ngày
- D. Một tệp nén theo cột

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Một số nút không trao đổi thông điệp được qua mạng

**Giải thích:** Network partition là chia cắt liên lạc, khác partition dữ liệu.

</details>

### Câu L05-21

Tình huống · Nguồn slide L05, tr. 43–45

Trong phân vùng, một phía từ chối ghi để tránh hai bản độc lập. Hệ thống đang ưu tiên gì?

- A. Giữ nhất quán mạnh bằng cách hy sinh khả năng phục vụ một số yêu cầu
- B. Đạt đủ C và A vì không nhận dữ liệu sai
- C. Loại bỏ network partition bằng việc từ chối
- D. Hy sinh consistency để mọi yêu cầu ghi đều thành công

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Giữ nhất quán mạnh bằng cách hy sinh khả năng phục vụ một số yêu cầu

**Giải thích:** Yêu cầu thất bại ở phía cô lập thể hiện đánh đổi availability.

</details>

### Câu L05-22

Áp dụng · Nguồn slide L05, tr. 42–45

**Chọn 2 đáp án.** Những phát biểu nào đúng về CAP?

- A. Có shard là đã hy sinh availability
- B. Availability có điều kiện về phản hồi từ nút không lỗi
- C. CAP nói mọi hệ thống luôn chọn đúng hai chữ cái mọi lúc
- D. Đánh đổi C/A phát sinh khi có phân vùng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Availability có điều kiện về phản hồi từ nút không lỗi; D. Đánh đổi C/A phát sinh khi có phân vùng

**Giải thích:** Định lý không đồng nhất sharding với lỗi liên lạc và không yêu cầu chọn cấu hình cố định mọi lúc.

</details>

### Câu L05-23

Tình huống · Nguồn slide L05, tr. 40–45

Hệ thống ngân hàng ngăn chi tiêu hai lần trong phân vùng bằng cách từ chối ghi không thể xác minh. Cần giải thích điều gì cho khách?

- A. Từ chối chứng minh dữ liệu bị mất vĩnh viễn
- B. Chỉ cần đổi khóa shard để tránh từ chối mọi lúc
- C. Giao dịch luôn thành công vì nhiều replica
- D. Có thể không xử lý được ngay để tránh hai số dư mâu thuẫn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Có thể không xử lý được ngay để tránh hai số dư mâu thuẫn

**Giải thích:** Chờ hoặc từ chối là chi phí để giữ bất biến cho nghiệp vụ.

</details>

### Câu L05-24

Tình huống · Nguồn slide L05, tr. 39–45

Cụm mất kết nối giữa hai vùng nhưng chỉ mục vector vẫn chạy từng vùng. Thước đo nào kiểm giả định availability của nghiệp vụ ghi?

- A. Yêu cầu ghi gửi đến mỗi phía có được phục vụ theo đặc tả hay không
- B. Chỉ xem process vector vẫn sống
- C. Chỉ đếm số file trên object storage
- D. Xem tiến trình nén ở xa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Yêu cầu ghi gửi đến mỗi phía có được phục vụ theo đặc tả hay không

**Giải thích:** Tiến trình sống không chứng minh thao tác nghiệp vụ nhận được phản hồi theo yêu cầu.

</details>

## 2PC, BASE và đọc qua replica

### Câu L05-25

Kiến thức nền · Nguồn slide L05, tr. 46–47

Giai đoạn đầu của 2PC làm gì?

- A. Chọn ngẫu nhiên một participant quyết định
- B. Hợp nhất bản sao cũ bằng vector similarity
- C. Coordinator hỏi các participant có sẵn sàng commit không
- D. Mọi participant công bố commit ngay

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Coordinator hỏi các participant có sẵn sàng commit không

**Giải thích:** Pha prepare thu thập vote. Commit/abort được quyết định ở pha sau.

</details>

### Câu L05-26

Áp dụng · Nguồn slide L05, tr. 47–48

Ba participant lần lượt vote yes, yes và no. Coordinator nên quyết định gì trong 2PC?

- A. Commit theo đa số 2/3
- B. Đưa giao dịch sang shard khác rồi coi như commit
- C. Abort cho giao dịch
- D. Chỉ commit hai participant đồng ý

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Abort cho giao dịch

**Giải thích:** Atomic commit đòi hỏi tất cả participant chuẩn bị được; không phải bỏ phiếu theo đa số.

</details>

### Câu L05-27

Tình huống · Nguồn slide L05, tr. 48–49

Participant đã vote yes, chưa nhận quyết định và coordinator mất liên lạc. Vì sao tài nguyên có thể bị giữ?

- A. Giao thức luôn giao cho một client bên ngoài quyết định
- B. Giao dịch đã chắc chắn commit trên toàn hệ thống
- C. Sao chép đĩa cục bộ tự tạo được quyết định
- D. Nó chưa biết quyết định chung, tự commit hay abort có thể gây bất nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Nó chưa biết quyết định chung, tự commit hay abort có thể gây bất nhất

**Giải thích:** Đây là khả năng blocking của 2PC. Sẵn sàng commit không đồng nghĩa đã được phép commit.

</details>

### Câu L05-28

Kiến thức nền · Nguồn slide L05, tr. 51–54

Eventual consistency cần giả định gì để nói các replica hội tụ?

- A. Mọi bản ghi bị xóa khi phân vùng
- B. Mọi replica luôn ở cùng process
- C. Mỗi đọc ở mọi replica luôn thấy lần ghi mới nhất
- D. Không còn cập nhật mới và có thể tiếp tục trao đổi sửa lệch

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Không còn cập nhật mới và có thể tiếp tục trao đổi sửa lệch

**Giải thích:** Điều kiện là hệ thống có thời gian và kênh để lan truyền. Hội tụ không buộc đọc mới nhất tức thì.

</details>

### Câu L05-29

Áp dụng · Nguồn slide L05, tr. 51–52

**Chọn 2 đáp án.** Hai mô tả nào phù hợp BASE theo trình bày trong bài?

- A. Mọi thao tác là giao dịch serializable xuyên shard
- B. Dữ liệu có thể tạm khác giữa replica
- C. Trạng thái có thể hội tụ theo thời gian
- D. Cấm đọc khi một bản sao lỗi trong mọi hệ thống

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Dữ liệu có thể tạm khác giữa replica; C. Trạng thái có thể hội tụ theo thời gian

**Giải thích:** BASE cho phép trạng thái mềm/tạm khác để đạt khả dụng, tùy hệ thống.

</details>

### Câu L05-30

Tình huống · Nguồn slide L05, tr. 53–55

Người sửa avatar thấy ảnh cũ trên replica nhưng người khác đã thấy ảnh mới. Bảo đảm nào bị vi phạm nếu đã hứa theo phiên?

- A. Read-your-own-writes
- B. Độ tương đồng vector
- C. Số bản sao cấu hình tối thiểu
- D. Khả năng mở rộng theo chiều ngang

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Read-your-own-writes

**Giải thích:** Cam kết theo phiên phải thấy ghi của chính mình. Việc client khác nhìn mới hơn không bù được.

</details>

### Câu L05-31

Tình huống · Nguồn slide L05, tr. 46–49, 51

Hệ thống tồn kho phải cập nhật nguyên tử hai mục chịu quản lý bởi hai participant. Đổi một thiết kế có 2PC sang ghi bất đồng bộ có nguy cơ gì?

- A. Mọi lần đọc luôn chậm hơn vì có thêm vote
- B. Giảm lỗi logic chỉ nhờ viết hai hàng riêng
- C. Hệ thống tự giữ atomicity nhờ cùng schema
- D. Trạng thái trung gian chỉ một mục cập nhật nếu chưa có cơ chế bù hoặc giao thức thay thế

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Trạng thái trung gian chỉ một mục cập nhật nếu chưa có cơ chế bù hoặc giao thức thay thế

**Giải thích:** Atomicity không do schema. Phải thiết kế bất biến hoặc cơ chế kết hợp hai lần cập nhật.

</details>

### Câu L05-32

Áp dụng · Nguồn slide L05, tr. 52–56

Một bảng follower cập nhật mười giây một lần. Yêu cầu cần thấy lượt theo dõi vừa thực hiện nên thiết kế thế nào?

- A. Đảm bảo follower trả về kết quả bất kỳ nhanh nhất
- B. Chỉ cấu hình shard key là tên người dùng
- C. Tắt replication mọi bảng theo mặc định
- D. Đọc theo phiên với bảo đảm đủ mới hoặc điều hướng đọc tới trạng thái đã nhận ghi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Đọc theo phiên với bảo đảm đủ mới hoặc điều hướng đọc tới trạng thái đã nhận ghi

**Giải thích:** Mục tiêu là nhìn được ghi phiên của mình; độ nhanh không đo được độ mới.

</details>

## Vector và SQL qua nguồn

### Câu L05-33

Kiến thức nền · Nguồn slide L05, tr. 57–59

Embedding trong vector search biểu diễn gì?

- A. Phiên bản mới nhất của offset
- B. Đối tượng bằng vector số để so tương đồng theo độ đo
- C. Bản sao trực tiếp của bảng khóa chính
- D. Bản kê file trong snapshot

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Đối tượng bằng vector số để so tương đồng theo độ đo

**Giải thích:** Vector mã hóa đặc trưng; giá trị tương đồng phụ thuộc mô hình và độ đo.

</details>

### Câu L05-34

Đọc code hoặc tính tay · Nguồn slide L05, tr. 59

Giả sử dùng khoảng cách Euclid và query (0,0). Ứng viên gần nhất trong (1,0), (2,0), (1,2), (2,2) là gì?

- A. (2,2)
- B. (1,0)
- C. (2,0)
- D. (1,2)

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. (1,0)

**Giải thích:** Khoảng cách bình phương lần lượt là 1, 4, 5 và 8. Thứ tự không đổi khi lấy căn.

</details>

### Câu L05-35

Áp dụng · Nguồn slide L05, tr. 58–60

**Chọn 2 đáp án.** Hai bài toán nào có mẫu truy cập tương đồng vector?

- A. Tính số dòng tuyệt đối của bảng
- B. Lấy số dư bằng khóa tài khoản chính xác
- C. Tìm sản phẩm có mô tả gần nghĩa
- D. Tìm văn bản có embedding gần câu hỏi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Tìm sản phẩm có mô tả gần nghĩa; D. Tìm văn bản có embedding gần câu hỏi

**Giải thích:** Tìm gần nghĩa là similarity search. Lookup và count yêu cầu kiểu truy vấn khác.

</details>

### Câu L05-36

Tình huống · Nguồn slide L05, tr. 58–60

Muốn tìm văn bản tương đồng nhưng chỉ trong tập người dùng có quyền xem. Thiết kế nào phù hợp?

- A. Cho phép đọc mọi hàng khi vector gần nhau
- B. Chỉ tin top-k luôn nằm trong phạm vi
- C. Dùng khoảng cách vector để thay kiểm quyền
- D. Kết hợp ràng buộc phân quyền với bước truy hồi, không xuất tài liệu ngoài phạm vi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Kết hợp ràng buộc phân quyền với bước truy hồi, không xuất tài liệu ngoài phạm vi

**Giải thích:** Tương đồng không mang nghĩa được cấp phép. Quyền truy cập là điều kiện riêng.

</details>

### Câu L05-37

Tình huống · Nguồn slide L05, tr. 59–60

Hai embedding sinh từ mô hình khác nhau nhưng đều 768 chiều. Có thể so trực tiếp để dùng chung chỉ mục không?

- A. Luôn so được vì có cùng số chiều
- B. Chỉ cần đổi kiểu dữ liệu để bảo đảm ngữ nghĩa
- C. Luôn so được nếu tệp Parquet giống nhau
- D. Chưa đủ căn cứ; chiều bằng nhau không chứng minh cùng không gian đặc trưng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Chưa đủ căn cứ; chiều bằng nhau không chứng minh cùng không gian đặc trưng

**Giải thích:** Cùng shape là điều kiện kỹ thuật; cơ sở biểu diễn và độ đo cần tương thích.

</details>

### Câu L05-38

Áp dụng · Nguồn slide L05, tr. 61–62

Engine SQL đọc các bảng từ nhiều hệ thống giúp ích gì?

- A. Có thể truy vấn kết hợp mà không cần nhập tất cả nguồn vào một DB chung
- B. Mọi hệ nguồn tự chia sẻ giao dịch ACID xuyên hệ
- C. Mọi phép ghép đều miễn phí I/O
- D. Các hệ nguồn tự chuyển sang mô hình quan hệ

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Có thể truy vấn kết hợp mà không cần nhập tất cả nguồn vào một DB chung

**Giải thích:** Federation cung cấp lối truy vấn chung. Semantics nguồn, network và chi phí join vẫn tồn tại.

</details>

### Câu L05-39

Tình huống · Nguồn slide L05, tr. 19, 56, 62

**Chọn 2 đáp án.** Một nhóm chọn NoSQL chỉ vì dự kiến bảng lớn. Hai điều nào cần kiểm còn thiếu?

- A. Bảo đảm nhất quán nghiệp vụ cần
- B. Kết quả benchmark lấy từ một workload không giống truy cập thực
- C. Số lượng dòng nguồn mà không xét cách đọc hay ghi
- D. Mẫu truy cập ưu tiên và khóa truy vấn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Bảo đảm nhất quán nghiệp vụ cần; D. Mẫu truy cập ưu tiên và khóa truy vấn

**Giải thích:** NoSQL chọn theo mẫu truy cập và trade-off, không chỉ theo số hàng.

</details>

### Câu L05-40

Tình huống · Nguồn slide L05, tr. 41, 56, 62

SQL engine nối số dư từ nguồn nhất quán mạnh với hồ sơ replica cập nhật trễ. Kết luận nào đúng về thời điểm đọc?

- A. SQL chung không tự tạo một snapshot toàn cục, phải xem hợp đồng của hai nguồn
- B. Một SELECT luôn làm hai nguồn commit đồng thời
- C. Nguồn replica tự đổi sang strong consistency khi bị join
- D. Thứ tự viết bảng trong SQL quyết định độ mới của nguồn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. SQL chung không tự tạo một snapshot toàn cục, phải xem hợp đồng của hai nguồn

**Giải thích:** Một cú pháp truy vấn không nâng cấp guarantee của connector và nguồn.

</details>

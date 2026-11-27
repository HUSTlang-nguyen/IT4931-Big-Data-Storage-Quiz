# L06 - Dynamo và DynamoDB

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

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

Băm lại theo modulo số máy thường đổi nhiều khóa hơn khi số máy thay đổi.

</details>

### Câu L06-02

Kiến thức nền · Nguồn slide L06, tr. 19–21 · Chuyển thể từ [CS101 câu 28, tr. 7](../course-docs/README.md#cs101)

Trong mô hình quorum với cùng tập N replica cố định, bất đẳng thức nào buộc tập đọc và tập ghi giao nhau?

- A. R × W > N
- B. R + W > N
- C. R + W = N
- D. R + W < N

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. R + W > N

**Giải thích:** Nếu R + W lớn hơn số replica, hai tập không thể rời nhau. Điều kiện này chỉ nói về giao nhau trong mô hình đã nêu.

Khi R + W = N, hai tập có thể chia đúng toàn bộ N replica mà không chung phần tử. Đề bài xét cùng tập replica cố định.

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

Vector clock theo dõi nhân quả; tổng đếm hoặc thời gian vật lý không thay phép so sánh từng thành phần.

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

W = 3 vừa đủ để tổng bằng 5 nhưng chưa đủ để bắt buộc giao nhau.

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

Nhiều điểm trên vòng tạo nhiều phần khóa dự kiến hơn; đặt cùng một điểm không phân tán tải.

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

Chỉ bằng số dòng thì vẫn có thể khác giá trị. Merkle so hash dữ liệu để định vị khác biệt.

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

Merkle hỗ trợ đồng bộ lệch diện rộng; hinted handoff cụ thể là hoàn trả bản sao đã được giữ hộ.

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

Hai vector có cùng tổng không biểu thị cùng phiên bản hoặc cùng nội dung.

</details>

## Mô hình Dynamo và vòng băm

### Câu L06-09

Kiến thức nền · Nguồn slide L06, tr. 5–8

Mô hình học thuật trong L06 tập trung vào điều gì?

- A. Kiến trúc MapReduce trên HDFS
- B. Thiết kế kho KV phân tán ưu tiên khả dụng
- C. Mọi chi tiết nội bộ của dịch vụ AWS đang chạy
- D. Truy vấn SQL qua columnar files

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Thiết kế kho KV phân tán ưu tiên khả dụng

**Giải thích:** Slide tách Dynamo trong bài báo khỏi bề mặt dịch vụ DynamoDB hiện nay.

</details>

### Câu L06-10

Tình huống · Nguồn slide L06, tr. 8, 10

Với giỏ hàng cần luôn nhận cập nhật khi tạm mất một replica, chọn điều gì nếu ứng dụng xử lý được xung đột?

- A. Chặn mọi ghi trong mọi sự cố nhỏ
- B. Xóa giỏ cũ khi node chậm phản hồi
- C. Ép mỗi giỏ chạy một truy vấn OLAP
- D. Chấp nhận phiên bản tạm khác và hòa giải sau

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Chấp nhận phiên bản tạm khác và hòa giải sau

**Giải thích:** Khả dụng ghi có thể tạo phiên bản song song. Cần chiến lược hòa giải tại ứng dụng.

</details>

### Câu L06-11

Đọc code hoặc tính tay · Nguồn slide L06, tr. 9

Với 1.000 yêu cầu, 10 yêu cầu chậm hơn hẳn và đúng 990 yêu cầu ≤ 100 ms. Tỷ lệ hoàn thành trong ngưỡng là?

- A. 10%
- B. 99,9%
- C. 99%
- D. 90%

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 99%

**Giải thích:** 990/1.000 = 99%. Median có thể thấp dù phần đuôi vượt ngưỡng.

</details>

### Câu L06-12

Đọc code hoặc tính tay · Nguồn slide L06, tr. 13–15

Vòng băm theo chiều tăng, các nút ở 10, 40, 80; một khóa có hash 42. Đi nút đầu tiên theo chiều tăng, nút nào nhận?

- A. 80
- B. 10
- C. 40
- D. 42

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 80

**Giải thích:** Nút 80 là điểm có tọa độ kế tiếp. Khóa không cần trùng một nút.

</details>

### Câu L06-13

Đọc code hoặc tính tay · Nguồn slide L06, tr. 13–15

Vòng có các nút 10, 40, 80 và hash khóa là 99. Theo quy tắc successor, chọn gì?

- A. 80
- B. Không có nút nhận
- C. 10
- D. 40

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. 10

**Giải thích:** Vòng quay từ cuối về đầu. Nút đầu tiên sau 99 là 10.

</details>

### Câu L06-14

Đọc code hoặc tính tay · Nguồn slide L06, tr. 13–16

Ban đầu vòng có nút 10, 50, 90. Thêm nút 30. Khóa có hash 20 đổi nơi nào?

- A. Từ 10 sang 90
- B. Từ 90 sang 50
- C. Từ 50 sang 30
- D. Không đổi vì chỉ hash key

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Từ 50 sang 30

**Giải thích:** Điểm 30 mới nằm giữa 20 và successor cũ 50. Các dải không bị cắt có thể giữ vị trí.

</details>

### Câu L06-15

Áp dụng · Nguồn slide L06, tr. 14–16, 18

**Chọn 2 đáp án.** Hai nguyên tắc nào hợp lý khi cấp replica qua vòng có virtual nodes?

- A. Chọn các máy vật lý phân biệt cho các bản sao
- B. Đổi thứ tự vòng sau mọi lần đọc
- C. Duyệt vòng theo thứ tự xác định
- D. Tính hai vnode cùng host thành hai miền lỗi độc lập

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Chọn các máy vật lý phân biệt cho các bản sao; C. Duyệt vòng theo thứ tự xác định

**Giải thích:** Vnode chia tải nhưng một host vẫn là một miền lỗi. Thứ tự xác định giúp tìm các vị trí ưu tiên.

</details>

### Câu L06-16

Tình huống · Nguồn slide L06, tr. 16

Hai vnode liền kề thuộc cùng host. Điều gì sai nếu phục vụ RF=2 bằng đúng hai vnode đó?

- A. Mất một host làm mất cả hai bản sao
- B. Đặt cùng host đảm bảo chịu lỗi rack
- C. RF được tăng lên 4 vì có một host
- D. Mỗi vnode cần một hash function hoàn toàn khác

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Mất một host làm mất cả hai bản sao

**Giải thích:** Sao chép phải tính theo host độc lập; vnode chỉ là một vị trí logic.

</details>

## Quorum và đường đọc ghi

### Câu L06-17

Kiến thức nền · Nguồn slide L06, tr. 19–22

Tham số W biểu diễn gì?

- A. Số vnode trên ổ đĩa
- B. Số ký tự tối đa của key
- C. Số worker còn chạy
- D. Số phản hồi replica tối thiểu cho ghi thành công

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Số phản hồi replica tối thiểu cho ghi thành công

**Giải thích:** W là ngưỡng ghi. R là ngưỡng đọc và N là số replica mỗi khóa.

</details>

### Câu L06-18

Đọc code hoặc tính tay · Nguồn slide L06, tr. 19–21

N=4, R=2, W=2. Bảo đảm hai tập giao nhau không?

- A. Không, có thể phân chia hai cặp rời nhau
- B. Có, vì R + W bằng N
- C. Có miễn cluster có bốn replica
- D. Có, vì R và W đều lớn hơn 1

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Không, có thể phân chia hai cặp rời nhau

**Giải thích:** Tập {1,2} và {3,4} là phản ví dụ khi tổng vừa bằng N.

</details>

### Câu L06-19

Đọc code hoặc tính tay · Nguồn slide L06, tr. 19–21

N=5, R=4, W=3 trong tập cố định. Kích thước giao nhỏ nhất là bao nhiêu?

- A. 1
- B. 2
- C. 0
- D. 3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 2

**Giải thích:** Tổng kích thước là 7 trên 5 phần tử. Ít nhất 7 − 5 = 2 phần tử trùng.

</details>

### Câu L06-20

Áp dụng · Nguồn slide L06, tr. 19–21

**Chọn 2 đáp án.** Với N=3, cặp (R,W) nào buộc giao nhau?

- A. (2,1)
- B. (1,2)
- C. (2,2)
- D. (1,3)

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. (2,2); D. (1,3)

**Giải thích:** Hai cặp đúng có tổng 4. Hai cặp còn lại chỉ bằng 3 nên vẫn có thể rời.

</details>

### Câu L06-21

Đọc code hoặc tính tay · Nguồn slide L06, tr. 20–22

Gửi ghi song song tới ba replica phản hồi sau 3, 12, 40 ms. Giả sử không overhead và W=2, có thể ACK sớm nhất khi nào?

- A. 12 ms
- B. 15 ms
- C. 40 ms
- D. 3 ms

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. 12 ms

**Giải thích:** ACK chờ tới phản hồi thứ hai. Không cộng thời gian của hai yêu cầu song song.

</details>

### Câu L06-22

Tình huống · Nguồn slide L06, tr. 19–22

**Chọn 2 đáp án.** Giữ N=3, tăng W từ 1 lên 3. Hai hệ quả có thể xảy ra?

- A. Ghi phải đợi nhiều phản hồi hơn
- B. Đọc luôn cần ít nhất 3 phản hồi dù R không đổi
- C. Một replica không phản hồi có thể chặn ghi trong tập cố định
- D. Giảm số bản sao N về 1

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Ghi phải đợi nhiều phản hồi hơn; C. Một replica không phản hồi có thể chặn ghi trong tập cố định

**Giải thích:** Thay W ảnh hưởng đường ghi; không thay R hoặc N.

</details>

### Câu L06-23

Áp dụng · Nguồn slide L06, tr. 19–22

Ứng dụng đọc nhiều, muốn giảm ngưỡng đọc nhưng vẫn giữ giao nhau với N=3 cố định. Cặp nào phù hợp?

- A. R=1, W=1
- B. R=1, W=2
- C. R=1, W=3
- D. R=3, W=1

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. R=1, W=3

**Giải thích:** Muốn R=1 và R + W > 3 thì phải chọn W=3, có chi phí ghi.

</details>

### Câu L06-24

Tình huống · Nguồn slide L06, tr. 19–22, 24

R + W > N nhưng ghi có thể dùng nút giữ hộ ngoài preference list. Vì sao không suy ra đọc luôn thấy ghi mới ngay?

- A. Bất đẳng thức chỉ dùng được với N chẵn
- B. Tập nút thực tế có thể khác giả định cùng tập N cố định
- C. Một lần ghi biến mọi replica thành leader
- D. Vector clock đổi phép cộng thành phép nhân

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Tập nút thực tế có thể khác giả định cùng tập N cố định

**Giải thích:** Lập luận giao tập yêu cầu chung miền phần tử. Sloppy quorum với nút thay thế thay giả định.

</details>

## Lỗi tạm thời và đồng bộ

### Câu L06-25

Kiến thức nền · Nguồn slide L06, tr. 24–25

Sloppy quorum có thể chọn replica thay thế khi nào?

- A. Khi Merkle root đã giống nhau
- B. Mỗi lần client đổi kiểu dữ liệu
- C. Sau khi xóa toàn bộ version
- D. Replica ưu tiên không liên lạc được

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Replica ưu tiên không liên lạc được

**Giải thích:** Dùng nút còn truy cập để tiếp tục ghi. Hint cho biết replica đích cần nhận lại.

</details>

### Câu L06-26

Áp dụng · Nguồn slide L06, tr. 25

Hint của nút đang giữ hộ cần tối thiểu chỉ ra gì?

- A. Câu SQL của dashboard
- B. Replica đích và dữ liệu cần bàn giao
- C. Số vCore cấp cho ứng dụng
- D. Chỉ số rack có nhiều máy nhất

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Replica đích và dữ liệu cần bàn giao

**Giải thích:** Giữ hộ khác đổi chủ khóa lâu dài; hint giúp hoàn trả đúng đích.

</details>

### Câu L06-27

Tình huống · Nguồn slide L06, tr. 24–25

Nút giữ hộ mất vĩnh viễn trước khi bàn giao và không còn bản sao nào khác cho cập nhật. Kết luận đúng?

- A. Hint tự chứa đủ dữ liệu trên nút đã mất
- B. Tăng R sẽ khôi phục cập nhật từ các replica cũ
- C. Vector clock suy lại giá trị payload
- D. Hinted handoff không thể phục hồi cập nhật đã mất ở mọi nơi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Hinted handoff không thể phục hồi cập nhật đã mất ở mọi nơi

**Giải thích:** Một cơ chế giao lại cần còn dữ liệu để giao. Version metadata không tái tạo payload.

</details>

### Câu L06-28

Kiến thức nền · Nguồn slide L06, tr. 26–27

Hash gốc Merkle khác nhau gợi ý bước nào tiếp theo?

- A. So hash các nhánh con để khoanh vùng lệch
- B. Xóa dữ liệu của replica có hash nhỏ hơn
- C. Luôn gửi đầy đủ hai kho ngay lập tức
- D. So version bằng tổng số key

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. So hash các nhánh con để khoanh vùng lệch

**Giải thích:** So cây thu hẹp vùng dữ liệu phải truyền. Thứ tự giá trị hash không nói ai mới hơn.

</details>

### Câu L06-29

Đọc code hoặc tính tay · Nguồn slide L06, tr. 26–27

Hai cây có 8 lá. Root khác; nhánh trái giống, nhánh phải khác. Có thể bỏ kiểm chi tiết bao nhiêu lá bên trái?

- A. 0
- B. 4
- C. 2
- D. 8

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 4

**Giải thích:** Nhánh trái bao quát bốn lá. Hash nhánh giống cho phép bỏ qua chi tiết nhánh đó trong mô hình.

</details>

### Câu L06-30

Áp dụng · Nguồn slide L06, tr. 24–27

**Chọn 2 đáp án.** Ghép hai tình huống đúng với cơ chế?

- A. Tìm thứ tự nhân quả: Merkle anti-entropy
- B. Cấp vnode theo công suất: hinted handoff
- C. Viết tạm vào nút khỏe rồi trả lại: hinted handoff
- D. So và sửa vùng dữ liệu lệch giữa replica: Merkle anti-entropy

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Viết tạm vào nút khỏe rồi trả lại: hinted handoff; D. So và sửa vùng dữ liệu lệch giữa replica: Merkle anti-entropy

**Giải thích:** Phục hồi tạm thời, chia tải và so sánh xung đột là các việc khác nhau.

</details>

### Câu L06-31

Tình huống · Nguồn slide L06, tr. 26–27

Cần truyền ít dữ liệu qua WAN vì chỉ 1% dải khóa khác. Đo nào phù hợp để đánh giá Merkle hiệu quả?

- A. Số kiểu vector clock client có thể tạo
- B. Byte đồng bộ và số dải phải dò so với truyền toàn bộ
- C. Số tag cài trong dashboard
- D. Độ dài tên application

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Byte đồng bộ và số dải phải dò so với truyền toàn bộ

**Giải thích:** Mục tiêu là tìm lệch và giảm data transfer. Đo byte và phạm vi đối chiếu sát mục tiêu.

</details>

### Câu L06-32

Áp dụng · Nguồn slide L06, tr. 32

Tin về một nút không phản hồi lan truyền giữa các thành viên nhằm hỗ trợ việc nào?

- A. Lập lịch báo cáo Spark theo ngày
- B. Nhận biết trạng thái thành viên để chọn replica còn truy cập
- C. Đổi schema thành bảng quan hệ
- D. Tính MAE của dự đoán

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Nhận biết trạng thái thành viên để chọn replica còn truy cập

**Giải thích:** Membership và phát hiện lỗi cung cấp thông tin điều phối, không tính KPI hay biến đổi schema.

</details>

## Phiên bản, hòa giải và phạm vi dịch vụ

### Câu L06-33

Kiến thức nền · Nguồn slide L06, tr. 28–30

Mỗi mục (node, counter) trong vector clock thể hiện gì?

- A. Tỷ lệ shard bị xóa
- B. Dung lượng đĩa và tốc độ mạng
- C. Số phiên bản tiến triển theo thành phần của node đó
- D. Số bản ghi trong toàn cluster

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Số phiên bản tiến triển theo thành phần của node đó

**Giải thích:** Counter mô tả lịch sử nhân quả theo node. Không quy đổi sang byte hay đồng hồ vật lý.

</details>

### Câu L06-34

Đọc code hoặc tính tay · Nguồn slide L06, tr. 29–31

So v1=(1,2,0) với v2=(2,2,1). Quan hệ nào đúng?

- A. v1 là tiền thân của v2
- B. v2 là tiền thân của v1
- C. Cùng phiên bản vì tọa độ thứ hai bằng nhau
- D. Cả hai chắc chắn đồng thời

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. v1 là tiền thân của v2

**Giải thích:** Mọi thành phần v1 ≤ v2 và có thành phần nhỏ hơn. Một thành phần bằng không xóa quan hệ.

</details>

### Câu L06-35

Đọc code hoặc tính tay · Nguồn slide L06, tr. 29–31

So (3,0,1) với (2,4,1). Điều gì suy ra theo vector clock?

- A. Bản thứ nhất mới hơn vì tọa độ đầu lớn hơn
- B. Hai bản không so sánh theo ưu thế từng thành phần
- C. Bản thứ hai luôn đi sau vì tổng lớn hơn
- D. Cả hai giống nhau vì tọa độ cuối giống

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Hai bản không so sánh theo ưu thế từng thành phần

**Giải thích:** Mỗi bản lớn hơn ở một chiều. Tổng các thành phần không xác định nhân quả.

</details>

### Câu L06-36

Đọc code hoặc tính tay · Nguồn slide L06, tr. 29–31

Gộp bối cảnh của (2,1) và (1,3) bằng max từng tọa độ rồi nút A tăng 1. Vector mới?

- A. (3,3)
- B. (2,3)
- C. (2,4)
- D. (3,4)

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. (3,3)

**Giải thích:** Max tạo (2,3), rồi chỉ tăng tọa độ A. (2,3) thiếu sự kiện ghi mới.

</details>

### Câu L06-37

Tình huống · Nguồn slide L06, tr. 28–31

Hai bản giỏ hàng sửa hai mục độc lập trong lúc phân vùng. Vì sao last-write-wins có thể làm mất cập nhật?

- A. Nó luôn trộn từng mục bằng association
- B. Nó buộc R + W luôn bằng 0
- C. Nó cập nhật vector của mọi replica trước khi ghi
- D. Nó bỏ toàn bộ một phiên bản dù chứa thay đổi độc lập

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Nó bỏ toàn bộ một phiên bản dù chứa thay đổi độc lập

**Giải thích:** Chọn một bản toàn phần không hợp nhất được hai ý định đồng thời. Hòa giải cần hiểu nghiệp vụ.

</details>

### Câu L06-38

Áp dụng · Nguồn slide L06, tr. 28–31

**Chọn 2 đáp án.** Hai dữ liệu nào hữu ích khi ứng dụng cần hòa giải siblings?

- A. Tên rack viết hoa
- B. Bối cảnh phiên bản của chúng
- C. Nội dung các bản xung đột
- D. Độ dài chuỗi SQL kiểm cluster

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Bối cảnh phiên bản của chúng; C. Nội dung các bản xung đột

**Giải thích:** Cần biết cả thay đổi lẫn nhân quả. Thông tin bố trí hoặc đặt tên không giải xung đột.

</details>

### Câu L06-39

Tình huống · Nguồn slide L06, tr. 5, 36–38

Đọc bài báo Dynamo rồi muốn cấu hình đúng R/W trực tiếp trên mọi bảng AWS DynamoDB. Vì sao cần kiểm lại?

- A. Giao diện dịch vụ quản lý có thể không phơi bày các nút điều chỉnh giống mô hình bài báo
- B. DynamoDB là engine Spark nên không có API
- C. Cả hai chắc chắn expose mọi thuật toán như nhau
- D. Quorum chỉ áp dụng được cho HDFS

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Giao diện dịch vụ quản lý có thể không phơi bày các nút điều chỉnh giống mô hình bài báo

**Giải thích:** Mô hình giúp hiểu trade-off; quyền điều khiển còn tùy hợp đồng dịch vụ.

</details>

### Câu L06-40

Tình huống · Nguồn slide L06, tr. 9–10, 20–21

Sau tăng W, throughput trung bình ổn nhưng một phân vị cao vượt SLA. Kiểm tra nào có ích?

- A. Phân vị độ trễ ghi và thời gian chờ các replica được yêu cầu
- B. Chỉ median đọc rồi kết luận ghi vẫn đạt
- C. Chỉ số loại vnode nhưng không lấy latency
- D. Chỉ số kích thước tên khóa

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Phân vị độ trễ ghi và thời gian chờ các replica được yêu cầu

**Giải thích:** Thay ngưỡng ghi có thể ảnh hưởng phần đuôi; trung bình hay median đọc không đo hậu quả đó.

</details>

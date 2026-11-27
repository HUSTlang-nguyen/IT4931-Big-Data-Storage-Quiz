# L13 - Spark ML

[Về mục lục](../IT4931_study.md)

## Ôn nhanh

### Câu L13-01

Kiến thức nền · Nguồn slide L13, tr. 7

Gói nào cung cấp API Pipeline dựa trên DataFrame cho Spark ML?

- A. spark.ml
- B. spark.streaming dựa trên DStream
- C. spark.mllib dựa trên RDD
- D. spark.graphx

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. spark.ml

**Giải thích:** Bài giảng dùng spark.ml và biến thể PySpark là pyspark.ml. API spark.mllib dựa trên RDD được trình bày để phân biệt.

spark.mllib là API RDD trong thư viện MLlib. Phân biệt API cũ với tên thư viện chung.

</details>

### Câu L13-02

Kiến thức nền · Nguồn slide L13, tr. 8, 17 · Chuyển thể từ [CS101 câu 12, tr. 4](../course-docs/README.md#cs101)

Trong LogisticRegression, featuresCol và labelCol lần lượt chỉ gì?

- A. Cột dự đoán và cột xác suất
- B. Cột định danh và cột dự đoán sau biến đổi
- C. Cột vector đầu vào và cột nhãn thật dùng để học
- D. Cột nhãn thật và cột vector đầu vào

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Cột vector đầu vào và cột nhãn thật dùng để học

**Giải thích:** featuresCol chỉ vector mô tả mẫu. labelCol là mục tiêu có sẵn trong dữ liệu huấn luyện, còn prediction là đầu ra của mô hình.

Cột nhãn được cung cấp khi huấn luyện; không dùng cột dự đoán làm nhãn thật.

</details>

### Câu L13-03

Kiến thức nền · Nguồn slide L13, tr. 9, 12–14

Gọi fit trên một Estimator trong spark.ml tạo ra gì?

- A. Một evaluator luôn trả RMSE
- B. Một mô hình có thể dùng như Transformer
- C. Một DataFrame đã bỏ toàn bộ cột nhãn
- D. Một ParamGridBuilder chưa có tham số

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Một mô hình có thể dùng như Transformer

**Giải thích:** fit học tham số từ dữ liệu. Mô hình thu được có transform để tạo cột hoặc dự đoán cho đầu vào mới.

Evaluator chấm đầu ra. ParamGridBuilder tạo tập cấu hình, không phải kết quả của fit.

</details>

### Câu L13-04

Áp dụng · Nguồn slide L13, tr. 17

Dữ liệu có ba cột số rời và thuật toán muốn nhận một cột vector. Dùng gì để ghép ba cột?

- A. RegressionEvaluator để ghép dữ liệu khi tính sai số
- B. StandardScaler trên từng cột để trực tiếp tạo một nhãn
- C. CrossValidator để tự nối các cột theo tên
- D. VectorAssembler

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. VectorAssembler

**Giải thích:** VectorAssembler biến các cột đầu vào được chọn thành một vector đặc trưng. Scaler có thể biến đổi vector ở bước sau.

VectorAssembler ghép cột. StandardScaler chuẩn hóa vector sau khi được fit, không thay bước ghép.

</details>

### Câu L13-05

Áp dụng · Nguồn slide L13, tr. 21

Một model dự báo PM2.5 có sai số tuyệt đối 2 ở ba giờ và 10 ở giờ còn lại. Nhóm muốn metric cùng đơn vị nồng độ và nhạy hơn với giờ sai lớn. Chọn gì?

- A. MAE = 4 vì nó bình phương lỗi trước khi lấy trung bình
- B. RMSE = 4 vì không cần tính căn của sai số
- C. ROC-AUC vì xếp hạng đúng các dự báo lớn
- D. RMSE = căn 28, khoảng 5,29

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. RMSE = căn 28, khoảng 5,29

**Giải thích:** RMSE lấy căn của (4 + 4 + 4 + 100)/4 = 28, giữ đơn vị nồng độ và phạt mạnh lỗi lớn. MAE là (2 + 2 + 2 + 10)/4 = 4 nhưng không bình phương lỗi. ROC-AUC chấm phân loại, không chấm sai số nồng độ.

</details>

### Câu L13-06

Áp dụng · Nguồn slide L13, tr. 22–23

Cần thử nhanh một lưới tham số bằng một lần chia train/validation, do chạy K-fold quá tốn. Dùng công cụ nào?

- A. CrossValidator với K-fold
- B. PipelineModel.load
- C. TrainValidationSplit
- D. VectorAssembler

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. TrainValidationSplit

**Giải thích:** TrainValidationSplit đánh giá các cấu hình trên một lần chia train/validation nên cần ít lượt fit hơn K-fold.

K-fold có nhiều lượt huấn luyện và đánh giá hơn; lựa chọn phụ thuộc chi phí và độ ổn định cần thiết.

</details>

### Câu L13-07

Tình huống · Nguồn slide L13, tr. 17, 25, 27 · Chuyển thể từ [CS101 câu 11, tr. 3](../course-docs/README.md#cs101)

Nhóm fit StandardScaler trên toàn bộ dữ liệu rồi mới chia train/test. Cách sửa nào giúp tránh rò rỉ dữ liệu?

- A. Fit một scaler riêng trên tập test rồi dùng nó để chấm
- B. Chia trước, fit pipeline có scaler bằng tập train, rồi transform tập test
- C. Đưa nhãn thật của tập test vào cột đặc trưng để ổn định scaler
- D. Giữ scaler đã fit toàn bộ, chỉ đổi seed khi chia tập

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Chia trước, fit pipeline có scaler bằng tập train, rồi transform tập test

**Giải thích:** Scaler học thống kê từ dữ liệu. Fit trước khi chia khiến thống kê của tập test ảnh hưởng quá trình học.

Fit lại scaler chỉ trên test vẫn dùng thông tin test và cho tiền xử lý không nhất quán với train.

</details>

### Câu L13-08

Tình huống · Nguồn slide L13, tr. 14, 24–25

Nhóm cần chấm dữ liệu mới bằng đúng các bước tạo đặc trưng và mô hình đã kiểm thử. Nên lưu và tải đối tượng nào?

- A. PipelineModel đã fit chứa toàn bộ các stage cần để transform
- B. Riêng ParamGridBuilder chứa các cấu hình thử
- C. Chỉ evaluator và con số MAE của lần đo trước
- D. Pipeline chưa fit rồi học lại trên lô cần chấm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. PipelineModel đã fit chứa toàn bộ các stage cần để transform

**Giải thích:** Lưu PipelineModel giúp tái dùng cùng các bước tiền xử lý đã fit và cùng bộ tham số dự đoán.

Pipeline chưa fit còn estimator. Lưu PipelineModel giữ các transformer và tham số đã học để chấm lại.

</details>

## Schema, feature và các thành phần ML

### Câu L13-09

Kiến thức nền · Nguồn slide L13, tr. 7–8

Có một RDD và muốn dùng Pipeline DataFrame của Spark ML. Cần chuẩn bị gì?

- A. Đổi tên RDD thành DataFrame mà giữ nguyên kiểu
- B. Gọi CrossValidator trực tiếp lên object dạng list tùy ý
- C. Chuyển thành DataFrame với schema và cột đầu vào phù hợp
- D. Chỉ cần thêm cột prediction do người dùng điền

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Chuyển thành DataFrame với schema và cột đầu vào phù hợp

**Giải thích:** spark.ml làm việc với cột DataFrame. Cột prediction do model tạo sau transform.

</details>

### Câu L13-10

Áp dụng · Nguồn slide L13, tr. 8

**Chọn 2 đáp án.** Hai mô tả nào phân biệt label và prediction?

- A. Prediction là giá trị suy ra từ model cho đầu vào
- B. Label là giá trị thực dùng học/đánh giá
- C. Prediction luôn bằng label khi model fit xong
- D. Label bắt buộc có khi inference trên dữ liệu mới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Prediction là giá trị suy ra từ model cho đầu vào; B. Label là giá trị thực dùng học/đánh giá

**Giải thích:** Không cần nhãn cho suy luận thông thường. Nhãn chỉ có nếu muốn huấn luyện hoặc chấm.

</details>

### Câu L13-11

Kiến thức nền · Nguồn slide L13, tr. 9–10

Chọn cặp API đúng cho Transformer và Estimator?

- A. Transformer.transform và Estimator.fit
- B. Cả hai chỉ gọi evaluate
- C. Transformer.fit và Estimator.transform bắt buộc
- D. Cả hai chỉ tạo ParamGrid

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Transformer.transform và Estimator.fit

**Giải thích:** Transformer biến đổi đầu vào. Estimator học mô hình từ dữ liệu.

</details>

### Câu L13-12

Đọc code hoặc tính tay · Nguồn slide L13, tr. 8, 17, 19

`VectorAssembler(inputCols=["b","a"], outputCol="features")` nhận a=2, b=5. Vector có thứ tự gì?

- A. [5,2]
- B. [2,5]
- C. [7]
- D. Hai cột độc lập luôn được sắp ABC

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. [5,2]

**Giải thích:** Thứ tự inputCols quyết định vị trí phần tử. Không cộng hay sắp tên cột tự động.

</details>

### Câu L13-13

Áp dụng · Nguồn slide L13, tr. 16–19

Để mô hình sử dụng văn bản mà không nhìn trực tiếp cột string, bước nào phù hợp với ví dụ bài?

- A. Token hóa rồi chuyển thành vector đặc trưng
- B. Chỉ gọi RegressionEvaluator để tự sinh từ
- C. Chuyển mỗi string thành số ngẫu nhiên không ổn định
- D. Đưa nhãn dự đoán vào làm input mới cho tất cả dòng

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Token hóa rồi chuyển thành vector đặc trưng

**Giải thích:** Các phép featurization biểu diễn văn bản bằng vector. Evaluator không tạo feature đầu vào.

</details>

### Câu L13-14

Tình huống · Nguồn slide L13, tr. 8, 17, 25

Một cột "kết_quả_xử_lý" chỉ có sau thời điểm dự báo, nhưng model train đạt điểm cao khi dùng nó. Rủi ro gì?

- A. Chỉ ảnh hưởng tốc độ đọc Parquet
- B. Rò rỉ thông tin tương lai; lúc inference cũng không có cột này
- C. Cột dự báo càng gần label càng hợp lệ
- D. Runtime sẽ tự tìm giá trị tương lai nếu record tới muộn

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Rò rỉ thông tin tương lai; lúc inference cũng không có cột này

**Giải thích:** Feature chỉ hợp lệ nếu có tại thời điểm dự báo. Điểm test có thể ảo do điều kiện khác thực tế.

</details>

### Câu L13-15

Áp dụng · Nguồn slide L13, tr. 17, 19

**Chọn 2 đáp án.** Hai phép chuẩn bị phù hợp trước một estimator cần vector với các giá trị có quy mô rất khác nhau?

- A. Thay mọi giá trị bằng prediction
- B. Ghép cột số thành vector đúng thứ tự
- C. Điền label của tập test để cân bằng độ lớn
- D. Cân nhắc scaler được fit trong tập train

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Ghép cột số thành vector đúng thứ tự; D. Cân nhắc scaler được fit trong tập train

**Giải thích:** Ghép vector tạo input; scaling tùy thuật toán. Label test không được bổ sung làm feature.

</details>

### Câu L13-16

Tình huống · Nguồn slide L13, tr. 8, 10, 17

Training assembler dùng ["x","y"] nhưng inference dựng lại bằng ["y","x"]. Hai cột số vẫn không lỗi schema. Nguy cơ?

- A. Estimator tự sắp lại vector theo tên cột gốc
- B. Mô hình tự retrain trước transform
- C. Kết quả giữ nguyên vì schema có cùng kiểu vector
- D. Mô hình áp trọng số sai nghĩa vì vị trí vector đổi

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Mô hình áp trọng số sai nghĩa vì vị trí vector đổi

**Giải thích:** Vector đã mất tên ngữ nghĩa theo tọa độ; tái dùng đúng PipelineModel giữ bước ghép.

</details>

## Pipeline và đọc code

### Câu L13-17

Kiến thức nền · Nguồn slide L13, tr. 12–14

Trong Pipeline Spark ML, các stage chạy theo thứ tự nào?

- A. Tất cả estimator bắt buộc chạy trước mọi transformer
- B. Evaluator chạy đầu tiên trong mọi trường hợp
- C. Theo thứ tự danh sách stages
- D. Theo tên class tăng dần

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Theo thứ tự danh sách stages

**Giải thích:** Đầu ra stage trước trở thành đầu vào cho stage sau; thứ tự trực tiếp ảnh hưởng cột hiện có.

</details>

### Câu L13-18

Đọc code hoặc tính tay · Nguồn slide L13, tr. 12–14

Pipeline có assembler (Transformer), scaler (Estimator), LR (Estimator). Gọi fit sẽ giữ gì trong PipelineModel?

- A. Chỉ LR đã fit, luôn loại hai bước trước
- B. Scaler chưa fit và LR chưa fit nhưng có evaluator
- C. Assembler, scaler đã fit và LR đã fit; cả ba có thể transform
- D. Ba tập dữ liệu train được lưu như ba stage

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Assembler, scaler đã fit và LR đã fit; cả ba có thể transform

**Giải thích:** Estimators được thay bằng model đã học. Các bước tạo đặc trưng vẫn cần cho inference.

</details>

### Câu L13-19

Đọc code hoặc tính tay · Nguồn slide L13, tr. 13–15

`model = pipe.fit(train); out = model.transform(test)`. Tham số model học từ đâu?

- A. Từ train + test vì dùng cùng biến model
- B. Từ test vì out đứng cuối
- C. Không từ tập nào vì Pipeline chỉ dùng evaluator
- D. Train; test chỉ đi qua các phép transform đã fit

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Train; test chỉ đi qua các phép transform đã fit

**Giải thích:** fit học trên train; transform không là lượt huấn luyện thêm.

</details>

### Câu L13-20

Áp dụng · Nguồn slide L13, tr. 12–17

**Chọn 2 đáp án.** Hai lỗi nào thường xảy ra nếu đảo thứ tự assembler và estimator?

- A. Nếu cột trùng tên đã tồn tại, có thể học trên feature không mong muốn
- B. Estimator tìm cột feature chưa được tạo
- C. Evaluator sẽ tự chèn assembler tới đầu pipeline
- D. Thứ tự không ảnh hưởng nếu cùng dataset

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Nếu cột trùng tên đã tồn tại, có thể học trên feature không mong muốn; B. Estimator tìm cột feature chưa được tạo

**Giải thích:** Stage phụ thuộc cột do stage trước tạo. Cột trùng tên có thể che lỗi thứ tự.

</details>

### Câu L13-21

Tình huống · Nguồn slide L13, tr. 12–15

Fit pipeline trên train chạy được, transform dữ liệu mới lỗi vì thiếu trường nguyên liệu. Cách sửa thích hợp?

- A. Gán mọi trường thiếu bằng label thật ở inference
- B. Chỉ đổi outputCol của prediction rồi coi xong
- C. Fit luôn dữ liệu mới để bỏ cột thiếu tự động
- D. Khôi phục hợp đồng cột đầu vào hoặc cập nhật và huấn luyện pipeline có chủ đích

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Khôi phục hợp đồng cột đầu vào hoặc cập nhật và huấn luyện pipeline có chủ đích

**Giải thích:** Tham số đầu vào của feature stages vẫn cần khi transform. Sửa ngữ nghĩa, không vá tùy ý.

</details>

### Câu L13-22

Tình huống · Nguồn slide L13, tr. 19, 24

Nhóm lưu riêng classifier nhưng quên tokenizer và vectorizer đã fit. Vấn đề nào có thể xảy ra?

- A. Có thể khôi phục chính xác vocabulary bằng cách fit lại trên lô inference
- B. Classifier tự tạo vocabulary từ file model
- C. Vectorizer có thể thay bằng phép đếm bất kỳ cùng số chiều
- D. Biểu diễn feature mới lệch vocabulary và thứ tự đã học

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Biểu diễn feature mới lệch vocabulary và thứ tự đã học

**Giải thích:** Cùng số chiều không bảo đảm cùng mapping từ token. Lưu toàn pipeline bảo toàn xử lý.

</details>

### Câu L13-23

Áp dụng · Nguồn slide L13, tr. 24–25

**Chọn 2 đáp án.** Hai bằng chứng nào nên ghi cùng model đã lưu để kiểm tra tái lập?

- A. Tốc độ refresh dashboard không liên quan
- B. Phiên bản dữ liệu/cách chia tập
- C. Tham số và metric đã đo
- D. Số cột vector mà không lưu thứ tự và cách tạo feature

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Phiên bản dữ liệu/cách chia tập; C. Tham số và metric đã đo

**Giải thích:** Cần biết model học từ dữ liệu nào và được đánh giá theo cấu hình gì.

</details>

### Câu L13-24

Tình huống · Nguồn slide L13, tr. 24

Nạp PipelineModel trong job scoring mới. Muốn kiểm tương thích nhanh trước khi chạy cả ngày, thử gì?

- A. Chỉ xem thư mục model có tồn tại
- B. Dùng label thật làm mọi prediction để tránh lỗi
- C. Transform một mẫu hợp lệ, kiểm schema và kết quả đầu ra mong đợi
- D. So độ dài đường dẫn model và đường dẫn data

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Transform một mẫu hợp lệ, kiểm schema và kết quả đầu ra mong đợi

**Giải thích:** Load thành công chưa chứng minh đầu vào đúng. Mẫu kiểm phát hiện lỗi schema và đổi feature.

</details>

## Evaluation và tính tay

### Câu L13-25

Kiến thức nền · Nguồn slide L13, tr. 21

RMSE khác MAE ở điểm nào?

- A. RMSE bình phương lỗi trước khi lấy trung bình và căn
- B. MAE cần xác suất phân loại còn RMSE không
- C. RMSE lấy median lỗi tuyệt đối
- D. RMSE cộng lỗi có dấu nên sai số tự triệt tiêu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. RMSE bình phương lỗi trước khi lấy trung bình và căn

**Giải thích:** Bình phương làm lỗi lớn có trọng số mạnh hơn. MAE dùng trị tuyệt đối.

</details>

### Câu L13-26

Đọc code hoặc tính tay · Nguồn slide L13, tr. 21

Giá trị thực [10,20,30], dự đoán [12,19,28]. MAE bằng bao nhiêu?

- A. 3
- B. 5/3
- C. 5
- D. 1/3

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. 5/3

**Giải thích:** Sai số tuyệt đối là 2, 1, 2. MAE là tổng 5 chia 3.

</details>

### Câu L13-27

Đọc code hoặc tính tay · Nguồn slide L13, tr. 21

Giá trị thực [10,10], dự đoán [10,14]. RMSE bao nhiêu?

- A. 2
- B. Căn 8, khoảng 2,83
- C. 4
- D. 8

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** B. Căn 8, khoảng 2,83

**Giải thích:** Bình phương lỗi 0 và 16, trung bình bằng 8, lấy căn. 2 là MAE.

</details>

### Câu L13-28

Đọc code hoặc tính tay · Nguồn slide L13, tr. 21

**Chọn 2 đáp án.** A có lỗi tuyệt đối [4,4,4], B có [0,0,9]. Những nhận xét nào đúng?

- A. A có RMSE thấp hơn
- B. B có RMSE thấp hơn
- C. B có MAE thấp hơn
- D. Hai mô hình bằng mọi metric

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. A có RMSE thấp hơn; C. B có MAE thấp hơn

**Giải thích:** MAE A=4, B=3. RMSE A=4, B=căn 27, nên xử lý lỗi lớn làm đổi thứ hạng.

</details>

### Câu L13-29

Tình huống · Nguồn slide L13, tr. 21

Tập 1.000 mẫu có 980 âm tính. Mô hình luôn đoán âm. Điều gì giải thích vì sao accuracy cao chưa đủ?

- A. RMSE là thước duy nhất cho mọi phân loại
- B. Tăng chiều vector sẽ tự tạo true positives
- C. 98% chứng minh mọi lớp đều tốt
- D. Nó đạt 98% nhưng phát hiện 0 dương tính; cần chỉ số hợp với lớp hiếm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Nó đạt 98% nhưng phát hiện 0 dương tính; cần chỉ số hợp với lớp hiếm

**Giải thích:** Accuracy bị chi phối lớp đa số. Đánh giá precision/recall hoặc PR theo mục tiêu.

</details>

### Câu L13-30

Áp dụng · Nguồn slide L13, tr. 21

**Chọn 2 đáp án.** Hai metric phổ biến trong bài phù hợp hồi quy nồng độ?

- A. ROC-AUC
- B. F1 phân loại
- C. RMSE
- D. MAE

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. RMSE; D. MAE

**Giải thích:** Nồng độ liên tục cần độ sai số giá trị. AUC/F1 dùng nhãn rời rạc hoặc xác suất phân loại.

</details>

### Câu L13-31

Tình huống · Nguồn slide L13, tr. 21, 25

Mô hình mới MAE thấp hơn nhưng dùng tập test dễ hơn với ít ngày ô nhiễm đột biến. Cần làm gì?

- A. Huấn luyện lại trên test rồi báo điểm
- B. So trực tiếp vì tên metric giống nhau
- C. Dùng mức tốt hơn làm kết quả chính thức
- D. Đánh giá cả hai trên cùng tập và cùng nhóm kỳ cần quan tâm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Đánh giá cả hai trên cùng tập và cùng nhóm kỳ cần quan tâm

**Giải thích:** Chỉ số so được khi mẫu đánh giá tương thích. Test nên tách khỏi train.

</details>

### Câu L13-32

Tình huống · Nguồn slide L13, tr. 21, 27

Dự báo giờ sau, persistence baseline dùng đo giờ hiện tại. RF có MAE 7, persistence 6 cùng tập. Kết luận thực nghiệm nào đúng?

- A. Baseline không hợp lệ vì không fit Spark ML
- B. Mọi RF kém persistence trên mọi dữ liệu
- C. RF tốt hơn vì 7 lớn hơn 6
- D. RF kém baseline về MAE trên tập đó, dù có thể khác theo metric khác

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. RF kém baseline về MAE trên tập đó, dù có thể khác theo metric khác

**Giải thích:** MAE thấp hơn là tốt hơn. Kết luận giới hạn cùng dữ liệu và metric.

</details>

## Tuning, chia tập và rò rỉ

### Câu L13-33

Kiến thức nền · Nguồn slide L13, tr. 22

CrossValidator cần bộ ba nào theo bài?

- A. Transformer, offset và group ID
- B. Label, prediction và snapshot ID nhưng không cần estimator
- C. VectorAssembler, checksum và checkpoint
- D. Estimator, danh sách cấu hình tham số và Evaluator

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Estimator, danh sách cấu hình tham số và Evaluator

**Giải thích:** Phải có mô hình cần fit, không gian tìm kiếm và tiêu chí chấm.

</details>

### Câu L13-34

Đọc code hoặc tính tay · Nguồn slide L13, tr. 22

Grid thử 2 maxDepth và 3 numTrees, CrossValidator 4 fold. Bao nhiêu lượt fit cho phần đánh giá grid, chưa tính fit lại tốt nhất?

- A. 6
- B. 10
- C. 25
- D. 24

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. 24

**Giải thích:** Grid có 6 tổ hợp nhân 4 fold. Fit lại sau chọn có thể thêm một, đề chưa tính.

</details>

### Câu L13-35

Áp dụng · Nguồn slide L13, tr. 22–23

**Chọn 2 đáp án.** Hai nhận định nào đúng khi so CrossValidator và TrainValidationSplit?

- A. Một split thường rẻ hơn nhưng kết quả nhạy với phân chia
- B. K-fold không cần evaluator
- C. K-fold thường cần nhiều lượt fit hơn cho cùng grid
- D. Một split luôn chính xác hơn bất kể tập dữ liệu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Một split thường rẻ hơn nhưng kết quả nhạy với phân chia; C. K-fold thường cần nhiều lượt fit hơn cho cùng grid

**Giải thích:** Tuning đổi chi phí lấy đánh giá qua nhiều fold. Cả hai cần metric chọn tham số.

</details>

### Câu L13-36

Tình huống · Nguồn slide L13, tr. 22, 25

Preprocess được fit một lần trên cả tập training, sau đó đưa feature làm sẵn vào CV. Vì sao điểm CV có thể lệch?

- A. Điểm không đổi nếu scaler chỉ học trung bình
- B. Không có leakage vì outer test chưa dùng
- C. Fold validation đã ảnh hưởng thống kê preprocess
- D. Mọi fold tự xóa thông tin scaler trước khi chấm

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Fold validation đã ảnh hưởng thống kê preprocess

**Giải thích:** Giữ preprocess trong Pipeline để fit theo từng fold. Tập test ngoài khác fold validation nội bộ.

</details>

### Câu L13-37

Tình huống · Nguồn slide L13, tr. 25, 27

Dự báo chuỗi thời gian, chia ngẫu nhiên khiến phần train chứa dữ liệu sau mốc test. Cách nào gần triển khai hơn?

- A. Chia theo thời gian, train trước và test sau, tạo feature chỉ từ quá khứ
- B. Tạo feature từ cả tương lai vì model hồi quy
- C. Random split lại nhiều lần rồi lấy điểm cao nhất
- D. Đổi label thành timestamp để giữ random split

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Chia theo thời gian, train trước và test sau, tạo feature chỉ từ quá khứ

**Giải thích:** Mô phỏng thứ tự availability lúc dự báo. Đổi seed không loại thông tin tương lai.

</details>

### Câu L13-38

Tình huống · Nguồn slide L13, tr. 22, 25

Chọn depth bằng điểm test sau khi đã so nhiều lần. Tập đó còn là test độc lập để báo điểm cuối không?

- A. Có vì model không fit trực tiếp từng hàng test
- B. Có miễn test đủ nhiều dòng
- C. Có nếu dùng cùng metric cho mọi depth
- D. Không; đã trở thành dữ liệu dùng chọn cấu hình, cần tập test chưa động tới

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** D. Không; đã trở thành dữ liệu dùng chọn cấu hình, cần tập test chưa động tới

**Giải thích:** Dùng điểm test để quyết định tham số là điều chỉnh theo test. Cần đánh giá cuối riêng.

</details>

### Câu L13-39

Áp dụng · Nguồn slide L13, tr. 21–25

**Chọn 2 đáp án.** Hai thứ nào cần thống nhất khi so các pipeline trên dữ liệu nồng độ?

- A. Tập đánh giá và chân trời dự báo
- B. Số tầng đúng bằng nhau
- C. Mọi model có cùng số tham số
- D. Metric và cách xử lý hàng thiếu cùng quy tắc

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** A. Tập đánh giá và chân trời dự báo; D. Metric và cách xử lý hàng thiếu cùng quy tắc

**Giải thích:** So sánh cần cùng mục tiêu và mẫu. Mô hình có thể khác cấu trúc.

</details>

### Câu L13-40

Tình huống · Nguồn slide L13, tr. 25, 27–29

Feature lag 1 giờ được tính bằng hàng trước đó dù chuỗi có ngày mất dữ liệu. Rủi ro và cách sửa?

- A. Chỉ sort theo giá trị PM2.5 để lag chính xác
- B. Hàng trước luôn đúng một giờ vì schema timestamp
- C. Hàng trước có thể cách hơn một giờ; ghép theo mốc thời gian chính xác và giữ missing rõ
- D. Điền missing 0 để mọi mô hình biết đây là thiếu

<details>
<summary>Hiện đáp án và giải thích</summary>

**Đáp án:** C. Hàng trước có thể cách hơn một giờ; ghép theo mốc thời gian chính xác và giữ missing rõ

**Giải thích:** Thứ tự hàng không đảm bảo khoảng thời gian đều. Cần xác định lag theo timestamp và quy tắc thiếu.

</details>

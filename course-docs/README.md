# Đối chiếu tài liệu ôn tập và slide IT4931

Slide 2026 là căn cứ chính để chọn chủ đề và kiểm đáp án. Hai tài liệu ôn tập tập trung vào kiến thức nền của Hadoop, HDFS và Spark, với độ phủ hạn chế ở các bài về kiến trúc và hệ thống hiện đại. Trong 600 câu, 581 câu được biên soạn từ slide và 19 câu được chuyển thể từ hai nguồn ôn tập. Mỗi bài có 40 câu. Phần liên chương gồm 40 câu với tham chiếu từ nhiều lecture.

## Slide 2026

Tệp nằm trong thư mục môn học `new slides/2026`. Các trang trong quiz tính từ trang đầu của PDF là trang 1.

| Bài | Chủ đề | PDF bài giảng | Độ phủ từ hai tài liệu và phần bổ sung |
| --- | --- | --- | --- |
| L01 | Tổng quan Big Data | `L01_overview.pdf` | Có ít câu về đặc trưng dữ liệu lớn. Bổ sung 5V, bốn tầng, scale-out và tích hợp dữ liệu. |
| L02 | Hadoop Ecosystem | `L02_hadoop_ecosystem.pdf` | Độ phủ cao về Hadoop và MapReduce. Đặt JobTracker/TaskTracker trong Hadoop 1.x và phân biệt với YARN. |
| L03 | HDFS | `L03_hdfs.pdf` | Độ phủ cao về NameNode, block và replication. Chọn lọc câu lệnh quản trị, bổ sung lựa chọn định dạng tệp. |
| L04 | Data Lakehouse và Iceberg | `L04_lakehouse.pdf` | Thiếu nhóm câu riêng. Bổ sung open table format, snapshot, time travel và partition evolution. |
| L05 | NoSQL và CAP | `L05_nosql.pdf` | Có CAP, key-value, HBase và MongoDB. Bổ sung bài chọn mô hình theo cách truy cập và đọc qua replica. |
| L06 | Dynamo và DynamoDB | `L06_dynamodb.pdf` | Có câu quorum. Bổ sung consistent hashing, virtual node, hinted handoff, Merkle tree và vector clock theo mô hình Dynamo trong slide. |
| L07 | Presto và Trino | `L07_presto_trino.pdf` | Có kiến thức SQL engine và pipelining. Bổ sung connector, split và pushdown; nêu rõ phạm vi fail-fast trong bài. |
| L08 | Apache Kafka | `L08_kafka.pdf` | Có câu về partition, thứ tự và consumer. Bổ sung offset, ISR và tình huống xử lý lặp. |
| L09 | Kiến trúc Lambda và Kappa | `L09_architecture_lambda_kappa.pdf` | Thiếu nhóm câu riêng. Bổ sung cách chọn kiến trúc, gộp view và replay có giới hạn retention. |
| L10 | Spark Batch | `L10_spark_batch.pdf` | Có RDD và bài tập code. Bổ sung vòng đời job, shuffle, cache và lineage. |
| L11 | Spark Structured Streaming | `L11_spark_structured_streaming.pdf` | Nguồn cũ thiên về DStream. Bổ sung bảng đầu vào không giới hạn, output mode, event time, watermark và checkpoint. |
| L12 | Apache Flink Internals | `L12_flink_internals.pdf` | Thiếu nhóm câu riêng. Bổ sung đồ thị thực thi, state, chaining, savepoint, watermark và checkpoint. |
| L13 | Spark ML | `L13_spark_ml.pdf` | Có câu chia tập và cột đặc trưng. Bổ sung Pipeline, evaluator, tuning, lưu PipelineModel và tránh rò rỉ dữ liệu. |
| L14 | Pipeline Lakehouse đầu cuối | `L14_lakehouse_pipeline.pdf` | Thiếu nhóm câu tích hợp. Bổ sung medallion, quality gate, điều phối Airflow và phục vụ batch/near-real-time. |

## Tài liệu ôn tập

Hai PDF nằm trong thư mục môn học `quiz resources`. Repo công khai lưu câu hỏi biên soạn và chỉ mục nguồn. Các câu chuyển thể được ghi mã nguồn, số câu và trang để tiện đối chiếu với bản lưu tại lớp.

### SCAN

`quiz it4931.pdf`, 21 trang, bản scan đánh số đến câu 128. Trọng tâm là Hadoop, HDFS và MapReduce, đặc biệt các câu về hành vi HDFS, lệnh và cấu hình. Các câu được chọn đã đối chiếu trực tiếp với ảnh trang. Câu về TaskTracker được đặt rõ trong mô hình MR1 của Hadoop 1.x.

### CS101

`- Final Exam - Spark and Hadoop Concepts Study Notes (CS101).pdf`, 13 trang, 40 mục gồm trắc nghiệm, tự luận và đọc code. Nguồn bổ sung NoSQL, Dynamo, Presto, Kafka, Spark Batch, DStream và Spark ML. Câu 19 thiếu phương án nên đã bỏ. Các câu chuyển thể dùng slide để kiểm đáp án và sửa cách diễn đạt hoặc làm rõ giả định khi cần.

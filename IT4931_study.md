# IT4931 - Ngân hàng câu hỏi Big Data Storage

**600 câu · 14 bài giảng · 40 câu liên chương**

Mở một bài, trả lời trước rồi bấm **Hiện đáp án và giải thích**. Mặc định mỗi câu có một đáp án đúng. Câu nhiều đáp án ghi rõ số lựa chọn cần chọn. Mỗi câu dẫn trang PDF theo thứ tự từ trang 1.

## Mục lục

- [L01 - Tổng quan Big Data](#l01)
- [L02 - Hadoop Ecosystem](#l02)
- [L03 - Hadoop Distributed File System](#l03)
- [L04 - Data Lakehouse và Iceberg](#l04)
- [L05 - NoSQL và CAP](#l05)
- [L06 - Dynamo và DynamoDB](#l06)
- [L07 - Presto và Trino](#l07)
- [L08 - Apache Kafka](#l08)
- [L09 - Kiến trúc Lambda và Kappa](#l09)
- [L10 - Spark Batch](#l10)
- [L11 - Spark Structured Streaming](#l11)
- [L12 - Apache Flink Internals](#l12)
- [L13 - Spark ML](#l13)
- [L14 - Pipeline Lakehouse đầu cuối](#l14)
- [Ôn tập liên chương](#ôn-tập-liên-chương)

## L01

[Tổng quan Big Data · 40 câu](quiz/L01-overview.md)

Từ dữ liệu đến giá trị · Hạ tầng và yêu cầu lưu trữ · Tích hợp và xử lý · Chất lượng, quyền riêng tư và khai thác

## L02

[Hadoop Ecosystem · 40 câu](quiz/L02-hadoop.md)

Thành phần và cách mở rộng Hadoop · Map, shuffle và reduce · Vận hành cụm và YARN · Công cụ hệ sinh thái và triển khai

## L03

[Hadoop Distributed File System · 40 câu](quiz/L03-hdfs.md)

Block, metadata và vai trò · Replication và đường đọc ghi · Namespace và thao tác thực hành · Định dạng, phân cột và thống kê

## L04

[Data Lakehouse và Iceberg · 40 câu](quiz/L04-lakehouse.md)

Lake, warehouse và hợp đồng bảng · Snapshot, commit và time travel · Hidden partitioning và evolution · Medallion và quyết định triển khai

## L05

[NoSQL và CAP · 40 câu](quiz/L05-nosql.md)

Mô hình dữ liệu và mẫu truy cập · Shard, replica và CAP · 2PC, BASE và đọc qua replica · Vector và SQL qua nguồn

## L06

[Dynamo và DynamoDB · 40 câu](quiz/L06-dynamo.md)

Mô hình Dynamo và vòng băm · Quorum và đường đọc ghi · Lỗi tạm thời và đồng bộ · Phiên bản, hòa giải và phạm vi dịch vụ

## L07

[Presto và Trino · 40 câu](quiz/L07-trino.md)

Catalog, connector và vai trò · Plans, stages, tasks và splits · Pushdown và đo hiệu năng · Chọn engine và chẩn đoán lỗi

## L08

[Apache Kafka · 40 câu](quiz/L08-kafka.md)

Log, khóa và phân vùng · Replication, ACK và điều phối · Group, lag và replay · Connect, CDC và quan sát pipeline

## L09

[Kiến trúc Lambda và Kappa · 40 câu](quiz/L09-lambda-kappa.md)

Đường tính và vai trò từng tầng · Bất biến, sửa lỗi và tính lại · Replay, retention và đưa logic mới vào Kappa · Chọn kiến trúc và vận hành

## L10

[Spark Batch · 40 câu](quiz/L10-spark-batch.md)

RDD và đọc code · Driver, executors và các stage · Cache, shuffle và phục hồi · DataFrame, Spark SQL và chất lượng thực thi

## L11

[Spark Structured Streaming · 40 câu](quiz/L11-spark-streaming.md)

Trigger và chế độ đầu ra · Event time, cửa sổ và trạng thái · Watermark và dữ liệu đến trễ · Checkpoint, khôi phục và sink

## L12

[Apache Flink Internals · 40 câu](quiz/L12-flink.md)

Từ API tới execution · State, backend và checkpoint · Thời gian, watermark và phát hiện trễ · Runtime, mạng và đích ghi

## L13

[Spark ML · 40 câu](quiz/L13-spark-ml.md)

Schema, feature và các thành phần ML · Pipeline và đọc code · Evaluation và tính tay · Tuning, chia tập và rò rỉ

## L14

[Pipeline Lakehouse đầu cuối · 40 câu](quiz/L14-pipeline.md)

Kiến trúc tham chiếu và hợp đồng dữ liệu · Ingest, Bronze và chuẩn hóa Silver · Chất lượng và điều phối · Phục vụ, đo tác động và hồi phục

## Ôn tập liên chương

[5 tình huống · 40 câu](quiz/mix-lien-chuong.md)

Kho log và xử lý phân tán · Nhất quán và truy vấn nhiều nguồn · Streaming và khôi phục · Iceberg và xuất bản dữ liệu · Quan trắc và ML

[Đối chiếu và chỉ mục nguồn](course-docs/README.md)

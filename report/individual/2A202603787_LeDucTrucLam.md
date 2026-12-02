# Báo cáo cá nhân — Lab 18

Đổi tên thành MSSV_HoTen.md. Thay hướng dẫn bằng phần trình bày của bạn; không dùng AI viết thay báo cáo hoặc tạo kết quả.

## 1. Thông tin

- Họ và tên: Lê Đức Trúc Lâm
- MSSV: 2A202603787
- Lớp: L3L4 - Track 2
- Repo bài nộp: https://github.com/truclamld/K5-L3L4-Track2-DAY18-LeDucTrucLam-2A202603787-Data-Pipelines
- Commit được nộp: 4be7bf630fe8791b5e6a10fdf7c0e475d9c2d4e1 (không tính commit điền phần này)
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.13.9, macOS, pytest 8.4.2

## 2. Tóm tắt cách làm

Trong CDC, các quy trình thay đổi nội dung dữ liệu được ghi lại đầy đủ, ví dụ như tình trạng hàng hoá trong dữ liệu hàng hoá thô có sẵn. Ở outbox, các dữ liệu được ghi trong 1 transaction database nhằm đảm bảo quá trình insert dữ liệu được ổn định trước khi commit và khả năng rollback nếu xảy ra lỗi. Các sự kiện trong outbox được định tuyến bằng aggregate ID, 1 ID gom toàn bộ các sự kiện của 1 shipment ID.

## 3. Kết quả và bằng chứng

Dẫn đến code `../../lab/src/template.py` và log đã tạo trong `../../lab/results`. Không thay hướng dẫn bằng số mẫu của đề nếu chưa chạy ra kết quả đó.

### M1 — Delete Visibility

**Commit:** 1f659dfa20571a67080646af064b28e39fa23ac1

**Test:** python lab/tools/test_lab.py lab/tests/autograder -k m1

**Log:** [pytest-core.txt](../../lab/results/pytest-core.txt)

Night Batch chỉ nhận thấy được kết quả cuối cùng của dữ liệu sau khi sửa đổi (COD_COLLECTED), không nhìn được các dữ liệu sửa đổi trước đó (như IN_TRANSIT, DELIVERY_FAILED). Batch cũng không ghi nhận dữ liệu LX-DEL-001 đã xoá do dữ liệu này không còn tồn tại trong batch.

Trong khi đó CDC log nhìn thấy được lịch sử thay đổi của dữ liệu trên (vd từ DELIVERY_FAILED thành COD_COLLECTED) và nhìn thấy cả dữ liệu đã delete dù dữ liệu không còn tồn tại trong database. Tombstone là những dữ liệu đã bị xoá hoàn toàn khỏi database, khác với xoá bình thường là đánh dấu "d" vào dữ liệu.

### M2 — Transactional Outbox

**Commit:** 46a69efbbfa110b9907b9972101e43545939237d

**Test:** python lab/tools/test_lab.py lab/tests/autograder -k m2

**Log:** [pytest-core.txt](../../lab/results/pytest-core.txt)

Sau khi ghi thành công (hàm trả True), bảng chứa dữ liệu thô (bảng order) có nhận 1 record với dữ liệu mới insert, đồng thời bảng outbox event cũng ghi nhận 1 record ghi lại sự kiện insert đấy với aggregate ID là ID của dữ liệu.

Ngược lại, khi ghi thất bại, hàm throw ra lỗi RuntimeError ngay trong transaction. Transaction bị lỗi sẽ rollback lại các thao tác đã làm trước đó, do vậy mà cả 2 bảng order và outbox event đều không có dữ liệu.

### M3 — Crash-and-Replay Proof

**Commit:** 57319104eed10928aee570d13277cd1767c58c6e

**Test:** python lab/tools/test_lab.py lab/tests/autograder -k m3

**Log:** [pytest-core.txt](../../lab/results/pytest-core.txt)

| Lượt chạy                  | Số dòng | Tổng COD (VND) | Trường lấy SHA-256       |
|----------------------------|--------:|---------------:|--------------------------|
| Merge không crash (golden) |       5 |      2.650.000 | `golden_sha256`          |
| Merge có crash và replay   |       5 |      2.650.000 | `merge_sha256`           |
| Append không crash         |      12 |      7.850.000 | `append_baseline_sha256` |
| Append có crash và replay  |      16 |     10.900.000 | `append_sha256`          |

Trong cùng 1 bộ sự kiện với chung 1 key, merge sử dụng shipment_id để cập nhật trạng thái của đơn hàng, và mã LSN để kiểm tra thứ tự các sự kiện như thêm, sửa, xoá. Nếu có khác biệt sẽ chạy lệnh UPDATE để sửa đúng.

Trong khi đó append chỉ thuần thêm các record vào mà không kiểm tra tình trạng đơn hàng hay tình trạng sửa và xoá, dẫn đến append luôn cả những record vốn là để sửa record khác

### M4 — Replication Slot Hygiene

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Lag vượt 32.768 byte; heartbeat đưa lag về 0; drop slot và reclaim đưa retained WAL về 0.

**Commit:** f07ded5819882f18cb65d573371192c53d56879b

**Test:** python lab/tools/test_lab.py lab/tests/autograder -k m4

**Log:** [pytest-core.txt](../../lab/results/pytest-core.txt)

Sau khi kết nối bị tạm dừng, 12 bản ghi nhiễu với kích cỡ 4096 bytes mỗi bản ghi được ghi vào database. Tổng cộng có 49152 bytes được ghi trong lúc tạm dừng, vượt quá số threshold để trigger báo động lag.

Khi kết nối hồi phục, heartbeat giúp vị trí xác nhận tiến đến bản ghi nhiễu cuối cùng và ghi 1 bản ghi xác nhận ở sau bản ghi nhiễu đó. LSN được cập nhật theo vị trí heartbeat, giúp đưa lag về 0.

Trong khi đó, drop_replication_slot xoá toàn bộ dữ liệu trong slot replication hiện tại (bao gồm dữ liệu nhiễu), rồi reclaim_wal khôi phục lại phần WAL đã bị dữ liệu nhiễu sử dụng dựa trên LSN của dữ liệu nhiễu đó.

### M5 — Schema Evolution BACKWARD

**Commit:** d2e98c46ee117bf767d0bcb0899265eafe8bd565

**Test:** python lab/tools/test_lab.py lab/tests/autograder -k m5

**Log:** [pytest-core.txt](../../lab/results/pytest-core.txt)

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: v1 và v2 được chấp nhận; v3 và v4 bị từ chối với lý do và tên trường cụ thể.

v1 là phiên bản schema mới, lúc này chưa có schema nào tồn tại trước đó nên được tạo luôn mà không cần kiểm tra. v2 chỉ thêm 1 trường là "cod_fee_vnd" nên không xung đột gì với các trường khác, và field này cũng đáp ứng yêu cầu là trường bắt buộc có default nên được chấp nhận.

Trong khi đó, v3 thêm trường bắt buộc là "customs_clearance_code" nhưng lại không có giá trị default nên bị từ chối. Còn v4 thì xung đột kiểu dữ liệu ở trường "cod_amount_vnd" (kiểu cũ int, kiểu mới string) nên cũng bị từ chối.

### Tham khảo Docker/dbt (tùy chọn, không cộng điểm)

Không thực hiện

## 4. Quyết định kỹ thuật

Chọn một quyết định ảnh hưởng kết quả, giải thích đầu vào/đầu ra và đánh đổi. Phân biệt khái niệm production với phần engine mô phỏng.

Trong phần M1, hệ thống CDC dựa trên log được lựa chọn là công cụ chuẩn để theo dõi quá trình thay đổi của dữ liệu đơn hàng. Nếu batch chỉ đọc dữ liệu ngay thời điểm query, CDC theo dõi các chuỗi sự kiện thay đổi dữ liệu như sửa hay xoá, ví dụ như việc CDC tìm ra lịch sử chỉnh sửa tình trạng của 1 đơn hàng (từ DELIVERY_FAILED thành COD_COLLECTED).

Đánh đổi lại là hệ thống CDC phức tạp hơn nên không phù hợp nếu chỉ cần xem tình trạng hiện tại của database mà không cần xem lịch sử thay đổi.

## 5. Khó khăn và cách xử lý

Trong Milestone 5, mặc dù mình đã làm theo đúng hướng dẫn trong folder docs, quá trình chạy test vẫn bị lỗi. Mình kiểm tra thì phát hiện lỗi xảy ra do dòng `field.get("required", False)` khiến cho phần kiểm tra tương thích bị ngược thành field không bắt buộc phải có giá trị default. Mình sửa lại cho đúng yêu cầu thành `field.get("required", True)` và tool test đã pass.

## 6. Tự đánh giá và sử dụng AI

Tất cả các checkpoint theo rubric đã hoàn thành, điểm có thể thấp hơn mức tối đa do lỗi câu từ diễn đạt trong báo cáo.

Sử dụng công cụ Codex nhằm mục đích tra soát độ chính xác (khớp với CP) và cách trình bày các đoạn code trong `template.py` được viết bằng tay (không dùng AI viết code hộ), hoặc giải đáp những chỗ chưa hiểu ở các bài test và dữ liệu, phục vụ quá trình tự viết báo cáo.

## 7. Tài liệu tham khảo

Không dùng nguồn ngoài

# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trong lô tích hợp, Q01 (độ chính xác) có 32/4.054 đơn vị lỗi và Q02 (tính nhất quán) có 8/2.000, cả hai trả `HOLD`. Q03 (tính đầy đủ) có 9/4.252 lần nhận lỗi và Q04 (tính hợp lệ) có 27/4.252, cả hai trả `QUARANTINE`. Q05 (tính duy nhất) có 162/4.090 khóa lặp và trả `WARN`, còn Q06 (tính kịp thời) có 60/4.252 lần nhận lỗi và vẫn `PASS` vì vượt ngưỡng 95%. Nếu đổi action của Q05 thành `HOLD`, lô chỉ có lỗi trùng cũng sẽ bị giữ, kể cả khi Silver có thể loại replay. Gold đối soát theo cutoff, ngày, vùng và tiền tệ vì chênh lệch giữa các nhóm có thể triệt tiêu trong tổng lô. Ca `hold` giữ `gold-prev` khi O-1042 tăng từ 240.000 VND ở Silver lên 480.000 VND ở ứng viên Gold do cộng replay.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Q01 bắt đơn `O-00141`, `source_seq=2`, ở dòng 817 của `order_events.jsonl` vì sự kiện ghi 261.500 VND còn ledger ghi 261.000 VND, lệch 500 VND. Giá trị 261.500 là số nguyên không âm và trạng thái `paid` nằm trong miền cho phép, nên lần nhận này qua Q04. Trong hệ thống thật, cần đối chiếu với sổ thanh toán từ hệ thống ghi nhận giao dịch, ghép đúng khóa đơn và phiên bản sự kiện để kiểm tra số tiền thực tế.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

JUnit ghi `BREAKING_REQUIRES_MAJOR` vì đổi tên ở 1.5.0 vừa bỏ `status` vừa thêm `order_status` bắt buộc. Ca 2.0.0 thiếu phê duyệt trả `MISSING_CONSUMER_APPROVAL`, còn ca đủ phê duyệt cho đúng SHA-256 của candidate và qua fixture trả `MIGRATION_VERIFIED`. Đề xuất thêm `order_status` dạng optional ở 1.5.0, giữ song song hai cột 30 ngày và chỉ bỏ `status` ở 2.0.0 sau khi cả `revenue_dashboard`, `cancel_training_set` và `orders_agent` đã chuyển đổi, kiểm thử và duyệt candidate. RACI cho thay đổi hợp đồng theo `ownership.yaml` gồm A là `orders_owner`, R là `orders_steward` và `platform_custodian`, C là `privacy_officer` và ba consumer, và tệp ownership chưa chỉ định I.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong ca `deck`, run `normalize_orders` có ID `7924f02e-8cad-5692-bb04-7b3993fccb16`. Đường cấp cột đi qua `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`. Độ phủ 2/3 xác nhận tác động từ Bronze đến view, còn từ nguồn đến view là `POSSIBLE_IMPACT` vì thiếu cạnh nguồn → Bronze. Ca `full` có `COMPLETE` của `ingest_orders` đi cùng `START` của cùng run, với facet ghi cạnh còn thiếu, nên độ phủ đạt 3/3 và tác động từ nguồn được xác nhận.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` được `ALLOW_REGION`, chạy một truy vấn và trả một đơn vùng `NORTH`, còn `req-03` bị `REGION_DENIED` khi cùng principal yêu cầu `SOUTH`, với 0 hàng và 0 truy vấn. Bộ mẫu công khai có 78 span đúng, 0 báo nhầm và 0 bỏ sót. Khi detector bỏ sót, nhãn `restricted` vẫn giúp xác định cột nào phải giữ ngoài projection, ví dụ họ tên, điện thoại và số định danh. Theo Điều 2 khoản 1 và 11 của Luật 91/2025/QH15 và Điều 3 khoản 1, 7, 11 của Nghị định 356/2025/NĐ-CP, cần bảo vệ cả email và `customer_id` khi chúng có thể liên kết với một người cụ thể. View giới hạn cột và vùng, che email và nhận ghi chú đã lọc span, nhưng email đã che và mã đơn vẫn có thể hỗ trợ nhận diện khi nối dữ liệu. Theo nguyên tắc lưu đúng mục đích tại Điều 3 và xóa an toàn tại Điều 14 của Luật, đề xuất giữ quarantine tối đa 30 ngày để đối soát và phát lại, xóa sớm khi xử lý xong, đồng thời ghi lý do và người phê duyệt nếu có yêu cầu lưu giữ bắt buộc. [Luật 91/2025/QH15](https://congbao.cdnchinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf) · [Nghị định 356/2025/NĐ-CP](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf)

# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Ca CP0 `run.py baseline` cho thấy cộng trực tiếp từng lần nhận làm O-1042 tăng thành 480.000 VND. CP2 chuyển sang gom theo khóa nguồn và chỉ giữ một đại diện cho replay cùng payload. `test_replay_keeps_one_row` xác nhận Silver giữ đúng 240.000 VND. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector trong ghi chú dựa vào mẫu ký tự. Ví dụ số điện thoại được viết bằng chữ có thể lọt qua bộ lọc dù precision và recall đều đạt 100% trên bộ mẫu công khai. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Dùng OpenAI Codex để đọc đặc tả, hỗ trợ triển khai mã, chạy kiểm tra và soạn hai tệp báo cáo. Các kết luận được đối chiếu với fixture công khai, dữ liệu tích hợp và tệp kết quả. `run.py test` có 88 test đạt và `evaluate.py` ghi 85/85 điểm D công khai. |

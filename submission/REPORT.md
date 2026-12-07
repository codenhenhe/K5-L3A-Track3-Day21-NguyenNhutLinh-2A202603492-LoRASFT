# LAB 21 · Báo cáo (1 trang)

- Nhóm: Nguyễn Nhựt Linh 2A202603492
- Máy: NVIDIA GeForce RTX 4050 Laptop GPU (CUDA, BF16)
- Adapter: live
- Đường: LogiX 
- Model: Qwen/Qwen3-0.6B
- Repo: [K5-L3A-Track3-Day21-NguyenNhutLinh-2A202603492-LoRASFT](https://github.com/codenhenhe/K5-L3A-Track3-Day21-NguyenNhutLinh-2A202603492-LoRASFT)
- Thành viên và đóng góp: xem [TEAM.md](../TEAM.md)
- Link adapter / GGUF: [codenhenhe/day21-qwen3-06b-lora](https://huggingface.co/codenhenhe/day21-qwen3-06b-lora/tree/main)
- Công cụ AI đã dùng: Codex (chạy và kiểm tra CP1–CP4)

## 1 · Mask audit

Ở mẫu `A-0002`, mask `decision` chỉ tính loss trên 37/1.194 token (3,1%), gồm lời gọi `assign_vehicle` và token kết thúc lượt. Chỉ dẫn, yêu cầu người dùng, lịch sử và kết quả tool được giữ làm ngữ cảnh, vì model cần đọc thông tin hệ thống để chọn xe phù hợp. Prompt inference là tiền tố của chuỗi train ở dòng mẫu, nên model thấy cùng ngữ cảnh trước khi sinh lời gọi tool.

## 2 · Train
LoRA `r=16`, `α=32`, `all-linear`, LR `2e-4`, 1 epoch, batch 1 với batch hiệu dụng 8. Lượt train chạy 130 bước trong 406,1 giây (6,8 phút).

Pipeline lọc 1.058 trajectory còn 782 lượt PASS, khử trùng còn 727 lượt trên hai contract, rồi tạo 1.040 dòng quyết định cho contract tool-call. Kiểm tra tách theo `task_id` xác nhận các dòng train chỉ thuộc tập train.

Loss train ghi nhận ở bước 5 là 0,6814 và ở bước 130 là 0,0054. Kết quả trên bộ dev được đo riêng ở CP3. Số liệu train lấy từ `results/train_meta.json`.

## 3 · Base và adapted trên cùng tập dev

Mỗi cấu hình chạy 3 lượt trên cùng 30 task dev của từng contract. Cả 5 run mang nhãn `live`.

| Cấu hình | Prompt | pass^3 | Token / lượt PASS |
|---|---|---|---|
| Base tool-call | zero | 0.1333 | 9.314 |
| Base tool-call (prompt tốt nhất) | few | 0.3333 | 10.996 |
| Adapted tool-call | zero | 0.9333 | 2.986 |
| Base SQL | few | 0.0667 | 2.063 |
| Adapted SQL | few | 0.1667 | 1.702 |

Trên tập dev đã đo, adapter tăng pass^3 trên tool-call từ 10/30 lên 28/30 task so với base few-shot, đồng thời giảm khoảng 73% token trên mỗi lượt PASS. Với cùng prompt few-shot trên SQL, pass^3 tăng từ 2/30 lên 5/30 task.

## 4 · Export

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.9333 |
| `n21-f16.gguf` | 1198.2 | 0.9667 |
| `n21-Q8_0.gguf` | 639.4 | 0.9667 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.9667 |

Trên cùng 30 task tool-call và 3 lượt mỗi task, cả ba bản GGUF đạt pass^3 29/30, tăng một task so với bản HF. Cả ba file chứa cùng chat template với model sau merge và được chấm lại bằng `llama-server --jinja` bản `b12977`.

## 5 · Điều chúng tôi chưa chắc
CP3 dùng 30 task dev đầu tiên của mỗi contract và 3 lượt trên mỗi task. Chênh lệch trên SQL tương ứng với 3 task, nên kết quả còn nhạy với tập task được chọn.

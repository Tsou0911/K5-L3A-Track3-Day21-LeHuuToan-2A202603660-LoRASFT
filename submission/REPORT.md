# LAB 21 · Báo cáo (1 trang)

Nhóm: Le Huu Toan · Máy: NVIDIA RTX 5060 Laptop GPU, Windows, CUDA 12.8 · Adapter: live do cá nhân train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-LeHuuToan-2A202603660-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: adapter và GGUF hiện lưu tại máy local trong `adapters/n21-lora` và `out`; chưa upload lên HF/Drive · Công cụ AI đã dùng: GitHub Copilot bằng Copilot SDK trong VS Code

## 1 · Mask audit
Audit task A-0002 decision 3/4 có 37/1194 token mang loss (3.1%); loss rơi vào khối `<tool_call>` của quyết định cuối và `<|im_end|>`.
Prompt, lịch sử hội thoại và tool result bị loại khỏi loss. Tool result không mang loss vì là quan sát của thế giới, còn prompt inference đã được xác nhận là prefix của text training.

## 2 · Train
Config: r=16 · α=32 · all-linear · lr=2e-4 · epochs=1 · effective batch=8 · seed=21 · rows=1040 · thời gian=10.9 phút.
Train loss giảm từ 0.6832 ở step 5 còn 0.0032 ở step 130. Loss chỉ mô tả quá trình học trên dữ liệu train, không được dùng làm kết luận về chất lượng held-out; kết quả bước 3 mới quyết định.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.40 | 9977 |
| adapted | zero | 1.00 | 3052 |
| regression: contract còn lại | base few → adapted few | 0.25 → 0.45 | |

Kết luận: adapted thắng base prompt tốt nhất trên contract tool: pass^3 tăng từ 0.40 lên 1.00 và giảm token cho mỗi task giải được từ 9977 xuống 3052. Regression text-to-SQL không bị hỏng; pass^3 tăng từ 0.25 lên 0.45. Hai bên đều live, dùng cùng 20 task dev đầu tiên cho mỗi contract và k=3.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Template chat được lưu trong GGUF và cùng 20 task được dùng trước/sau export. Điểm giữ nguyên 1.00 cho HF, f16, Q8_0 và Q4_K_M, nên quantization không làm mất pass^3 trong slice này.

## 5 · Điều chúng tôi chưa chắc
Dev slice chỉ có 20 task mỗi contract thay vì toàn bộ dev, k=3 và train chỉ dùng một seed. Kết quả có thể thay đổi theo seed, máy và bộ task; chưa upload adapter/GGUF lên external storage nên chưa kiểm tra reproducibility ở môi trường khác.

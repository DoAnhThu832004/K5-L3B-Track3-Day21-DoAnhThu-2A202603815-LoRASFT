# LAB 21 · Báo cáo (1 trang)

Nhóm: Đỗ Anh Thư · Máy: Colab T4 (bước 1–3), CPU Intel i5-12500H (bước 4) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-DoAnhThu-2A202603815-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1zD1AJjkhlK269jHE752LhGtS52R0a6O- · Công cụ AI đã dùng: Claude (hướng dẫn, chạy bước 4, soạn nháp báo cáo)

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng được tính loss (37/1194 token ở dòng mẫu, 3.1%). System prompt, câu người dùng, các lượt trước và tool result bị loại, vì tool result là lời của hệ thống; train lên nó là dạy model bịa observation.

## 2 · Train
Config: r = 16, α = 32, target all-linear, lr 2e-4, 1 epoch, seed 21, fp16 · rows: 1040 · thời gian: 12.0 phút.
Loss giảm từ 0.6452 (step 5) xuống 0.0040 (step 130). Loss chỉ cho biết model khớp dữ liệu train, không cho biết nó làm đúng task trên dev, nên kết luận dựa vào mục 3.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14207 |
| adapted | zero | 0.97 | 3449 |
| regression: contract còn lại (SQL, prompt few) | base → adapted | 0.17 → 0.20 | |

Kết luận: Trên contract tool-call, train thắng prompt mạnh nhất của base: số task đúng cả 3 lượt tăng từ 15/60 lên 58/60, token cho mỗi lượt giải được giảm khoảng 4 lần. Trên SQL (không được train) không thấy dấu hiệu bị hỏng; chênh +2 task là quá nhỏ để nói adapter làm SQL tốt lên. Đổi lại phải train và quản lý thêm một adapter. Bước 3 chạy với `--batch 8` vì batch mặc định 16 bị hết bộ nhớ GPU.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.97 |

Trên 30 task dev, export không làm mất điểm đáng kể: các file chỉ chênh nhau 1 task (29/30 và 30/30), nằm trong mức ngẫu nhiên do lấy mẫu và khác runtime, nên không kết luận GGUF tốt hơn bản HF. Chat template có nằm trong GGUF; Q4_K_M nhỏ bằng khoảng 1/3 f16 mà tỉ lệ đúng định dạng vẫn là 1.00.

## 5 · Điều chúng tôi chưa chắc
Chỉ 60 task dev, k = 3 và một seed train, nên chênh vài task (như ở SQL) có thể chỉ là ngẫu nhiên. Dữ liệu là synthetic và task dev cùng kiểu với task train, nên 0.97 chưa nói lên chất lượng với yêu cầu thật của người dùng. Bước 4 chỉ chạy lại 30 task và chạy trên CPU, khác máy với bước 3.

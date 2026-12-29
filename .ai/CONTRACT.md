# HỢP ĐỒNG LÀM VIỆC CỦA 3 AI

1. **ChatGPT #1 (Planner):**
   - Chỉ tạo/sửa file trong `docs/`.
   - Chốt xong tính năng thì tạo GitHub Issue mới, ghi rõ mục tiêu + các file cần sửa, gắn nhãn `ready-to-code`.

2. **ChatGPT #2 (Coder / Codex):**
   - Chỉ nhận Issue có nhãn `ready-to-code`.
   - Kéo code mới nhất từ `main` và tạo nhánh riêng dạng `feat/<ten-tinh-nang>`.
   - Chỉ sửa code trong `src/` và tuân thủ cấu trúc ở `.ai/DATA_SCHEMA.json`.
   - Làm xong phải tạo Pull Request (PR) vào `main` và gắn nhãn `ready-to-test`.

3. **Antigravity (Tester & Data):**
   - Quét các PR có nhãn `ready-to-test`.
   - Kéo nhánh của PR về máy local, chạy kiểm thử trong `tests/` và nạp dữ liệu thật.
   - Nếu lấy được dữ liệu mới, cập nhật cấu trúc mẫu vào `.ai/DATA_SCHEMA.json`.
   - Test đạt -> gắn nhãn `passed`. Test lỗi -> comment log lỗi vào PR và gắn nhãn `need-fix`.

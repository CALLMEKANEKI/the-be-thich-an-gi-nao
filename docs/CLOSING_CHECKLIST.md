# Checklist đóng dự án

Đánh dấu khi xong. Mục nào "Giang" do Giang tự làm; mục khác phân cho đúng người.

## A. Trước khi nộp (bắt buộc)

- [ ] **Khôi phục dự án Supabase** `The-be-thich-an-gi-nao` (đang INACTIVE do gói miễn phí tự tạm dừng): Dashboard → Restore project. Sau đó gọi `/health` và `/api/v1/dishes` kiểm tra. Free tier có thể tạm dừng lại nếu không dùng, nên restore sát ngày demo. (Giang)
- [ ] Chạy prompt kiểm tra ở `docs/AGENT_VERIFY_PROMPT.md`, sửa README tại mọi chỗ `[CẦN XÁC NHẬN]`, rồi xóa hết marker. (Giang)
- [ ] Quét bí mật trong lịch sử Git (lệnh trong prompt). Nếu thấy khóa thật đã từng commit: **thu hồi/đổi khóa**, không chỉ xóa file. (Giang)
- [ ] Repo ở chế độ **Public**, mở được khi chưa đăng nhập GitHub; không có `.env`, `*.pth`, `ml_models/`. (Giang)
- [ ] Có `docs/images/architecture.png`, `docs/images/flow.png` trong repo. (Giang)
- [ ] `git tag v1.0` và ghi commit cuối vào báo cáo. (Giang)
- [ ] Báo cáo: điền bìa, MSSV, link Git, ảnh chụp màn hình từng chức năng, cột trạng thái, kết quả test. (Cả nhóm; ảnh: Phi Anh/Mạnh)
- [ ] Bảng phân công (Google Sheet): điền % tiến độ thật sau khi cả nhóm xác nhận. (Giang)
- [ ] Quay video demo dự phòng 1–2 phút (phòng khi mạng/API hỏng lúc chấm). (Phi Anh/Mạnh)

## B. Notion

- [ ] Cập nhật trạng thái Task Board: nhiều task của Phi Anh, Mạnh, My vẫn "Chưa bắt đầu" dù đã làm; "Security & Secrets Review" và "Flutter ↔ FastAPI E2E" chưa tick. Từng người tự cập nhật hoặc báo Claude task nào đã xong.
- [ ] Trang 01, 03, 05, 06, 07 còn nhắc n8n: ghi rõ "n8n không dùng trong bản nộp, webhook tùy chọn". Hỏi GVHD nếu n8n nằm trong kiến trúc đã duyệt.
- [ ] Xóa tay các trang thừa (Claude không xóa được trang Notion).

## C. Rủi ro khi demo

| Rủi ro | Phòng ngừa |
|---|---|
| Supabase tạm dừng | Restore trước demo, xem mục A |
| Hết hạn mức Gemini/Goong | Có video dự phòng; kiểm tra khóa còn hạn mức |
| Backend chạy máy cá nhân | Cùng Wi-Fi, `--host 0.0.0.0`, dùng `--dart-define=API_BASE_URL=http://<IP>:8000` |
| Khởi động chậm (nạp PhoBERT) | Chạy backend và gọi thử một lần trước khi trình bày |
| Quán/giỏ hàng chậm (~4 s) | Nói trước với người xem; đã có prefetch ở app |

## D. Bàn giao và dọn dẹp (sau khi chấm)

- [ ] Xoay (rotate) các khóa: Gemini, Goong, Geoapify, Weather, Hugging Face token, mật khẩu DB Supabase.
- [ ] Nếu không dùng nữa: tắt Google Cloud billing (từng bị tính phí 2 × 630k VND), xóa khóa không dùng.
- [ ] Giữ Hugging Face repo private đến khi kiểm tra xong giấy phép dữ liệu huấn luyện.
- [ ] Lưu bản sao lưu: DB (`pg_dump` hoặc export bảng `dishes`), `sku_catalog.csv`, checkpoint mô hình.

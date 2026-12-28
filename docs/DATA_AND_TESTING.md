# Dữ liệu, mô hình và kiểm thử

## Cơ sở dữ liệu (PostgreSQL / Supabase)

| Bảng | Nội dung chính |
|---|---|
| `users` | `auth_user_id` (UUID, unique, nullable) liên kết Supabase Auth; `device_id` (nullable) |
| `dishes` | Tên món, nhóm, mô tả; `ingredients` (JSON, cache nguyên liệu 2 người) |
| `spin_history` | Người dùng đã chọn món nào, khi nào |
| `shopping_list` | Có cấu trúc bảng nhưng API giỏ hàng chưa ghi vào |

Backend vẫn còn API `POST /api/v1/me/migrate` chuyển dữ liệu khách (theo `device_id`) sang tài khoản. Ứng dụng không gọi API này, và nó không kiểm tra quyền sở hữu `device_id` nên có rủi ro giả mạo; nên gỡ nếu không dùng.

## Danh mục sản phẩm giả lập

- Tệp: `backend/data/sku_catalog.csv` (~130 dòng), do nhóm soạn theo sản phẩm Bách Hóa Xanh; **không** lấy tự động từ website.
- Khóa khớp: `(normalized_name, unit)`. `normalized_name` sinh bằng `slugify` + `ingredient_rules.json` (đồng nghĩa: lạc→`dau_phong`, bơ→`qua_bo`, dứa→`thom`...).
- Dòng `KHONG_CO` = hàng không có trên BHX, ứng dụng báo "Tự mua".
- Độ phủ đo được: khoảng **91,3%** lượt dùng nguyên liệu.
- Kiểm tra định dạng bằng `backend/scripts/check_sku*.py` (các dòng `KHONG_CO` được báo "không có sản phẩm, cần quyết định" là bình thường).
- Giá chỉ để tham khảo, có thể lệch giá thật.

## Mô hình cảm xúc

- PhoBERT đa nhiệm, 28 nhãn cảm xúc; checkpoint `best_multitask_model.pth` + `emotion_thresholds.json`.
- Tệp mô hình **không** commit vào Git. Backend tự tải từ Hugging Face khi khởi động (`HF_MODEL_REPO`, `HF_TOKEN`).
- Kho Hugging Face để private cho đến khi kiểm tra xong giấy phép bộ dữ liệu huấn luyện.

## Kiểm thử

```bash
cd backend
pip install -r tests/requirements-dev.txt
python -m pytest -q        # 90 test
```

- Test chạy **không cần mạng, DB thật hay khóa API**: `tests/conftest.py` thay `emotion_model` và `ai_agent` bằng stub, ép `DATABASE_URL` giả, để trống `N8N_BHX_WEBHOOK_URL`.
- Nhóm test: giỏ hàng, quán gần đây, router, service, duyệt món, xác thực JWT, lịch sử.
- Kiểm thử thủ công (ứng dụng + backend thật): xem bảng kết quả trong báo cáo; các mục do Mạnh/My thực hiện.

### Kiểm tra tay trước khi demo (checklist 10 phút)

| Bước | Thao tác | Kết quả mong đợi |
|---|---|---|
| 1 | Mở `http://<backend>/health` | Trả OK |
| 2 | Nhập tâm trạng, bấm gợi ý | 10 món trên vòng quay, không lỗi |
| 3 | Quay, chọn một món | Màn hình chi tiết món |
| 4 | Chọn "Ăn ngoài" | Danh sách tối đa 8 quán + bản đồ; mở chỉ đường được |
| 5 | Chọn "Tự nấu" → giỏ hàng | Nguyên liệu 2 người, tổng tiền, mục "Tự mua" nếu thiếu |
| 6 | Tắt mạng, mở lại giỏ hàng | Hiện giỏ hàng gần nhất (SQLite) |
| 7 | Gọi `GET /api/v1/me` không kèm token (Swagger) | Trả `401` |
| 8 | Gọi `POST /api/v1/spin/select` không kèm token (Swagger) | `recorded: false` |

Đăng nhập và lịch sử chưa có màn hình trong ứng dụng nên chỉ kiểm tra được qua API.

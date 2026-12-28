# API Reference

Base URL (local): `http://localhost:8000` · Swagger: `/docs` · Prefix: `/api/v1`

> Tài liệu này mô tả hành vi đã triển khai ở mức tổng quan. Schema đầy đủ (tên trường, kiểu) luôn lấy từ Swagger `/docs` hoặc `backend/app/schemas/`; nếu hai nơi khác nhau thì **code là đúng**.

## Xác thực

- Gửi `Authorization: Bearer <access_token Supabase>` khi đã đăng nhập.
- Các API gợi ý, duyệt món, quán, giỏ hàng **không** yêu cầu đăng nhập (chế độ khách).
- Token sai hoặc hết hạn → `401`, kể cả ở API "Tùy chọn". Không lấy được khóa công khai (JWKS) của Supabase → `503`.
- Backend kiểm tra: chữ ký (RS256/ES256 qua JWKS; HS256 nếu có `SUPABASE_JWT_SECRET`), `exp`, `sub`, `aud=authenticated`, `iss`.

## Danh sách

| Phương thức | Đường dẫn | Đăng nhập | Mô tả |
|---|---|---|---|
| GET | `/health` | Không | Kiểm tra backend sống |
| POST | `/api/v1/spin/recommend` | Tùy chọn | Gợi ý 10 món theo tâm trạng |
| POST | `/api/v1/spin/select` | Tùy chọn | Ghi món đã chọn |
| GET | `/api/v1/spin/history` | Bắt buộc | Lịch sử món đã chọn |
| GET | `/api/v1/dishes` | Không | Danh sách món (tìm kiếm, lọc, phân trang) |
| GET | `/api/v1/dishes/categories` | Không | Nhóm món |
| GET | `/api/v1/dishes/{id}` | Không | Chi tiết món |
| GET | `/api/v1/dishes/{id}/ingredients` | Không | Nguyên liệu cho 2 người |
| POST | `/api/v1/places/nearby` | Không | Quán gần vị trí |
| POST | `/api/v1/cart` | Không | Giỏ hàng + tổng tiền ước tính |
| GET | `/api/v1/me` | Bắt buộc | Thông tin tài khoản |
| POST | `/api/v1/me/migrate` | Bắt buộc | Chuyển dữ liệu khách theo `device_id` sang tài khoản |

Trừ `/health` (trả `{"status": "ok"}`), mọi phản hồi thành công có dạng `{"success": true, "data": ...}`. Các bảng dưới mô tả nội dung của `data`. Lỗi có dạng `{"detail": ...}`. Ứng dụng Flutter trong repo hiện chỉ gọi `spin/recommend`, `dishes/{id}/ingredients`, `places/nearby` và `cart`, không gửi token.

## Chi tiết hành vi

### POST `/api/v1/spin/recommend`

| Trường request | Kiểu | Bắt buộc | Ghi chú |
|---|---|---|---|
| `text` | string | Có | Câu mô tả tâm trạng |
| `latitude`, `longitude` | float | Không | Được nhận nhưng router **chưa dùng**, nên thời tiết luôn là "không rõ" |

| Trường response | Kiểu | Ghi chú |
|---|---|---|
| `recommendation_id` | string | `rec_` + 8 ký tự |
| `detected_mood` | string[] | Nhãn cảm xúc; không nhãn nào vượt ngưỡng thì `["neutral"]` |
| `total` | int | Số món thực trả |
| `wheel_options[].dish` | object | `id`, `name`, `description`, `image_url`, `category` |
| `wheel_options[].reason` | string | Lý do chọn |
| `wheel_options[].confidence` | float | 0 đến 1 |
| `wheel_options[].ingredients` | array \| null | Nguyên liệu đã cache; `null` nếu chưa sinh |
| `wheel_options[].available_modes` | string[] | `["restaurant", "cook"]` |

- Quy trình: PhoBERT nhận diện cảm xúc (28 nhãn, ngưỡng theo nhãn) → thêm các món gần đây của người dùng (nếu đã đăng nhập) → Gemini chọn món từ CSDL.
- Gemini được yêu cầu trả **10 món**; món có `dish_id` không tồn tại bị loại nên có thể ít hơn. Không còn món hợp lệ nào thì trả 10 món đầu trong CSDL. Việc quay chọn ngẫu nhiên 1 món do **ứng dụng Flutter** thực hiện, backend không chọn.
- Gemini lỗi → thử mô hình dự phòng trong `MODELS_TO_TRY`; tất cả đều lỗi → `500`.

### POST `/api/v1/spin/select`

| Trường request | Kiểu | Bắt buộc | Ghi chú |
|---|---|---|---|
| `dish_id` | int | Có | |
| `mood` | string | Không | Tối đa 50 ký tự |

Response: `recorded` (bool). Món không tồn tại → `404`; lỗi CSDL → `503`.

- Đã đăng nhập: ghi vào `spin_history`.
- Khách: không ghi, trả `recorded: false`.

### GET `/api/v1/spin/history`

Query: `limit` (1–100, mặc định 20), `offset` (≥ 0, mặc định 0).

| Trường response | Kiểu | Ghi chú |
|---|---|---|
| `total`, `limit`, `offset` | int | |
| `items[].id` | int | |
| `items[].mood` | string \| null | |
| `items[].created_at` | string \| null | ISO 8601; mới nhất trước |
| `items[].dish` | object | `id`, `name`, `description`, `image_url`, `category` |

- Chỉ trả dữ liệu của chính người dùng trong token.

### GET `/api/v1/dishes`

| Query | Kiểu | Ghi chú |
|---|---|---|
| `q` | string | Tối đa 100 ký tự; tìm theo tên, không dấu (`pho` khớp "Phở bò") |
| `category` | string | Tối đa 50 ký tự; không phân biệt hoa/thường |
| `limit`, `offset` | int | `limit` 1–100 (mặc định 20); `offset` ≥ 0 |

Response: `total`, `limit`, `offset`, `items[]` gồm `id`, `name`, `description`, `image_url`, `category`.

### GET `/api/v1/dishes/categories`
- `data` là mảng `{name, count}`, nhóm nhiều món nhất đứng trước.

### GET `/api/v1/dishes/{id}`
- `data`: `id`, `name`, `description`, `image_url`, `category`. Không có món → `404`.

### GET `/api/v1/dishes/{id}/ingredients`
- Nguyên liệu cho 2 người. Lần đầu Gemini sinh rồi lưu vào `dishes.ingredients` (JSON); các lần sau đọc từ CSDL.
- Không có món → `404`; Gemini hoặc CSDL lỗi → `503`.

| Trường response | Kiểu | Ghi chú |
|---|---|---|
| `dish_id` | int | |
| `items[].ingredient` | string | Tên hiển thị |
| `items[].normalized_name` | string | Dùng để khớp danh mục sản phẩm |
| `items[].quantity` | float | |
| `items[].unit` | string | `g, ml, quả, củ, tép, con, miếng, bó` |

### POST `/api/v1/places/nearby`

| Trường request | Kiểu | Bắt buộc | Ghi chú |
|---|---|---|---|
| `dish_name` | string | Có | |
| `latitude`, `longitude` | float | Có | |
| `radius_m` | int | Không | **Mét**, mặc định 3000 |
| `limit` | int | Không | Mặc định 20 |

`data` là mảng quán:

| Trường response | Kiểu | Ghi chú |
|---|---|---|
| `name`, `address` | string | |
| `latitude`, `longitude` | float | |
| `rating` | float | Luôn `0.0` (nguồn dữ liệu không có đánh giá) |
| `distance_m` | int | Mét |
| `map_url` | string | Liên kết Google Maps |

- Goong Place API (AutoComplete + Detail) là nguồn chính, Geoapify là dự phòng.
- Goong: lọc theo loại, tối đa **8** kết quả, khoảng cách tính bằng Haversine (backend tự đổi bán kính sang km khi gọi Goong). Geoapify: tối đa `limit` kết quả. Có thể mất vài giây.
- Goong lỗi hoặc không có kết quả → chuyển sang Geoapify. Geoapify không có kết quả → mảng rỗng; Geoapify lỗi → `500`.

### POST `/api/v1/cart`

| Trường request | Kiểu | Bắt buộc | Ghi chú |
|---|---|---|---|
| `dish` | object | Có | `id` (int hoặc string), `name` |
| `ingredients[]` | array | Có | Ít nhất 1 phần tử |
| `ingredients[].name` | string | Có | |
| `ingredients[].normalized_name` | string | Không | Thiếu thì backend tự tính từ `name` |
| `ingredients[].quantity` | float | Có | > 0 |
| `ingredients[].unit` | string | Có | |
| `request_id`, `user_id` | string | Không | |
| `location` | object | Không | `latitude`, `longitude`; hiện chưa dùng |

| Trường response | Kiểu | Ghi chú |
|---|---|---|
| `request_id` | string | Tự sinh nếu request không có |
| `status` | string | `processed` |
| `summary` | object | `total`, `available`, `unavailable`, `estimated_total_vnd` |
| `items[].ingredient`, `normalized_name`, `quantity`, `unit` | | |
| `items[].available` | bool | |
| `items[].sku`, `product_name`, `pack_size`, `packs_needed`, `price_vnd`, `subtotal_vnd`, `search_url` | | `null` khi `available: false` |
| `items[].note` | string \| null | Ghi chú khi không tìm thấy |
| `notion_page_id` | string \| null | |

- Khớp từng nguyên liệu với `data/sku_catalog.csv` theo cặp `(normalized_name, unit)` (khớp chính xác).
- Mỗi dòng trả `available`. Nguyên liệu không có trong danh mục (hoặc đánh dấu `KHONG_CO`) → `available: false`, ghi chú "Chưa tìm thấy trên Bách Hoá Xanh"; ứng dụng hiển thị ở mục "Tự mua".
- `packs_needed = ceil(quantity / pack_size)`; tổng tiền chỉ cộng các dòng `available`.
- `notion_page_id` luôn `null` trừ khi cấu hình webhook n8n (`N8N_BHX_WEBHOOK_URL`); mặc định bỏ qua.
- Đây là **ước tính** từ danh mục giả lập, không đặt hàng, không thanh toán.

### GET `/api/v1/me`
- Trả thông tin người dùng theo `sub` trong token; tự tạo bản ghi `users` (liên kết `auth_user_id`) nếu chưa có.
- Response: `id` (int), `auth_user_id` (UUID), `email` (lấy từ token, có thể `null`).

### POST `/api/v1/me/migrate`
- Request: `device_id` (string, bắt buộc).
- Response: `spin_history`, `shopping_lists` (int, số bản ghi đã chuyển). Không có dữ liệu khách → cả hai bằng 0.
- Chuyển lịch sử và giỏ hàng của bản ghi khách có `device_id` sang tài khoản trong token, rồi xóa bản ghi khách.
- **Lưu ý bảo mật:** API không kiểm tra người gọi có sở hữu `device_id` hay không. Ứng dụng hiện không gọi API này.

## Mã lỗi thường gặp

| Mã | Ý nghĩa |
|---|---|
| 401 | Thiếu token ở API bắt buộc đăng nhập, hoặc token sai/hết hạn ở API có kiểm tra token |
| 404 | Không tìm thấy món |
| 422 | Dữ liệu gửi lên sai định dạng (Pydantic) |
| 503 | Không tải được JWKS của Supabase; lỗi CSDL ở `dishes`, `select`, `history`, `me`; chưa sinh được nguyên liệu |
| 500 | Lỗi chưa xử lý: mọi mô hình Gemini lỗi ở `recommend`, Geoapify lỗi ở `places/nearby`, có token nhưng chưa cấu hình `SUPABASE_URL` |

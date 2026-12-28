# Thế bé thích ăn gì nào?

Ứng dụng di động (Flutter, Android) gợi ý món ăn theo cảm xúc. Người dùng nhập một câu mô tả tâm trạng; hệ thống nhận diện cảm xúc (PhoBERT), gợi ý 10 món (Gemini) và dùng vòng quay chọn ngẫu nhiên một món. Sau đó người dùng chọn **ăn ngoài** (tìm quán gần đây, bản đồ, chỉ đường) hoặc **tự nấu** (nguyên liệu cho 2 người, giỏ hàng ước tính theo sản phẩm Bách Hóa Xanh).

> Đồ án cuối kỳ học phần Lập trình trên thiết bị di động (ECMP177), HUTECH.

## Tính năng

- **Gợi ý món theo cảm xúc:** nhập một câu mô tả tâm trạng, nhận 10 món gợi ý, vòng quay chọn 1 món.
- **Ăn ngoài:** quán gần đây (Goong, dự phòng Geoapify), bản đồ OpenStreetMap, chỉ đường bằng Google Maps.
- **Tự nấu:** nguyên liệu cho 2 người (AI sinh ở lần đầu rồi lưu vào CSDL), giỏ hàng (danh mục Bách Hóa Xanh giả lập, tổng tiền ước tính, mục "Tự mua"), lưu giỏ hàng gần nhất bằng SQLite để xem khi mất mạng.

**Đã có ở backend, ứng dụng Flutter trong repo này chưa dùng:**

- **Duyệt món:** danh sách, tìm kiếm không dấu (gõ "pho" ra "Phở bò"), lọc theo nhóm, xem chi tiết.
- **Tài khoản:** kiểm tra JWT của Supabase Auth, `/api/v1/me`. Ứng dụng hiện luôn chạy ở chế độ khách (không cần đăng nhập).
- **Lịch sử chọn món** cho người đã đăng nhập; AI dùng các món gần đây để tránh gợi ý lặp lại.
- **Thời tiết:** có `weather_service`, nhưng API gợi ý chưa truyền vị trí vào nên thời tiết chưa ảnh hưởng kết quả.

## Kiến trúc

![Kiến trúc tổng quan](docs/images/architecture.png)

![Luồng hoạt động chính](docs/images/flow.png)

Ứng dụng Flutter gọi REST API của backend FastAPI. Theo thiết kế, client đã đăng nhập gửi kèm token JWT do Supabase Auth cấp; backend kiểm tra token bằng khóa công khai (JWKS) của Supabase. Sơ đồ thể hiện thiết kế đầy đủ; các phần đăng nhập, món gần đây và thời tiết chưa được nối từ ứng dụng (xem "Tính năng"). Khóa API của các dịch vụ bên ngoài (Gemini, Goong, thời tiết) chỉ nằm ở backend.

## Công nghệ

| Thành phần | Công nghệ |
|---|---|
| Ứng dụng | Flutter (Dart), Provider, gói `http`, SQLite (`sqflite`), `flutter_map` + OpenStreetMap, `geolocator`, `url_launcher` |
| Xác thực (ứng dụng) | Chưa tích hợp (`pubspec.yaml` không có `supabase_flutter`) |
| Backend | Python, FastAPI, SQLAlchemy |
| Cơ sở dữ liệu | PostgreSQL trên Supabase |
| AI | PhoBERT (PyTorch, Transformers), Gemini API |
| Địa điểm / thời tiết | Goong Place API (dự phòng Geoapify), OpenWeatherMap |
| Xác thực (máy chủ) | Supabase Auth, JWT (PyJWT) |
| Kiểm thử | pytest |

## Cấu trúc thư mục

```
.
├── backend/
│   ├── app/
│   │   ├── main.py        # khởi tạo FastAPI, tạo bảng, đăng ký router
│   │   ├── core/          # cấu hình (config), xác thực JWT (auth)
│   │   ├── data/          # ingredient_rules.json (đồng nghĩa nguyên liệu)
│   │   ├── db/            # kết nối và mô hình SQLAlchemy
│   │   ├── routers/       # spin, places, dishes, cart, me
│   │   ├── schemas/       # Pydantic
│   │   └── services/      # AI, tìm quán, nguyên liệu, giỏ hàng, lịch sử...
│   ├── data/              # dishes.csv (món ăn), sku_catalog.csv (sản phẩm giả lập)
│   ├── n8n/               # bhx-cart.json (workflow n8n tùy chọn)
│   ├── scripts/           # script nhập món, làm nóng cache nguyên liệu, kiểm tra danh mục
│   ├── tests/             # kiểm thử tự động, pytest.ini, requirements-dev.txt
│   ├── requirements.txt
│   └── .env_sample
├── docs/                  # API, dữ liệu và kiểm thử, checklist, ảnh
└── frontend/              # ứng dụng Flutter
    ├── lib/               # core, models, provider, screens, services, widgets
    ├── test/
    └── android/, ios/, web/, windows/, macos/, linux/
```

## Cài đặt và chạy

### Yêu cầu

- Python 3.12 trở lên, Flutter SDK 3.47.7 (tối thiểu 3.44.0 theo `pubspec.lock`), Dart 3.13.3 trở lên (`pubspec.yaml`)
- Một dự án Supabase (PostgreSQL; Auth nếu dùng các API cần đăng nhập)
- Khóa API: Gemini, Goong và/hoặc Geoapify; OpenWeatherMap không bắt buộc

### Backend

```bash
cd backend
python -m venv venv
# Windows (PowerShell): .\venv\Scripts\Activate.ps1
# macOS / Linux:        source venv/bin/activate
pip install -r requirements.txt

# Tạo file cấu hình rồi điền giá trị (không commit file .env)
cp .env_sample .env          # Windows: copy .env_sample .env

uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Tài liệu API tương tác (Swagger): http://localhost:8000/docs. `--host 0.0.0.0` để máy ảo hoặc điện thoại cùng mạng truy cập được.

**Dữ liệu lần đầu:** các bảng được tạo khi backend khởi động (`Base.metadata.create_all` trong `app/main.py`), nên hãy chạy backend một lần trước. Sau đó, trong thư mục `backend/`, nhập danh sách món và (tùy chọn) làm nóng cache nguyên liệu:

```bash
python -m scripts.import_dishes        # đọc data/dishes.csv; món đã có thì cập nhật
python -m scripts.warm_ingredients     # gọi Gemini cho từng món; nguyên liệu cũng tự sinh ở lần gọi API đầu tiên
```

**Mô hình PhoBERT:** backend tự tải `best_multitask_model.pth` và `emotion_thresholds.json` từ Hugging Face khi khởi động (`hf_hub_download`), không cần đặt tệp thủ công. Đặt `HF_MODEL_REPO=CALLMEKANEKI/phobert-emotion-multitask` ([trang mô hình](https://huggingface.co/CALLMEKANEKI/phobert-emotion-multitask)); nếu kho ở chế độ private thì cần `HF_TOKEN` có quyền đọc. Mô hình nền `vinai/phobert-base-v2` cũng được tải tự động. Lần chạy đầu tải và nạp mô hình nên khởi động lâu hơn.

### Biến môi trường (`backend/.env`)

| Biến | Bắt buộc | Mô tả |
|---|---|---|
| `DATABASE_URL` | Có | Chuỗi kết nối PostgreSQL (Supabase) |
| `GEMINI_API_KEY` | Có | Khóa Gemini API |
| `SUPABASE_URL` | Chỉ khi dùng API cần đăng nhập | URL dự án Supabase, dùng để kiểm tra JWT |
| `SUPABASE_JWT_SECRET` | Không | Chỉ cần khi dự án Supabase còn dùng khóa ký HS256 cũ |
| `WEATHER_API_KEY` | Không | OpenWeatherMap; thiếu thì bỏ qua thông tin thời tiết (hiện API gợi ý chưa dùng) |
| `MAP_PROVIDER` | Không | `goong` (mặc định khi **không khai báo** biến) hoặc `geoapify`. `.env_sample` để trống biến này: hãy điền `goong` hoặc xóa dòng, vì giá trị rỗng sẽ dùng Geoapify |
| `GOONG_API_KEY` | Nếu dùng Goong | Khóa Goong Place API |
| `GEOAPIFY_API_KEY` | Nếu dùng Geoapify / làm dự phòng | Khóa Geoapify |
| `HF_MODEL_REPO` | Có | Kho Hugging Face chứa mô hình cảm xúc |
| `HF_TOKEN` | Nếu kho private | Token đọc của Hugging Face |
| `N8N_BHX_WEBHOOK_URL` | Không | Tùy chọn: gửi giỏ hàng sang webhook n8n. Để trống thì bỏ qua |

Đây là toàn bộ 11 biến được đọc trong `app/core/config.py`, khớp với `.env_sample`. Chỉ `MAP_PROVIDER` có giá trị mặc định trong code; các biến "Có" mà thiếu thì backend không khởi động được.

### Ứng dụng Flutter

```bash
cd frontend
flutter pub get
flutter run                                                     # máy ảo Android: backend mặc định http://10.0.2.2:8000
flutter run --dart-define=API_BASE_URL=http://<IP-máy-chạy-backend>:8000   # thiết bị thật cùng Wi-Fi
```

`API_BASE_URL` là cấu hình duy nhất ứng dụng đọc (`lib/core/api_config.dart`).

Cấu hình Supabase trong ứng dụng (URL, khóa công khai anon/publishable): **[CẦN XÁC NHẬN: KHÔNG TÌM THẤY trong `frontend/`]**. Redirect URL cho đăng nhập Google/GitHub: **[CẦN XÁC NHẬN: KHÔNG TÌM THẤY deep link trong `AndroidManifest.xml` hay tham số `redirectTo`]**. Khi tích hợp, khai báo cùng redirect URL đó trong Supabase Dashboard → Authentication → URL Configuration, và không đưa khóa `service_role` vào ứng dụng.

## API chính

| Phương thức | Đường dẫn | Chức năng | Đăng nhập |
|---|---|---|---|
| POST | `/api/v1/spin/recommend` | Gợi ý 10 món theo cảm xúc | Không bắt buộc |
| POST | `/api/v1/spin/select` | Ghi món đã chọn (khách: không ghi) | Không bắt buộc |
| GET | `/api/v1/spin/history` | Lịch sử món đã chọn | Bắt buộc |
| GET | `/api/v1/dishes` | Danh sách món (tìm kiếm, lọc, phân trang) | Không |
| GET | `/api/v1/dishes/categories` | Nhóm món | Không |
| GET | `/api/v1/dishes/{id}` | Chi tiết món | Không |
| GET | `/api/v1/dishes/{id}/ingredients` | Nguyên liệu cho 2 người | Không |
| POST | `/api/v1/places/nearby` | Quán ăn gần vị trí | Không |
| POST | `/api/v1/cart` | Giỏ hàng và tổng tiền ước tính | Không |
| GET | `/api/v1/me` | Thông tin tài khoản | Bắt buộc |
| POST | `/api/v1/me/migrate` | Chuyển dữ liệu khách theo `device_id` sang tài khoản | Bắt buộc |
| GET | `/health` | Kiểm tra hoạt động | Không |

Chi tiết request và response: [`docs/API.md`](docs/API.md) hoặc Swagger ở `/docs`. Dữ liệu, mô hình và kiểm thử: [`docs/DATA_AND_TESTING.md`](docs/DATA_AND_TESTING.md).

## Kiểm thử

```bash
cd backend
pip install -r tests/requirements-dev.txt
python -m pytest -q          # 90 test, chạy không cần mạng hay cơ sở dữ liệu thật
```

## Hạn chế đã biết

- Tìm quán dựa trên tên quán, không theo thực đơn; dữ liệu không có đánh giá sao.
- Danh mục sản phẩm Bách Hóa Xanh do nhóm tự soạn (khoảng 130 dòng), một số nguyên liệu chưa có; giá chỉ để tham khảo. Ứng dụng không đặt hàng và không thanh toán.
- Gợi ý và nguyên liệu do AI sinh nên mang tính tham khảo; phản hồi mất vài giây và phụ thuộc hạn mức miễn phí của dịch vụ bên ngoài.
- Backend chạy trên máy phát triển, chưa có cấu hình triển khai (Docker, CI...).
- Chỉ kiểm thử trên Android. Thư mục `ios/` là bản mẫu của Flutter, chưa khai báo quyền vị trí trong `Info.plist`.
- Ứng dụng chưa có màn hình đăng nhập, lịch sử và duyệt món; thời tiết chưa được dùng khi gợi ý (xem "Tính năng").

## Nhóm thực hiện

| Thành viên | Vai trò |
|---|---|
| Phan Trường Giang | Backend, tích hợp AI, xác thực, cơ sở dữ liệu, kiểm thử backend |
| **[Họ tên – Phi Anh]** | Thiết kế UI/UX, lập trình giao diện Flutter |
| **[Họ tên – Mạnh]** | Kiểm thử ứng dụng |
| **[Họ tên – My]** | Thu thập, rà soát dữ liệu; hỗ trợ kiểm thử |

## English summary

**"What does the little one want to eat?"** is an Android app (Flutter) that suggests Vietnamese dishes from the user's mood. A FastAPI backend detects emotion with PhoBERT, asks Gemini to pick 10 dishes from a database, and a spin wheel chooses one. The user can then find nearby restaurants (map and directions) or cook at home (ingredient list and an estimated shopping cart from a mock grocery catalog). The app currently runs in guest mode; the backend already supports Supabase Auth tokens, spin history and dish browsing, but the app does not use them yet. The data and UI are in Vietnamese by design.

## Ghi chú bảo mật

Không commit `.env`, khóa API, token hay tệp mô hình. Chỉ `.env_sample` (giá trị trống) nằm trong repo.

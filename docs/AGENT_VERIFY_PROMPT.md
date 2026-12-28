# Prompt cho agent (Claude Code / Codex / Gemini CLI) — chạy ở thư mục gốc repo

Dán nguyên khối dưới đây. Agent chỉ đọc và sửa tài liệu, **không** sửa code ứng dụng.

```
Vai trò: kiểm tra và hoàn thiện tài liệu để đóng dự án "Thế bé thích ăn gì nào?" (Flutter + FastAPI + Supabase).
Quy tắc: không sửa mã nguồn trong backend/app hay frontend/lib; không in giá trị bí mật ra màn hình (chỉ báo "có/không" và đường dẫn tệp:số dòng); mọi kết luận phải dựa trên tệp thật trong repo; không đoán, không thấy thì ghi "KHÔNG TÌM THẤY".

Bước 1 — Đối chiếu README.md. Với MỖI chỗ có "[CẦN XÁC NHẬN ...]" trong README.md, tìm bằng chứng trong repo và sửa README cho đúng, rồi xóa marker:
 a. frontend/pubspec.yaml: có supabase_flutter không; phiên bản Flutter/Dart SDK (environment).
 b. Cây thư mục thật (ls 2 cấp): README có khớp không, sửa mục "Cấu trúc thư mục".
 c. backend/app/main.py: bảng có được tạo bằng Base.metadata.create_all khi khởi động không.
 d. backend/scripts/: tên script thật (import_dishes, warm_ingredients...), đường dẫn CSV món ăn thật; sửa lệnh trong README.
 e. backend/app/services/emotion_model.py + core/config.py: mô hình lấy từ Hugging Face (hf_hub_download, HF_MODEL_REPO, HF_TOKEN) hay đường dẫn cục bộ; đường dẫn cục bộ nếu có.
 f. backend/app/core/config.py và backend/.env_sample: liệt kê TẤT CẢ biến môi trường được đọc (os.getenv / Setting). So với bảng biến môi trường trong README: thêm thiếu, xóa thừa, đánh dấu bắt buộc/không bắt buộc theo việc có giá trị mặc định hay không. .env_sample phải chứa đủ biến và để giá trị trống.
 g. frontend: cách ứng dụng nhận SUPABASE_URL và anon/publishable key (dart-define, hằng số, .env); redirect URL OAuth (deep link trong AndroidManifest.xml, tham số redirectTo). Ghi vào README và nhắc cần khai báo cùng URL đó trong Supabase Dashboard → Authentication → URL Configuration.
 h. Backend đã deploy chưa (Dockerfile, render.yaml, Procfile, fly.toml, workflow CI); nếu không có thì giữ ghi chú "chạy trên máy phát triển".
 i. iOS: thư mục frontend/ios có tồn tại và cấu hình không; ghi rõ chỉ kiểm thử trên Android nếu không có bằng chứng khác.

Bước 2 — Đối chiếu docs/API.md với code: đọc backend/app/routers/*.py và schemas/*.py, so từng endpoint (phương thức, đường dẫn, yêu cầu đăng nhập, tên trường request/response). Bổ sung bảng trường thật vào docs/API.md; sửa chỗ nào sai.

Bước 3 — Quét bí mật:
 - git ls-files | grep -Ei '\.env$|\.pth$|ml_models|\.pem$|serviceAccount|google-services\.json' (báo cáo tệp nào đang được theo dõi; google-services.json chỉ là cảnh báo nếu có khóa).
 - git log --all --oneline -G"hf_[A-Za-z0-9]{20,}|AIza[0-9A-Za-z_-]{20,}|ntn_[A-Za-z0-9]{20,}|eyJ[A-Za-z0-9_-]{30,}\.[A-Za-z0-9_-]{20,}|postgres(ql)?://[^ ]+:[^ ]+@|service_role"
 - grep trong cây làm việc các mẫu tương tự (loại trừ .env_sample, venv, node_modules, build).
 - Kiểm tra .gitignore có .env, venv, *.pth, ml_models, build/, .dart_tool/, __pycache__/.
 Chỉ báo: tệp, commit, loại bí mật (KHÔNG in giá trị). Nếu có phát hiện, liệt kê khóa cần thu hồi.

Bước 4 — Chạy kiểm tra: cd backend && python -m pytest -q (báo số test pass/fail); pip check; flutter analyze (nếu có Flutter) — chỉ báo cáo, không sửa code.

Bước 5 — Kiểm tra repo: có LICENSE chưa (nếu chưa, đề xuất MIT nhưng nhắc cần xem lại giấy phép dữ liệu/mô hình); README link ảnh docs/images/architecture.png và flow.png có tồn tại không.

Đầu ra: (1) các tệp tài liệu đã sửa; (2) báo cáo ngắn dạng bảng: Mục | Kết quả | Bằng chứng (tệp:dòng) | Việc còn phải làm tay. Không tự commit.
```

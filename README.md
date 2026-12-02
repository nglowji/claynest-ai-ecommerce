# Nàng Gốm · ClayNest AI

Nền tảng thương mại điện tử bán đồ gốm, kết hợp storefront tiếng Việt, dashboard quản trị và trợ lý AI hỗ trợ khách hàng lẫn người vận hành. Backend commerce sử dụng **ASP.NET Core/.NET 10 theo Clean Architecture**; service **Python/FastAPI** phụ trách Gemini và RAG.

## Tính năng chính

- **Cửa hàng:** tìm kiếm/lọc sản phẩm, gallery, chất liệu/kích thước, giỏ hàng và đánh giá sau khi hoàn tất mua hàng.
- **Đơn hàng:** báo giá có thời hạn, checkout idempotent, theo dõi riêng tư, lịch sử mua và đặt lại theo giá/tồn kho hiện tại.
- **Quản trị:** catalog, biến thể/SKU, ảnh, tồn kho, xử lý đơn, danh sách khách hàng, báo cáo theo kỳ và xuất CSV.
- **Thanh toán:** COD và ZaloPay sandbox, QR trên trang thanh toán, xác minh callback và đối soát trạng thái nền.
- **Tài khoản:** cookie session, phân quyền Admin, xác minh email và đặt lại mật khẩu; mailbox local khi phát triển.
- **AI:** tư vấn sản phẩm từ catalog hiện tại; trợ lý quản trị dùng snapshot dữ liệu; RAG có duyệt nguồn, trích dẫn và thu hồi.

UI dùng VND và múi giờ nghiệp vụ `Asia/Ho_Chi_Minh`; thời điểm được xử lý/lưu UTC. Catalog khởi tạo gồm 30 sản phẩm do dự án xây dựng. Dữ liệu seed phục vụ phát triển không phải số liệu bán hàng thực tế.

## Công nghệ và kiến trúc

| Thành phần | Công nghệ |
|---|---|
| Commerce API | C#, .NET 10, ASP.NET Core Minimal APIs, Identity, EF Core, Npgsql |
| AI service | Python 3.13, FastAPI, Pydantic, SQLAlchemy Core, Alembic, HTTPX |
| Database / RAG | PostgreSQL 17, pgvector, Gemini REST API, embedding 768 chiều |
| Frontend | React 19, TypeScript, React Router, Vite, CSS/SVG, QRCode |
| Hạ tầng / kiểm thử | Docker Compose, Caddy, GitHub Actions, xUnit, pytest, Playwright |

```text
Browser / React -> Caddy (HTTPS) -> ASP.NET Core API -> PostgreSQL: commerce
                                         |
                                  scoped HMAC
                                         |
                                   FastAPI -> Gemini
                                         |
                                  PostgreSQL: ai / pgvector
```

Commerce là backend phân lớp theo module, cùng một service AI riêng. .NET giữ quyền quyết định giá, tồn kho, đơn hàng và thanh toán; LLM không được chạy SQL tùy ý hoặc ghi nghiệp vụ. Schema commerce/AI có owner và quyền runtime tách biệt. Checkout kết hợp transaction, advisory/ordered row locks và idempotency; ledger kho/audit bảo vệ lịch sử thay đổi.

```text
backend/src/ClayNest.Domain/           Entity, policy và invariant
backend/src/ClayNest.Application/      Use-case contracts theo module
backend/src/ClayNest.Infrastructure/   EF Core, Identity, gateway và services
backend/src/ClayNest.API/              HTTP endpoints và composition root
backend/tests/                        xUnit unit/integration tests
ai-service/app/                       AI advisor, RAG, private API
ai-service/migrations/                 Alembic schema AI
frontend/src/                         Storefront và dashboard
infra/                                PostgreSQL permissions, proxy, recovery
scripts/                              Configuration, CI, release và backup
.github/workflows/                    GitHub Actions
```

## Yêu cầu cài đặt

- Git; Docker Engine/Desktop đang chạy **Linux containers** và Docker Compose hỗ trợ `!override` (2.24.4+).
- Python **3.13** để chạy script vận hành; trên Windows có thể dùng `py -3.13` thay `python`.
- Node.js **22.12+** và npm để chạy frontend local; Node 24 được dùng trong production image.
- .NET 10 SDK chỉ cần khi phát triển/chạy .NET trực tiếp; luồng Docker bên dưới không cần SDK .NET hay Python dependency trên host.

Các lệnh chạy từ thư mục gốc. Trên PowerShell, dùng `npm.cmd` nếu execution policy chặn `npm.ps1`. Cần mạng để tải image/dependency; Gemini cần API key hợp lệ khi sử dụng AI.

## Chạy local

### 1. Clone và tạo cấu hình riêng

```sh
git clone https://github.com/nglowji/claynest-ai-ecommerce.git
cd claynest-ai-ecommerce
python scripts/configure.py
```

Script tạo `.env` và bổ sung giá trị còn thiếu, giữ nguyên cấu hình đã có và không in mật khẩu. Không cần `.env.example`. Mở `.env` bằng editor, đặt `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_DISPLAY_NAME` theo nhu cầu **trước bước bootstrap**. Mật khẩu mặc định được tạo ngẫu nhiên; không có mật khẩu Admin công khai.

### 2. Khởi tạo database, Admin và catalog

```sh
docker compose up -d --wait db
docker compose --profile app run --rm db-bootstrap
docker compose --profile app build api ai-service
docker compose --profile setup run --rm --no-deps auth-bootstrap --bootstrap-auth --seed-catalog
docker compose --profile app up -d --wait api ai-service
```

Bootstrap chạy EF migration, tạo Admin và seed catalog trước khi kiểm tra readiness API. AI container chạy Alembic migration trong môi trường development. Bootstrap không tự đổi mật khẩu của Admin đã tồn tại; chỉnh `.env` sau đó không phải thao tác reset mật khẩu. Tránh thêm `--refresh-catalog` khi đã chỉnh nội dung sản phẩm và không có ý định ghi lại nội dung seed.

### 3. Chạy frontend ở terminal riêng

```sh
cd frontend
npm ci
npm run dev
```

| Địa chỉ | Mục đích |
|---|---|
| http://127.0.0.1:5173 | Storefront |
| http://127.0.0.1:5173/login | Đăng nhập/đăng ký; Admin được đưa vào dashboard |
| http://127.0.0.1:5173/admin | Dashboard, yêu cầu quyền Admin |
| http://127.0.0.1:8000/health | Liveness commerce API |
| http://127.0.0.1:8000/ready | Readiness commerce API |
| http://127.0.0.1:8000/openapi/v1.json | OpenAPI JSON, chỉ Development; không phải Swagger UI |

Vite proxy `/api` và `/media` về `127.0.0.1:8000`. Dùng nhất quán origin `127.0.0.1:5173` để kiểm tra cookie/CSRF. Nếu đổi `COMMERCE_API_PORT`, đặt thêm `API_PROXY_TARGET` trong môi trường terminal trước khi chạy Vite, ví dụ PowerShell: `$env:API_PROXY_TARGET = "http://127.0.0.1:8002"`. Không đặt secret trong biến `VITE_*` vì có thể bị đưa vào browser bundle.

## Cấu hình tích hợp

| Biến trong `.env` | Cách sử dụng |
|---|---|
| `GEMINI_API_KEY`, `AI_GEMINI_MODEL` | Điền key ở backend; chọn model tài khoản hỗ trợ. Default hiện tại là `gemini-3.5-flash-lite`. |
| `AI_DAILY_TURN_LIMIT`, `AI_MAX_OUTPUT_TOKENS` | Giới hạn lượt/ngày và output AI trong development; không phải quota phân tán nhiều replica. |
| `AI_GATEWAY_SECRET`, `AI_TOOL_SECRET`, `AI_KNOWLEDGE_ADMIN_SECRET` | Script tự sinh để ký HMAC giữa service; không gửi cho frontend. |
| `ZALO_APP_ID`, `ZALO_KEY1`, `ZALO_KEY2`, `ZALO_API_ENDPOINT` | Credentials **sandbox**; key1 ký request, key2 xác thực callback. |
| `ZALO_CALLBACK_URL`, `ZALO_FRONTEND_URL` | Callback backend phải được provider truy cập; frontend URL local mặc định là `http://127.0.0.1:5173`. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_FROM` | SMTP khi có nhà cung cấp; nếu chưa có, development ghi email vào `.local/mail/*.eml`. |
| `ACCOUNT_FRONTEND_URL`, `ACCOUNT_REQUIRE_CONFIRMED_EMAIL` | URL link recovery và yêu cầu email đã xác minh; production bật xác minh. |

Sau khi đổi `.env`, chạy lại `docker compose --profile app up -d --wait api ai-service` để Compose áp dụng biến mới. Không có Gemini key thì chức năng AI chưa sử dụng được; không cần key để chạy nghiệp vụ cửa hàng. RAG cần thêm nguồn, index và duyệt trước khi truy xuất; không có bước tự train model từ toàn database. Callback ZaloPay qua `localhost` không thể được provider bên ngoài gọi trực tiếp; có thể đối soát bằng query, nhưng không coi đó là kiểm chứng callback public.

## Kiểm thử và CI

```sh
python -m unittest discover -s scripts/tests -v
python scripts/ci.py backend
python scripts/ci.py browser
cd frontend
npm run typecheck
npm run build
```

Backend runner chạy xUnit/pytest với `db-test`; browser runner build frontend và chạy Playwright theo từng suite, reset fixture riêng. Có thể chọn suite: `python scripts/ci.py browser --suite checkout.spec.ts` từ root. Không chạy đồng thời các runner dùng chung `db-test`. Fixture browser không cần Gemini/payment thật. GitHub Actions chạy backend, browser 3 shard và HTTPS release rehearsal; pipeline chưa tự deploy lên VPS.

## Diễn tập production local qua HTTPS

```sh
python scripts/rehearsal.py up
python scripts/release_smoke.py
```

Mở **https://localhost:8443**. Script dùng Compose project `nanggom-rehearsal`, tạo `.local/rehearsal.env`, migration, bootstrap Admin và seed catalog riêng. Credentials nằm trong file này. Local CA được lưu tại `.local/rehearsal-ca.crt`; script không thay system trust nên browser có thể cảnh báo certificate. Smoke test dùng CA để kiểm tra TLS/session, checkout/replay, private tracking, restock và runtime privileges. SMTP rehearsal chưa nối thật nên không dùng để kiểm chứng email delivery.

Dừng riêng rehearsal bằng `python scripts/rehearsal.py stop`. Volume được giữ lại; thao tác này không dừng môi trường development.

## Triển khai trên máy chủ / VPS

Cần máy chủ Linux chạy Docker Compose, tên miền trỏ DNS về máy chủ, cổng 80/443 và SMTP hoạt động. Từ checkout trên máy chủ:

```sh
python scripts/configure_release.py --domain shop.example.com
```

Mở **`.local/production.env`**, hoàn tất `SITE_DOMAIN`, `RELEASE_ADMIN_EMAIL`, `RELEASE_ADMIN_PASSWORD`, SMTP và Gemini nếu dùng AI. Dùng `SMTP_FROM` thuộc domain được nhà cung cấp cho phép; production yêu cầu email xác minh. Script tạo credentials riêng, không sao chép mật khẩu development; file đã tồn tại được giữ nguyên. Chọn `RELEASE_TAG` cho lần phát hành trước khi build.

```sh
docker compose --env-file .local/production.env -f compose.production.yml config --quiet
docker compose --env-file .local/production.env -f compose.production.yml build api ai-service web
docker compose --env-file .local/production.env -f compose.production.yml up -d --wait api ai-service web
```

Compose chạy migration, Admin bootstrap và runtime grants trước API. Caddy phục vụ frontend/API cùng origin và quản lý TLS tên miền. Chỉ web public 80/443; PostgreSQL/API/AI không publish host port. Production bootstrap mặc định **không seed catalog**: thêm sản phẩm qua dashboard hoặc chủ động seed ban đầu bằng service `bootstrap` với argument `--seed-catalog`. Không chạy seed activity/report cho dữ liệu cửa hàng thật.

Kiểm tra `https://<domain>/healthz`, đăng nhập Admin, tải ảnh, xác minh/reset email và thử quy trình đặt hàng trước khi mở cửa hàng. `compose.production.yml` hiện **chưa map biến ZaloPay**: nếu cần thanh toán, phải bổ sung Compose override với các khóa `ZaloPay__*` tương ứng development, secret từ cấu hình riêng và URL callback public. Gateway hiện giới hạn sandbox; không chỉ đổi endpoint để tuyên bố hỗ trợ merchant live. Chưa có public deployment được xác minh trong tài liệu này.

## Backup, khôi phục và vận hành

```sh
python scripts/backup.py
python scripts/restore_drill.py .local/backups/<backup-directory>
docker compose ps
docker compose logs --tail 100 api ai-service
docker compose --profile app stop api ai-service db
```

**Backup/restore script hiện chỉ nhắm development `docker-compose.yml`**, không tự nhắm production/rehearsal. Backup dừng writer tạm thời, lưu dump DB, ảnh, public assets, Data Protection keys, `.env` và checksum vào `.local/backups`; restore drill chỉ nạp vào DB disposable để đối chiếu dữ liệu/quyền, không phải restore in-place. Với production, cần backup riêng các volume `database`, `keys`, `images`, cấu hình riêng và certificate trước nâng cấp; kiểm chứng restore vào môi trường tách biệt. Không dùng bundle development như backup production.

Giữ Data Protection keys cùng database để token/session còn giải mã được sau phục hồi. Bundle/log/email chứa dữ liệu riêng tư: không upload Git và không chia sẻ nguyên nội dung. `docker compose down` giữ named volume; `down -v` xóa volume và mất dữ liệu. Thay mật khẩu `.env` không tự đổi tài khoản PostgreSQL trong volume cũ. Khi cập nhật production, backup trước, dùng release tag mới, migration qua service quyền riêng và chạy lại health/flow checks; rollback schema cần kế hoạch riêng, không chỉ đổi image tag.

## Xử lý lỗi thường gặp

| Triệu chứng | Kiểm tra |
|---|---|
| API chưa ready ở lần chạy đầu | Database healthy, `db-bootstrap` và `auth-bootstrap` đã hoàn tất; kiểm tra log migration. |
| Login/CSRF không hợp lệ | Dùng một origin nhất quán, Vite proxy đúng cổng, cookie mới sau đổi keys/password. |
| Port đã bị chiếm | Chỉnh port tương ứng; đổi API thì cập nhật `API_PROXY_TARGET`. |
| AI báo unavailable | Key/model/quota, outbound network, HMAC giữa service; RAG cần nguồn đã index/duyệt. |
| Email chưa đến inbox | Local dev đọc `.local/mail`; production kiểm tra SMTP/from/domain và frontend URL. |
| Lỗi quyền database sau thay secret | Credentials trong volume không tự cập nhật theo `.env`; không xóa volume để chữa lỗi nếu cần giữ dữ liệu. |
| Rehearsal thất bại | Đọc riêng `.local/rehearsal-error.log`; kiểm tra subnet/cổng trùng, không đăng log có secret. |

Repository giữ secrets, `.env*`, `.local/` và tài liệu Markdown riêng ngoài Git. README này được công bố riêng để hướng dẫn sử dụng; không chứa credentials mặc định hoặc API key.

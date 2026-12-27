# HỆ THỐNG QUẢN LÝ NHÀ HÀNG THỰC TẾ (RESTAURANT MANAGEMENT SYSTEM)

> **Học phần:** Nhập môn Công nghệ Phần mềm (IT3180) — Trường CNTT&TT, Đại học Bách khoa Hà Nội  
> **Tác giả:** Đào Trần Hoàng Hải — `202416190`  
> **Phương pháp phát triển:** Agile / Scrum (4 Sprint — 8 tuần)  
> **Mô hình kiến trúc:** Modular Monolith phân tầng (Controller – Service – Domain – Repository) + Event-Driven (WebSocket STOMP)  
> **Phiên bản phát hành hiện tại:** `v1.1.0` *(Pre-Demo Hardening Release trên nền Baseline `BL-05`)*

---

## 1. Tổng quan dự án & Quy trình phát triển

**Restaurant Management System (RMS)** là hệ thống phần mềm quản lý hoạt động nhà hàng, được phát triển theo mô hình dự án cá nhân, bao gồm toàn bộ quy trình kỹ nghệ phần mềm từ phân tích nghiệp vụ, đặc tả yêu cầu, thiết kế hệ thống, phát triển Backend/Frontend đến kiểm thử và triển khai.

Các hoạt động phát triển được tổ chức theo phương pháp **Agile / Scrum**, chia thành 4 Sprint trong 8 tuần, kết hợp quản lý cấu hình phần mềm (SCM) với 5 đường cơ sở cấu hình cứng.

**Phạm vi công việc thực hiện:**

- **Quản lý dự án & Yêu cầu:** Lập kế hoạch dự án (`PROJECT_MANAGEMENT_PLAN.md`), Product Backlog, SCM Plan, đặc tả SRS v1.0 (22 FR, 8 NFR, 6 UC, RTM).
- **Phân tích & Thiết kế:** Xây dựng SDD v1.0, 4 ADRs, thiết kế CSDL chuẩn hóa 3NF, ERD, DFD, Sequence Diagram và thiết kế giao diện Figma.
- **Backend:** Phát triển REST API, xác thực JWT/BCrypt, phân quyền RBAC, quản lý bàn với `@Version`, chuyển/gộp bàn ACID, xử lý đơn hàng, KDS, State Machine và WebSocket STOMP.
- **Frontend:** Xây dựng giao diện Sơ đồ bàn (`FloorMapPage`), Gọi món POS (`OrderPadPage`, `usePosCart`), Chuyển/Gộp bàn, KDS (`KdsBoardPage`) và kết nối WebSocket (`useStompClient`).
- **Thanh toán & Thống kê:** Triển khai VietQR động NAPAS 247 theo chuẩn EMVCo CRC16, in hóa đơn, lịch sử đơn hàng, thống kê doanh thu, Top 10 món và Audit Log.
- **Kiểm thử & DevOps:** Xây dựng bộ kiểm thử tự động, GitHub Actions CI, Docker Compose, báo cáo chất lượng và tài liệu bảo trì.

---

## 2. Kiến trúc Kỹ thuật & Điểm nhấn Công nghệ

Hệ thống tuân thủ các nguyên lý **SOLID**, **High Cohesion – Loose Coupling**, đồng thời hiện thực hóa 3 mẫu thiết kế (Design Patterns) trọng tâm:

- **State Pattern (`TableStateMachine`, `OrderItemStateMachine`):** Kiểm soát đồ thị chuyển trạng thái của bàn ăn (`AVAILABLE → OCCUPIED → WAITING_PAYMENT → CLEANING`) và món chế biến (`PENDING → COOKING → READY → SERVED / CANCELLED`), kết hợp phân quyền hủy món theo vai trò.
- **Strategy Pattern (`PaymentStrategy`):** Đóng gói thuật toán thanh toán tiền mặt (`CashPaymentStrategy`) và sinh mã VietQR động (`VietQRPaymentStrategy`) theo chuẩn EMVCo TLV + CRC-16/CCITT-FALSE (`0x1021`), đảm bảo nguyên lý Open-Closed (OCP).
- **Observer / Pub-Sub Pattern (`@TransactionalEventListener(AFTER_COMMIT)` + STOMP):** Phát sự kiện thời gian thực (`< 1s`) tới `/topic/tables`, `/topic/kds/orders`, `/topic/pos/notifications`, `/topic/menu/availability` chỉ sau khi giao dịch PostgreSQL commit thành công.

| Tầng công nghệ | Chi tiết giải pháp sử dụng |
| :--- | :--- |
| **Backend** | Java 17 bytecode, Spring Boot 3.3.5 (Web, Data JPA, Security + Stateless JWT HS256, WebSocket STOMP, Actuator), Flyway, SpringDoc OpenAPI 3 |
| **Frontend** | React 18.3, TypeScript 5.6, Vite 5.4, TailwindCSS 3.4, `@stomp/stompjs` (10s heartbeat + auto-reconnect resync), `qrcode.react` |
| **Database** | PostgreSQL 16 (chuẩn hóa 3NF gồm 10 bảng, kiểm soát 1 đơn `OPEN`/bàn qua transaction + `@Version` + chỉ mục `idx_orders_status_created_at`) |
| **QA & DevOps** | JUnit 5 + Mockito (61 tests, JaCoCo: **97.7% Line / 87.4% Branch** tầng Service; **100% / 100%** `domain.state`, `domain.payment`, `service.mapper`), Vitest (15 tests), GitHub Actions CI, Multi-stage Docker Compose |

---

## 3. Cấu trúc Kho Mã nguồn & Bộ Hồ sơ Kỹ nghệ Phần mềm

```text
restaurant-management-system/
├── .github/                              # Issue/PR Templates & CI Pipeline
├── backend/                              # Spring Boot 3.3 Backend + Flyway V1/V2
├── frontend/                             # React 18 + TypeScript + TailwindCSS
├── docs/
│   ├── 01-project-management/            # Kế hoạch QLDA, Product Backlog, SCM Plan
│   ├── 02-requirements/                  # SRS v1.0 (FR, NFR, UC, DFD, Sequence, FSM, ERD, RTM)
│   ├── 03-design/                        # SDD v1.0, 4 ADRs, DDL schema.sql, seed.sql, UI/UX
│   ├── 04-testing-qa/                    # STP v1.0, CFG, JaCoCo, 45 TCs, Maintenance Log
│   └── 05-presentations/                 # Báo cáo BTL, ảnh E2E và Defense Playbook
├── docker-compose.yml                    # Triển khai PostgreSQL + Backend + Frontend
├── .env.example                          # Mẫu biến môi trường
├── CHANGELOG.md                          # Lịch sử phát triển qua 5 Baseline
└── README.md
```

### Danh mục Hồ sơ Kỹ nghệ Phần mềm

- **Quản lý dự án & Cấu hình:** [PROJECT_MANAGEMENT_PLAN.md](docs/01-project-management/PROJECT_MANAGEMENT_PLAN.md) • [PRODUCT_BACKLOG.md](docs/01-project-management/PRODUCT_BACKLOG.md) • [SCM_PLAN.md](docs/01-project-management/SCM_PLAN.md)
- **Phân tích yêu cầu:** [SRS_v1.0.md](docs/02-requirements/SRS_v1.0.md)
- **Thiết kế hệ thống & Giao diện:** [SDD_v1.0.md](docs/03-design/SDD_v1.0.md) • [schema.sql](docs/03-design/schema.sql) • [UI_UX_EVALUATION.md](docs/03-design/UI_UX_EVALUATION.md)
- **Kiểm thử & Bảo trì:** [STP_v1.0.md](docs/04-testing-qa/STP_v1.0.md) • [MAINTENANCE_LOG.md](docs/04-testing-qa/MAINTENANCE_LOG.md)
- **Báo cáo & Vấn đáp:** [Bao_cao_BTL_IT3180_Final.docx](docs/05-presentations/Bao_cao_BTL_IT3180_Final.docx) • [DEFENSE_PLAYBOOK_QNA.md](docs/05-presentations/DEFENSE_PLAYBOOK_QNA.md)

---

## 4. Hướng dẫn Khởi chạy & Kiểm thử

### 4.1. Khởi chạy bằng Docker Compose

```bash
# 1. Sao chép và cấu hình biến môi trường
cp .env.example .env

# 2. Build và khởi chạy toàn bộ hệ thống
docker compose -p rms up -d --build --wait

# 3. Kiểm tra trạng thái các dịch vụ
docker compose -p rms ps
```

**Các dịch vụ sau khi khởi chạy:**

- **Web Application (POS / KDS / Admin):** `http://localhost:3000`
- **Backend API / Swagger UI:** `http://localhost:8080/swagger-ui.html`

### 4.2. Tài khoản dữ liệu mẫu (`V2__seed_data.sql`)

| Vai trò | Tên đăng nhập | Mật khẩu | Màn hình mặc định |
| :--- | :---: | :---: | :--- |
| **Quản trị viên (`ADMIN`)** | `admin` | `admin123` | `/admin/menu` & `/admin/dashboard` |
| **Thu ngân / Phục vụ (`STAFF`)** | `staff1` / `staff2` | `staff123` | `/pos/tables` & `/pos/orders/:tableId` |
| **Nhân viên Bếp (`KITCHEN`)** | `kitchen1` / `kitchen2` | `kitchen123` | `/kds` |

### 4.3. Chạy kiểm thử

**Backend (JUnit 5 + JaCoCo):**

```bash
cd backend
./mvnw verify
```

**Frontend (Vitest):**

```bash
cd frontend
npm install
npm test
```

Báo cáo JaCoCo được tạo tại `backend/target/site/jacoco/`.

---

**Tác giả:** Đào Trần Hoàng Hải  
**MSSV:** `202416190`  
**Repository:** [restaurant-management-system](https://github.com/daotranhoanghai/restaurant-management-system)  
**Phiên bản:** `v1.1.0`

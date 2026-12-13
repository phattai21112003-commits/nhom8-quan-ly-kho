# Hệ thống Quản lý Kho (Spring Boot)

Ứng dụng web quản lý kho hàng được xây dựng cho học phần **Phát triển ứng dụng với J2EE** (Trường Đại học Công nghệ TP.HCM - HUTECH), sử dụng **Java Spring Boot, Thymeleaf, Spring Data JPA (Hibernate)**; hỗ trợ chạy cục bộ với **H2 Database** và triển khai trực tuyến bằng **Docker** trên **Render** kết nối **Neon PostgreSQL**.

- **Ứng dụng trực tuyến (Demo):** https://nhom8-quan-ly-kho.onrender.com  
  *(Lưu ý: Hệ thống sử dụng gói miễn phí của Render nên lần truy cập đầu tiên sau thời gian nghỉ có thể mất khoảng 50–100 giây để khởi động lại máy chủ).*

---

## Thông tin nhóm thực hiện (Nhóm 8)
- **Giảng viên hướng dẫn:** Trịnh Đồng Thạch Trúc

| MSSV | Họ và tên | Lớp |
|---|---|---|
| 2410060170 | Bùi Phú Quốc | 24TXTHE1 |
| 2410060282 | Phạm Hồng Thái | 24TXTHG1 |
| 2410060287 | Lục Văn Thắng | 24TXTHG1 |
| 2410060310 | Nguyễn Hữu Phát Tài | 24TXTHG1 |

---

## Công nghệ sử dụng
- **Backend:** Java 17+ (khuyến nghị JDK 21), Spring Boot 3.3.5, Spring MVC, Spring Data JPA (Hibernate), Bean Validation
- **Frontend:** Thymeleaf, Bootstrap 5 (CDN)
- **Cơ sở dữ liệu:** H2 Database (môi trường cục bộ - chế độ file), PostgreSQL trên Neon Cloud (môi trường triển khai `prod`)
- **Triển khai:** Docker (multi-stage build), Render Web Service

## Chức năng chính
- **Trang tổng quan:** Thống kê số mặt hàng, tổng số lượng tồn, tổng giá trị tồn kho, cảnh báo mặt hàng sắp hết và 5 giao dịch gần nhất.
- **Quản lý danh mục & nhà cung cấp:** Thêm, sửa, xóa; chặn xóa khi còn sản phẩm tham chiếu.
- **Quản lý sản phẩm:** Thêm, sửa, xóa, tìm kiếm theo mã hoặc tên; kiểm tra trùng mã sản phẩm và không cho xóa sản phẩm đã phát sinh giao dịch.
- **Nhập kho & Xuất kho:** Tự động cập nhật tồn kho và ghi nhận lịch sử trong cùng một giao dịch (`@Transactional`), chặn xuất vượt tồn kho hiện có.
- **Lịch sử giao dịch:** Tra cứu toàn bộ phiếu nhập/xuất theo thời gian mới nhất và lọc theo loại giao dịch.

---

## Yêu cầu môi trường
- **Chạy cục bộ:** JDK 17 trở lên (khuyến nghị JDK 21), Maven 3.9+ hoặc IDE hỗ trợ Spring Boot (IntelliJ IDEA / VS Code).
- **Chạy bằng Docker:** Docker Desktop hoặc Docker Engine.

---

## Hướng dẫn cài đặt và chạy chương trình

### Cách 1: Chạy cục bộ với H2 Database (Mặc định)
1. Tải mã nguồn về máy:
   ```bash
   git clone [https://github.com/phattai21112003-commits/nhom8-quan-ly-kho.git](https://github.com/phattai21112003-commits/nhom8-quan-ly-kho.git)
   cd nhom8-quan-ly-kho
   ```
2. Khởi chạy ứng dụng theo một trong hai cách:
   - **Bằng IntelliJ IDEA / VS Code:** Mở thư mục dự án (chứa tệp `pom.xml`), chờ Maven tải thư viện, sau đó chạy lớp `WarehouseApplication`.
   - **Bằng Terminal:**
     ```bash
     mvn spring-boot:run
     ```
3. Mở trình duyệt tại: `http://localhost:8080` *(dữ liệu mẫu gồm 3 danh mục, 2 nhà cung cấp, 5 sản phẩm và 3 phiếu giao dịch sẽ tự động nạp ở lần chạy đầu tiên)*.

**Quản trị CSDL H2 cục bộ:**
- Dữ liệu được lưu bền vững tại thư mục `./data/warehouse`.
- Truy cập giao diện H2 Console tại: `http://localhost:8080/h2-console`
  - **JDBC URL:** `jdbc:h2:file:./data/warehouse`
  - **Username:** `sa`
  - **Password:** *(để trống)*
- Muốn khôi phục lại dữ liệu mẫu ban đầu: dừng ứng dụng, xóa thư mục `data/` rồi chạy lại.

### Cách 2: Chạy bằng Docker với PostgreSQL (Môi trường Production)
Ứng dụng sử dụng Spring Profile `prod` (`application-prod.properties`) và đọc thông số kết nối từ biến môi trường:

```bash
docker build -t nhom8-quan-ly-kho .
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e DB_URL="jdbc:postgresql://<host-neon>/neondb?sslmode=require" \
  -e DB_USERNAME="<db_username>" \
  -e DB_PASSWORD="<db_password>" \
  nhom8-quan-ly-kho
```

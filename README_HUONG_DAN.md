# Hướng dẫn mở đồ án MilkTeaHouse trên máy giảng viên

## 1. Tạo database bằng SQL Server Management Studio (SSMS)

1. Mở SSMS và kết nối **Database Engine** bằng tên server/instance của máy đang sử dụng, Windows Authentication.
2. Chọn **File > Open > File** (Ctrl+O), mở `database/MilkTeaShopMVC_schema.sql`.
3. Không bôi đen một đoạn riêng. Nhấn **Execute (F5)** để chạy toàn bộ file. Tài khoản kết nối phải có quyền tạo database/bảng.
4. Khi chạy thành công, bảng kết quả sẽ có 16 bảng, 3 danh mục, 8 sản phẩm và 4 topping. Nhấp chuột phải **Databases > Refresh**, mở **MilkTeaShopMVC > Tables**.

Script dùng cú pháp T-SQL phổ thông hướng tới SQL Server 2012 trở lên (bao gồm SQL Server 2016, 2017, 2019, 2022 và 2025).
Không bắt buộc SQL Server 2025 hoặc mức tương thích 170, không có đường dẫn MDF/LDF của máy khác. Không cần Attach hoặc Restore từ file BAK.

**Nếu database MilkTeaShopMVC đã có bảng:** script sẽ báo và dừng để tránh ghi đè dữ liệu, kể cả database được tạo dở từ script lỗi. Không xóa database có dữ liệu.
Hãy sao lưu trước, rồi dùng database trống có tên MilkTeaShopMVC. Nếu chọn tạo một database tên khác để giữ bản cũ, sửa toàn bộ tên MilkTeaShopMVC trong script và Initial Catalog trong Web.config cho trùng nhau.

## 2. Mở website

- Giải nén toàn bộ ZIP, giữ nguyên cấu trúc thư mục.
- Mở `MilkTeaShopMVC.sln` bằng Visual Studio 2022/2026 với workload ASP.NET and web development, .NET Framework 4.8 Developer Pack và IIS Express.
- Nếu tải từ GitHub và chưa có `MilkTeaShopMVC/Web.config`, hãy sao chép `MilkTeaShopMVC/Web.config.example` thành `MilkTeaShopMVC/Web.config` trước.
- Mở `MilkTeaShopMVC/Web.config` ở gốc project (không phải Views/Web.config), tìm connection string `MilkTeaDb`.
- Sửa **chỉ Data Source** theo đúng Server name đã kết nối thành công trong SSMS:
  - Instance mặc định trên máy cục bộ: `localhost` hoặc `.`
  - SQL Server Express: `.\SQLEXPRESS` (nếu đúng tên instance)
  - Instance khác: `TENMAY\TENINSTANCE` (thay bằng thông tin thực tế)
- Ví dụ Windows Authentication trên instance cục bộ mặc định:

```xml
<add name="MilkTeaDb" connectionString="Data Source=localhost;Initial Catalog=MilkTeaShopMVC;Integrated Security=True;MultipleActiveResultSets=True;TrustServerCertificate=True" providerName="System.Data.SqlClient" />
```

- Nếu dùng SQL Server Authentication, cần cấu hình tài khoản SQL có quyền trên database thay vì Integrated Security; không chia sẻ mật khẩu thật.
- Restore NuGet Packages nếu cần, Rebuild Solution, đặt MilkTeaShopMVC làm Startup Project, nhấn Ctrl+F5.

## 3. Dữ liệu demo

- Dữ liệu mẫu lấy từ lớp MilkTeaInitializer trong source: 3 danh mục, 8 sản phẩm, 4 topping. Có bổ sung đường dẫn ảnh tương ứng có sẵn trong source.
- Quản trị: /Admin/Login
- Email: `admin@milktea.local`
- Mật khẩu: `Demo@12345` (đã hash bằng cách tương thích với PasswordHelper trong project)
- Chỉ dùng admin demo trên localhost/học tập; không deploy công khai với mật khẩu demo.
- Có thể đăng ký tài khoản khách hàng mới để thử đặt hàng. Đơn hàng, khách, giao dịch và khuyến mãi bắt đầu trống; script gốc không chứa dữ liệu thật.

## 4. Kiểm tra nhanh trong SSMS

```sql
USE MilkTeaShopMVC;
GO
SELECT @@SERVERNAME AS ServerName, SERVERPROPERTY('ProductVersion') AS Version;
SELECT name, compatibility_level FROM sys.databases WHERE name = N'MilkTeaShopMVC';
SELECT name FROM sys.tables WHERE is_ms_shipped = 0 ORDER BY name;
SELECT Id, Name, Price FROM dbo.Products ORDER BY Id;
```

Lưu ý: EF trong source đã tắt database initializer, nên phải chạy script SQL trước khi mở web.
Phiên bản chuyển đổi đã được đối chiếu tĩnh với schema gốc và source. Chưa chạy thử F5 trên SQL Server hoặc build bằng Visual Studio vì môi trường chỉnh sửa không có các công cụ Windows đó. Phiên bản SQL Server thực tế của giảng viên chưa được cung cấp.

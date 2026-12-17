# Database MilkTeaShopMVC

Mở `MilkTeaShopMVC_schema.sql` trong SSMS và nhấn F5 trên toàn bộ file.
Script tự tạo database bằng thư mục DATA mặc định, 16 bảng, 12 chỉ mục, 11 khóa ngoại, các giá trị mặc định và ràng buộc gốc.
Các tùy chọn vật lý và thiết lập riêng của SQL Server 2025 đã được bỏ; server dùng giá trị mặc định của mình.
Bản này kèm dữ liệu demo (3 danh mục, 8 sản phẩm, 4 topping, 1 quản trị thử nghiệm), không có dữ liệu khách hàng/đơn hàng thật.
Database đã có bảng sẽ được giữ nguyên, script báo lỗi và dừng. Dùng database mới/trống, không xóa dữ liệu chưa sao lưu.
Chỉnh `Data Source` trong `MilkTeaShopMVC/Web.config` đúng server trong SSMS trước khi mở web.
Chi tiết xem [README_HUONG_DAN.md](../README_HUONG_DAN.md).

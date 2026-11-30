# Bài Tập Cá Nhân: Xây Dựng Website Cửa Hàng Phim (ASP.NET Core MVC)

- **Sinh viên thực hiện:** Nguyễn Bảo Hân
- **MSSV:** 31241020124
- **Website demo (Somee):** http://uehptudw31241020124.somee.com

## 1. Mục tiêu website
Xây dựng ứng dụng web quản lý và bán vé/phim trực tuyến theo mô hình MVC, hỗ trợ người dùng tra cứu danh mục phim theo thể loại, đặt mua phim và quản trị dữ liệu phim/thể loại trên cơ sở dữ liệu SQL Server.

## 2. Công nghệ sử dụng
- **Backend:** ASP.NET Core MVC (.NET 10), Entity Framework Core
- **Frontend:** Razor Views, HTML5, CSS3, Bootstrap 5
- **Cơ sở dữ liệu:** Microsoft SQL Server (Somee Hosting)
- **Công cụ phát triển:** Visual Studio Code, Git / GitHub

## 3. Chức năng chính
- Hiển thị danh sách phim kèm poster, thông tin chi tiết, giá bán và xếp hạng.
- Tìm kiếm phim theo tên và lọc danh sách phim theo thể loại (`Genres`).
- Thêm, xem chi tiết, chỉnh sửa và xóa thông tin phim (`CRUD Movies`) và thể loại (`CRUD Genres`).
- Quản lý giỏ hàng / đặt mua phim và lưu trữ hóa đơn vào cơ sở dữ liệu.

## 4. Cấu trúc thư mục
```text
ASP-CORE/
├── README.md                                  # Tài liệu hướng dẫn dự án
├── SourceCode/                                # Mã nguồn ASP.NET Core MVC
│   ├── Controllers/                           # Các controller xử lý nghiệp vụ
│   ├── Models/                                # Các lớp thực thể và ViewModel
│   ├── Views/                                 # Giao diện Razor Views
│   ├── Data/                                  # DbContext cấu hình kết nối CSDL
│   ├── Migrations/                            # Lịch sử khởi tạo bảng CSDL
│   ├── wwwroot/                               # Tài nguyên tĩnh (CSS, JS, images)
│   ├── appsettings.example.json               # Tệp cấu hình chuỗi kết nối mẫu
│   └── 31241020124_NguyenBaoHan.csproj        # Tệp cấu hình dự án .NET
└── Report/                                    # Báo cáo và minh chứng thực hành
    ├── BaiTap_CaNhan_ASP_CORE_LMS.docx        # File báo cáo nộp LMS
    └── images/                                # Ảnh chụp màn hình kết quả thực hiện
```

## 5. Cách cấu hình cơ sở dữ liệu
1. Sao chép tệp `SourceCode/appsettings.example.json` thành `SourceCode/appsettings.json`.
2. Cập nhật chuỗi kết nối `"DefaultConnection"` trong `appsettings.json` theo thông tin SQL Server của bạn (`Server`, `Database`, `User Id`, `Password`).
3. Mở Terminal tại thư mục `SourceCode` và cập nhật cấu trúc bảng vào CSDL:
   ```bash
   dotnet ef database update
   ```

## 6. Cách khôi phục package và chạy ứng dụng
Mở Terminal tại thư mục `ASP-CORE/SourceCode` và chạy lần lượt các lệnh sau:
```bash
dotnet restore
dotnet build
dotnet run --launch-profile https
```
Sau khi chạy thành công, mở trình duyệt và truy cập địa chỉ hiển thị trên Terminal (ví dụ: `https://localhost:7134`).

# 🛒 ECommerce1 - ASP.NET Core Backend API

Hệ thống Backend Web API cho nền tảng Thương mại điện tử Bán lẻ (E-Commerce), được phát triển trên nền tảng **.NET 8 ASP.NET Core**.

## Công nghệ
- ASP.NET Core Web API
- Entity Framework Core + Microsoft SQL Server
- JWT, Google OAuth
- Stripe, VNPay, Ahamove
- MailKit / SMTP

## Khởi chạy
1. Cài .NET 8 SDK và SQL Server.
2. Sao chép `ECommerce1/.env.example` thành `ECommerce1/.env`.
3. Cập nhật các biến cấu hình trong `.env`.
4. Chạy migration và ứng dụng:

```bash
cd ECommerce1
dotnet restore
dotnet ef database update
dotnet run
```

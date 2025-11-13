# News Reader App

## 📌 Mô tả
News Reader App là một ứng dụng Flutter đơn giản cho phép bạn **xem tin tức thời gian thực** từ [NewsAPI.org](https://newsapi.org/).  
Ứng dụng hiển thị danh sách bài viết, hình ảnh, tiêu đề và nguồn, kèm màn hình chi tiết bài viết.

**Mục tiêu:**  
- Làm quen với **REST API** trong Flutter  
- Sử dụng **http package**, **FutureBuilder**  
- Xử lý loading và lỗi mạng  
- Tạo trải nghiệm người dùng mượt mà, responsive  

---

## 🛠️ Tính năng
- Lấy danh sách tin tức từ API  
- Hiển thị tiêu đề, nguồn và hình ảnh thumbnail  
- Mở màn hình chi tiết bài viết  
- Loading indicator khi đang tải dữ liệu  
- Hiển thị thông báo lỗi nếu mạng bị lỗi hoặc API không phản hồi  

---

## ⚙️ Yêu cầu
- Flutter SDK >= 3.9  
- Dart >= 3.1  
- Kết nối Internet  

---

## 📦 Cài đặt & chạy

1. Clone project về máy:

```bash
git clone <link-repo-cua-ban>
cd news_reader
Cài thư viện:

bash
Sao chép mã
flutter pub get
Thêm API Key của bạn từ NewsAPI.org vào file lib/main.dart:

dart
Sao chép mã
final String apiKey = 'YOUR_API_KEY_HERE';
Chạy app trên thiết bị mong muốn:

bash
Sao chép mã
flutter run
Chọn Chrome để chạy Web

Hoặc chọn Android/iOS nếu muốn chạy trên điện thoại

Hoặc Windows để chạy desktop app

🧩 Công nghệ & Package sử dụng
Flutter: framework chính

http: gọi REST API

FutureBuilder: hiển thị dữ liệu bất đồng bộ

Material Widgets: AppBar, Card, ListTile, ElevatedButton
# Image 
  in lib/asset
  
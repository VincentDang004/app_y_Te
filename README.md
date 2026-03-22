# flutter_application_1

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Hướng dẫn chạy & dùng tính năng nhắc lịch tái khám

- Cài dependencies:

```bash
flutter pub get
```

- Trên Android: không cần cấu hình thêm với mục đích phát triển, nhưng để đảm bảo thông báo hoạt động tốt, kiểm tra `AndroidManifest.xml` có quyền và icon mặc định (`@mipmap/ic_launcher`).

- Chạy app (Android):

```bash
flutter run -d <device-id>
```

- Cách dùng tính năng nhắc tái khám:
	- Vào `Lịch khám định kỳ` (mục Lịch khám trong app).
	- Nhấn nút `+` để thêm lịch khám; chọn loại, nhập lý do, triệu chứng, chọn ngày khám.
	- Khi lưu lịch, ứng dụng sẽ tự lên lịch thông báo local: mặc định sẽ gửi nhắc 24 giờ trước ngày khám (nếu đã quá hạn thì gửi gần nhất).

- Ghi chú:
	- Phụ thuộc vào thiết bị/emulator — trên iOS cần cấu hình quyền thông báo; trên Android thông báo sẽ hiển thị bằng `flutter_local_notifications`.

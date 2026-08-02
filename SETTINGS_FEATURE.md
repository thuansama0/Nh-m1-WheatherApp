# Tóm tắt Chức năng Cài đặt (Mục 4)

Tính năng **User Settings / Preferences** (Cài đặt hệ thống) đã được hoàn thiện và tích hợp vào ứng dụng dựa theo kiến trúc MVVM, đảm bảo đáp ứng đầy đủ các yêu cầu (CRUD cho cài đặt):

## 🌟 Các chức năng đã thực hiện

1. **Đơn vị đo nhiệt độ (Temperature Unit)**:
   - Cho phép người dùng chuyển đổi giữa độ **Celsius (°C)** và **Fahrenheit (°F)**.
2. **Giao diện ứng dụng (Theme)**:
   - Cho phép chọn chế độ giao diện: **Sáng (Light)**, **Tối (Dark)**, hoặc tự động theo **Hệ thống (System)**.
3. **Ngôn ngữ (Language)**:
   - Hỗ trợ thay đổi ngôn ngữ hiển thị: **Tiếng Việt** và **English**.
4. **Tần suất cập nhật (Update Frequency)**:
   - Cung cấp thanh trượt (slider) để tuỳ chỉnh thời gian tự động cập nhật dữ liệu thời tiết (từ 15 phút đến 120 phút).
5. **Khôi phục mặc định (Reset to Default)**:
   - Cho phép người dùng đưa toàn bộ cấu hình về trạng thái mặc định ban đầu chỉ với một thao tác.
6. **Lưu trữ cục bộ**:
   - Mọi thay đổi đều được lưu lại và tự động tải lên ở lần khởi động ứng dụng tiếp theo thông qua `SharedPreferences`.

---

## 📂 Danh sách các File liên quan

Dưới đây là các file cấu thành nên tính năng Cài đặt theo chuẩn cấu trúc của dự án:

### 1. Tầng Model (Data Shape)
- **[user_settings.dart](lib/shared/models/user_settings.dart)**
  > Định nghĩa cấu trúc dữ liệu `UserSettings` cùng với các Enums như `TemperatureUnit`, `AppTheme`. Cung cấp phương thức mặc định (`defaultSettings`) và logic chuyển đổi sang JSON (`toJson`, `fromJson`).

### 2. Tầng Repository (Data Access)
- **[settings_repository.dart](lib/shared/repositories/settings_repository.dart)**
  > Đóng vai trò giao tiếp với bộ nhớ máy (`SharedPreferences`). Chứa logic đọc (`getSettings`) và ghi (`saveSettings`) dữ liệu, đảm bảo nguyên lý Single Source of Truth cho phần cài đặt.

### 3. Tầng ViewModel (State Management & Logic)
- **[settings_viewmodel.dart](lib/features/settings/presentation/viewmodels/settings_viewmodel.dart)**
  > Mở rộng từ `ChangeNotifier`. Giao tiếp với `SettingsRepository` để nạp dữ liệu. Xử lý các nghiệp vụ cập nhật từng cài đặt (theme, ngôn ngữ, tần suất...) và thông báo cho UI (`notifyListeners`) khi có thay đổi.

### 4. Tầng View (UI)
- **[settings_view.dart](lib/features/settings/presentation/views/settings_view.dart)**
  > Giao diện hiển thị trực quan cho người dùng. Dùng `ListenableBuilder` để lắng nghe từ `SettingsViewModel`. Chứa các UI Component như Radio Buttons (cho đơn vị), Dropdowns (cho theme và ngôn ngữ) và Slider (cho tần suất cập nhật).

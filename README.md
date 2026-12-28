# Flutter MVVM Riverpod Starter

A lightweight Flutter starter template implementing **MVVM architecture** with **Riverpod state management** and **Supabase backend**. Perfect for indie hackers and solo developers looking to quickly bootstrap their projects.

This project was inspired by the [Flutter App Architecture Guide](https://docs.flutter.dev/app-architecture/guide) and the [Starter Architecture for Flutter & Firebase](https://github.com/bizz84/starter_architecture_flutter_firebase).

## 🎯 Features

- **MVVM Architecture**: Clean separation of concerns
- **Riverpod State Management**: Efficient and type-safe state management solution
- **Supabase Backend**: Ready-to-use backend infrastructure
- **Dark/Light Theme**: Built-in theme support
- **Localization**: Multi-language support
- **Authentication**: Email & Social login ready
- **Routing**: Declarative routing with go_router
- **In-App Purchases**: RevenueCat integration for subscriptions and purchases

## 📚 Libraries & Tools

| Category             | Library                | Purpose                      |
|----------------------|------------------------|------------------------------|
| **State Management** |
|                      | `flutter_riverpod`     | Reactive state management    |
|                      | `riverpod_annotation`  | Code generation for Riverpod |
| **Backend & Auth**   |
|                      | `supabase_flutter`     | Backend as a service         |
|                      | `google_sign_in`       | Google authentication        |
|                      | `sign_in_with_apple`   | Apple authentication         |
| **Navigation**       |
|                      | `go_router`            | Declarative routing          |
| **Storage**          |
|                      | `shared_preferences`   | Local key-value storage      |
|                      | `sqflite`              | Local database               |
| **Network**          |
|                      | `dio`                  | HTTP client                  |
|                      | `connectivity_plus`    | Network connectivity         |
| **UI/UX**            |
|                      | `google_fonts`         | Custom fonts                 |
|                      | `flutter_svg`          | SVG rendering                |
|                      | `shimmer`              | Loading animations           |
|                      | `lottie`               | Animation files              |
| **Utilities**        |
|                      | `easy_localization`    | Internationalization         |
|                      | `envied`               | Environment variables        |
|                      | `uuid`                 | Unique identifiers           |
| **Analytics**        |
|                      | `firebase_analytics`   | Usage tracking               |
|                      | `firebase_crashlytics` | Crash reporting              |
| **Monetization**     |
|                      | `in_app_purchase`      | In-app purchases             |
|                      | `purchases_flutter`    | RevenueCat integration       |

## 🏗 Project Structure

```
lib/
├── constants/         # App constants and configurations
├── environment/       # Environment variables and config files
├── extensions/        # Extension methods and helpers
├── features/          # Feature modules
│   ├── common/
│   ├── authentication/
│   ├── hero_list/
│   ├── main/
│   ├── onboarding/
│   ├── profile/
│   ├── premium/
├── routing/           # Route configurations
├── theme/             # Theme configurations
└── utils/             # Utility functions
```

## 🚀 Hướng dẫn mở và chạy dự án

Nếu chỉ muốn xem giao diện, anh chị có thể xem [ảnh chụp màn hình](#giao-dien) mà không cần cài Flutter.

### 1. Tải và mở mã nguồn

Để chạy ứng dụng, chuẩn bị Flutter từ 3.47.0 với Dart từ 3.13.0 đến dưới 4.0 theo [pubspec.lock](pubspec.lock). Dùng Android Studio để tạo máy ảo Android hoặc kết nối điện thoại đã bật gỡ lỗi USB. Để chạy iOS, cần macOS và Xcode.

**Dùng Git:** Mở Terminal hoặc PowerShell và chạy:

```sh
git clone https://github.com/Hinhsonhen/flutter_mvvm_riverpod.git
cd flutter_mvvm_riverpod
```

**Không dùng Git:** [Tải bản ZIP](https://github.com/Hinhsonhen/flutter_mvvm_riverpod/archive/refs/heads/main.zip), giải nén rồi mở thư mục chứa trực tiếp `pubspec.yaml`.

Trong VS Code, chọn **File → Open Folder**. Trong Android Studio, chọn **File → Open**. Chọn thư mục chứa `pubspec.yaml`, không chọn riêng `android` hoặc `lib`. Mở terminal trong IDE và chạy:

```sh
flutter doctor
flutter pub get
```

### 2. Cấu hình Supabase

Ứng dụng khởi tạo Supabase ngay khi mở. Trong tệp `.env` ở thư mục gốc, điền URL dự án vào `SUPABASE_URL` và khóa công khai dành cho ứng dụng vào `SUPABASE_ANON_KEY`. Giữ nguyên các dòng Google và RevenueCat nếu chưa dùng.

> Git đang theo dõi tệp `.env`. Không đẩy cấu hình cá nhân lên kho công khai và không dùng khóa `service_role` trong ứng dụng.

### 3. Tạo mã và chạy ứng dụng

```sh
dart run easy_localization:generate -f keys -o locale_keys.g.dart --source-dir assets/translations
dart run build_runner build --delete-conflicting-outputs
flutter devices
flutter run
```

Nếu có nhiều thiết bị, dùng `flutter run -d <device_id>` với ID từ `flutter devices`. Sau khi sửa `.env`, chạy lại lệnh `build_runner` rồi khởi động lại ứng dụng.

### Đổi tên ứng dụng (không bắt buộc)

- **Mã định danh:** Thay `com.example.myapp` bằng mã của bạn trong lệnh `dart run change_app_package_name:main com.example.myapp`.
- **Android:** Sửa `android:label` trong [AndroidManifest.xml](android/app/src/main/AndroidManifest.xml).
- **iOS:** Sửa `CFBundleDisplayName` và `CFBundleName` trong [Info.plist](ios/Runner/Info.plist).

<a id="giao-dien"></a>
## 📱 Giao diện

| Light Hero                                | Light Profile                                   | Dark Hero                               | Dark Profile                                  |
|-------------------------------------------|-------------------------------------------------|-----------------------------------------|-----------------------------------------------|
| ![Hero Light](/screenshots/HeroLight.png) | ![Profile Light](/screenshots/ProfileLight.png) | ![Hero Dark](/screenshots/HeroDark.png) | ![Profile Dark](/screenshots/ProfileDark.png) |

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

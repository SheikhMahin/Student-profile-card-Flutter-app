# Student Profile Card App

A simple single-screen Flutter app built with `flutter_screenutil`, `shimmer`, `Card`, `CircleAvatar`, custom `Dialog`, and a custom `SnackBar`.

## Features

- **Shimmer loading** — a 3-second shimmer placeholder shown when the app starts.
- **Student Profile Card** — shows Name, Student ID, Department, and a `CircleAvatar`.
- **"New" badge** — small red badge on the avatar.
- **View Details button** — opens a custom `Dialog` with Name, ID, and Department.
- **Mark Present button** — shows a custom success `SnackBar`.
- Fully responsive via `flutter_screenutil`.

## Project Structure

```
student_profile_app/
├── pubspec.yaml
└── lib/
    ├── main.dart                  # App entry point, ScreenUtilInit setup
    └── student_profile_screen.dart # The single Student Profile Screen
```

## Getting Started

1. Make sure Flutter is installed: https://docs.flutter.dev/get-started/install
2. Clone this repo and move into the folder:
   ```bash
   git clone <your-repo-url>
   cd student_profile_app
   ```
3. Get dependencies:
   ```bash
   flutter pub get
   ```
4. Run the app:
   ```bash
   flutter run
   ```

## Dependencies

```yaml
flutter_screenutil: ^5.9.3
shimmer: ^3.0.0
```

## Notes

- The app contains only **one screen**: `StudentProfileScreen`.
- Student data (name, ID, department) is static/hardcoded as per the assignment.
- No backend or state management package is used — `setState` is enough for this scope.

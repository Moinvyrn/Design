# Design: Flutter UI Sandbox

A scratch Flutter project for trying out UI designs. Most of it is a set of screens for a fitness app concept called "FITWAY": onboarding, login, sign-up, a dashboard and an account page.

![Flutter](.github/badges/flutter.svg)
![Dart](.github/badges/dart.svg)
![Platform](.github/badges/platform-android-ios.svg)
![License](.github/badges/license-mit.svg)

> Design practice only. There is no backend, authentication or real data; buttons navigate between static screens.

## What's in it

- **Onboarding/login screen** (`pages/auth/login.dart`): full-screen background image with a `PageView` of taglines that auto-advances every 10 seconds using a `Timer` and `PageController`.
- **Login and sign-up forms** (`login_page.dart`, `sign_up.dart`): reusable text field and button widgets plus Google/Apple sign-in buttons (visual only).
- **Dashboard** (`pages/dashboard/dashboard.dart`): image cards for training plan, meal plan, supplement plan and progress tracking that open a detail screen, and a frosted notification pop-up.
- **Bottom navigation shell** (`main_page.dart`): Home, Progress, Shop and Menu tabs; only the first tab has real content, and the shell is not yet wired into the login flow.
- **Account page** with profile header and settings list (placeholder user).
- **Frosted-glass effects**: a `BackdropFilter` blur demo (`sample_page.dart`) and a "glossy" notification card using the [glossy](https://pub.dev/packages/glossy) package.

## Tech stack

Flutter, Dart, google_fonts, glossy.

## Project structure

The Flutter project lives in `design_sample/`.

```
design_sample/lib/
├── main.dart                 # app entry, sets the theme and home screen
├── globals/theme.dart        # light colour scheme
├── assets/                   # background images, Google/Apple logos
├── pages/
│   ├── sample_page.dart      # blur (BackdropFilter) experiment
│   ├── shop_page.dart        # card grid variant of the dashboard
│   ├── auth/                 # onboarding, login, sign-up
│   └── dashboard/            # bottom-nav shell, dashboard, detail, account
└── widgets/                  # buttons, text field, glossy notification card
```

## Getting started

```bash
git clone https://github.com/Moinvyrn/Design.git
cd Design/design_sample
flutter pub get
flutter run
```

`main.dart` currently opens the blur experiment (`SamplePage`). To see the FITWAY screens, change `home:` in `lib/main.dart` to `const Login()`.

## About

Built by Mueen Aly, a mobile developer working with Flutter, Swift and Kotlin.
Portfolio: https://portfolio.mwien.com · GitHub: https://github.com/Moinvyrn

## License

[MIT](LICENSE)

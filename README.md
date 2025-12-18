# ChemSuggest 🧪

[![Flutter](https://img.shields.io/badge/Flutter-3.9.2+-02569B?logo=flutter)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.9.2+-0175C2?logo=dart)](https://dart.dev/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](https://flutter.dev/)

A modern, feature-rich Flutter application designed to help users learn and explore chemistry through an interactive interface. ChemSuggest provides comprehensive chemical information, educational quizzes, and a beautiful user experience with support for light and dark themes.

> **Your Chemistry Companion** - Learn, explore, and test your chemistry knowledge with an intuitive and engaging mobile experience.

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#️-tech-stack)
- [Dependencies](#-dependencies)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Key Features Explained](#-key-features-explained)
- [Testing](#-testing)
- [Supported Platforms](#-supported-platforms)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)
- [Acknowledgments](#-acknowledgments)

## 📸 Screenshots

> **Note**: Add screenshots of your app here to showcase the UI and features.

<!-- 
Add screenshots like this:
![Home Screen](screenshots/home.png)
![Chemical Details](screenshots/chemical-details.png)
![Quiz Screen](screenshots/quiz.png)
![Settings](screenshots/settings.png)
-->

## ✨ Features

### 🏠 Home Screen
- **Welcome Card**: Personalized greeting and quick access
- **Quick Stats**: Visual statistics grid showing your progress
- **Categories Section**: Browse chemical categories easily
- **Quick Actions**: Fast navigation to quizzes and chemical browser
- **Did You Know**: Fun chemistry facts and trivia

### 🧬 Chemical Database
- **Comprehensive Information**: Detailed data on hundreds of chemicals
- **Categorized Browsing**: Organized by categories and subcategories
- **Chemical Details**: 
  - Chemical formulas and names
  - Physical properties (melting point, boiling point, density)
  - Toxicity levels
  - Discovery information
  - Common uses and applications
  - Advantages and disadvantages
- **Search Functionality**: Find chemicals quickly

### 📝 Interactive Quizzes
- **Multiple Categories**: 
  - Acids
  - Bases
  - Salts
  - Organic Compounds
  - Elements
  - Inorganic Compounds
  - Biochemical Compounds
- **Question Types**: Multiple choice questions with explanations
- **Results Tracking**: View your quiz performance and scores
- **Educational Explanations**: Learn from detailed answer explanations

### ⚙️ Settings
- **Theme Customization**: 
  - Light mode
  - Dark mode
  - System default
- **Privacy Policy**: Access to privacy information
- **About Section**: App information and version details
- **Data Management**: Clear app data option

### 🎨 User Experience
- **Modern UI**: Material Design 3 with beautiful gradients
- **Smooth Navigation**: Bottom navigation bar with intuitive icons
- **Onboarding**: Welcome screen for new users
- **Splash Screen**: Professional app launch experience
- **Responsive Design**: Optimized for various screen sizes

## 🛠️ Tech Stack

- **Framework**: Flutter 3.9.2+
- **Language**: Dart
- **State Management**: Provider
- **Local Storage**: SharedPreferences
- **Architecture**: Clean Architecture with separation of concerns
- **UI**: Material Design 3

## 📦 Dependencies

### Main Dependencies
- `flutter`: SDK
- `provider: ^6.1.5+1` - State management
- `shared_preferences: ^2.5.3` - Local data persistence
- `cupertino_icons: ^1.0.8` - iOS-style icons

### Dev Dependencies
- `flutter_test`: Testing framework
- `flutter_lints: ^5.0.0` - Linting rules

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:
- [Flutter SDK](https://flutter.dev/docs/get-started/install) (3.9.2 or higher)
- [Dart SDK](https://dart.dev/get-dart) (comes with Flutter)
- Android Studio / Xcode (for mobile development)
- VS Code or Android Studio (recommended IDEs)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/chemisfest-client-project.git
   cd chemisfest-client-project
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### Building for Production

#### Android
```bash
flutter build apk --release
# or for app bundle
flutter build appbundle --release
```

#### iOS
```bash
flutter build ios --release
```

#### Web
```bash
flutter build web --release
```

#### Windows
```bash
flutter build windows --release
```

#### macOS
```bash
flutter build macos --release
```

#### Linux
```bash
flutter build linux --release
```

## 📁 Project Structure

```
lib/
├── config/
│   ├── routes/          # App routing configuration
│   └── theme/           # Theme configuration
├── core/
│   └── utils/           # Utility functions
├── data/
│   ├── constants/       # Static data (chemicals, quizzes)
│   └── models/          # Data models
└── presentation/
    ├── navigation/      # Navigation components
    ├── providers/       # State providers
    ├── screens/         # App screens
    │   ├── chemicals/   # Chemical-related screens
    │   ├── home/        # Home screen
    │   ├── onboarding/  # Onboarding screen
    │   ├── quiz/        # Quiz screens
    │   ├── settings/    # Settings screens
    │   └── splash/      # Splash screen
    └── widgets/         # Reusable widgets
```

## 🎯 Key Features Explained

### State Management
The app uses the Provider pattern for state management, making it easy to manage app-wide state like theme preferences.

### Data Models
- `QuestionModel`: Quiz question structure
- `QuizCategoryModel`: Quiz category organization
- `QuizResultModel`: Quiz results tracking
- `ThemeModeModel`: Theme preference management
- `ChemicalModel`: Chemical information structure

### Theme System
The app supports three theme modes:
- **Light Mode**: Bright, clean interface
- **Dark Mode**: Modern dark theme (default)
- **System Mode**: Follows device theme

## 🧪 Testing

Run tests with:
```bash
flutter test
```

## 📱 Supported Platforms

- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- Material Design for UI inspiration
- Chemistry community for educational content

## 📞 Support

If you have any questions or need help, please open an issue on GitHub.

---

Made with ❤️ using Flutter

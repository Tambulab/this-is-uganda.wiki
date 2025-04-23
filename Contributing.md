---

# 🤝 Contributing to [This is Uganda]

Welcome! We're excited that you're interested in contributing to our **React Native** project. This guide will help you get started, understand the project structure, and follow the correct workflow to make contributions smooth and efficient.

---

## 🧰 Prerequisites

Make sure you have the following installed:

- Node.js (v18+ recommended)
- React Native CLI (`npm install -g react-native-cli`)
- Xcode (macOS) or Android Studio
- Git

---

## 🚀 Getting Started

1. **Fork the repository**  
   Click the "Fork" button on the top-right of the repo.

2. **Clone your fork**
   ```bash
   git clone https://github.com/your-username/your-forked-repo.git
   cd your-forked-repo
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Run the project**
   - Android:
     ```bash
     npx react-native run-android
     ```
   - iOS (macOS only):
     ```bash
     npx pod-install
     npx react-native run-ios
     ```

---

## 📁 Project Structure

```
├── android/             # Native Android code
├── ios/                 # Native iOS code
├── src/
│   ├── components/      # Reusable components
│   ├── screens/         # App screens
│   ├── navigation/      # Navigation setup
│   └── redux/ or state/ # State management (optional)
├── App.tsx              # Entry point
└── package.json
```

---

## 🧑‍💻 How to Contribute

### 🪄 Step 1: Create a Branch

Name your branch clearly:
```bash
git checkout -b feature/add-login-screen
```

### 🧹 Step 2: Code Style and Linting

- Follow our ESLint and Prettier setup.
- Run the linter before pushing:
  ```bash
  npm run lint
  ```

### 🧪 Step 3: Test Your Changes

Make sure your changes:
- Work on both Android and iOS
- Don’t break existing functionality
- Include relevant unit tests (if applicable)

### 📝 Step 4: Commit Your Changes

Use meaningful commit messages:
```bash
git commit -m "feat: add login screen UI with form validation"
```

### 🔄 Step 5: Push and Create a Pull Request

```bash
git push origin feature/add-login-screen
```

Then go to GitHub and open a **Pull Request** from your branch to the `main` branch of the original repo.

---

## ✅ Pull Request Checklist

- [ ] My code follows the project’s style guidelines
- [ ] I’ve tested on both iOS and Android
- [ ] I’ve added/updated necessary documentation
- [ ] I’ve squashed my commits into a logical sequence

---

## 👋 Need Help?

Feel free to open a GitHub Issue or reach out to a maintainer. We're here to help!

Happy coding 💻🎉

---

# Module 1: Foundation & Environment Setup

> **Duration**: 5-7 hours | **Week**: 1

---

## 🎯 Module Overview

Welcome to your React Native journey! In this module, you'll set up your development environment, understand the React Native architecture, and create your first mobile application. By the end, you'll have a fully configured development setup and a solid understanding of how React Native works.

### Learning Objectives

By the end of this module, you will be able to:

- ✅ Explain how React Native works and when to use it
- ✅ Set up a complete React Native development environment
- ✅ Create and run applications on iOS and Android
- ✅ Use developer tools effectively for debugging
- ✅ Understand the project structure and configuration files

### Prerequisites Check

Before starting, ensure you have:

- ✅ Solid understanding of JavaScript (ES6+)
- ✅ Experience with React.js (hooks, components, JSX)
- ✅ A Mac (for iOS development) or Windows/Linux (Android only)
- ✅ At least 8GB RAM and 20GB free disk space

---

## 📚 Lesson 1: Introduction to React Native

### 1.1 What is React Native?

React Native is a **JavaScript framework** for building native mobile applications. Created by Meta (Facebook) in 2015, it allows developers to use React to build applications that run on both iOS and Android.

#### Key Concepts:

**Native vs Hybrid vs Cross-Platform**

- **Native**: Built with platform-specific languages (Swift/Objective-C for iOS, Kotlin/Java for Android)
  - ✅ Best performance
  - ❌ Maintain separate codebases
- **Hybrid** (Cordova, Ionic): Web apps wrapped in a native container
  - ✅ Web technologies
  - ❌ Poor performance, not truly native
- **Cross-Platform** (React Native, Flutter): Single codebase, native rendering
  - ✅ Shared codebase (70-90%)
  - ✅ True native components
  - ⚠️ Slight performance overhead

**How React Native Works**

```
JavaScript Code (Your React Components)
         ↓
    JavaScript Bridge
         ↓
   Native Modules (iOS/Android)
         ↓
    Native UI Components
```

React Native uses a **bridge** to communicate between JavaScript and native code:

1. You write React components in JavaScript
2. React Native translates your components to native equivalents
3. Native modules render actual platform-specific UI components

**Example**: When you write `<View>`, React Native renders:

- `UIView` on iOS
- `android.view.View` on Android

#### New Architecture (2024+)

React Native is moving to a new architecture that includes:

- **JSI (JavaScript Interface)**: Direct communication between JS and native (no bridge)
- **Fabric**: New rendering system
- **TurboModules**: Faster native module loading

Don't worry about these details yet - Expo handles most of this for you!

### 1.2 React Native vs Other Technologies

| Feature        | React Native             | Flutter         | Native (Swift/Kotlin) |
| -------------- | ------------------------ | --------------- | --------------------- |
| Language       | JavaScript/TypeScript    | Dart            | Swift/Kotlin          |
| Code Reuse     | 70-90%                   | 90%+            | 0% (separate apps)    |
| Performance    | Near-native              | Near-native     | Best                  |
| Learning Curve | Easy (if you know React) | Moderate        | Steep                 |
| Community      | Huge (React ecosystem)   | Growing         | Platform-specific     |
| UI Components  | Native                   | Custom-rendered | Native                |
| Hot Reload     | ✅ Yes                   | ✅ Yes          | Limited               |

### 1.3 When to Use React Native

**✅ Great for:**

- Business apps (e.g., e-commerce, social media, productivity)
- MVP and startup apps
- Apps with complex UI but standard interactions
- Teams with React/JavaScript expertise
- Apps needing rapid iteration

**❌ Not ideal for:**

- Extremely performance-critical apps (3D games, video editing)
- Apps requiring cutting-edge platform features immediately
- Simple apps (consider web or PWA)

### 1.4 Expo vs Bare React Native

**Expo** is a framework built on top of React Native that provides:

- Pre-configured build toolchain
- Access to many native APIs without native code
- Over-the-air updates
- Easy deployment with EAS (Expo Application Services)

**Comparison:**

| Feature        | Expo                         | Bare React Native               |
| -------------- | ---------------------------- | ------------------------------- |
| Setup          | Easy (`npx create-expo-app`) | Complex (requires native setup) |
| Native Modules | Pre-built modules only       | Any native module               |
| Development    | Faster, simpler              | More control                    |
| Build          | EAS Build (cloud)            | Local builds                    |
| Updates        | OTA updates built-in         | Manual setup                    |
| Best for       | Most apps, rapid development | Apps needing custom native code |

**We'll use Expo** because:

- Faster development and learning
- Covers 95% of use cases
- Easy to "eject" to bare React Native if needed
- Better developer experience

---

## 🛠️ Lesson 2: Development Environment Setup

### 2.1 Prerequisites Installation

#### Step 1: Install Node.js

React Native requires **Node.js 18+**.

**Mac:**

```bash
# Using Homebrew (recommended)
brew install node

# Verify installation
node --version  # Should be v18 or higher
npm --version
```

**Windows:**

1. Download from [nodejs.org](https://nodejs.org/)
2. Run installer (choose LTS version)
3. Verify in Command Prompt:

```bash
node --version
npm --version
```

**Linux (Ubuntu/Debian):**

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

#### Step 2: Install Git

**Mac:**

```bash
brew install git
```

**Windows:**
Download from [git-scm.com](https://git-scm.com/)

**Linux:**

```bash
sudo apt-get install git
```

#### Step 3: Install a Code Editor

**Visual Studio Code** (recommended):

- Download from [code.visualstudio.com](https://code.visualstudio.com/)

**Essential VS Code Extensions:**

1. **ES7+ React/Redux/React-Native snippets** - Code snippets
2. **React Native Tools** - Debugging and IntelliSense
3. **Prettier** - Code formatting
4. **ESLint** - Linting
5. **Expo Tools** - Expo integration

Install extensions:

```bash
code --install-extension dsznajder.es7-react-js-snippets
code --install-extension msjsdiag.vscode-react-native
code --install-extension esbenp.prettier-vscode
code --install-extension dbaeumer.vscode-eslint
code --install-extension expo.vscode-expo-tools
```

### 2.2 Install Expo CLI

```bash
# Install Expo CLI globally
npm install -g expo-cli

# Or use npx (no global install needed)
npx expo --version
```

### 2.3 Setting Up iOS Development (Mac Only)

#### Install Xcode

1. Open **App Store**
2. Search for **Xcode** (14.0+)
3. Click **Install** (this will take a while - it's ~15GB)

After installation:

```bash
# Install Command Line Tools
sudo xcode-select --install

# Accept license
sudo xcodebuild -license accept
```

#### Install iOS Simulator

1. Open **Xcode**
2. Go to **Xcode > Preferences > Components**
3. Download **iOS Simulators** (at least one version)

#### Install Watchman (recommended)

Watchman watches files for changes:

```bash
brew install watchman
```

### 2.4 Setting Up Android Development

#### Install Android Studio

1. Download from [developer.android.com/studio](https://developer.android.com/studio)
2. Run the installer
3. During installation, ensure these components are selected:
   - Android SDK
   - Android SDK Platform
   - Android Virtual Device (AVD)

#### Configure Android SDK

1. Open **Android Studio**
2. Click **More Actions** > **SDK Manager**
3. In **SDK Platforms**, select:
   - Android 13.0 (Tiramisu) - API Level 33
   - Android 12.0 (S) - API Level 31
4. In **SDK Tools**, select:
   - Android SDK Build-Tools
   - Android Emulator
   - Android SDK Platform-Tools
   - Intel x86 Emulator Accelerator (HAXM) [Intel processors]

#### Set Environment Variables

**Mac/Linux** - Add to `~/.zshrc` or `~/.bash_profile`:

```bash
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
```

Apply changes:

```bash
source ~/.zshrc  # or ~/.bash_profile
```

**Windows** - Set System Environment Variables:

1. Open **System Properties** > **Environment Variables**
2. Add new **System Variable**:
   - Variable name: `ANDROID_HOME`
   - Variable value: `C:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk`
3. Edit **Path** variable, add:
   - `%ANDROID_HOME%\platform-tools`
   - `%ANDROID_HOME%\emulator`
   - `%ANDROID_HOME%\tools`
   - `%ANDROID_HOME%\tools\bin`

#### Create Android Virtual Device (AVD)

1. Open **Android Studio**
2. Click **More Actions** > **Virtual Device Manager**
3. Click **Create Device**
4. Select a device (e.g., **Pixel 5**)
5. Download and select a system image (e.g., **Tiramisu - API 33**)
6. Click **Finish**

Test the emulator:

```bash
# List available emulators
emulator -list-avds

# Start an emulator
emulator -avd Pixel_5_API_33
```

### 2.5 Install Expo Go App

While developing, you can test on physical devices using **Expo Go**:

**iOS:**

1. Open **App Store**
2. Search for **Expo Go**
3. Install

**Android:**

1. Open **Google Play Store**
2. Search for **Expo Go**
3. Install

---

## 🚀 Lesson 3: Creating Your First React Native App

### 3.1 Create a New Expo Project

```bash
# Create a new project
npx create-expo-app@latest my-first-app

# Or
npx create-expo-app@latest my-first-app --template expo-template-blank-typescript

# Navigate to project directory
cd my-first-app
```

You'll be prompted to choose a template. For now, select:

- **blank** (bare minimum, TypeScript recommended)

### 3.2 Understanding Project Structure

```
my-first-app/
├── .expo/                  # Expo configuration (auto-generated)
├── assets/                 # Images, fonts, etc.
│   ├── adaptive-icon.png
│   ├── favicon.png
│   ├── icon.png
│   └── splash.png
├── node_modules/          # Dependencies
├── .gitignore            # Git ignore rules
├── App.tsx               # Main app component (entry point)
├── app.json              # Expo app configuration
├── babel.config.js       # Babel configuration
├── package.json          # NPM dependencies and scripts
└── tsconfig.json         # TypeScript configuration
```

#### Key Files Explained:

**`app.json`** - Expo app configuration:

```json
{
  "expo": {
    "name": "my-first-app",
    "slug": "my-first-app",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.yourcompany.myfirstapp"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      },
      "package": "com.yourcompany.myfirstapp"
    }
  }
}
```

**`package.json`** - Dependencies and scripts:

```json
{
  "name": "my-first-app",
  "version": "1.0.0",
  "main": "expo-router/entry",
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web"
  },
  "dependencies": {
    "expo": "~50.0.0",
    "react": "18.2.0",
    "react-native": "0.73.0"
  },
  "devDependencies": {
    "@babel/core": "^7.20.0",
    "@types/react": "~18.2.14",
    "typescript": "^5.1.3"
  }
}
```

**`App.tsx`** - Main component:

```typescript
import { StatusBar } from 'expo-status-bar';
import { StyleSheet, Text, View } from 'react-native';

export default function App() {
  return (
    <View style={styles.container}>
      <Text>Open up App.tsx to start working on your app!</Text>
      <StatusBar style="auto" />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
});
```

### 3.3 Running Your App

#### Start Development Server

```bash
npm start
# or
expo start
```

This will start **Metro Bundler** and show a QR code in the terminal.

#### Run on iOS Simulator (Mac only)

```bash
# Press 'i' in the terminal
# or
npm run ios
```

#### Run on Android Emulator

```bash
# Start Android emulator first, then press 'a' in terminal
# or
npm run android
```

#### Run on Physical Device

1. Open **Expo Go** app on your phone
2. Scan the QR code from the terminal
3. App will load on your device

**Note**: Your phone and computer must be on the same Wi-Fi network.

### 3.4 Making Your First Changes

Let's modify `App.tsx`:

```typescript
import { StatusBar } from 'expo-status-bar';
import { StyleSheet, Text, View, Button, Alert } from 'react-native';

export default function App() {
  const handlePress = () => {
    Alert.alert('Hello!', 'Welcome to React Native! 🎉');
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>My First React Native App</Text>
      <Text style={styles.subtitle}>Built with Expo</Text>
      <Button title="Press Me!" onPress={handlePress} />
      <StatusBar style="auto" />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f0f0',
    alignItems: 'center',
    justifyContent: 'center',
    padding: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    marginBottom: 10,
    color: '#333',
  },
  subtitle: {
    fontSize: 18,
    color: '#666',
    marginBottom: 20,
  },
});
```

**Save the file** and watch the app automatically reload! This is **Fast Refresh** in action.

---

## 🔧 Lesson 4: Developer Tools & Debugging

### 4.1 Expo Developer Tools

When you run `expo start`, you get access to:

**In Terminal:**

- Press **`r`** - Reload app
- Press **`m`** - Toggle menu
- Press **`j`** - Open debugger
- Press **`c`** - Clear cache and restart

**In Browser** (Metro Bundler UI):

- View logs
- Open on device/simulator
- Toggle performance monitor
- View connection status

### 4.2 React Native Debugger

#### Install React Native Debugger

**Mac:**

```bash
brew install --cask react-native-debugger
```

**Windows/Linux:**
Download from [GitHub releases](https://github.com/jhen0409/react-native-debugger/releases)

#### Using the Debugger

1. Start your app
2. Open **React Native Debugger**
3. In your app, shake device or press `Cmd+D` (iOS) / `Cmd+M` (Android)
4. Select **"Debug Remote JS"**

Features:

- **Console**: View `console.log()` output
- **Network**: Inspect API requests
- **Redux DevTools**: Debug state (if using Redux)
- **React DevTools**: Inspect component tree

### 4.3 Debug Menu

**On iOS Simulator:**

- Press `Cmd + D`

**On Android Emulator:**

- Press `Cmd + M` (Mac) or `Ctrl + M` (Windows/Linux)

**On Physical Device:**

- Shake the device

**Debug Menu Options:**

- **Reload** - Refresh the app
- **Debug** - Open debugger
- **Enable Fast Refresh** - Auto-reload on save
- **Enable Performance Monitor** - Show FPS
- **Toggle Inspector** - Inspect element layout
- **Show/Hide Element Inspector** - Tap to inspect elements

### 4.4 Console Logging

```typescript
// Basic logging
console.log("Hello from React Native");

// Log objects
const user = { name: "John", age: 30 };
console.log("User:", user);

// Different log levels
console.warn("This is a warning");
console.error("This is an error");

// Grouping logs
console.group("User Details");
console.log("Name:", user.name);
console.log("Age:", user.age);
console.groupEnd();
```

### 4.5 Element Inspector

Enable element inspector from debug menu, then tap any element to see:

- Component name
- Style properties
- Layout dimensions
- Component hierarchy

---

## 🎯 Hands-on Project 1.1: "Hello World Plus"

### Objective

Create a personalized greeting app with your name, profile picture, and interactive elements.

### Requirements

1. Display your name in a large, styled text
2. Show a brief bio or tagline
3. Display an image (can be a placeholder)
4. Add a button that shows an alert with a fun fact
5. Style everything nicely

### Starter Code

```typescript
import { StatusBar } from 'expo-status-bar';
import { StyleSheet, Text, View, Image, Button, Alert } from 'react-native';

export default function App() {
  const showFunFact = () => {
    Alert.alert(
      'Fun Fact!',
      'React Native is used by Facebook, Instagram, Discord, and many more!'
    );
  };

  return (
    <View style={styles.container}>
      <Image
        source={{ uri: 'https://via.placeholder.com/150' }}
        style={styles.profileImage}
      />
      <Text style={styles.name}>Your Name Here</Text>
      <Text style={styles.bio}>
        React Native Developer in Training 🚀
      </Text>
      <Button title="Show Fun Fact" onPress={showFunFact} />
      <StatusBar style="auto" />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
    padding: 20,
  },
  profileImage: {
    width: 150,
    height: 150,
    borderRadius: 75,
    marginBottom: 20,
  },
  name: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#333',
    marginBottom: 10,
  },
  bio: {
    fontSize: 18,
    color: '#666',
    textAlign: 'center',
    marginBottom: 30,
  },
});
```

### Challenge Extensions

- Add multiple buttons for different facts
- Use a local image from assets folder
- Add icons (you'll need to install expo-icons)
- Experiment with different colors and fonts

---

## 🎯 Hands-on Project 1.2: "DevTools Explorer"

### Objective

Practice using all the developer tools you've learned.

### Tasks

1. **Console Logging**
   - Add console.log statements in different parts of your component
   - Use console.group to organize logs
   - Log component lifecycle events

2. **Debugging**
   - Open React Native Debugger
   - Set breakpoints in your code
   - Inspect variables

3. **Element Inspector**
   - Enable element inspector
   - Tap different elements
   - Note their styles and dimensions

4. **Performance Monitor**
   - Enable performance monitor
   - Watch FPS while interacting with your app
   - Note any performance issues

### Sample Code

```typescript
import { useEffect, useState } from 'react';
import { StyleSheet, Text, View, Button, ScrollView } from 'react-native';

export default function App() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.group('Component Lifecycle');
    console.log('Component mounted');
    console.groupEnd();

    return () => {
      console.log('Component will unmount');
    };
  }, []);

  useEffect(() => {
    console.log('Count updated:', count);
  }, [count]);

  const handleIncrement = () => {
    console.log('Incrementing count from', count, 'to', count + 1);
    setCount(prev => prev + 1);
  };

  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.title}>DevTools Explorer</Text>

      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Counter: {count}</Text>
        <Button title="Increment" onPress={handleIncrement} />
      </View>

      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Practice Tasks:</Text>
        <Text style={styles.task}>✓ Open React Native Debugger</Text>
        <Text style={styles.task}>✓ Check console logs</Text>
        <Text style={styles.task}>✓ Use element inspector</Text>
        <Text style={styles.task}>✓ Enable performance monitor</Text>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flexGrow: 1,
    backgroundColor: '#f5f5f5',
    padding: 20,
    paddingTop: 60,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    marginBottom: 30,
    textAlign: 'center',
  },
  section: {
    backgroundColor: '#fff',
    padding: 20,
    borderRadius: 10,
    marginBottom: 20,
  },
  sectionTitle: {
    fontSize: 20,
    fontWeight: '600',
    marginBottom: 15,
  },
  task: {
    fontSize: 16,
    color: '#666',
    marginBottom: 8,
  },
});
```

---

## 📝 Module 1 Summary

### What You've Learned

- ✅ How React Native works and when to use it
- ✅ Set up complete development environment for iOS and Android
- ✅ Created and run your first React Native app
- ✅ Used Expo CLI and Metro Bundler
- ✅ Practiced with developer tools and debugging
- ✅ Understood project structure and configuration

### Key Takeaways

1. **React Native** renders native components, not web views
2. **Expo** simplifies development with pre-configured tools
3. **Fast Refresh** enables instant feedback during development
4. **Debug menu** and **React Native Debugger** are essential tools
5. **Metro Bundler** is the JavaScript bundler for React Native

### Common Issues & Solutions

**Issue: Metro bundler won't start**

```bash
# Clear cache and restart
expo start -c
```

**Issue: App won't load on device**

- Ensure phone and computer are on same Wi-Fi
- Check firewall settings
- Try toggling "Tunnel" mode in Expo DevTools

**Issue: Android emulator is slow**

- Allocate more RAM in AVD settings
- Enable hardware acceleration
- Use a physical device instead

**Issue: iOS simulator not opening**

```bash
# Ensure Xcode command line tools are installed
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
```

---

## ✅ Module 1 Checklist

Before moving to Module 2, ensure you can:

- [ ] Explain how React Native differs from React Web
- [ ] Start an iOS simulator or Android emulator
- [ ] Create a new Expo project
- [ ] Run an app on simulator/emulator and physical device
- [ ] Use Fast Refresh to see changes instantly
- [ ] Access and use the debug menu
- [ ] View console logs in React Native Debugger
- [ ] Use element inspector to debug layouts
- [ ] Modify `app.json` configuration
- [ ] Import and use React Native components

---

## 🎓 Additional Practice

### Exercises

1. Create a "Business Card" app with your contact information
2. Build a "Random Quote Generator" that shows different quotes on button press
3. Make a "Color Picker" that changes background color with buttons

### Resources

- [Expo Documentation](https://docs.expo.dev/)
- [React Native Basics](https://reactnative.dev/docs/getting-started)
- [VS Code for React Native](https://code.visualstudio.com/docs/nodejs/reactjs-tutorial)
- [Debugging Guide](https://reactnative.dev/docs/debugging)

### Video Tutorials

- [Expo Setup](https://www.youtube.com/watch?v=0-S5a0eXPoc) - Official Expo tutorial
- [React Native Crash Course](https://www.youtube.com/watch?v=Hf4MJH0jDb4) - Traversy Media
- [Development Workflow](https://www.youtube.com/watch?v=FmiIZpsDRd8) - Expo Channel

---

## 🚀 Ready for Module 2?

Once you're comfortable with:

- Creating and running apps
- Using developer tools
- Understanding the project structure

**You're ready to dive into Core Components & React Native Fundamentals!**

---

## 📌 Quick Reference

### Essential Commands

```bash
# Create new Expo app
npx create-expo-app my-app

# Start development server
expo start

# Run on iOS
expo start --ios

# Run on Android
expo start --android

# Clear cache
expo start -c

# Check Expo version
expo --version
```

### Debug Shortcuts

- **iOS Simulator**: `Cmd + D` - Open debug menu
- **Android Emulator**: `Cmd + M` / `Ctrl + M` - Open debug menu
- **Reload**: `Cmd + R` (iOS) / `RR` (Android)
- **Element Inspector**: Enable from debug menu, then tap elements

---

**Next Module Preview**: In Module 2, we'll explore all the core React Native components like View, Text, Image, FlatList, TextInput, and more. You'll build a contact list app and master handling user input!

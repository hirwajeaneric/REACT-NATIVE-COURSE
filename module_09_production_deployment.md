# Module 9: Production & Deployment

> **Duration**: 6-8 hours | **Week**: 8-9

---

## 🎯 Module Overview

You've built your app - now it's time to ship it! This module covers everything you need to know about preparing your app for production, building release versions, and deploying to the App Store and Google Play Store.

### Learning Objectives

By the end of this module, you will be able to:

- ✅ Prepare app for production release
- ✅ Configure app icons and splash screens
- ✅ Build release versions for iOS and Android
- ✅ Sign your app for distribution
- ✅ Deploy to App Store (iOS)
- ✅ Deploy to Google Play Store (Android)
- ✅ Set up over-the-air (OTA) updates with EAS
- ✅ Monitor app performance in production

---

## 📚 Lesson 1: Pre-Release Checklist

### 1.1 App Configuration

**app.json / app.config.js:**

```json
{
  "expo": {
    "name": "My Awesome App",
    "slug": "my-awesome-app",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "automatic",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "updates": {
      "fallbackToCacheTimeout": 0
    },
    "assetBundlePatterns": ["**/*"],
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.yourcompany.myapp",
      "buildNumber": "1.0.0"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#FFFFFF"
      },
      "package": "com.yourcompany.myapp",
      "versionCode": 1
    }
  }
}
```

### 1.2 App Icons & Splash Screen

```bash
# Generate app icons (1024x1024 PNG)
# Place in assets/icon.png

# Generate splash screen (1242x2436 PNG minimum)
# Place in assets/splash.png

# Expo will automatically generate all required sizes
```

**Using app.json for adaptive icons (Android):**

```json
{
  "android": {
    "adaptiveIcon": {
      "foregroundImage": "./assets/adaptive-icon.png",
      "backgroundColor": "#FFFFFF"
    }
  }
}
```

### 1.3 Environment Variables

**Production vs Development:**

```typescript
// config.ts
const ENV = {
  dev: {
    apiUrl: "http://localhost:3000",
    analyticsId: "dev-analytics-id",
  },
  prod: {
    apiUrl: "https://api.production.com",
    analyticsId: "prod-analytics-id",
  },
};

const getEnvVars = () => {
  if (__DEV__) {
    return ENV.dev;
  }
  return ENV.prod;
};

export default getEnvVars();
```

---

## 📚 Lesson 2: Building for iOS

### 2.1 EAS Build Setup

```bash
# Install EAS CLI
npm install -g eas-cli

# Login to Expo
eas login

# Configure project
eas build:configure
```

**eas.json:**

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "ios": {
        "simulator": true
      }
    },
    "production": {
      "ios": {
        "resourceClass": "m1-medium"
      }
    }
  }
}
```

### 2.2 Build iOS App

```bash
# Build for simulator (testing)
eas build --platform ios --profile preview

# Build for TestFlight/App Store
eas build --platform ios --profile production
```

### 2.3 App Store Submission

**Required Assets:**

- App icon (1024x1024)
- Screenshots (various device sizes)
- App description
- Keywords
- Privacy policy URL
- Support URL

**Steps:**

1. Create App Store Connect account
2. Create app in App Store Connect
3. Fill in metadata (description, keywords, etc.)
4. Upload screenshots
5. Submit for review

```bash
# Submit to App Store
eas submit --platform ios
```

---

## 📚 Lesson 3: Building for Android

### 3.1 Generate Keystore

```bash
# Generate upload keystore
keytool -genkeypair -v -storetype PKCS12 \
  -keystore upload-keystore.keystore \
  -alias upload \
  -keyalg RSA -keysize 2048 -validity 10000
```

**Store credentials in eas.json:**

```json
{
  "submit": {
    "production": {
      "android": {
        "serviceAccountKeyPath": "./service-account.json",
        "track": "internal"
      }
    }
  }
}
```

### 3.2 Build Android App

```bash
# Build APK (testing)
eas build --platform android --profile preview

# Build AAB (production)
eas build --platform android --profile production
```

### 3.3 Google Play Store Submission

**Required Assets:**

- App icon (512x512)
- Feature graphic (1024x500)
- Screenshots (phone & tablet)
- Short description (80 chars)
- Full description (4000 chars)
- Privacy policy URL

**Steps:**

1. Create Google Play Console account ($25 one-time fee)
2. Create new app
3. Fill in store listing
4. Upload APK/AAB
5. Set up pricing & distribution
6. Submit for review

```bash
# Submit to Google Play
eas submit --platform android
```

---

## 📚 Lesson 4: Over-The-Air (OTA) Updates

### 4.1 EAS Update Setup

```bash
# Install updates library
npx expo install expo-updates

# Configure updates
eas update:configure
```

**app.json:**

```json
{
  "expo": {
    "updates": {
      "url": "https://u.expo.dev/[your-project-id]"
    },
    "runtimeVersion": {
      "policy": "sdkVersion"
    }
  }
}
```

### 4.2 Publishing Updates

```bash
# Publish update to production
eas update --branch production --message "Fix critical bug"

# Publish to staging
eas update --branch staging --message "Test new feature"

# View update history
eas update:list --branch production
```

### 4.3 Checking for Updates

```typescript
import * as Updates from "expo-updates";

async function checkForUpdates() {
  try {
    const update = await Updates.checkForUpdateAsync();

    if (update.isAvailable) {
      await Updates.fetchUpdateAsync();
      await Updates.reloadAsync();
    }
  } catch (error) {
    console.error("Error checking for updates:", error);
  }
}

// Check on app start
useEffect(() => {
  if (!__DEV__) {
    checkForUpdates();
  }
}, []);
```

---

## 📚 Lesson 5: App Versioning

### 5.1 Version Management

**iOS (app.json):**

```json
{
  "ios": {
    "buildNumber": "1.0.0",
    "version": "1.0.0"
  }
}
```

**Android (app.json):**

```json
{
  "android": {
    "versionCode": 1,
    "version": "1.0.0"
  }
}
```

### 5.2 Semantic Versioning

```
MAJOR.MINOR.PATCH (e.g., 1.2.3)

MAJOR: Breaking changes
MINOR: New features (backward compatible)
PATCH: Bug fixes
```

**Example progression:**

- 1.0.0 - Initial release
- 1.0.1 - Bug fix
- 1.1.0 - New feature
- 2.0.0 - Breaking changes

---

## 📚 Lesson 6: Monitoring & Analytics

### 6.1 Production Monitoring

```typescript
import * as Sentry from "@sentry/react-native";
import analytics from "@react-native-firebase/analytics";

// Error monitoring
Sentry.captureException(new Error("Production error"));

// Performance monitoring
const transaction = Sentry.startTransaction({
  name: "App Launch",
});

// Analytics
await analytics().logEvent("app_open");
await analytics().logEvent("purchase", {
  value: 29.99,
  currency: "USD",
});
```

### 6.2 App Store Metrics

**Key metrics to track:**

- Daily Active Users (DAU)
- Monthly Active Users (MAU)
- Retention rate (Day 1, Day 7, Day 30)
- Crash-free rate
- App Store ratings
- Session duration
- Conversion rates

---

## 📚 Lesson 7: Post-Launch

### 7.1 Beta Testing

```bash
# TestFlight (iOS)
eas build --platform ios --profile preview
eas submit --platform ios --latest

# Google Play Internal Testing
eas submit --platform android --track internal
```

### 7.2 Gradual Rollout

**Google Play:**

- Start with 10% rollout
- Monitor crash reports
- Increase to 50% if stable
- Full rollout if no issues

### 7.3 Responding to Reviews

**Best Practices:**

- Respond to negative reviews professionally
- Thank users for positive feedback
- Fix bugs mentioned in reviews
- Ask satisfied users to update ratings

---

## 📝 Module 9 Summary

### What You've Learned

- ✅ Preparing app for production
- ✅ Configuring app icons and splash screens
- ✅ Building for iOS and Android
- ✅ App Store and Play Store submission
- ✅ OTA updates with EAS
- ✅ Version management
- ✅ Production monitoring

### Key Takeaways

1. **Test thoroughly** before release
2. **Use different environments** for dev/staging/production
3. **Version carefully** following semantic versioning
4. **Monitor crashes** and errors in production
5. **Respond to reviews** professionally
6. **Use OTA updates** for quick fixes

---

## ✅ Module 9 Checklist

Before finishing, ensure you can:

- [ ] Configure app.json for production
- [ ] Generate app icons and splash screens
- [ ] Build iOS app with EAS
- [ ] Build Android app with EAS
- [ ] Submit to App Store
- [ ] Submit to Google Play Store
- [ ] Publish OTA updates
- [ ] Monitor production metrics

---

## 🎉 Congratulations!

You've completed the production and deployment module. You now know how to ship your React Native apps to millions of users!

**Next**: Module 10 - Capstone Projects to apply everything you've learned!

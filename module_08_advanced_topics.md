# Module 8: Advanced Topics & Optimization

> **Duration**: 8-10 hours | **Week**: 7-8

---

## 🎯 Module Overview

Take your React Native skills to the next level with advanced patterns, performance optimization, testing strategies, and debugging techniques. This module covers the essential knowledge needed to build production-ready, high-performance mobile applications.

### Learning Objectives

By the end of this module, you will be able to:

- ✅ Test React Native apps with Jest and Testing Library
- ✅ Optimize app performance and reduce bundle size
- ✅ Debug effectively with React Native tools
- ✅ Implement app analytics and crash reporting
- ✅ Handle deep linking and universal links
- ✅ Implement code splitting and lazy loading
- ✅ Monitor performance metrics
- ✅ Secure your mobile application

---

## 📚 Lesson 1: Testing

### 1.1 Unit Testing with Jest

```bash
npm install --save-dev @testing-library/react-native @testing-library/jest-native
```

**jest.config.js:**

```javascript
module.exports = {
  preset: "jest-expo",
  setupFilesAfterEnv: ["@testing-library/jest-native/extend-expect"],
  transformIgnorePatterns: [
    "node_modules/(?!((jest-)?react-native|@react-native(-community)?)|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg)",
  ],
};
```

**Component Test:**

```typescript
import { render, fireEvent } from '@testing-library/react-native';
import Counter from '../Counter';

describe('Counter Component', () => {
  it('renders correctly', () => {
    const { getByText } = render(<Counter />);
    expect(getByText('Count: 0')).toBeTruthy();
  });

  it('increments counter', () => {
    const { getByText } = render(<Counter />);
    const button = getByText('Increment');

    fireEvent.press(button);

    expect(getByText('Count: 1')).toBeTruthy();
  });

  it('displays initial count prop', () => {
    const { getByText } = render(<Counter initialCount={5} />);
    expect(getByText('Count: 5')).toBeTruthy();
  });
});
```

**Hook Testing:**

```typescript
import { renderHook, act } from "@testing-library/react-hooks";
import { useCounter } from "../useCounter";

describe("useCounter Hook", () => {
  it("increments counter", () => {
    const { result } = renderHook(() => useCounter());

    act(() => {
      result.current.increment();
    });

    expect(result.current.count).toBe(1);
  });

  it("decrements counter", () => {
    const { result } = renderHook(() => useCounter(5));

    act(() => {
      result.current.decrement();
    });

    expect(result.current.count).toBe(4);
  });
});
```

### 1.2 API Mocking

```typescript
import { render, waitFor } from '@testing-library/react-native';
import { rest } from 'msw';
import { setupServer } from 'msw/node';
import UserProfile from '../UserProfile';

const server = setupServer(
  rest.get('/api/user/123', (req, res, ctx) => {
    return res(
      ctx.json({
        id: '123',
        name: 'John Doe',
        email: 'john@example.com',
      })
    );
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe('UserProfile', () => {
  it('loads and displays user data', async () => {
    const { getByText } = render(<UserProfile userId="123" />);

    await waitFor(() => {
      expect(getByText('John Doe')).toBeTruthy();
      expect(getByText('john@example.com')).toBeTruthy();
    });
  });

  it('handles API error', async () => {
    server.use(
      rest.get('/api/user/123', (req, res, ctx) => {
        return res(ctx.status(500));
      })
    );

    const { getByText } = render(<UserProfile userId="123" />);

    await waitFor(() => {
      expect(getByText('Error loading user')).toBeTruthy();
    });
  });
});
```

---

## 📚 Lesson 2: Performance Optimization

### 2.1 React.memo & useCallback

```typescript
import { memo, useCallback } from 'react';

// Memoize component to prevent unnecessary re-renders
const ListItem = memo(({ item, onPress }: { item: Item; onPress: (id: string) => void }) => {
  console.log('Rendering:', item.id);

  return (
    <TouchableOpacity onPress={() => onPress(item.id)}>
      <Text>{item.title}</Text>
    </TouchableOpacity>
  );
});

function ParentComponent() {
  const [items, setItems] = useState<Item[]>([]);

  // Memoize callback to maintain referential equality
  const handlePress = useCallback((id: string) => {
    console.log('Item pressed:', id);
  }, []);

  return (
    <FlatList
      data={items}
      renderItem={({ item }) => <ListItem item={item} onPress={handlePress} />}
      keyExtractor={(item) => item.id}
    />
  );
}
```

### 2.2 FlatList Optimization

```typescript
<FlatList
  data={data}
  renderItem={renderItem}
  keyExtractor={(item) => item.id}

  // Performance optimizations
  removeClippedSubviews={true}
  maxToRenderPerBatch={10}
  updateCellsBatchingPeriod={50}
  initialNumToRender={10}
  windowSize={10}

  // Fixed height items
  getItemLayout={(data, index) => ({
    length: ITEM_HEIGHT,
    offset: ITEM_HEIGHT * index,
    index,
  })}

  // Optimize re-renders
  extraData={selectedId}
/>
```

### 2.3 Image Optimization

```typescript
import { Image } from 'react-native';
import FastImage from 'react-native-fast-image';

// Use FastImage for better performance
<FastImage
  source={{
    uri: 'https://example.com/image.jpg',
    priority: FastImage.priority.normal,
    cache: FastImage.cacheControl.immutable,
  }}
  resizeMode={FastImage.resizeMode.cover}
  style={{ width: 200, height: 200 }}
/>

// Preload images
FastImage.preload([
  { uri: 'https://example.com/image1.jpg' },
  { uri: 'https://example.com/image2.jpg' },
]);
```

### 2.4 Bundle Size Analysis

```bash
# Analyze bundle size
npx react-native bundle \
  --platform android \
  --dev false \
  --entry-file index.js \
  --bundle-output /tmp/bundle.js \
  --assets-dest /tmp

# View bundle size
du -h /tmp/bundle.js
```

---

## 📚 Lesson 3: Debugging

### 3.1 React Native Debugger

```typescript
// Enable debugging
if (__DEV__) {
  require("react-devtools");
}

// Console logging
console.log("Debug message");
console.warn("Warning");
console.error("Error");

// Debugger statement
debugger;

// Performance marking
console.time("API Call");
await fetchData();
console.timeEnd("API Call");
```

### 3.2 Flipper

Flipper is a platform for debugging mobile apps with plugins for:

- Network inspection
- Layout inspection
- Crash reports
- Logs
- Redux DevTools

**Installation:**

```bash
npx expo install react-native-flipper
```

### 3.3 Error Boundaries

```typescript
import { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
    // Log to error reporting service
    logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback || (
          <View className="flex-1 items-center justify-center p-4">
            <Text className="text-xl font-bold text-red-500 mb-4">
              Something went wrong
            </Text>
            <Text className="text-gray-600 mb-4">
              {this.state.error?.message}
            </Text>
            <Button
              title="Try Again"
              onPress={() => this.setState({ hasError: false, error: null })}
            />
          </View>
        )
      );
    }

    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <App />
</ErrorBoundary>
```

---

## 📚 Lesson 4: Analytics & Crash Reporting

### 4.1 Firebase Analytics

```bash
npx expo install @react-native-firebase/app @react-native-firebase/analytics
```

```typescript
import analytics from "@react-native-firebase/analytics";

// Log events
await analytics().logEvent("user_signup", {
  method: "email",
});

await analytics().logEvent("purchase", {
  value: 29.99,
  currency: "USD",
  items: ["product_123"],
});

// Set user properties
await analytics().setUserId("user_123");
await analytics().setUserProperty("account_type", "premium");

// Log screen views
await analytics().logScreenView({
  screen_name: "HomeScreen",
  screen_class: "HomeScreen",
});
```

### 4.2 Sentry for Error Tracking

```bash
npx expo install @sentry/react-native
```

```typescript
import * as Sentry from "@sentry/react-native";

Sentry.init({
  dsn: "YOUR_SENTRY_DSN",
  enableInExpoDevelopment: true,
  debug: __DEV__,
});

// Capture errors
try {
  throw new Error("Test error");
} catch (error) {
  Sentry.captureException(error);
}

// Add context
Sentry.setUser({ id: "123", email: "user@example.com" });
Sentry.setContext("character", {
  name: "Mighty Fighter",
  level: 19,
});

// Breadcrumbs
Sentry.addBreadcrumb({
  category: "auth",
  message: "User logged in",
  level: "info",
});
```

---

## 📚 Lesson 5: Security Best Practices

### 5.1 Secure Storage

```typescript
import * as SecureStore from "expo-secure-store";

// Never store sensitive data in AsyncStorage
// Use SecureStore instead

// WRONG
await AsyncStorage.setItem("apiKey", "secret_key_123");

// CORRECT
await SecureStore.setItemAsync("apiKey", "secret_key_123");
```

### 5.2 API Key Protection

```typescript
// Use environment variables
import Constants from "expo-constants";

const API_KEY = Constants.expoConfig?.extra?.apiKey;

// .env file
API_KEY = your_api_key_here;

// app.config.js
export default {
  extra: {
    apiKey: process.env.API_KEY,
  },
};
```

### 5.3 SSL Pinning

```typescript
// Ensure API calls use HTTPS
const api = axios.create({
  baseURL: "https://api.example.com",
  httpsAgent: new https.Agent({
    rejectUnauthorized: true,
  }),
});
```

---

## 📚 Lesson 6: Code Splitting & Lazy Loading

### 6.1 Lazy Loading Screens

```typescript
import { lazy, Suspense } from 'react';

const ProfileScreen = lazy(() => import('./screens/ProfileScreen'));
const SettingsScreen = lazy(() => import('./screens/SettingsScreen'));

function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen
          name="Profile"
          component={() => (
            <Suspense fallback={<LoadingScreen />}>
              <ProfileScreen />
            </Suspense>
          )}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

### 6.2 Dynamic Imports

```typescript
// Load heavy libraries only when needed
const loadChartLibrary = async () => {
  const { Chart } = await import('react-native-chart-kit');
  return Chart;
};

function ChartScreen() {
  const [Chart, setChart] = useState(null);

  useEffect(() => {
    loadChartLibrary().then(setChart);
  }, []);

  if (!Chart) return <ActivityIndicator />;

  return <Chart data={data} />;
}
```

---

## 📝 Module 8 Summary

### What You've Learned

- ✅ Testing with Jest and Testing Library
- ✅ Performance optimization techniques
- ✅ Debugging tools and strategies
- ✅ Analytics and crash reporting
- ✅ Security best practices
- ✅ Code splitting and lazy loading

### Key Takeaways

1. **Test critical user flows** and business logic
2. **Optimize FlatList** for large datasets
3. **Use Error Boundaries** to handle crashes gracefully
4. **Monitor performance** with analytics
5. **Never store secrets** in plain text
6. **Lazy load** heavy components

---

## ✅ Module 8 Checklist

Before moving to Module 9, ensure you can:

- [ ] Write unit tests for components
- [ ] Mock API calls in tests
- [ ] Optimize FlatList performance
- [ ] Use React.memo and useCallback
- [ ] Set up error boundaries
- [ ] Integrate analytics
- [ ] Implement crash reporting
- [ ] Secure sensitive data

---

## 🚀 Ready for Module 9?

Once you've mastered advanced topics, **you're ready to learn about Production Deployment!**

# Module 3: Styling, Layouts & Animations

> **Duration**: 10-12 hours | **Week**: 2-3

---

## 🎯 Module Overview

Welcome to one of the most exciting modules! Here you'll learn how to create beautiful, responsive, and animated user interfaces using NativeWind (Tailwind CSS for React Native). You'll master modern layout techniques, build a reusable design system, and implement smooth animations that bring your apps to life.

### Learning Objectives

By the end of this module, you will be able to:

- ✅ Set up and use NativeWind (Tailwind CSS) in React Native
- ✅ Style components using Tailwind utility classes
- ✅ Create responsive designs for different screen sizes
- ✅ Build a consistent design system with custom themes
- ✅ Implement dark mode with Tailwind
- ✅ Create smooth animations with React Native Reanimated
- ✅ Build complex gesture-based interactions

### Prerequisites

Before starting, ensure you have:

- ✅ Completed Module 1 & 2
- ✅ Understanding of Flexbox (web concepts translate directly)
- ✅ Familiarity with Tailwind CSS (helpful but not required)

---

## 📚 Lesson 1: Introduction to NativeWind

### 1.1 What is NativeWind?

**NativeWind** uses Tailwind CSS as a scripting language to create a universal style system for React Native. It provides the same utility-first approach you know from web development, optimized for mobile.

#### Why NativeWind?

**Advantages:**

- ✅ Familiar Tailwind syntax
- ✅ No StyleSheet.create needed
- ✅ Responsive design utilities
- ✅ Dark mode support out of the box
- ✅ Smaller bundle size than traditional styling
- ✅ Type-safe with TypeScript

**vs Traditional React Native Styling:**

```typescript
// Traditional StyleSheet
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#ffffff',
    padding: 16,
    justifyContent: 'center',
    alignItems: 'center',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#333333',
    marginBottom: 16,
  },
});

<View style={styles.container}>
  <Text style={styles.title}>Hello</Text>
</View>

// With NativeWind
<View className="flex-1 bg-white p-4 justify-center items-center">
  <Text className="text-2xl font-bold text-gray-800 mb-4">Hello</Text>
</View>
```

### 1.2 Setting Up NativeWind

#### Step 1: Install Dependencies

```bash
# Install NativeWind and dependencies
npm install nativewind
npm install --save-dev tailwindcss@3.3.2

# Initialize Tailwind CSS config
npx tailwindcss init
```

#### Step 2: Configure Tailwind

Edit `tailwind.config.js`:

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./App.{js,jsx,ts,tsx}",
    "./screens/**/*.{js,jsx,ts,tsx}",
    "./components/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: "#f0f9ff",
          100: "#e0f2fe",
          200: "#bae6fd",
          300: "#7dd3fc",
          400: "#38bdf8",
          500: "#0ea5e9",
          600: "#0284c7",
          700: "#0369a1",
          800: "#075985",
          900: "#0c4a6e",
        },
      },
      fontFamily: {
        sans: ["Inter", "sans-serif"],
        mono: ["Courier New", "monospace"],
      },
    },
  },
  plugins: [],
};
```

#### Step 3: Configure Babel

Edit `babel.config.js`:

```javascript
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ["babel-preset-expo"],
    plugins: ["nativewind/babel"],
  };
};
```

#### Step 4: TypeScript Support (Optional)

Create `app.d.ts`:

```typescript
/// <reference types="nativewind/types" />
```

Update `tsconfig.json`:

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true
  },
  "include": ["**/*.ts", "**/*.tsx", "app.d.ts"]
}
```

#### Step 5: Test Installation

```typescript
import { View, Text } from 'react-native';

export default function App() {
  return (
    <View className="flex-1 items-center justify-center bg-blue-500">
      <Text className="text-white text-2xl font-bold">
        NativeWind is working! 🎉
      </Text>
    </View>
  );
}
```

---

## 📚 Lesson 2: Tailwind Utility Classes in React Native

### 2.1 Layout & Flexbox

NativeWind uses the same Flexbox utilities as Tailwind CSS web.

#### Flex Direction

```typescript
// Column (default in React Native)
<View className="flex flex-col">
  <Text>Item 1</Text>
  <Text>Item 2</Text>
</View>

// Row
<View className="flex flex-row">
  <Text>Item 1</Text>
  <Text>Item 2</Text>
</View>

// Reverse
<View className="flex flex-col-reverse">
  <Text>Item 1</Text>
  <Text>Item 2</Text>
</View>
```

#### Justify Content & Align Items

```typescript
// Center everything
<View className="flex-1 justify-center items-center">
  <Text>Centered Content</Text>
</View>

// Space between
<View className="flex flex-row justify-between items-center">
  <Text>Left</Text>
  <Text>Right</Text>
</View>

// Align to bottom
<View className="flex-1 justify-end items-center">
  <Text>Bottom Content</Text>
</View>
```

#### Flex Grow, Shrink, Basis

```typescript
<View className="flex flex-row">
  <View className="flex-1 bg-blue-500 p-4">
    <Text className="text-white">Flexible</Text>
  </View>
  <View className="w-20 bg-red-500 p-4">
    <Text className="text-white">Fixed</Text>
  </View>
</View>
```

### 2.2 Spacing (Padding & Margin)

```typescript
// Padding
<View className="p-4">All sides: 16px</View>
<View className="px-6 py-3">Horizontal: 24px, Vertical: 12px</View>
<View className="pt-8 pb-4">Top: 32px, Bottom: 16px</View>
<View className="pl-2 pr-4">Left: 8px, Right: 16px</View>

// Margin
<View className="m-4">All sides: 16px</View>
<View className="mx-auto">Horizontal center</View>
<View className="mt-6 mb-2">Top: 24px, Bottom: 8px</View>

// Negative margins
<View className="-mt-4">Negative top margin</View>

// Space between children
<View className="flex flex-col space-y-4">
  <View>Item 1</View>
  <View>Item 2</View>
  <View>Item 3</View>
</View>
```

### 2.3 Width & Height

```typescript
// Fixed sizes
<View className="w-20 h-20">80x80px</View>
<View className="w-64 h-32">256x128px</View>

// Percentage-based
<View className="w-1/2">50% width</View>
<View className="w-1/3">33.33% width</View>
<View className="w-2/3">66.66% width</View>

// Full width/height
<View className="w-full h-full">100%</View>

// Min/Max sizes
<View className="min-w-0 max-w-xs">Max width 320px</View>
<View className="min-h-screen">Min height = screen height</View>
```

### 2.4 Colors

```typescript
// Background colors
<View className="bg-blue-500">Blue background</View>
<View className="bg-red-100">Light red background</View>
<View className="bg-gray-900">Dark gray background</View>

// Text colors
<Text className="text-blue-600">Blue text</Text>
<Text className="text-red-500">Red text</Text>
<Text className="text-gray-700">Gray text</Text>

// Transparent
<View className="bg-transparent">Transparent</View>

// Custom colors (from tailwind.config.js)
<View className="bg-primary-500">Custom primary color</View>
```

### 2.5 Typography

```typescript
// Font sizes
<Text className="text-xs">12px</Text>
<Text className="text-sm">14px</Text>
<Text className="text-base">16px</Text>
<Text className="text-lg">18px</Text>
<Text className="text-xl">20px</Text>
<Text className="text-2xl">24px</Text>
<Text className="text-3xl">30px</Text>
<Text className="text-4xl">36px</Text>

// Font weights
<Text className="font-thin">100</Text>
<Text className="font-normal">400</Text>
<Text className="font-medium">500</Text>
<Text className="font-semibold">600</Text>
<Text className="font-bold">700</Text>
<Text className="font-extrabold">800</Text>

// Text alignment
<Text className="text-left">Left aligned</Text>
<Text className="text-center">Center aligned</Text>
<Text className="text-right">Right aligned</Text>

// Text decoration
<Text className="underline">Underlined text</Text>
<Text className="line-through">Strikethrough text</Text>

// Text transform
<Text className="uppercase">UPPERCASE</Text>
<Text className="lowercase">lowercase</Text>
<Text className="capitalize">Capitalized Text</Text>

// Letter spacing
<Text className="tracking-tight">Tight spacing</Text>
<Text className="tracking-wide">Wide spacing</Text>
```

### 2.6 Borders & Border Radius

```typescript
// Border width
<View className="border border-gray-300">1px border</View>
<View className="border-2 border-blue-500">2px border</View>
<View className="border-4 border-red-500">4px border</View>

// Border sides
<View className="border-t border-gray-300">Top border</View>
<View className="border-b-2 border-gray-300">Bottom border</View>
<View className="border-l border-r border-gray-300">Left & right</View>

// Border radius
<View className="rounded">4px radius (all corners)</View>
<View className="rounded-lg">8px radius</View>
<View className="rounded-full">Full circle/pill</View>
<View className="rounded-t-lg">Top corners only</View>
<View className="rounded-bl-lg">Bottom-left only</View>

// Border color
<View className="border-2 border-blue-500">Blue border</View>
<View className="border-2 border-red-300">Light red border</View>
```

### 2.7 Shadows (iOS & Android)

```typescript
// iOS shadows (shadowColor, shadowOffset, shadowOpacity, shadowRadius)
<View className="shadow-sm">Small shadow</View>
<View className="shadow-md">Medium shadow</View>
<View className="shadow-lg">Large shadow</View>
<View className="shadow-xl">Extra large shadow</View>

// Android elevation (automatically handled by NativeWind)
<View className="shadow-lg">Works on Android too!</View>

// Custom shadow colors
<View className="shadow-lg shadow-blue-500/50">Blue shadow with opacity</View>
```

### 2.8 Opacity

```typescript
<View className="opacity-0">Invisible</View>
<View className="opacity-25">25% opacity</View>
<View className="opacity-50">50% opacity</View>
<View className="opacity-75">75% opacity</View>
<View className="opacity-100">Fully visible</View>
```

---

## 📚 Lesson 3: Responsive Design with NativeWind

### 3.1 Screen Size Breakpoints

While mobile apps don't have traditional breakpoints, NativeWind supports responsive design for tablets and different orientations.

#### Custom Breakpoints

Update `tailwind.config.js`:

```javascript
module.exports = {
  theme: {
    extend: {
      screens: {
        sm: "380px", // Small phones
        md: "420px", // Medium phones
        lg: "768px", // Tablets
        xl: "1024px", // Large tablets/iPad Pro
      },
    },
  },
};
```

#### Using Responsive Utilities

```typescript
import { useWindowDimensions } from 'react-native';

<View className="p-4 lg:p-8">
  {/* Padding 16px on phone, 32px on tablet */}
</View>

<View className="flex flex-col lg:flex-row">
  {/* Column on phone, row on tablet */}
  <View className="w-full lg:w-1/2">Left</View>
  <View className="w-full lg:w-1/2">Right</View>
</View>

<Text className="text-lg lg:text-2xl">
  {/* Responsive text size */}
</Text>
```

### 3.2 Dynamic Sizing with Dimensions

```typescript
import { useWindowDimensions } from 'react-native';

function ResponsiveCard() {
  const { width } = useWindowDimensions();
  const isTablet = width >= 768;

  return (
    <View className={`
      p-4 rounded-lg bg-white shadow-lg
      ${isTablet ? 'w-1/2' : 'w-full'}
    `}>
      <Text className={isTablet ? 'text-2xl' : 'text-lg'}>
        Responsive Card
      </Text>
    </View>
  );
}
```

### 3.3 Orientation Handling

```typescript
import { useWindowDimensions } from 'react-native';

function OrientationAware() {
  const { width, height } = useWindowDimensions();
  const isLandscape = width > height;

  return (
    <View className={`
      flex-1
      ${isLandscape ? 'flex-row' : 'flex-col'}
    `}>
      <View className="flex-1 bg-blue-500" />
      <View className="flex-1 bg-red-500" />
    </View>
  );
}
```

---

## 📚 Lesson 4: Dark Mode with NativeWind

### 4.1 Setup Dark Mode

Update `tailwind.config.js`:

```javascript
module.exports = {
  content: ["./App.{js,jsx,ts,tsx}", "./screens/**/*.{js,jsx,ts,tsx}"],
  darkMode: "class", // Enable dark mode
  theme: {
    extend: {},
  },
};
```

### 4.2 Creating a Dark Mode Toggle

```typescript
import { useState } from 'react';
import { View, Text, Switch } from 'react-native';
import { useColorScheme } from 'nativewind';

function DarkModeExample() {
  const { colorScheme, toggleColorScheme } = useColorScheme();
  const isDark = colorScheme === 'dark';

  return (
    <View className="flex-1 bg-white dark:bg-gray-900 p-6">
      <View className="flex-row items-center justify-between mb-8">
        <Text className="text-lg font-semibold text-gray-900 dark:text-white">
          Dark Mode
        </Text>
        <Switch
          value={isDark}
          onValueChange={toggleColorScheme}
        />
      </View>

      <View className="bg-gray-100 dark:bg-gray-800 p-6 rounded-lg">
        <Text className="text-gray-900 dark:text-gray-100 text-xl font-bold mb-2">
          Card Title
        </Text>
        <Text className="text-gray-600 dark:text-gray-400">
          This card adapts to the color scheme automatically!
        </Text>
      </View>
    </View>
  );
}
```

### 4.3 System Color Scheme

```typescript
import { useColorScheme as useSystemColorScheme } from 'react-native';

function SystemAwareTheme() {
  const systemColorScheme = useSystemColorScheme();

  return (
    <View className={`flex-1 ${systemColorScheme === 'dark' ? 'dark' : ''}`}>
      <View className="bg-white dark:bg-gray-900 p-6">
        <Text className="text-gray-900 dark:text-white">
          Follows system preference
        </Text>
      </View>
    </View>
  );
}
```

---

## 📚 Lesson 5: Building a Design System

### 5.1 Creating Reusable Components

**Button Component:**

```typescript
import { Text, Pressable } from 'react-native';

interface ButtonProps {
  title: string;
  onPress: () => void;
  variant?: 'primary' | 'secondary' | 'outline';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
}

export function Button({
  title,
  onPress,
  variant = 'primary',
  size = 'md',
  disabled = false,
}: ButtonProps) {
  const baseClasses = 'rounded-lg items-center justify-center';

  const variantClasses = {
    primary: 'bg-blue-500 dark:bg-blue-600',
    secondary: 'bg-gray-500 dark:bg-gray-600',
    outline: 'bg-transparent border-2 border-blue-500',
  };

  const sizeClasses = {
    sm: 'px-3 py-2',
    md: 'px-4 py-3',
    lg: 'px-6 py-4',
  };

  const textSizeClasses = {
    sm: 'text-sm',
    md: 'text-base',
    lg: 'text-lg',
  };

  const textColorClasses = {
    primary: 'text-white',
    secondary: 'text-white',
    outline: 'text-blue-500 dark:text-blue-400',
  };

  return (
    <Pressable
      onPress={onPress}
      disabled={disabled}
      className={`
        ${baseClasses}
        ${variantClasses[variant]}
        ${sizeClasses[size]}
        ${disabled ? 'opacity-50' : 'opacity-100'}
      `}
    >
      <Text className={`font-semibold ${textSizeClasses[size]} ${textColorClasses[variant]}`}>
        {title}
      </Text>
    </Pressable>
  );
}

// Usage
<Button title="Primary Button" onPress={() => {}} />
<Button title="Secondary" onPress={() => {}} variant="secondary" />
<Button title="Large Outline" onPress={() => {}} variant="outline" size="lg" />
```

**Card Component:**

```typescript
import { View, Text } from 'react-native';

interface CardProps {
  title?: string;
  children: React.ReactNode;
  variant?: 'default' | 'elevated';
}

export function Card({ title, children, variant = 'default' }: CardProps) {
  const shadowClass = variant === 'elevated' ? 'shadow-lg' : 'shadow-sm';

  return (
    <View className={`bg-white dark:bg-gray-800 rounded-xl p-4 ${shadowClass}`}>
      {title && (
        <Text className="text-xl font-bold text-gray-900 dark:text-white mb-3">
          {title}
        </Text>
      )}
      {children}
    </View>
  );
}

// Usage
<Card title="Profile" variant="elevated">
  <Text className="text-gray-600 dark:text-gray-400">
    User information goes here
  </Text>
</Card>
```

**Input Component:**

```typescript
import { TextInput, Text, View } from 'react-native';

interface InputProps {
  label?: string;
  value: string;
  onChangeText: (text: string) => void;
  placeholder?: string;
  error?: string;
  [key: string]: any;
}

export function Input({
  label,
  value,
  onChangeText,
  placeholder,
  error,
  ...props
}: InputProps) {
  return (
    <View className="mb-4">
      {label && (
        <Text className="text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
          {label}
        </Text>
      )}
      <TextInput
        value={value}
        onChangeText={onChangeText}
        placeholder={placeholder}
        placeholderTextColor="#9ca3af"
        className={`
          bg-white dark:bg-gray-800
          border rounded-lg px-4 py-3
          text-gray-900 dark:text-white
          ${error ? 'border-red-500' : 'border-gray-300 dark:border-gray-600'}
        `}
        {...props}
      />
      {error && (
        <Text className="text-sm text-red-500 mt-1">{error}</Text>
      )}
    </View>
  );
}
```

### 5.2 Design Tokens

Create a centralized theme configuration:

```typescript
// theme.ts
export const theme = {
  colors: {
    primary: {
      50: "#eff6ff",
      500: "#3b82f6",
      900: "#1e3a8a",
    },
    gray: {
      50: "#f9fafb",
      500: "#6b7280",
      900: "#111827",
    },
  },
  spacing: {
    xs: 4,
    sm: 8,
    md: 16,
    lg: 24,
    xl: 32,
  },
  borderRadius: {
    sm: 4,
    md: 8,
    lg: 16,
    full: 9999,
  },
  fontSize: {
    xs: 12,
    sm: 14,
    base: 16,
    lg: 18,
    xl: 20,
    "2xl": 24,
  },
};
```

---

## 📚 Lesson 6: Animations with React Native Reanimated

### 6.1 Setup Reanimated

```bash
npx expo install react-native-reanimated
```

Update `babel.config.js`:

```javascript
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ["babel-preset-expo"],
    plugins: [
      "nativewind/babel",
      "react-native-reanimated/plugin", // Must be last
    ],
  };
};
```

### 6.2 Basic Animations

**Fade In Animation:**

```typescript
import { useEffect } from 'react';
import { View, Text } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withTiming,
  withSpring,
} from 'react-native-reanimated';

function FadeInExample() {
  const opacity = useSharedValue(0);

  useEffect(() => {
    opacity.value = withTiming(1, { duration: 1000 });
  }, []);

  const animatedStyle = useAnimatedStyle(() => ({
    opacity: opacity.value,
  }));

  return (
    <Animated.View style={animatedStyle} className="p-6 bg-blue-500 rounded-lg">
      <Text className="text-white text-xl font-bold">Fade In!</Text>
    </Animated.View>
  );
}
```

**Slide In Animation:**

```typescript
function SlideInExample() {
  const translateY = useSharedValue(100);

  useEffect(() => {
    translateY.value = withSpring(0);
  }, []);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ translateY: translateY.value }],
  }));

  return (
    <Animated.View style={animatedStyle} className="p-6 bg-green-500 rounded-lg">
      <Text className="text-white text-xl font-bold">Slide In!</Text>
    </Animated.View>
  );
}
```

### 6.3 Interactive Animations

**Animated Button:**

```typescript
import { Pressable } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
} from 'react-native-reanimated';

function AnimatedButton() {
  const scale = useSharedValue(1);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));

  return (
    <Pressable
      onPressIn={() => {
        scale.value = withSpring(0.95);
      }}
      onPressOut={() => {
        scale.value = withSpring(1);
      }}
    >
      <Animated.View
        style={animatedStyle}
        className="bg-blue-500 px-6 py-4 rounded-lg"
      >
        <Text className="text-white font-bold text-center">Press Me!</Text>
      </Animated.View>
    </Pressable>
  );
}
```

### 6.4 Complex Animations

**Card Flip Animation:**

```typescript
import { useState } from 'react';
import { Pressable } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withTiming,
  interpolate,
} from 'react-native-reanimated';

function FlipCard() {
  const [isFlipped, setIsFlipped] = useState(false);
  const rotation = useSharedValue(0);

  const frontAnimatedStyle = useAnimatedStyle(() => {
    const rotateValue = interpolate(rotation.value, [0, 1], [0, 180]);
    return {
      transform: [{ rotateY: `${rotateValue}deg` }],
      backfaceVisibility: 'hidden',
    };
  });

  const backAnimatedStyle = useAnimatedStyle(() => {
    const rotateValue = interpolate(rotation.value, [0, 1], [180, 360]);
    return {
      transform: [{ rotateY: `${rotateValue}deg` }],
      backfaceVisibility: 'hidden',
    };
  });

  const handleFlip = () => {
    rotation.value = withTiming(isFlipped ? 0 : 1, { duration: 500 });
    setIsFlipped(!isFlipped);
  };

  return (
    <Pressable onPress={handleFlip} className="w-64 h-40">
      <Animated.View
        style={[frontAnimatedStyle]}
        className="absolute w-full h-full bg-blue-500 rounded-xl items-center justify-center"
      >
        <Text className="text-white text-2xl font-bold">Front</Text>
      </Animated.View>

      <Animated.View
        style={[backAnimatedStyle]}
        className="absolute w-full h-full bg-red-500 rounded-xl items-center justify-center"
      >
        <Text className="text-white text-2xl font-bold">Back</Text>
      </Animated.View>
    </Pressable>
  );
}
```

---

## 🎯 Hands-on Project 3.1: "Responsive Dashboard"

### Objective

Build a responsive dashboard that adapts to different screen sizes and supports dark mode.

### Features

1. Responsive grid layout
2. Dark mode toggle
3. Animated cards
4. Statistics widgets
5. Charts (placeholder)

### Implementation

```typescript
import { useState } from 'react';
import { View, Text, ScrollView, Switch, useWindowDimensions } from 'react-native';
import { useColorScheme } from 'nativewind';
import Animated, { FadeInDown } from 'react-native-reanimated';

export default function ResponsiveDashboard() {
  const { colorScheme, toggleColorScheme } = useColorScheme();
  const { width } = useWindowDimensions();
  const isTablet = width >= 768;

  return (
    <ScrollView className="flex-1 bg-gray-50 dark:bg-gray-900">
      {/* Header */}
      <View className="bg-white dark:bg-gray-800 p-6 shadow-sm">
        <View className="flex-row justify-between items-center">
          <Text className="text-2xl font-bold text-gray-900 dark:text-white">
            Dashboard
          </Text>
          <View className="flex-row items-center">
            <Text className="text-sm text-gray-600 dark:text-gray-400 mr-2">
              Dark Mode
            </Text>
            <Switch
              value={colorScheme === 'dark'}
              onValueChange={toggleColorScheme}
            />
          </View>
        </View>
      </View>

      {/* Stats Grid */}
      <View className="p-4">
        <View className={`flex-row flex-wrap ${isTablet ? '-mx-2' : ''}`}>
          <StatCard
            title="Total Users"
            value="10,543"
            change="+12%"
            isPositive
            delay={0}
            isTablet={isTablet}
          />
          <StatCard
            title="Revenue"
            value="$45,231"
            change="+23%"
            isPositive
            delay={100}
            isTablet={isTablet}
          />
          <StatCard
            title="Orders"
            value="1,234"
            change="-5%"
            isPositive={false}
            delay={200}
            isTablet={isTablet}
          />
          <StatCard
            title="Bounce Rate"
            value="24.5%"
            change="-3%"
            isPositive
            delay={300}
            isTablet={isTablet}
          />
        </View>
      </View>

      {/* Charts Section */}
      <View className={`p-4 ${isTablet ? 'flex-row space-x-4' : ''}`}>
        <View className={isTablet ? 'flex-1' : 'mb-4'}>
          <ChartCard title="Revenue Overview" />
        </View>
        <View className={isTablet ? 'flex-1' : ''}>
          <ChartCard title="User Activity" />
        </View>
      </View>
    </ScrollView>
  );
}

interface StatCardProps {
  title: string;
  value: string;
  change: string;
  isPositive: boolean;
  delay: number;
  isTablet: boolean;
}

function StatCard({ title, value, change, isPositive, delay, isTablet }: StatCardProps) {
  return (
    <Animated.View
      entering={FadeInDown.delay(delay)}
      className={`${isTablet ? 'w-1/2 p-2' : 'w-full mb-4'}`}
    >
      <View className="bg-white dark:bg-gray-800 p-6 rounded-xl shadow-md">
        <Text className="text-sm text-gray-500 dark:text-gray-400 mb-2">
          {title}
        </Text>
        <Text className="text-3xl font-bold text-gray-900 dark:text-white mb-2">
          {value}
        </Text>
        <View className="flex-row items-center">
          <Text className={`text-sm font-semibold ${isPositive ? 'text-green-500' : 'text-red-500'}`}>
            {change}
          </Text>
          <Text className="text-sm text-gray-500 dark:text-gray-400 ml-2">
            vs last month
          </Text>
        </View>
      </View>
    </Animated.View>
  );
}

function ChartCard({ title }: { title: string }) {
  return (
    <View className="bg-white dark:bg-gray-800 p-6 rounded-xl shadow-md">
      <Text className="text-lg font-bold text-gray-900 dark:text-white mb-4">
        {title}
      </Text>
      <View className="h-48 bg-gray-100 dark:bg-gray-700 rounded-lg items-center justify-center">
        <Text className="text-gray-400">Chart Placeholder</Text>
      </View>
    </View>
  );
}
```

---

## 📝 Module 3 Summary

### What You've Learned

- ✅ Set up and use NativeWind (Tailwind CSS) in React Native
- ✅ Apply utility classes for layout, spacing, colors, and typography
- ✅ Create responsive designs for different screen sizes
- ✅ Implement dark mode with theme switching
- ✅ Build reusable design system components
- ✅ Create smooth animations with Reanimated
- ✅ Build interactive, animated UI elements

### Key Takeaways

1. **NativeWind brings Tailwind's utility-first approach** to React Native
2. **Dark mode is easy** with the `dark:` prefix
3. **Responsive design** uses dimension hooks and custom breakpoints
4. **Reanimated provides performant animations** that run on the UI thread
5. **Design systems ensure consistency** across your app

---

## ✅ Module 3 Checklist

Before moving to Module 4, ensure you can:

- [ ] Set up NativeWind in a React Native project
- [ ] Use Tailwind utility classes for styling
- [ ] Create responsive layouts
- [ ] Implement dark mode
- [ ] Build reusable component library
- [ ] Create basic animations with Reanimated
- [ ] Use shared values and animated styles
- [ ] Handle gestures and interactions

---

## 🎓 Additional Practice

### Exercises

1. **Theme Switcher**: Build an app settings screen with multiple theme options
2. **Animated Onboarding**: Create 3-screen onboarding with swipe animations
3. **Product Card Grid**: Build a responsive e-commerce product grid

### Resources

- [NativeWind Documentation](https://www.nativewind.dev/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Reanimated Documentation](https://docs.swmansion.com/react-native-reanimated/)
- [Reanimated Examples](https://github.com/software-mansion/react-native-reanimated/tree/main/app/src/examples)

---

## 🚀 Ready for Module 4?

Once you're comfortable with:

- Styling with NativeWind
- Responsive layouts
- Animations

**You're ready to learn Navigation & Routing!**

---

**Next Module Preview**: In Module 4, we'll master React Navigation - implementing stack navigation, tab navigation, drawer navigation, and handling deep linking for a complete navigation system!

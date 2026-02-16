# Module 4: Navigation & Routing

> **Duration**: 8-10 hours | **Week**: 3-4

---

## 🎯 Module Overview

Navigation is fundamental to any mobile app. In this module, you'll master React Navigation - the most popular navigation library for React Native. You'll learn how to implement different navigation patterns, handle deep linking, manage navigation state, and create seamless user experiences.

### Learning Objectives

By the end of this module, you will be able to:

- ✅ Understand mobile navigation patterns and best practices
- ✅ Implement stack navigation for hierarchical flows
- ✅ Create tab navigation for primary app sections
- ✅ Build drawer navigation for side menus
- ✅ Combine multiple navigators (nested navigation)
- ✅ Handle deep linking and universal links
- ✅ Implement authentication flows
- ✅ Customize headers and navigation bars
- ✅ Manage navigation state and persistence

### Prerequisites

Before starting, ensure you have:

- ✅ Completed Modules 1-3
- ✅ Understanding of React hooks and context
- ✅ Familiarity with component composition

---

## 📚 Lesson 1: Navigation Fundamentals

### 1.1 Mobile Navigation Patterns

#### Common Navigation Patterns

**Stack Navigation**

- Hierarchical navigation (parent → child)
- Back button to return to previous screen
- Example: Settings → Profile → Edit Profile

**Tab Navigation**

- Primary app sections at bottom (iOS) or top (Android)
- Quick switching between main features
- Example: Home, Search, Profile tabs

**Drawer Navigation**

- Side menu with navigation options
- Access to secondary features
- Example: Settings, Help, Logout in drawer

**Modal Navigation**

- Overlays current screen
- Temporary context for specific tasks
- Example: Share sheet, create post

### 1.2 React Navigation vs Alternatives

| Feature            | React Navigation | React Native Navigation |
| ------------------ | ---------------- | ----------------------- |
| Installation       | Easy             | Complex (native config) |
| Performance        | Very Good        | Excellent (native)      |
| Customization      | Excellent        | Good                    |
| Community Support  | Huge             | Good                    |
| Learning Curve     | Moderate         | Steep                   |
| Expo Compatibility | ✅ Full          | ⚠️ Needs custom build   |

**We'll use React Navigation** because:

- Full Expo support
- Great documentation
- Active community
- Covers 95% of use cases

---

## 📚 Lesson 2: Setup React Navigation

### 2.1 Installation

```bash
# Install core navigation library
npm install @react-navigation/native

# Install dependencies for Expo
npx expo install react-native-screens react-native-safe-area-context

# Install navigators (we'll use all of these)
npm install @react-navigation/native-stack
npm install @react-navigation/bottom-tabs
npm install @react-navigation/drawer

# For drawer gestures
npx expo install react-native-gesture-handler react-native-reanimated
```

### 2.2 Basic Setup

**App.tsx:**

```typescript
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { View, Text, Button } from 'react-native';

// Define screen param types
type RootStackParamList = {
  Home: undefined;
  Details: { itemId: number; title: string };
};

const Stack = createNativeStackNavigator<RootStackParamList>();

function HomeScreen({ navigation }) {
  return (
    <View className="flex-1 items-center justify-center">
      <Text className="text-2xl font-bold mb-4">Home Screen</Text>
      <Button
        title="Go to Details"
        onPress={() =>
          navigation.navigate('Details', {
            itemId: 42,
            title: 'Sample Item',
          })
        }
      />
    </View>
  );
}

function DetailsScreen({ route, navigation }) {
  const { itemId, title } = route.params;

  return (
    <View className="flex-1 items-center justify-center">
      <Text className="text-2xl font-bold">Details Screen</Text>
      <Text className="text-lg mt-2">Item ID: {itemId}</Text>
      <Text className="text-lg">Title: {title}</Text>
      <Button title="Go Back" onPress={() => navigation.goBack()} />
    </View>
  );
}

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Details" component={DetailsScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

---

## 📚 Lesson 3: Stack Navigation

### 3.1 Basic Stack Navigator

```typescript
import { createNativeStackNavigator } from '@react-navigation/native-stack';

type StackParamList = {
  Home: undefined;
  Profile: { userId: string };
  Settings: undefined;
};

const Stack = createNativeStackNavigator<StackParamList>();

function MyStack() {
  return (
    <Stack.Navigator
      initialRouteName="Home"
      screenOptions={{
        headerStyle: { backgroundColor: '#3b82f6' },
        headerTintColor: '#fff',
        headerTitleStyle: { fontWeight: 'bold' },
      }}
    >
      <Stack.Screen
        name="Home"
        component={HomeScreen}
        options={{ title: 'My Home' }}
      />
      <Stack.Screen
        name="Profile"
        component={ProfileScreen}
        options={{ title: 'User Profile' }}
      />
      <Stack.Screen name="Settings" component={SettingsScreen} />
    </Stack.Navigator>
  );
}
```

### 3.2 Navigation Methods

```typescript
import { NativeStackNavigationProp } from '@react-navigation/native-stack';

type ProfileScreenProps = {
  navigation: NativeStackNavigationProp<StackParamList, 'Profile'>;
  route: RouteProp<StackParamList, 'Profile'>;
};

function ProfileScreen({ navigation, route }: ProfileScreenProps) {
  const { userId } = route.params;

  return (
    <View className="flex-1 p-4">
      {/* Navigate to a screen */}
      <Button
        title="Go to Settings"
        onPress={() => navigation.navigate('Settings')}
      />

      {/* Go back */}
      <Button title="Go Back" onPress={() => navigation.goBack()} />

      {/* Push same screen (creates new instance) */}
      <Button
        title="View Another Profile"
        onPress={() => navigation.push('Profile', { userId: '456' })}
      />

      {/* Pop to top of stack */}
      <Button title="Go to Home" onPress={() => navigation.popToTop()} />

      {/* Replace current screen */}
      <Button
        title="Replace with Settings"
        onPress={() => navigation.replace('Settings')}
      />
    </View>
  );
}
```

### 3.3 Dynamic Header Customization

```typescript
function DetailScreen({ navigation, route }) {
  useEffect(() => {
    navigation.setOptions({
      title: route.params.title,
      headerRight: () => (
        <Button
          onPress={() => alert('Saved!')}
          title="Save"
          color="#fff"
        />
      ),
    });
  }, [navigation, route.params.title]);

  return <View>{/* Content */}</View>;
}
```

### 3.4 Header Buttons

```typescript
import { HeaderBackButton } from '@react-navigation/elements';

<Stack.Screen
  name="Details"
  component={DetailsScreen}
  options={({ navigation }) => ({
    headerLeft: (props) => (
      <HeaderBackButton
        {...props}
        onPress={() => {
          // Custom back behavior
          alert('Going back!');
          navigation.goBack();
        }}
      />
    ),
    headerRight: () => (
      <View className="flex-row">
        <TouchableOpacity className="mr-4" onPress={() => alert('Share')}>
          <Text className="text-white">Share</Text>
        </TouchableOpacity>
        <TouchableOpacity onPress={() => alert('More')}>
          <Text className="text-white">More</Text>
        </TouchableOpacity>
      </View>
    ),
  })}
/>
```

### 3.5 Modal Presentation

```typescript
<Stack.Navigator>
  <Stack.Screen name="Home" component={HomeScreen} />

  {/* Modal screens */}
  <Stack.Group screenOptions={{ presentation: 'modal' }}>
    <Stack.Screen name="CreatePost" component={CreatePostScreen} />
    <Stack.Screen name="ShareSheet" component={ShareSheetScreen} />
  </Stack.Group>

  {/* Full screen modal */}
  <Stack.Group screenOptions={{ presentation: 'fullScreenModal' }}>
    <Stack.Screen name="FullScreenEdit" component={EditScreen} />
  </Stack.Group>
</Stack.Navigator>
```

---

## 📚 Lesson 4: Tab Navigation

### 4.1 Bottom Tab Navigator

```typescript
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import Ionicons from '@expo/vector-icons/Ionicons';

type TabParamList = {
  Home: undefined;
  Search: undefined;
  Notifications: undefined;
  Profile: undefined;
};

const Tab = createBottomTabNavigator<TabParamList>();

function MyTabs() {
  return (
    <Tab.Navigator
      screenOptions={({ route }) => ({
        tabBarIcon: ({ focused, color, size }) => {
          let iconName;

          if (route.name === 'Home') {
            iconName = focused ? 'home' : 'home-outline';
          } else if (route.name === 'Search') {
            iconName = focused ? 'search' : 'search-outline';
          } else if (route.name === 'Notifications') {
            iconName = focused ? 'notifications' : 'notifications-outline';
          } else if (route.name === 'Profile') {
            iconName = focused ? 'person' : 'person-outline';
          }

          return <Ionicons name={iconName} size={size} color={color} />;
        },
        tabBarActiveTintColor: '#3b82f6',
        tabBarInactiveTintColor: 'gray',
      })}
    >
      <Tab.Screen name="Home" component={HomeScreen} />
      <Tab.Screen name="Search" component={SearchScreen} />
      <Tab.Screen name="Notifications" component={NotificationsScreen} />
      <Tab.Screen name="Profile" component={ProfileScreen} />
    </Tab.Navigator>
  );
}
```

### 4.2 Custom Tab Bar

```typescript
import { View, Text, TouchableOpacity } from 'react-native';

function MyTabBar({ state, descriptors, navigation }) {
  return (
    <View className="flex-row bg-white border-t border-gray-200">
      {state.routes.map((route, index) => {
        const { options } = descriptors[route.key];
        const label = options.tabBarLabel ?? options.title ?? route.name;
        const isFocused = state.index === index;

        const onPress = () => {
          const event = navigation.emit({
            type: 'tabPress',
            target: route.key,
            canPreventDefault: true,
          });

          if (!isFocused && !event.defaultPrevented) {
            navigation.navigate(route.name);
          }
        };

        return (
          <TouchableOpacity
            key={index}
            onPress={onPress}
            className={`flex-1 items-center justify-center py-3 ${
              isFocused ? 'bg-blue-50' : ''
            }`}
          >
            {options.tabBarIcon?.({
              focused: isFocused,
              color: isFocused ? '#3b82f6' : '#9ca3af',
              size: 24,
            })}
            <Text
              className={`text-xs mt-1 ${
                isFocused ? 'text-blue-600 font-semibold' : 'text-gray-500'
              }`}
            >
              {label}
            </Text>
          </TouchableOpacity>
        );
      })}
    </View>
  );
}

// Usage
<Tab.Navigator tabBar={(props) => <MyTabBar {...props} />}>
  {/* ... screens */}
</Tab.Navigator>
```

### 4.3 Badge on Tab

```typescript
<Tab.Screen
  name="Notifications"
  component={NotificationsScreen}
  options={{
    tabBarBadge: 3,
    tabBarBadgeStyle: { backgroundColor: '#ef4444' },
  }}
/>
```

---

## 📚 Lesson 5: Drawer Navigation

### 5.1 Basic Drawer Navigator

```typescript
import { createDrawerNavigator } from '@react-navigation/drawer';

const Drawer = createDrawerNavigator();

function MyDrawer() {
  return (
    <Drawer.Navigator
      screenOptions={{
        drawerStyle: {
          backgroundColor: '#fff',
          width: 280,
        },
        drawerActiveTintColor: '#3b82f6',
        drawerInactiveTintColor: '#9ca3af',
      }}
    >
      <Drawer.Screen
        name="Home"
        component={HomeScreen}
        options={{
          drawerIcon: ({ color, size }) => (
            <Ionicons name="home" size={size} color={color} />
          ),
        }}
      />
      <Drawer.Screen
        name="Profile"
        component={ProfileScreen}
        options={{
          drawerIcon: ({ color, size }) => (
            <Ionicons name="person" size={size} color={color} />
          ),
        }}
      />
      <Drawer.Screen
        name="Settings"
        component={SettingsScreen}
        options={{
          drawerIcon: ({ color, size }) => (
            <Ionicons name="settings" size={size} color={color} />
          ),
        }}
      />
    </Drawer.Navigator>
  );
}
```

### 5.2 Custom Drawer Content

```typescript
import { DrawerContentScrollView, DrawerItemList } from '@react-navigation/drawer';

function CustomDrawerContent(props) {
  return (
    <DrawerContentScrollView {...props} className="bg-white">
      {/* Header */}
      <View className="bg-blue-500 p-6 mb-4">
        <Image
          source={{ uri: 'https://via.placeholder.com/100' }}
          className="w-20 h-20 rounded-full mb-3"
        />
        <Text className="text-white text-xl font-bold">John Doe</Text>
        <Text className="text-blue-100">john@example.com</Text>
      </View>

      {/* Navigation items */}
      <DrawerItemList {...props} />

      {/* Custom items */}
      <View className="border-t border-gray-200 mt-4 pt-4">
        <TouchableOpacity
          className="px-4 py-3"
          onPress={() => alert('Logout')}
        >
          <View className="flex-row items-center">
            <Ionicons name="log-out-outline" size={24} color="#ef4444" />
            <Text className="ml-8 text-red-500 text-base">Logout</Text>
          </View>
        </TouchableOpacity>
      </View>
    </DrawerContentScrollView>
  );
}

// Usage
<Drawer.Navigator drawerContent={(props) => <CustomDrawerContent {...props} />}>
  {/* screens */}
</Drawer.Navigator>
```

---

## 📚 Lesson 6: Nested Navigation

### 6.1 Tabs with Stack Navigation

```typescript
// Bottom tabs as main navigator
function HomeTabs() {
  return (
    <Tab.Navigator>
      <Tab.Screen name="Feed" component={FeedStack} />
      <Tab.Screen name="Search" component={SearchStack} />
      <Tab.Screen name="Profile" component={ProfileStack} />
    </Tab.Navigator>
  );
}

// Each tab has its own stack
function FeedStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="FeedList" component={FeedListScreen} />
      <Stack.Screen name="PostDetails" component={PostDetailsScreen} />
      <Stack.Screen name="Comments" component={CommentsScreen} />
    </Stack.Navigator>
  );
}

function ProfileStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="ProfileHome" component={ProfileHomeScreen} />
      <Stack.Screen name="EditProfile" component={EditProfileScreen} />
      <Stack.Screen name="Settings" component={SettingsScreen} />
    </Stack.Navigator>
  );
}

// Root navigator
export default function App() {
  return (
    <NavigationContainer>
      <HomeTabs />
    </NavigationContainer>
  );
}
```

### 6.2 Drawer with Tabs

```typescript
function DrawerWithTabs() {
  return (
    <Drawer.Navigator>
      <Drawer.Screen name="HomeTabs" component={HomeTabs} />
      <Drawer.Screen name="Settings" component={SettingsScreen} />
      <Drawer.Screen name="Help" component={HelpScreen} />
    </Drawer.Navigator>
  );
}

function HomeTabs() {
  return (
    <Tab.Navigator>
      <Tab.Screen name="Home" component={HomeScreen} />
      <Tab.Screen name="Explore" component={ExploreScreen} />
      <Tab.Screen name="Profile" component={ProfileScreen} />
    </Tab.Navigator>
  );
}
```

---

## 📚 Lesson 7: Deep Linking

### 7.1 Configure Deep Linking

**app.json:**

```json
{
  "expo": {
    "scheme": "myapp",
    "android": {
      "intentFilters": [
        {
          "action": "VIEW",
          "data": [
            {
              "scheme": "https",
              "host": "*.myapp.com",
              "pathPrefix": "/records"
            }
          ],
          "category": ["BROWSABLE", "DEFAULT"]
        }
      ]
    },
    "ios": {
      "associatedDomains": ["applinks:myapp.com"]
    }
  }
}
```

**App.tsx:**

```typescript
import { Linking } from 'react-native';

const linking = {
  prefixes: ['myapp://', 'https://myapp.com'],
  config: {
    screens: {
      Home: '',
      Profile: 'profile/:userId',
      Post: 'post/:postId',
      Settings: 'settings',
    },
  },
};

export default function App() {
  return (
    <NavigationContainer linking={linking}>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Profile" component={ProfileScreen} />
        <Stack.Screen name="Post" component={PostScreen} />
        <Stack.Screen name="Settings" component={SettingsScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

// Now these URLs work:
// myapp://profile/123
// https://myapp.com/post/456
// myapp://settings
```

### 7.2 Handling Deep Links

```typescript
import { useEffect } from "react";
import * as Linking from "expo-linking";

function useDeepLinking(navigation) {
  useEffect(() => {
    // Handle initial URL
    Linking.getInitialURL().then((url) => {
      if (url) {
        handleDeepLink(url);
      }
    });

    // Handle URL when app is already open
    const subscription = Linking.addEventListener("url", ({ url }) => {
      handleDeepLink(url);
    });

    return () => subscription.remove();
  }, []);

  const handleDeepLink = (url: string) => {
    const { path, queryParams } = Linking.parse(url);

    if (path === "post") {
      navigation.navigate("Post", { postId: queryParams.id });
    } else if (path === "profile") {
      navigation.navigate("Profile", { userId: queryParams.id });
    }
  };
}
```

---

## 📚 Lesson 8: Authentication Flow

### 8.1 Auth Navigation Pattern

```typescript
import { useState, useEffect, createContext, useContext } from 'react';

type AuthContextType = {
  user: any | null;
  signIn: (email: string, password: string) => Promise<void>;
  signOut: () => void;
  isLoading: boolean;
};

const AuthContext = createContext<AuthContextType>({} as AuthContextType);

export function useAuth() {
  return useContext(AuthContext);
}

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    // Check if user is logged in on app start
    checkAuth();
  }, []);

  const checkAuth = async () => {
    try {
      // Check stored token/session
      const token = await AsyncStorage.getItem('token');
      if (token) {
        // Validate token and get user
        const user = await fetchUser(token);
        setUser(user);
      }
    } catch (error) {
      console.error('Auth check failed:', error);
    } finally {
      setIsLoading(false);
    }
  };

  const signIn = async (email: string, password: string) => {
    const response = await login(email, password);
    setUser(response.user);
    await AsyncStorage.setItem('token', response.token);
  };

  const signOut = async () => {
    setUser(null);
    await AsyncStorage.removeItem('token');
  };

  return (
    <AuthContext.Provider value={{ user, signIn, signOut, isLoading }}>
      {children}
    </AuthContext.Provider>
  );
}

// Navigation structure
function Navigation() {
  const { user, isLoading } = useAuth();

  if (isLoading) {
    return <LoadingScreen />;
  }

  return (
    <NavigationContainer>
      {user ? <AppNavigator /> : <AuthNavigator />}
    </NavigationContainer>
  );
}

// Auth screens (login, register)
function AuthNavigator() {
  return (
    <Stack.Navigator screenOptions={{ headerShown: false }}>
      <Stack.Screen name="Login" component={LoginScreen} />
      <Stack.Screen name="Register" component={RegisterScreen} />
      <Stack.Screen name="ForgotPassword" component={ForgotPasswordScreen} />
    </Stack.Navigator>
  );
}

// Main app screens (after login)
function AppNavigator() {
  return (
    <Tab.Navigator>
      <Tab.Screen name="Home" component={HomeScreen} />
      <Tab.Screen name="Profile" component={ProfileScreen} />
      <Tab.Screen name="Settings" component={SettingsScreen} />
    </Tab.Navigator>
  );
}

// Root component
export default function App() {
  return (
    <AuthProvider>
      <Navigation />
    </AuthProvider>
  );
}
```

---

## 🎯 Hands-on Project 4.1: "E-commerce Navigation"

### Objective

Build a complete navigation system for an e-commerce app with nested navigators, authentication, and deep linking.

### Features

1. Authentication flow (login/register)
2. Bottom tabs with nested stacks
3. Drawer navigation
4. Product detail deep linking
5. Shopping cart

### Implementation

```typescript
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { createDrawerNavigator } from '@react-navigation/drawer';
import Ionicons from '@expo/vector-icons/Ionicons';

const Stack = createNativeStackNavigator();
const Tab = createBottomTabNavigator();
const Drawer = createDrawerNavigator();

// Auth Navigator
function AuthNavigator() {
  return (
    <Stack.Navigator screenOptions={{ headerShown: false }}>
      <Stack.Screen name="Login" component={LoginScreen} />
      <Stack.Screen name="Register" component={RegisterScreen} />
    </Stack.Navigator>
  );
}

// Home Stack
function HomeStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen
        name="ProductList"
        component={ProductListScreen}
        options={{ title: 'Shop' }}
      />
      <Stack.Screen
        name="ProductDetails"
        component={ProductDetailsScreen}
        options={({ route }) => ({ title: route.params.product.name })}
      />
    </Stack.Navigator>
  );
}

// Categories Stack
function CategoriesStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Categories" component={CategoriesScreen} />
      <Stack.Screen name="Category" component={CategoryScreen} />
    </Stack.Navigator>
  );
}

// Cart Stack
function CartStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Cart" component={CartScreen} />
      <Stack.Screen name="Checkout" component={CheckoutScreen} />
    </Stack.Navigator>
  );
}

// Profile Stack
function ProfileStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Profile" component={ProfileScreen} />
      <Stack.Screen name="Orders" component={OrdersScreen} />
      <Stack.Screen name="OrderDetails" component={OrderDetailsScreen} />
    </Stack.Navigator>
  );
}

// Main Tabs
function MainTabs() {
  return (
    <Tab.Navigator
      screenOptions={({ route }) => ({
        tabBarIcon: ({ focused, color, size }) => {
          const icons = {
            Home: focused ? 'home' : 'home-outline',
            Categories: focused ? 'grid' : 'grid-outline',
            Cart: focused ? 'cart' : 'cart-outline',
            Profile: focused ? 'person' : 'person-outline',
          };
          return <Ionicons name={icons[route.name]} size={size} color={color} />;
        },
        tabBarActiveTintColor: '#3b82f6',
        tabBarInactiveTintColor: '#9ca3af',
        headerShown: false,
      })}
    >
      <Tab.Screen name="Home" component={HomeStack} />
      <Tab.Screen name="Categories" component={CategoriesStack} />
      <Tab.Screen name="Cart" component={CartStack} />
      <Tab.Screen name="Profile" component={ProfileStack} />
    </Tab.Navigator>
  );
}

// App Navigator with Drawer
function AppNavigator() {
  return (
    <Drawer.Navigator>
      <Drawer.Screen name="MainTabs" component={MainTabs} options={{ title: 'Shop' }} />
      <Drawer.Screen name="Wishlist" component={WishlistScreen} />
      <Drawer.Screen name="Settings" component={SettingsScreen} />
      <Drawer.Screen name="Help" component={HelpScreen} />
    </Drawer.Navigator>
  );
}

// Root Navigator
export default function App() {
  const { user, isLoading } = useAuth();

  if (isLoading) {
    return <LoadingScreen />;
  }

  const linking = {
    prefixes: ['myshop://', 'https://myshop.com'],
    config: {
      screens: {
        MainTabs: {
          screens: {
            Home: {
              screens: {
                ProductDetails: 'product/:productId',
              },
            },
          },
        },
      },
    },
  };

  return (
    <NavigationContainer linking={linking}>
      {user ? <AppNavigator /> : <AuthNavigator />}
    </NavigationContainer>
  );
}
```

---

## 📝 Module 4 Summary

### What You've Learned

- ✅ Mobile navigation patterns and best practices
- ✅ React Navigation setup and configuration
- ✅ Stack navigation for hierarchical flows
- ✅ Tab navigation for primary sections
- ✅ Drawer navigation for side menus
- ✅ Nested navigation (combining navigators)
- ✅ Deep linking and universal links
- ✅ Authentication flow implementation
- ✅ Custom headers and tab bars

### Key Takeaways

1. **Stack Navigator** is for hierarchical navigation
2. **Tab Navigator** provides quick access to main sections
3. **Drawer Navigator** works well for secondary features
4. **Nesting navigators** creates complex navigation structures
5. **Deep linking** enables sharing and external navigation
6. **Authentication flows** use conditional rendering

### Common Navigation Patterns

```typescript
// Navigate to screen
navigation.navigate("ScreenName", { param: value });

// Go back
navigation.goBack();

// Replace current screen
navigation.replace("ScreenName");

// Reset navigation state
navigation.reset({
  index: 0,
  routes: [{ name: "Home" }],
});

// Access params
const { param } = route.params;
```

---

## ✅ Module 4 Checklist

Before moving to Module 5, ensure you can:

- [ ] Set up React Navigation in a project
- [ ] Create stack navigators
- [ ] Implement tab navigation
- [ ] Build drawer navigation
- [ ] Combine multiple navigators
- [ ] Pass parameters between screens
- [ ] Customize headers and navigation bars
- [ ] Handle deep linking
- [ ] Implement authentication flows

---

## 🎓 Additional Practice

### Exercises

1. **Social Media App Navigation**: Implement tabs with nested stacks for feed, search, and profile
2. **Settings Flow**: Create a hierarchical settings navigation with multiple levels
3. **Onboarding**: Build a stack-based onboarding flow with skip functionality

### Resources

- [React Navigation Documentation](https://reactnavigation.org/)
- [Navigation Patterns](https://reactnavigation.org/docs/use-cases)
- [Deep Linking Guide](https://reactnavigation.org/docs/deep-linking/)

---

## 🚀 Ready for Module 5?

Once you're comfortable with:

- Navigation patterns
- Stack, tab, and drawer navigators
- Deep linking

**You're ready to learn State Management & Data Persistence!**

---

**Next Module Preview**: In Module 5, we'll explore state management solutions (Context, Redux Toolkit, Zustand), local data persistence (AsyncStorage, SQLite), and offline-first patterns to build robust, data-driven applications!

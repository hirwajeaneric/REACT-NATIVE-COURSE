# Module 5: State Management & Data Persistence

> **Duration**: 10-12 hours | **Week**: 4-5

---

## 🎯 Module Overview

State management and data persistence are crucial for building robust mobile applications. In this module, you'll learn how to manage application state effectively, store data locally on the device, and implement offline-first patterns for a seamless user experience.

### Learning Objectives

By the end of this module, you will be able to:

- ✅ Choose the right state management solution for your app
- ✅ Implement global state with Context API
- ✅ Use Redux Toolkit for complex state management
- ✅ Leverage Zustand as a lightweight alternative
- ✅ Store data locally with AsyncStorage
- ✅ Work with SQLite for relational data
- ✅ Implement offline-first patterns
- ✅ Handle app lifecycle and background states
- ✅ Sync local data with remote servers

### Prerequisites

Before starting, ensure you have:

- ✅ Completed Modules 1-4
- ✅ Understanding of React hooks (useState, useEffect, useContext)
- ✅ Familiarity with async/await

---

## 📚 Lesson 1: State Management Fundamentals

### 1.1 Types of State

**Local State**

- UI state (modals, dropdowns, form inputs)
- Scoped to a single component
- Use `useState` hook

**Global State**

- Authentication (user session)
- Theme preferences
- Shopping cart
- Shared across multiple components

**Server State**

- Data from APIs
- Cache management
- Loading and error states
- Consider React Query or SWR

### 1.2 When to Use What

```typescript
// Local state - Component-specific
function Counter() {
  const [count, setCount] = useState(0);
  return <Button title={`Count: ${count}`} onPress={() => setCount(count + 1)} />;
}

// Lifted state - Shared between sibling components
function Parent() {
  const [user, setUser] = useState(null);
  return (
    <>
      <UserProfile user={user} />
      <UserSettings user={user} onUpdate={setUser} />
    </>
  );
}

// Global state - App-wide
// Use Context, Redux, or Zustand
```

---

## 📚 Lesson 2: Context API

### 2.1 Basic Context Setup

```typescript
import { createContext, useContext, useState, ReactNode } from 'react';

// Define context type
type ThemeContextType = {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
};

// Create context
const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

// Provider component
export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');

  const toggleTheme = () => {
    setTheme((prev) => (prev === 'light' ? 'dark' : 'light'));
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// Custom hook for consuming context
export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}

// Usage in App
function App() {
  return (
    <ThemeProvider>
      <NavigationContainer>
        <AppNavigator />
      </NavigationContainer>
    </ThemeProvider>
  );
}

// Usage in components
function MyScreen() {
  const { theme, toggleTheme } = useTheme();

  return (
    <View className={theme === 'dark' ? 'bg-gray-900' : 'bg-white'}>
      <Button title="Toggle Theme" onPress={toggleTheme} />
    </View>
  );
}
```

### 2.2 Complex Context with Reducer

```typescript
import { createContext, useContext, useReducer, ReactNode } from 'react';

type CartItem = {
  id: string;
  name: string;
  price: number;
  quantity: number;
};

type CartState = {
  items: CartItem[];
  total: number;
};

type CartAction =
  | { type: 'ADD_ITEM'; payload: CartItem }
  | { type: 'REMOVE_ITEM'; payload: string }
  | { type: 'UPDATE_QUANTITY'; payload: { id: string; quantity: number } }
  | { type: 'CLEAR_CART' };

const cartReducer = (state: CartState, action: CartAction): CartState => {
  switch (action.type) {
    case 'ADD_ITEM': {
      const existingItem = state.items.find((item) => item.id === action.payload.id);

      if (existingItem) {
        const updatedItems = state.items.map((item) =>
          item.id === action.payload.id
            ? { ...item, quantity: item.quantity + action.payload.quantity }
            : item
        );
        return {
          items: updatedItems,
          total: calculateTotal(updatedItems),
        };
      }

      const newItems = [...state.items, action.payload];
      return {
        items: newItems,
        total: calculateTotal(newItems),
      };
    }

    case 'REMOVE_ITEM': {
      const filtered = state.items.filter((item) => item.id !== action.payload);
      return {
        items: filtered,
        total: calculateTotal(filtered),
      };
    }

    case 'UPDATE_QUANTITY': {
      const updated = state.items.map((item) =>
        item.id === action.payload.id
          ? { ...item, quantity: action.payload.quantity }
          : item
      );
      return {
        items: updated,
        total: calculateTotal(updated),
      };
    }

    case 'CLEAR_CART':
      return { items: [], total: 0 };

    default:
      return state;
  }
};

function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

type CartContextType = {
  state: CartState;
  addItem: (item: CartItem) => void;
  removeItem: (id: string) => void;
  updateQuantity: (id: string, quantity: number) => void;
  clearCart: () => void;
};

const CartContext = createContext<CartContextType | undefined>(undefined);

export function CartProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(cartReducer, { items: [], total: 0 });

  const addItem = (item: CartItem) => {
    dispatch({ type: 'ADD_ITEM', payload: item });
  };

  const removeItem = (id: string) => {
    dispatch({ type: 'REMOVE_ITEM', payload: id });
  };

  const updateQuantity = (id: string, quantity: number) => {
    dispatch({ type: 'UPDATE_QUANTITY', payload: { id, quantity } });
  };

  const clearCart = () => {
    dispatch({ type: 'CLEAR_CART' });
  };

  return (
    <CartContext.Provider value={{ state, addItem, removeItem, updateQuantity, clearCart }}>
      {children}
    </CartContext.Provider>
  );
}

export function useCart() {
  const context = useContext(CartContext);
  if (!context) {
    throw new Error('useCart must be used within CartProvider');
  }
  return context;
}
```

---

## 📚 Lesson 3: Redux Toolkit

### 3.1 Setup Redux Toolkit

```bash
npm install @reduxjs/toolkit react-redux
```

### 3.2 Create a Store

**store/userSlice.ts:**

```typescript
import { createSlice, PayloadAction } from "@reduxjs/toolkit";

type User = {
  id: string;
  name: string;
  email: string;
};

type UserState = {
  currentUser: User | null;
  isLoading: boolean;
  error: string | null;
};

const initialState: UserState = {
  currentUser: null,
  isLoading: false,
  error: null,
};

const userSlice = createSlice({
  name: "user",
  initialState,
  reducers: {
    setUser: (state, action: PayloadAction<User>) => {
      state.currentUser = action.payload;
      state.error = null;
    },
    clearUser: (state) => {
      state.currentUser = null;
    },
    setLoading: (state, action: PayloadAction<boolean>) => {
      state.isLoading = action.payload;
    },
    setError: (state, action: PayloadAction<string>) => {
      state.error = action.payload;
      state.isLoading = false;
    },
  },
});

export const { setUser, clearUser, setLoading, setError } = userSlice.actions;
export default userSlice.reducer;
```

**store/index.ts:**

```typescript
import { configureStore } from "@reduxjs/toolkit";
import userReducer from "./userSlice";
import cartReducer from "./cartSlice";

export const store = configureStore({
  reducer: {
    user: userReducer,
    cart: cartReducer,
  },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

**store/hooks.ts:**

```typescript
import { TypedUseSelectorHook, useDispatch, useSelector } from "react-redux";
import type { RootState, AppDispatch } from "./index";

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

### 3.3 Provider Setup

```typescript
import { Provider } from 'react-redux';
import { store } from './store';

export default function App() {
  return (
    <Provider store={store}>
      <NavigationContainer>
        <AppNavigator />
      </NavigationContainer>
    </Provider>
  );
}
```

### 3.4 Using Redux in Components

```typescript
import { useAppSelector, useAppDispatch } from '../store/hooks';
import { setUser, clearUser } from '../store/userSlice';

function ProfileScreen() {
  const dispatch = useAppDispatch();
  const user = useAppSelector((state) => state.user.currentUser);
  const isLoading = useAppSelector((state) => state.user.isLoading);

  const handleLogin = async () => {
    const userData = await login();
    dispatch(setUser(userData));
  };

  const handleLogout = () => {
    dispatch(clearUser());
  };

  return (
    <View className="flex-1 p-4">
      {user ? (
        <>
          <Text className="text-xl font-bold">{user.name}</Text>
          <Text className="text-gray-600">{user.email}</Text>
          <Button title="Logout" onPress={handleLogout} />
        </>
      ) : (
        <Button title="Login" onPress={handleLogin} />
      )}
    </View>
  );
}
```

### 3.5 Async Thunks

```typescript
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";

// Async action
export const fetchUser = createAsyncThunk(
  "user/fetchUser",
  async (userId: string, { rejectWithValue }) => {
    try {
      const response = await fetch(`/api/users/${userId}`);
      if (!response.ok) throw new Error("Failed to fetch user");
      return await response.json();
    } catch (error) {
      return rejectWithValue(error.message);
    }
  },
);

const userSlice = createSlice({
  name: "user",
  initialState,
  reducers: {
    // ... synchronous reducers
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchUser.pending, (state) => {
        state.isLoading = true;
        state.error = null;
      })
      .addCase(fetchUser.fulfilled, (state, action) => {
        state.currentUser = action.payload;
        state.isLoading = false;
      })
      .addCase(fetchUser.rejected, (state, action) => {
        state.isLoading = false;
        state.error = action.payload as string;
      });
  },
});

// Usage
function MyComponent() {
  const dispatch = useAppDispatch();

  useEffect(() => {
    dispatch(fetchUser("123"));
  }, []);
}
```

---

## 📚 Lesson 4: Zustand (Lightweight Alternative)

### 4.1 Setup Zustand

```bash
npm install zustand
```

### 4.2 Create a Store

```typescript
import { create } from 'zustand';

type User = {
  id: string;
  name: string;
  email: string;
};

type UserStore = {
  user: User | null;
  isLoading: boolean;
  error: string | null;
  setUser: (user: User) => void;
  clearUser: () => void;
  fetchUser: (id: string) => Promise<void>;
};

export const useUserStore = create<UserStore>((set) => ({
  user: null,
  isLoading: false,
  error: null,

  setUser: (user) => set({ user, error: null }),

  clearUser: () => set({ user: null }),

  fetchUser: async (id) => {
    set({ isLoading: true, error: null });
    try {
      const response = await fetch(`/api/users/${id}`);
      const user = await response.json();
      set({ user, isLoading: false });
    } catch (error) {
      set({ error: error.message, isLoading: false });
    }
  },
}));

// Usage in component
function ProfileScreen() {
  const { user, isLoading, fetchUser, clearUser } = useUserStore();

  useEffect(() => {
    fetchUser('123');
  }, []);

  return (
    <View>
      {isLoading ? (
        <ActivityIndicator />
      ) : user ? (
        <>
          <Text>{user.name}</Text>
          <Button title="Logout" onPress={clearUser} />
        </>
      ) : (
        <Text>No user</Text>
      )}
    </View>
  );
}
```

### 4.3 Persist Store

```typescript
import { create } from "zustand";
import { persist, createJSONStorage } from "zustand/middleware";
import AsyncStorage from "@react-native-async-storage/async-storage";

export const useUserStore = create(
  persist<UserStore>(
    (set) => ({
      user: null,
      setUser: (user) => set({ user }),
      clearUser: () => set({ user: null }),
    }),
    {
      name: "user-storage",
      storage: createJSONStorage(() => AsyncStorage),
    },
  ),
);
```

---

## 📚 Lesson 5: Local Data Persistence

### 5.1 AsyncStorage

**Installation:**

```bash
npx expo install @react-native-async-storage/async-storage
```

**Basic Usage:**

```typescript
import AsyncStorage from "@react-native-async-storage/async-storage";

// Store data
const storeData = async (key: string, value: any) => {
  try {
    await AsyncStorage.setItem(key, JSON.stringify(value));
  } catch (error) {
    console.error("Error storing data:", error);
  }
};

// Retrieve data
const getData = async (key: string) => {
  try {
    const value = await AsyncStorage.getItem(key);
    return value ? JSON.parse(value) : null;
  } catch (error) {
    console.error("Error retrieving data:", error);
    return null;
  }
};

// Remove data
const removeData = async (key: string) => {
  try {
    await AsyncStorage.removeItem(key);
  } catch (error) {
    console.error("Error removing data:", error);
  }
};

// Clear all data
const clearAll = async () => {
  try {
    await AsyncStorage.clear();
  } catch (error) {
    console.error("Error clearing storage:", error);
  }
};

// Get all keys
const getAllKeys = async () => {
  try {
    return await AsyncStorage.getAllKeys();
  } catch (error) {
    console.error("Error getting keys:", error);
    return [];
  }
};
```

**Custom Hook:**

```typescript
import { useState, useEffect } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';

export function useAsyncStorage<T>(key: string, initialValue: T) {
  const [storedValue, setStoredValue] = useState<T>(initialValue);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    loadStoredValue();
  }, [key]);

  const loadStoredValue = async () => {
    try {
      const item = await AsyncStorage.getItem(key);
      if (item) {
        setStoredValue(JSON.parse(item));
      }
    } catch (error) {
      console.error('Error loading stored value:', error);
    } finally {
      setLoading(false);
    }
  };

  const setValue = async (value: T) => {
    try {
      setStoredValue(value);
      await AsyncStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error('Error setting value:', error);
    }
  };

  const removeValue = async () => {
    try {
      setStoredValue(initialValue);
      await AsyncStorage.removeItem(key);
    } catch (error) {
      console.error('Error removing value:', error);
    }
  };

  return { storedValue, setValue, removeValue, loading };
}

// Usage
function SettingsScreen() {
  const { storedValue: theme, setValue: setTheme } = useAsyncStorage('theme', 'light');

  return (
    <Button
      title={`Current: ${theme}`}
      onPress={() => setTheme(theme === 'light' ? 'dark' : 'light')}
    />
  );
}
```

### 5.2 Expo SecureStore (Sensitive Data)

```bash
npx expo install expo-secure-store
```

```typescript
import * as SecureStore from "expo-secure-store";

// Save secure data
const saveSecure = async (key: string, value: string) => {
  try {
    await SecureStore.setItemAsync(key, value);
  } catch (error) {
    console.error("Error saving secure data:", error);
  }
};

// Retrieve secure data
const getSecure = async (key: string) => {
  try {
    return await SecureStore.getItemAsync(key);
  } catch (error) {
    console.error("Error retrieving secure data:", error);
    return null;
  }
};

// Delete secure data
const deleteSecure = async (key: string) => {
  try {
    await SecureStore.deleteItemAsync(key);
  } catch (error) {
    console.error("Error deleting secure data:", error);
  }
};

// Usage for tokens
const saveAuthToken = async (token: string) => {
  await saveSecure("authToken", token);
};

const getAuthToken = async () => {
  return await getSecure("authToken");
};

const clearAuthToken = async () => {
  await deleteSecure("authToken");
};
```

### 5.3 SQLite Database

```bash
npx expo install expo-sqlite
```

```typescript
import * as SQLite from "expo-sqlite";

// Open database
const db = SQLite.openDatabase("myapp.db");

// Create table
const initDatabase = () => {
  db.transaction((tx) => {
    tx.executeSql(
      `CREATE TABLE IF NOT EXISTS notes (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT NOT NULL,
        content TEXT,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP
      );`,
      [],
      () => console.log("Table created"),
      (_, error) => {
        console.error("Error creating table:", error);
        return false;
      },
    );
  });
};

// Insert data
const addNote = (title: string, content: string) => {
  return new Promise((resolve, reject) => {
    db.transaction((tx) => {
      tx.executeSql(
        "INSERT INTO notes (title, content) VALUES (?, ?)",
        [title, content],
        (_, result) => resolve(result.insertId),
        (_, error) => {
          reject(error);
          return false;
        },
      );
    });
  });
};

// Query data
const getNotes = (): Promise<any[]> => {
  return new Promise((resolve, reject) => {
    db.transaction((tx) => {
      tx.executeSql(
        "SELECT * FROM notes ORDER BY created_at DESC",
        [],
        (_, { rows }) => resolve(rows._array),
        (_, error) => {
          reject(error);
          return false;
        },
      );
    });
  });
};

// Update data
const updateNote = (id: number, title: string, content: string) => {
  return new Promise((resolve, reject) => {
    db.transaction((tx) => {
      tx.executeSql(
        "UPDATE notes SET title = ?, content = ? WHERE id = ?",
        [title, content, id],
        (_, result) => resolve(result.rowsAffected),
        (_, error) => {
          reject(error);
          return false;
        },
      );
    });
  });
};

// Delete data
const deleteNote = (id: number) => {
  return new Promise((resolve, reject) => {
    db.transaction((tx) => {
      tx.executeSql(
        "DELETE FROM notes WHERE id = ?",
        [id],
        (_, result) => resolve(result.rowsAffected),
        (_, error) => {
          reject(error);
          return false;
        },
      );
    });
  });
};

// Custom hook for SQLite
function useNotes() {
  const [notes, setNotes] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    initDatabase();
    loadNotes();
  }, []);

  const loadNotes = async () => {
    try {
      const data = await getNotes();
      setNotes(data);
    } catch (error) {
      console.error("Error loading notes:", error);
    } finally {
      setLoading(false);
    }
  };

  const createNote = async (title: string, content: string) => {
    await addNote(title, content);
    await loadNotes();
  };

  const updateNoteById = async (id: number, title: string, content: string) => {
    await updateNote(id, title, content);
    await loadNotes();
  };

  const deleteNoteById = async (id: number) => {
    await deleteNote(id);
    await loadNotes();
  };

  return {
    notes,
    loading,
    createNote,
    updateNoteById,
    deleteNoteById,
    refreshNotes: loadNotes,
  };
}
```

---

## 📚 Lesson 6: Offline-First Patterns

### 6.1 Network Status Detection

```typescript
import NetInfo from '@react-native-community/netinfo';
import { useState, useEffect } from 'react';

export function useNetworkStatus() {
  const [isConnected, setIsConnected] = useState(true);
  const [isInternetReachable, setIsInternetReachable] = useState(true);

  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener((state) => {
      setIsConnected(state.isConnected ?? false);
      setIsInternetReachable(state.isInternetReachable ?? false);
    });

    return () => unsubscribe();
  }, []);

  return { isConnected, isInternetReachable };
}

// Usage
function MyScreen() {
  const { isConnected } = useNetworkStatus();

  return (
    <View>
      {!isConnected && (
        <View className="bg-yellow-500 p-2">
          <Text className="text-center text-white">You are offline</Text>
        </View>
      )}
      {/* Rest of the screen */}
    </View>
  );
}
```

### 6.2 Optimistic Updates

```typescript
function TodoList() {
  const [todos, setTodos] = useState([]);

  const addTodo = async (title: string) => {
    const tempId = Date.now().toString();
    const newTodo = { id: tempId, title, synced: false };

    // Optimistic update
    setTodos([...todos, newTodo]);

    try {
      // Sync with server
      const response = await fetch('/api/todos', {
        method: 'POST',
        body: JSON.stringify({ title }),
      });
      const serverTodo = await response.json();

      // Replace temp with server data
      setTodos((prev) =>
        prev.map((todo) => (todo.id === tempId ? { ...serverTodo, synced: true } : todo))
      );
    } catch (error) {
      // Revert on error
      setTodos((prev) => prev.filter((todo) => todo.id !== tempId));
      Alert.alert('Error', 'Failed to add todo');
    }
  };

  return (
    <FlatList
      data={todos}
      renderItem={({ item }) => (
        <View className={item.synced ? '' : 'opacity-50'}>
          <Text>{item.title}</Text>
          {!item.synced && <Text className="text-xs text-gray-500">Syncing...</Text>}
        </View>
      )}
    />
  );
}
```

---

## 📝 Module 5 Summary

### What You've Learned

- ✅ Different types of state (local, global, server)
- ✅ Context API for global state
- ✅ Redux Toolkit for complex state management
- ✅ Zustand as a lightweight alternative
- ✅ AsyncStorage for simple key-value storage
- ✅ SecureStore for sensitive data
- ✅ SQLite for relational data
- ✅ Offline-first patterns and network detection
- ✅ Optimistic updates for better UX

### Key Takeaways

1. **Choose the right tool**: Context for simple global state, Redux for complex apps, Zustand for simplicity
2. **AsyncStorage is async**: Always use await
3. **SecureStore for sensitive data**: Tokens, passwords, API keys
4. **SQLite for relational data**: When you need queries and relationships
5. **Think offline-first**: Better UX and resilience

---

## ✅ Module 5 Checklist

Before moving to Module 6, ensure you can:

- [ ] Set up and use Context API
- [ ] Implement Redux Toolkit with slices
- [ ] Create async thunks for API calls
- [ ] Use Zustand for state management
- [ ] Store and retrieve data with AsyncStorage
- [ ] Secure sensitive data with SecureStore
- [ ] Create and query SQLite databases
- [ ] Detect network status
- [ ] Implement optimistic updates

---

## 🎓 Additional Practice

### Exercises

1. **Notes App**: Build a complete notes app with SQLite and offline support
2. **Shopping Cart**: Implement a persistent cart with AsyncStorage
3. **Theme Manager**: Create a theme system with Context and AsyncStorage

### Resources

- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [Zustand Documentation](https://github.com/pmndrs/zustand)
- [AsyncStorage Documentation](https://react-native-async-storage.github.io/async-storage/)
- [SQLite Documentation](https://docs.expo.dev/versions/latest/sdk/sqlite/)

---

## 🚀 Ready for Module 6?

Once you're comfortable with:

- State management
- Data persistence
- Offline patterns

**You're ready to learn Backend Integration & Networking!**

---

**Next Module Preview**: In Module 6, we'll integrate with REST APIs, implement authentication with JWT tokens, handle file uploads, and build real-time features with WebSockets!

# Module 6: Backend Integration with NestJS

> **Duration**: 12-14 hours | **Week**: 5-6

---

## 🎯 Module Overview

Most mobile apps need a backend to store data, authenticate users, and provide dynamic content. In this module, you'll learn how to integrate your React Native app with a NestJS backend, handle authentication with JWT tokens, make API requests, upload files, and implement real-time features with WebSockets.

### Learning Objectives

By the end of this module, you will be able to:

- ✅ Set up a NestJS backend API
- ✅ Make HTTP requests with Axios
- ✅ Implement JWT authentication flow
- ✅ Handle secure token storage
- ✅ Upload images and files
- ✅ Implement pagination and filtering
- ✅ Handle errors and loading states
- ✅ Use WebSockets for real-time updates
- ✅ Implement push notifications
- ✅ Cache API responses

### Prerequisites

Before starting, ensure you have:

- ✅ Completed Modules 1-5
- ✅ Basic understanding of REST APIs
- ✅ Node.js installed (v16+)
- ✅ Familiarity with async/await

---

## 📚 Lesson 1: NestJS Backend Setup

### 1.1 Install NestJS CLI

```bash
npm install -g @nestjs/cli
```

### 1.2 Create Backend Project

```bash
# Create new NestJS project
nest new react-native-backend

# Navigate to project
cd react-native-backend

# Install dependencies
npm install @nestjs/jwt @nestjs/passport passport passport-jwt
npm install @nestjs/config class-validator class-transformer
npm install bcrypt
npm install -D @types/bcrypt @types/passport-jwt

# Start development server
npm run start:dev
```

### 1.3 Basic API Structure

**Create User Module:**

```bash
nest g module users
nest g controller users
nest g service users
```

**users/users.controller.ts:**

```typescript
import { Controller, Get, Post, Body, Param } from "@nestjs/common";
import { UsersService } from "./users.service";

@Controller("users")
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Get(":id")
  findOne(@Param("id") id: string) {
    return this.usersService.findOne(id);
  }

  @Post()
  create(@Body() createUserDto: any) {
    return this.usersService.create(createUserDto);
  }
}
```

**users/users.service.ts:**

```typescript
import { Injectable } from "@nestjs/common";

@Injectable()
export class UsersService {
  private users = [
    { id: "1", name: "John Doe", email: "john@example.com" },
    { id: "2", name: "Jane Smith", email: "jane@example.com" },
  ];

  findAll() {
    return this.users;
  }

  findOne(id: string) {
    return this.users.find((user) => user.id === id);
  }

  create(user: any) {
    const newUser = { id: Date.now().toString(), ...user };
    this.users.push(newUser);
    return newUser;
  }
}
```

### 1.4 Enable CORS

**main.ts:**

```typescript
import { NestFactory } from "@nestjs/core";
import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.enableCors({
    origin: true,
    credentials: true,
  });

  await app.listen(3000);
  console.log("Server running on http://localhost:3000");
}
bootstrap();
```

---

## 📚 Lesson 2: Making HTTP Requests

### 2.1 Setup Axios

```bash
npm install axios
```

### 2.2 Create API Service

**services/api.ts:**

```typescript
import axios from "axios";

const API_URL = __DEV__
  ? "http://localhost:3000" // Development
  : "https://api.yourapp.com"; // Production

export const api = axios.create({
  baseURL: API_URL,
  timeout: 10000,
  headers: {
    "Content-Type": "application/json",
  },
});

// Request interceptor
api.interceptors.request.use(
  async (config) => {
    const token = await getAuthToken();
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error),
);

// Response interceptor
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Handle unauthorized - logout user
      await clearAuthToken();
      // Navigate to login screen
    }
    return Promise.reject(error);
  },
);
```

### 2.3 API Methods

**services/userService.ts:**

```typescript
import { api } from "./api";

export type User = {
  id: string;
  name: string;
  email: string;
};

export const userService = {
  // Get all users
  getAll: async (): Promise<User[]> => {
    const response = await api.get("/users");
    return response.data;
  },

  // Get user by ID
  getById: async (id: string): Promise<User> => {
    const response = await api.get(`/users/${id}`);
    return response.data;
  },

  // Create user
  create: async (userData: Partial<User>): Promise<User> => {
    const response = await api.post("/users", userData);
    return response.data;
  },

  // Update user
  update: async (id: string, userData: Partial<User>): Promise<User> => {
    const response = await api.patch(`/users/${id}`, userData);
    return response.data;
  },

  // Delete user
  delete: async (id: string): Promise<void> => {
    await api.delete(`/users/${id}`);
  },
};
```

### 2.4 Using in Components

```typescript
import { useState, useEffect } from 'react';
import { View, Text, FlatList, ActivityIndicator } from 'react-native';
import { userService, User } from '../services/userService';

function UsersScreen() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    loadUsers();
  }, []);

  const loadUsers = async () => {
    try {
      setLoading(true);
      setError(null);
      const data = await userService.getAll();
      setUsers(data);
    } catch (err) {
      setError('Failed to load users');
      console.error(err);
    } finally {
      setLoading(false);
    }
  };

  if (loading) {
    return (
      <View className="flex-1 items-center justify-center">
        <ActivityIndicator size="large" />
      </View>
    );
  }

  if (error) {
    return (
      <View className="flex-1 items-center justify-center">
        <Text className="text-red-500">{error}</Text>
        <Button title="Retry" onPress={loadUsers} />
      </View>
    );
  }

  return (
    <FlatList
      data={users}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <View className="p-4 border-b border-gray-200">
          <Text className="text-lg font-bold">{item.name}</Text>
          <Text className="text-gray-600">{item.email}</Text>
        </View>
      )}
    />
  );
}
```

### 2.5 Custom Hook for API Calls

```typescript
import { useState, useCallback } from 'react';

type UseApiOptions<T> = {
  onSuccess?: (data: T) => void;
  onError?: (error: any) => void;
};

export function useApi<T>(
  apiFunc: (...args: any[]) => Promise<T>,
  options?: UseApiOptions<T>
) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const execute = useCallback(
    async (...args: any[]) => {
      try {
        setLoading(true);
        setError(null);
        const result = await apiFunc(...args);
        setData(result);
        options?.onSuccess?.(result);
        return result;
      } catch (err: any) {
        const errorMessage = err.response?.data?.message || 'An error occurred';
        setError(errorMessage);
        options?.onError?.(err);
        throw err;
      } finally {
        setLoading(false);
      }
    },
    [apiFunc, options]
  );

  return { data, loading, error, execute };
}

// Usage
function MyScreen() {
  const { data: users, loading, error, execute } = useApi(userService.getAll);

  useEffect(() => {
    execute();
  }, []);

  return (
    <View>
      {loading && <ActivityIndicator />}
      {error && <Text>{error}</Text>}
      {users && <UserList users={users} />}
    </View>
  );
}
```

---

## 📚 Lesson 3: Authentication with JWT

### 3.1 Backend Authentication Setup

**auth/auth.module.ts:**

```typescript
import { Module } from "@nestjs/common";
import { JwtModule } from "@nestjs/jwt";
import { PassportModule } from "@nestjs/passport";
import { AuthService } from "./auth.service";
import { AuthController } from "./auth.controller";
import { JwtStrategy } from "./jwt.strategy";

@Module({
  imports: [
    PassportModule,
    JwtModule.register({
      secret: process.env.JWT_SECRET || "your-secret-key",
      signOptions: { expiresIn: "7d" },
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, JwtStrategy],
  exports: [AuthService],
})
export class AuthModule {}
```

**auth/auth.controller.ts:**

```typescript
import { Controller, Post, Body, UnauthorizedException } from "@nestjs/common";
import { AuthService } from "./auth.service";

@Controller("auth")
export class AuthController {
  constructor(private authService: AuthService) {}

  @Post("register")
  async register(
    @Body() registerDto: { email: string; password: string; name: string },
  ) {
    return this.authService.register(registerDto);
  }

  @Post("login")
  async login(@Body() loginDto: { email: string; password: string }) {
    const user = await this.authService.validateUser(
      loginDto.email,
      loginDto.password,
    );
    if (!user) {
      throw new UnauthorizedException("Invalid credentials");
    }
    return this.authService.login(user);
  }
}
```

**auth/auth.service.ts:**

```typescript
import { Injectable } from "@nestjs/common";
import { JwtService } from "@nestjs/jwt";
import * as bcrypt from "bcrypt";

@Injectable()
export class AuthService {
  private users = [];

  constructor(private jwtService: JwtService) {}

  async register(userData: { email: string; password: string; name: string }) {
    const hashedPassword = await bcrypt.hash(userData.password, 10);
    const user = {
      id: Date.now().toString(),
      email: userData.email,
      name: userData.name,
      password: hashedPassword,
    };
    this.users.push(user);

    const { password, ...result } = user;
    const token = this.jwtService.sign({ sub: user.id, email: user.email });

    return {
      user: result,
      access_token: token,
    };
  }

  async validateUser(email: string, password: string) {
    const user = this.users.find((u) => u.email === email);
    if (user && (await bcrypt.compare(password, user.password))) {
      const { password, ...result } = user;
      return result;
    }
    return null;
  }

  async login(user: any) {
    const payload = { sub: user.id, email: user.email };
    return {
      user,
      access_token: this.jwtService.sign(payload),
    };
  }
}
```

**auth/jwt.strategy.ts:**

```typescript
import { Injectable } from "@nestjs/common";
import { PassportStrategy } from "@nestjs/passport";
import { ExtractJwt, Strategy } from "passport-jwt";

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor() {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: process.env.JWT_SECRET || "your-secret-key",
    });
  }

  async validate(payload: any) {
    return { userId: payload.sub, email: payload.email };
  }
}
```

### 3.2 Frontend Authentication

**services/authService.ts:**

```typescript
import { api } from "./api";
import * as SecureStore from "expo-secure-store";

export type AuthResponse = {
  user: {
    id: string;
    email: string;
    name: string;
  };
  access_token: string;
};

export const authService = {
  login: async (email: string, password: string): Promise<AuthResponse> => {
    const response = await api.post("/auth/login", { email, password });
    await SecureStore.setItemAsync("token", response.data.access_token);
    return response.data;
  },

  register: async (
    email: string,
    password: string,
    name: string,
  ): Promise<AuthResponse> => {
    const response = await api.post("/auth/register", {
      email,
      password,
      name,
    });
    await SecureStore.setItemAsync("token", response.data.access_token);
    return response.data;
  },

  logout: async (): Promise<void> => {
    await SecureStore.deleteItemAsync("token");
  },

  getToken: async (): Promise<string | null> => {
    return await SecureStore.getItemAsync("token");
  },
};
```

**contexts/AuthContext.tsx:**

```typescript
import { createContext, useState, useContext, useEffect, ReactNode } from 'react';
import { authService, AuthResponse } from '../services/authService';

type AuthContextType = {
  user: any | null;
  login: (email: string, password: string) => Promise<void>;
  register: (email: string, password: string, name: string) => Promise<void>;
  logout: () => Promise<void>;
  isLoading: boolean;
};

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<any | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    checkAuth();
  }, []);

  const checkAuth = async () => {
    try {
      const token = await authService.getToken();
      if (token) {
        // Optionally fetch user profile
        // const profile = await userService.getProfile();
        // setUser(profile);
        setUser({ token }); // Simplified
      }
    } catch (error) {
      console.error('Auth check failed:', error);
    } finally {
      setIsLoading(false);
    }
  };

  const login = async (email: string, password: string) => {
    const response = await authService.login(email, password);
    setUser(response.user);
  };

  const register = async (email: string, password: string, name: string) => {
    const response = await authService.register(email, password, name);
    setUser(response.user);
  };

  const logout = async () => {
    await authService.logout();
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, register, logout, isLoading }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}
```

**Login Screen:**

```typescript
import { useState } from 'react';
import { View, Text, TextInput, Button, Alert } from 'react-native';
import { useAuth } from '../contexts/AuthContext';

function LoginScreen({ navigation }) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);
  const { login } = useAuth();

  const handleLogin = async () => {
    if (!email || !password) {
      Alert.alert('Error', 'Please fill in all fields');
      return;
    }

    try {
      setLoading(true);
      await login(email, password);
      // Navigation handled by auth state change
    } catch (error: any) {
      Alert.alert('Login Failed', error.response?.data?.message || 'Invalid credentials');
    } finally {
      setLoading(false);
    }
  };

  return (
    <View className="flex-1 p-6 justify-center bg-white">
      <Text className="text-3xl font-bold mb-8 text-center">Login</Text>

      <TextInput
        className="border border-gray-300 rounded-lg px-4 py-3 mb-4"
        placeholder="Email"
        value={email}
        onChangeText={setEmail}
        autoCapitalize="none"
        keyboardType="email-address"
      />

      <TextInput
        className="border border-gray-300 rounded-lg px-4 py-3 mb-6"
        placeholder="Password"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
      />

      <Button title={loading ? 'Logging in...' : 'Login'} onPress={handleLogin} disabled={loading} />

      <Text className="text-center mt-4 text-gray-600">
        Don't have an account?{' '}
        <Text className="text-blue-500" onPress={() => navigation.navigate('Register')}>
          Register
        </Text>
      </Text>
    </View>
  );
}
```

---

## 📚 Lesson 4: File Upload

### 4.1 Backend File Upload

```bash
npm install @nestjs/platform-express multer
npm install -D @types/multer
```

**upload/upload.controller.ts:**

```typescript
import {
  Controller,
  Post,
  UseInterceptors,
  UploadedFile,
  UploadedFiles,
} from "@nestjs/common";
import { FileInterceptor, FilesInterceptor } from "@nestjs/platform-express";
import { diskStorage } from "multer";
import { extname } from "path";

@Controller("upload")
export class UploadController {
  @Post("single")
  @UseInterceptors(
    FileInterceptor("file", {
      storage: diskStorage({
        destination: "./uploads",
        filename: (req, file, cb) => {
          const uniqueSuffix =
            Date.now() + "-" + Math.round(Math.random() * 1e9);
          cb(
            null,
            `${file.fieldname}-${uniqueSuffix}${extname(file.originalname)}`,
          );
        },
      }),
      fileFilter: (req, file, cb) => {
        if (!file.mimetype.match(/\/(jpg|jpeg|png|gif)$/)) {
          return cb(new Error("Only image files are allowed!"), false);
        }
        cb(null, true);
      },
      limits: { fileSize: 5 * 1024 * 1024 }, // 5MB
    }),
  )
  uploadFile(@UploadedFile() file: Express.Multer.File) {
    return {
      filename: file.filename,
      path: `/uploads/${file.filename}`,
      size: file.size,
    };
  }

  @Post("multiple")
  @UseInterceptors(FilesInterceptor("files", 10))
  uploadMultiple(@UploadedFiles() files: Express.Multer.File[]) {
    return files.map((file) => ({
      filename: file.filename,
      path: `/uploads/${file.filename}`,
      size: file.size,
    }));
  }
}
```

### 4.2 Frontend File Upload

```bash
npx expo install expo-image-picker
```

**Services/uploadService.ts:**

```typescript
import * as ImagePicker from "expo-image-picker";
import { api } from "./api";

export const uploadService = {
  pickImage: async () => {
    const { status } = await ImagePicker.requestMediaLibraryPermissionsAsync();

    if (status !== "granted") {
      throw new Error("Permission denied");
    }

    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ImagePicker.MediaTypeOptions.Images,
      allowsEditing: true,
      aspect: [4, 3],
      quality: 0.8,
    });

    if (!result.canceled) {
      return result.assets[0];
    }
    return null;
  },

  takePhoto: async () => {
    const { status } = await ImagePicker.requestCameraPermissionsAsync();

    if (status !== "granted") {
      throw new Error("Permission denied");
    }

    const result = await ImagePicker.launchCameraAsync({
      allowsEditing: true,
      aspect: [4, 3],
      quality: 0.8,
    });

    if (!result.canceled) {
      return result.assets[0];
    }
    return null;
  },

  uploadImage: async (imageUri: string) => {
    const formData = new FormData();

    // Extract filename from URI
    const filename = imageUri.split("/").pop() || "photo.jpg";

    formData.append("file", {
      uri: imageUri,
      type: "image/jpeg",
      name: filename,
    } as any);

    const response = await api.post("/upload/single", formData, {
      headers: {
        "Content-Type": "multipart/form-data",
      },
    });

    return response.data;
  },
};
```

**Upload Component:**

```typescript
import { useState } from 'react';
import { View, Image, Button, ActivityIndicator, Alert } from 'react-native';
import { uploadService } from '../services/uploadService';

function ImageUploadScreen() {
  const [imageUri, setImageUri] = useState<string | null>(null);
  const [uploadedUrl, setUploadedUrl] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  const handlePickImage = async () => {
    try {
      const image = await uploadService.pickImage();
      if (image) {
        setImageUri(image.uri);
      }
    } catch (error) {
      Alert.alert('Error', 'Failed to pick image');
    }
  };

  const handleUpload = async () => {
    if (!imageUri) return;

    try {
      setLoading(true);
      const result = await uploadService.uploadImage(imageUri);
      setUploadedUrl(result.path);
      Alert.alert('Success', 'Image uploaded successfully!');
    } catch (error) {
      Alert.alert('Error', 'Failed to upload image');
    } finally {
      setLoading(false);
    }
  };

  return (
    <View className="flex-1 p-4">
      {imageUri && (
        <Image source={{ uri: imageUri }} className="w-full h-64 rounded-lg mb-4" />
      )}

      <Button title="Pick Image" onPress={handlePickImage} />

      {imageUri && (
        <View className="mt-4">
          {loading ? (
            <ActivityIndicator />
          ) : (
            <Button title="Upload" onPress={handleUpload} />
          )}
        </View>
      )}

      {uploadedUrl && (
        <Text className="mt-4 text-green-600">Uploaded to: {uploadedUrl}</Text>
      )}
    </View>
  );
}
```

---

## 📚 Lesson 5: Pagination & Filtering

### 5.1 Backend Pagination

```typescript
@Get()
async findAll(
  @Query('page') page: number = 1,
  @Query('limit') limit: number = 10,
  @Query('search') search?: string,
) {
  const skip = (page - 1) * limit;

  let items = this.items;

  if (search) {
    items = items.filter((item) =>
      item.name.toLowerCase().includes(search.toLowerCase())
    );
  }

  const total = items.length;
  const data = items.slice(skip, skip + limit);

  return {
    data,
    meta: {
      page: Number(page),
      limit: Number(limit),
      total,
      totalPages: Math.ceil(total / limit),
    },
  };
}
```

### 5.2 Frontend Pagination

```typescript
import { useState, useEffect } from 'react';
import { FlatList, View, Text, TextInput, ActivityIndicator } from 'react-native';

function PaginatedList() {
  const [data, setData] = useState([]);
  const [page, setPage] = useState(1);
  const [loading, setLoading] = useState(false);
  const [refreshing, setRefreshing] = useState(false);
  const [hasMore, setHasMore] = useState(true);
  const [search, setSearch] = useState('');

  useEffect(() => {
    loadData(1, true);
  }, [search]);

  const loadData = async (pageNum: number, reset: boolean = false) => {
    if (loading || (!hasMore && !reset)) return;

    try {
      setLoading(true);
      const response = await api.get('/items', {
        params: { page: pageNum, limit: 20, search },
      });

      if (reset) {
        setData(response.data.data);
      } else {
        setData([...data, ...response.data.data]);
      }

      setHasMore(pageNum < response.data.meta.totalPages);
      setPage(pageNum);
    } catch (error) {
      console.error('Error loading data:', error);
    } finally {
      setLoading(false);
      setRefreshing(false);
    }
  };

  const handleLoadMore = () => {
    if (!loading && hasMore) {
      loadData(page + 1);
    }
  };

  const handleRefresh = () => {
    setRefreshing(true);
    setHasMore(true);
    loadData(1, true);
  };

  return (
    <View className="flex-1">
      <TextInput
        className="m-4 p-3 border border-gray-300 rounded-lg"
        placeholder="Search..."
        value={search}
        onChangeText={setSearch}
      />

      <FlatList
        data={data}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <View className="p-4 border-b border-gray-200">
            <Text>{item.name}</Text>
          </View>
        )}
        onEndReached={handleLoadMore}
        onEndReachedThreshold={0.5}
        refreshing={refreshing}
        onRefresh={handleRefresh}
        ListFooterComponent={() =>
          loading && !refreshing ? <ActivityIndicator className="my-4" /> : null
        }
        ListEmptyComponent={() => (
          <View className="p-8">
            <Text className="text-center text-gray-500">No items found</Text>
          </View>
        )}
      />
    </View>
  );
}
```

---

## 📝 Module 6 Summary

### What You've Learned

- ✅ Set up NestJS backend with REST API
- ✅ Make HTTP requests with Axios
- ✅ Implement JWT authentication
- ✅ Handle secure token storage
- ✅ Upload files and images
- ✅ Implement pagination and search
- ✅ Handle errors and loading states
- ✅ Create reusable API hooks

### Key Takeaways

1. **Use interceptors** for authentication and error handling
2. **Store tokens securely** with SecureStore
3. **Handle loading states** for better UX
4. **Implement pagination** for large datasets
5. **Validate user input** on both client and server

---

## ✅ Module 6 Checklist

Before moving to Module 7, ensure you can:

- [ ] Set up a NestJS backend
- [ ] Make API requests with Axios
- [ ] Implement JWT authentication flow
- [ ] Store and retrieve auth tokens securely
- [ ] Upload images from device
- [ ] Implement paginated lists
- [ ] Handle API errors gracefully
- [ ] Create custom API hooks

---

## 🎓 Additional Practice

### Exercises

1. **Blog API**: Create a complete blog with CRUD operations
2. **Chat App**: Build real-time chat with WebSockets
3. **E-commerce**: Implement product catalog with filters

### Resources

- [NestJS Documentation](https://docs.nestjs.com/)
- [Axios Documentation](https://axios-http.com/)
- [JWT.io](https://jwt.io/)
- [Expo ImagePicker](https://docs.expo.dev/versions/latest/sdk/imagepicker/)

---

## 🚀 Ready for Module 7?

Once you're comfortable with:

- Backend integration
- Authentication
- File uploads

**You're ready to learn Native Features & Device APIs!**

---

**Next Module Preview**: In Module 7, we'll explore native device capabilities like camera, location, notifications, biometric authentication, and more to create truly native mobile experiences!

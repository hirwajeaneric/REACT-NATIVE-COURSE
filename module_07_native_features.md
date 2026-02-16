# Module 7: Native Features & Device APIs

> **Duration**: 10-12 hours | **Week**: 6-7

---

## 🎯 Module Overview

Mobile apps shine when they leverage native device capabilities. In this module, you'll learn how to access the camera, GPS location, send notifications, use biometric authentication, and interact with other device features to create truly native mobile experiences.

### Learning Objectives

By the end of this module, you will be able to:

- ✅ Access device camera and photo library
- ✅ Get and track user location
- ✅ Send local and push notifications
- ✅ Implement biometric authentication (Face ID/Touch ID)
- ✅ Access device sensors (accelerometer, gyroscope)
- ✅ Handle contacts and calendar
- ✅ Use device storage and file system
- ✅ Implement app permissions properly

### Prerequisites

Before starting, ensure you have:

- ✅ Completed Modules 1-6
- ✅ Physical device or emulator for testing
- ✅ Understanding of async/await and permissions

---

## 📚 Lesson 1: Camera & Media

### 1.1 Camera Access

```bash
npx expo install expo-camera
```

**Basic Camera Implementation:**

```typescript
import { useState } from 'react';
import { View, Text, TouchableOpacity, Image } from 'react-native';
import { Camera, CameraType } from 'expo-camera';

function CameraScreen() {
  const [hasPermission, setHasPermission] = useState<boolean | null>(null);
  const [type, setType] = useState(CameraType.back);
  const [camera, setCamera] = useState<Camera | null>(null);
  const [photo, setPhoto] = useState<string | null>(null);

  useEffect(() => {
    (async () => {
      const { status } = await Camera.requestCameraPermissionsAsync();
      setHasPermission(status === 'granted');
    })();
  }, []);

  const takePicture = async () => {
    if (camera) {
      const photo = await camera.takePictureAsync();
      setPhoto(photo.uri);
    }
  };

  const toggleCameraType = () => {
    setType(type === CameraType.back ? CameraType.front : CameraType.back);
  };

  if (hasPermission === null) {
    return <View />;
  }

  if (hasPermission === false) {
    return (
      <View className="flex-1 items-center justify-center">
        <Text>No access to camera</Text>
      </View>
    );
  }

  if (photo) {
    return (
      <View className="flex-1">
        <Image source={{ uri: photo }} className="flex-1" />
        <TouchableOpacity
          className="absolute bottom-8 self-center bg-blue-500 px-6 py-3 rounded-lg"
          onPress={() => setPhoto(null)}
        >
          <Text className="text-white font-bold">Retake</Text>
        </TouchableOpacity>
      </View>
    );
  }

  return (
    <View className="flex-1">
      <Camera ref={(ref) => setCamera(ref)} type={type} className="flex-1">
        <View className="flex-1 bg-transparent flex-row justify-between p-8">
          <TouchableOpacity
            className="self-end bg-white/30 px-4 py-2 rounded-lg"
            onPress={toggleCameraType}
          >
            <Text className="text-white text-lg">Flip</Text>
          </TouchableOpacity>

          <TouchableOpacity
            className="self-end bg-white w-16 h-16 rounded-full"
            onPress={takePicture}
          />
        </View>
      </Camera>
    </View>
  );
}
```

### 1.2 Video Recording

```typescript
import { Camera, CameraRecordingOptions } from 'expo-camera';

function VideoCamera() {
  const [recording, setRecording] = useState(false);
  const [camera, setCamera] = useState<Camera | null>(null);

  const startRecording = async () => {
    if (camera) {
      setRecording(true);
      const video = await camera.recordAsync({
        quality: Camera.Constants.VideoQuality['720p'],
        maxDuration: 60,
      });
      setRecording(false);
      console.log('Video saved:', video.uri);
    }
  };

  const stopRecording = () => {
    if (camera && recording) {
      camera.stopRecording();
    }
  };

  return (
    <Camera ref={(ref) => setCamera(ref)} className="flex-1">
      <TouchableOpacity
        className="absolute bottom-8 self-center"
        onPress={recording ? stopRecording : startRecording}
      >
        <View className={`w-20 h-20 rounded-full ${recording ? 'bg-red-500' : 'bg-white'}`} />
      </TouchableOpacity>
    </Camera>
  );
}
```

---

## 📚 Lesson 2: Location Services

### 2.1 Get Current Location

```bash
npx expo install expo-location
```

```typescript
import * as Location from 'expo-location';
import { useState, useEffect } from 'react';

function LocationScreen() {
  const [location, setLocation] = useState<Location.LocationObject | null>(null);
  const [errorMsg, setErrorMsg] = useState<string | null>(null);

  useEffect(() => {
    getCurrentLocation();
  }, []);

  const getCurrentLocation = async () => {
    try {
      const { status } = await Location.requestForegroundPermissionsAsync();

      if (status !== 'granted') {
        setErrorMsg('Permission to access location was denied');
        return;
      }

      const location = await Location.getCurrentPositionAsync({
        accuracy: Location.Accuracy.High,
      });

      setLocation(location);
    } catch (error) {
      setErrorMsg('Error getting location');
    }
  };

  return (
    <View className="flex-1 p-4 justify-center">
      {errorMsg ? (
        <Text className="text-red-500">{errorMsg}</Text>
      ) : location ? (
        <>
          <Text className="text-lg mb-2">Latitude: {location.coords.latitude}</Text>
          <Text className="text-lg mb-2">Longitude: {location.coords.longitude}</Text>
          <Text className="text-lg mb-2">Accuracy: {location.coords.accuracy}m</Text>
          <Text className="text-lg">Altitude: {location.coords.altitude}m</Text>
        </>
      ) : (
        <ActivityIndicator size="large" />
      )}
    </View>
  );
}
```

### 2.2 Location Tracking

```typescript
function LocationTracker() {
  const [subscription, setSubscription] = useState<Location.LocationSubscription | null>(null);
  const [locations, setLocations] = useState<Location.LocationObject[]>([]);

  const startTracking = async () => {
    const { status } = await Location.requestForegroundPermissionsAsync();

    if (status !== 'granted') return;

    const sub = await Location.watchPositionAsync(
      {
        accuracy: Location.Accuracy.High,
        timeInterval: 5000,
        distanceInterval: 10,
      },
      (location) => {
        setLocations((prev) => [...prev, location]);
      }
    );

    setSubscription(sub);
  };

  const stopTracking = () => {
    subscription?.remove();
    setSubscription(null);
  };

  return (
    <View className="flex-1 p-4">
      <View className="flex-row gap-2 mb-4">
        <Button title="Start Tracking" onPress={startTracking} disabled={!!subscription} />
        <Button title="Stop" onPress={stopTracking} disabled={!subscription} />
      </View>

      <Text className="text-lg font-bold mb-2">Tracked Locations: {locations.length}</Text>

      <FlatList
        data={locations}
        keyExtractor={(_, index) => index.toString()}
        renderItem={({ item }) => (
          <Text className="p-2">
            {item.coords.latitude.toFixed(6)}, {item.coords.longitude.toFixed(6)}
          </Text>
        )}
      />
    </View>
  );
}
```

### 2.3 Reverse Geocoding

```typescript
async function getAddressFromCoords(latitude: number, longitude: number) {
  const addresses = await Location.reverseGeocodeAsync({
    latitude,
    longitude,
  });

  if (addresses.length > 0) {
    const address = addresses[0];
    return `${address.street}, ${address.city}, ${address.region} ${address.postalCode}`;
  }
  return null;
}

// Usage
const address = await getAddressFromCoords(37.7749, -122.4194);
console.log(address); // "Market St, San Francisco, CA 94102"
```

---

## 📚 Lesson 3: Push Notifications

### 3.1 Local Notifications

```bash
npx expo install expo-notifications
```

```typescript
import * as Notifications from 'expo-notifications';
import { useState, useEffect } from 'react';

// Configure notification behavior
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: true,
  }),
});

function NotificationsScreen() {
  const [expoPushToken, setExpoPushToken] = useState('');

  useEffect(() => {
    registerForPushNotifications();

    // Listen for notifications
    const subscription = Notifications.addNotificationReceivedListener((notification) => {
      console.log('Notification received:', notification);
    });

    const responseSubscription = Notifications.addNotificationResponseReceivedListener(
      (response) => {
        console.log('Notification tapped:', response);
      }
    );

    return () => {
      subscription.remove();
      responseSubscription.remove();
    };
  }, []);

  const registerForPushNotifications = async () => {
    const { status: existingStatus } = await Notifications.getPermissionsAsync();
    let finalStatus = existingStatus;

    if (existingStatus !== 'granted') {
      const { status } = await Notifications.requestPermissionsAsync();
      finalStatus = status;
    }

    if (finalStatus !== 'granted') {
      alert('Failed to get push token!');
      return;
    }

    const token = (await Notifications.getExpoPushTokenAsync()).data;
    setExpoPushToken(token);
  };

  const schedulePushNotification = async () => {
    await Notifications.scheduleNotificationAsync({
      content: {
        title: "You've got mail! 📬",
        body: 'Here is the notification body',
        data: { data: 'goes here' },
      },
      trigger: { seconds: 2 },
    });
  };

  const scheduleRepeatingNotification = async () => {
    await Notifications.scheduleNotificationAsync({
      content: {
        title: 'Daily Reminder',
        body: 'Time to check your tasks!',
      },
      trigger: {
        hour: 9,
        minute: 0,
        repeats: true,
      },
    });
  };

  const cancelAllNotifications = async () => {
    await Notifications.cancelAllScheduledNotificationsAsync();
  };

  return (
    <View className="flex-1 p-4 justify-center">
      <Text className="mb-4">Your Expo Push Token: {expoPushToken}</Text>

      <Button title="Send Notification (2s)" onPress={schedulePushNotification} />
      <Button title="Schedule Daily Notification" onPress={scheduleRepeatingNotification} />
      <Button title="Cancel All" onPress={cancelAllNotifications} />
    </View>
  );
}
```

### 3.2 Push Notifications Backend

**NestJS Backend:**

```typescript
import { Injectable } from "@nestjs/common";
import { Expo, ExpoPushMessage } from "expo-server-sdk";

@Injectable()
export class PushNotificationService {
  private expo = new Expo();

  async sendPushNotification(
    pushToken: string,
    title: string,
    body: string,
    data?: any,
  ) {
    if (!Expo.isExpoPushToken(pushToken)) {
      console.error(`Push token ${pushToken} is not a valid Expo push token`);
      return;
    }

    const messages: ExpoPushMessage[] = [
      {
        to: pushToken,
        sound: "default",
        title,
        body,
        data,
      },
    ];

    const chunks = this.expo.chunkPushNotifications(messages);
    const tickets = [];

    for (const chunk of chunks) {
      try {
        const ticketChunk = await this.expo.sendPushNotificationsAsync(chunk);
        tickets.push(...ticketChunk);
      } catch (error) {
        console.error("Error sending push notification:", error);
      }
    }

    return tickets;
  }
}
```

---

## 📚 Lesson 4: Biometric Authentication

### 4.1 Face ID / Touch ID

```bash
npx expo install expo-local-authentication
```

```typescript
import * as LocalAuthentication from 'expo-local-authentication';
import { useState, useEffect } from 'react';

function BiometricAuth() {
  const [isAvailable, setIsAvailable] = useState(false);
  const [authType, setAuthType] = useState<string>('');

  useEffect(() => {
    checkBiometricSupport();
  }, []);

  const checkBiometricSupport = async () => {
    const compatible = await LocalAuthentication.hasHardwareAsync();
    setIsAvailable(compatible);

    if (compatible) {
      const types = await LocalAuthentication.supportedAuthenticationTypesAsync();

      if (types.includes(LocalAuthentication.AuthenticationType.FACIAL_RECOGNITION)) {
        setAuthType('Face ID');
      } else if (types.includes(LocalAuthentication.AuthenticationType.FINGERPRINT)) {
        setAuthType('Touch ID');
      } else {
        setAuthType('Biometric');
      }
    }
  };

  const authenticate = async () => {
    const hasEnrolled = await LocalAuthentication.isEnrolledAsync();

    if (!hasEnrolled) {
      Alert.alert('No biometric authentication enrolled');
      return;
    }

    const result = await LocalAuthentication.authenticateAsync({
      promptMessage: 'Authenticate to continue',
      fallbackLabel: 'Use Passcode',
      cancelLabel: 'Cancel',
    });

    if (result.success) {
      Alert.alert('Success', 'Authentication successful!');
    } else {
      Alert.alert('Failed', 'Authentication failed');
    }
  };

  return (
    <View className="flex-1 items-center justify-center p-4">
      {isAvailable ? (
        <>
          <Text className="text-lg mb-4">{authType} is available</Text>
          <Button title={`Authenticate with ${authType}`} onPress={authenticate} />
        </>
      ) : (
        <Text>Biometric authentication not available</Text>
      )}
    </View>
  );
}
```

---

## 📚 Lesson 5: Device Sensors

### 5.1 Accelerometer & Gyroscope

```bash
npx expo install expo-sensors
```

```typescript
import { Accelerometer, Gyroscope } from 'expo-sensors';
import { useState, useEffect } from 'react';

function SensorsScreen() {
  const [accelData, setAccelData] = useState({ x: 0, y: 0, z: 0 });
  const [gyroData, setGyroData] = useState({ x: 0, y: 0, z: 0 });

  useEffect(() => {
    // Accelerometer
    const accelSubscription = Accelerometer.addListener((data) => {
      setAccelData(data);
    });
    Accelerometer.setUpdateInterval(100);

    // Gyroscope
    const gyroSubscription = Gyroscope.addListener((data) => {
      setGyroData(data);
    });
    Gyroscope.setUpdateInterval(100);

    return () => {
      accelSubscription.remove();
      gyroSubscription.remove();
    };
  }, []);

  return (
    <View className="flex-1 p-4 justify-center">
      <View className="mb-8">
        <Text className="text-xl font-bold mb-2">Accelerometer</Text>
        <Text>X: {accelData.x.toFixed(2)}</Text>
        <Text>Y: {accelData.y.toFixed(2)}</Text>
        <Text>Z: {accelData.z.toFixed(2)}</Text>
      </View>

      <View>
        <Text className="text-xl font-bold mb-2">Gyroscope</Text>
        <Text>X: {gyroData.x.toFixed(2)}</Text>
        <Text>Y: {gyroData.y.toFixed(2)}</Text>
        <Text>Z: {gyroData.z.toFixed(2)}</Text>
      </View>
    </View>
  );
}
```

### 5.2 Shake Detection

```typescript
function ShakeDetector() {
  const [shakeCount, setShakeCount] = useState(0);
  const SHAKE_THRESHOLD = 1.5;

  useEffect(() => {
    const subscription = Accelerometer.addListener((data) => {
      const acceleration = Math.sqrt(
        data.x * data.x + data.y * data.y + data.z * data.z
      );

      if (acceleration > SHAKE_THRESHOLD) {
        setShakeCount((prev) => prev + 1);
        // Trigger shake action
        Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Heavy);
      }
    });

    Accelerometer.setUpdateInterval(100);

    return () => subscription.remove();
  }, []);

  return (
    <View className="flex-1 items-center justify-center">
      <Text className="text-2xl">Shake the device!</Text>
      <Text className="text-lg mt-4">Shakes detected: {shakeCount}</Text>
    </View>
  );
}
```

---

## 📚 Lesson 6: Contacts & Calendar

### 6.1 Access Contacts

```bash
npx expo install expo-contacts
```

```typescript
import * as Contacts from 'expo-contacts';

function ContactsScreen() {
  const [contacts, setContacts] = useState<Contacts.Contact[]>([]);

  const loadContacts = async () => {
    const { status } = await Contacts.requestPermissionsAsync();

    if (status === 'granted') {
      const { data } = await Contacts.getContactsAsync({
        fields: [Contacts.Fields.PhoneNumbers, Contacts.Fields.Emails],
      });

      setContacts(data);
    }
  };

  return (
    <View className="flex-1">
      <Button title="Load Contacts" onPress={loadContacts} />

      <FlatList
        data={contacts}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <View className="p-4 border-b border-gray-200">
            <Text className="font-bold">{item.name}</Text>
            {item.phoneNumbers?.map((phone, index) => (
              <Text key={index} className="text-gray-600">
                {phone.number}
              </Text>
            ))}
          </View>
        )}
      />
    </View>
  );
}
```

### 6.2 Calendar Events

```bash
npx expo install expo-calendar
```

```typescript
import * as Calendar from "expo-calendar";

async function createCalendarEvent() {
  const { status } = await Calendar.requestCalendarPermissionsAsync();

  if (status === "granted") {
    const calendars = await Calendar.getCalendarsAsync(
      Calendar.EntityTypes.EVENT,
    );
    const defaultCalendar = calendars[0];

    const eventId = await Calendar.createEventAsync(defaultCalendar.id, {
      title: "Meeting",
      startDate: new Date(),
      endDate: new Date(Date.now() + 3600000), // 1 hour later
      location: "Office",
      notes: "Discuss project updates",
      alarms: [{ relativeOffset: -15 }], // 15 min before
    });

    return eventId;
  }
}
```

---

## 📚 Lesson 7: Haptics & Device Info

### 7.1 Haptic Feedback

```bash
npx expo install expo-haptics
```

```typescript
import * as Haptics from 'expo-haptics';

function HapticsDemo() {
  return (
    <View className="flex-1 justify-center items-center gap-4">
      <Button
        title="Light Impact"
        onPress={() => Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light)}
      />

      <Button
        title="Medium Impact"
        onPress={() => Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium)}
      />

      <Button
        title="Heavy Impact"
        onPress={() => Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Heavy)}
      />

      <Button
        title="Success Notification"
        onPress={() => Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success)}
      />

      <Button
        title="Error Notification"
        onPress={() => Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error)}
      />
    </View>
  );
}
```

### 7.2 Device Info

```bash
npx expo install expo-device
```

```typescript
import * as Device from 'expo-device';

function DeviceInfo() {
  return (
    <View className="flex-1 p-4">
      <Text>Brand: {Device.brand}</Text>
      <Text>Model: {Device.modelName}</Text>
      <Text>OS: {Device.osName} {Device.osVersion}</Text>
      <Text>Device Type: {Device.deviceType}</Text>
      <Text>Device Name: {Device.deviceName}</Text>
      <Text>Year: {Device.deviceYearClass}</Text>
    </View>
  );
}
```

---

## 📝 Module 7 Summary

### What You've Learned

- ✅ Camera and video recording
- ✅ GPS location and tracking
- ✅ Local and push notifications
- ✅ Biometric authentication
- ✅ Device sensors (accelerometer, gyroscope)
- ✅ Contacts and calendar access
- ✅ Haptic feedback
- ✅ Device information

### Key Takeaways

1. **Always request permissions** before accessing device features
2. **Handle permission denials** gracefully
3. **Test on real devices** for sensors and biometrics
4. **Use fallbacks** when features aren't available
5. **Consider battery impact** when using location/sensors

---

## ✅ Module 7 Checklist

Before moving to Module 8, ensure you can:

- [ ] Access and use device camera
- [ ] Get current location
- [ ] Send local notifications
- [ ] Implement biometric auth
- [ ] Read sensor data
- [ ] Access contacts
- [ ] Provide haptic feedback
- [ ] Handle permissions properly

---

## 🚀 Ready for Module 8?

Once you're comfortable with native features, **you're ready for Advanced Topics including testing, performance optimization, and production readiness!**

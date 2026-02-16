# Module 2: Core Components & React Native Fundamentals

> **Duration**: 8-10 hours | **Week**: 1-2

---

## 🎯 Module Overview

Now that you have your development environment set up, it's time to dive into the core building blocks of React Native applications. In this module, you'll master all essential React Native components, learn how to handle user input effectively, and build efficient, performant lists.

### Learning Objectives

By the end of this module, you will be able to:

- ✅ Use all essential React Native core components effectively
- ✅ Understand the differences between React Native and React Web components
- ✅ Build forms with proper validation and keyboard handling
- ✅ Create optimized, scrollable lists with thousands of items
- ✅ Handle platform-specific differences (iOS vs Android)
- ✅ Implement common UI patterns (modals, alerts, loading states)

### Prerequisites

Before starting, ensure you have:

- ✅ Completed Module 1 (Environment Setup)
- ✅ A working Expo development environment
- ✅ Understanding of React basics (hooks, state, props)

---

## 📚 Lesson 1: Core Components Deep Dive

### 1.1 View - The Foundation

`View` is the fundamental building block in React Native - equivalent to `div` in web development.

#### Basic Usage

```typescript
import { View, StyleSheet } from 'react-native';

export default function App() {
  return (
    <View style={styles.container}>
      <View style={styles.box}>
        {/* Content goes here */}
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
  },
  box: {
    width: 100,
    height: 100,
    backgroundColor: '#3498db',
  },
});
```

#### Key Properties

- **`style`**: Styling object or array of styles
- **`onLayout`**: Callback when layout changes
- **`pointerEvents`**: Control touch event handling
- **`accessible`**: For accessibility

#### Platform-Specific Views

```typescript
import { Platform, View } from 'react-native';

<View
  style={{
    backgroundColor: Platform.OS === 'ios' ? '#f0f0f0' : '#e0e0e0',
    elevation: Platform.OS === 'android' ? 4 : 0, // Android shadow
    shadowOpacity: Platform.OS === 'ios' ? 0.3 : 0, // iOS shadow
  }}
>
  {/* Content */}
</View>
```

### 1.2 Text - Displaying Content

`Text` is used for displaying text. Unlike web, text must always be wrapped in a `Text` component.

#### Basic Usage

```typescript
import { Text, StyleSheet } from 'react-native';

<Text style={styles.title}>Hello React Native</Text>
<Text style={styles.subtitle}>Subheading text</Text>
<Text numberOfLines={2} ellipsizeMode="tail">
  This is a very long text that will be truncated after two lines...
</Text>

const styles = StyleSheet.create({
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#333',
  },
  subtitle: {
    fontSize: 16,
    color: '#666',
  },
});
```

#### Text Nesting

```typescript
<Text style={styles.paragraph}>
  I am <Text style={styles.bold}>bold</Text> and{' '}
  <Text style={styles.italic}>italic</Text>
</Text>
```

#### Important Properties

- **`numberOfLines`**: Limit text to specific number of lines
- **`ellipsizeMode`**: How to truncate ('head' | 'middle' | 'tail' | 'clip')
- **`selectable`**: Allow text selection (default: false)
- **`onPress`**: Make text tappable

### 1.3 Image - Displaying Images

`Image` component displays images from various sources.

#### Local Images

```typescript
import { Image, StyleSheet } from 'react-native';

// Import local image
import logo from './assets/logo.png';

<Image source={logo} style={styles.logo} />
// Or
<Image source={require('./assets/logo.png')} style={styles.logo} />

const styles = StyleSheet.create({
  logo: {
    width: 100,
    height: 100,
  },
});
```

#### Remote Images

```typescript
<Image
  source={{ uri: 'https://example.com/image.jpg' }}
  style={styles.image}
  resizeMode="cover"
/>
```

#### Image Resize Modes

- **`cover`**: Scale to fill, maintain aspect ratio (crop if needed)
- **`contain`**: Scale to fit, maintain aspect ratio
- **`stretch`**: Scale to fill, ignore aspect ratio
- **`repeat`**: Tile the image
- **`center`**: Center image without scaling

#### Loading States

```typescript
import { useState } from 'react';
import { Image, ActivityIndicator } from 'react-native';

function ImageWithLoading() {
  const [loading, setLoading] = useState(true);

  return (
    <>
      {loading && <ActivityIndicator />}
      <Image
        source={{ uri: 'https://example.com/image.jpg' }}
        style={styles.image}
        onLoadStart={() => setLoading(true)}
        onLoadEnd={() => setLoading(false)}
      />
    </>
  );
}
```

### 1.4 ImageBackground

`ImageBackground` allows placing content over an image.

```typescript
import { ImageBackground, Text, StyleSheet } from 'react-native';

<ImageBackground
  source={require('./assets/background.jpg')}
  style={styles.background}
  resizeMode="cover"
>
  <Text style={styles.text}>Content over image</Text>
</ImageBackground>

const styles = StyleSheet.create({
  background: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  text: {
    color: 'white',
    fontSize: 24,
    fontWeight: 'bold',
  },
});
```

### 1.5 ScrollView - Scrollable Container

`ScrollView` renders all children at once. Good for small lists.

#### Basic Usage

```typescript
import { ScrollView, View, Text } from 'react-native';

<ScrollView style={styles.container}>
  <View style={styles.content}>
    <Text>Item 1</Text>
    <Text>Item 2</Text>
    {/* ... more items */}
  </View>
</ScrollView>
```

#### Horizontal Scrolling

```typescript
<ScrollView horizontal showsHorizontalScrollIndicator={false}>
  <View style={styles.card} />
  <View style={styles.card} />
  <View style={styles.card} />
</ScrollView>
```

#### Pull to Refresh

```typescript
import { useState } from 'react';
import { ScrollView, RefreshControl } from 'react-native';

function MyScreen() {
  const [refreshing, setRefreshing] = useState(false);

  const onRefresh = async () => {
    setRefreshing(true);
    // Fetch new data
    await fetchData();
    setRefreshing(false);
  };

  return (
    <ScrollView
      refreshControl={
        <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
      }
    >
      {/* Content */}
    </ScrollView>
  );
}
```

### 1.6 Button & Touchable Components

#### Button Component

Simple, platform-specific button.

```typescript
import { Button, Alert } from 'react-native';

<Button
  title="Press Me"
  onPress={() => Alert.alert('Button pressed!')}
  color="#3498db"
/>
```

**Limitations**: Limited styling options.

#### TouchableOpacity

Most commonly used touchable component with opacity feedback.

```typescript
import { TouchableOpacity, Text, StyleSheet } from 'react-native';

<TouchableOpacity
  style={styles.button}
  onPress={() => console.log('Pressed')}
  activeOpacity={0.7}
>
  <Text style={styles.buttonText}>Custom Button</Text>
</TouchableOpacity>

const styles = StyleSheet.create({
  button: {
    backgroundColor: '#3498db',
    padding: 15,
    borderRadius: 8,
    alignItems: 'center',
  },
  buttonText: {
    color: 'white',
    fontSize: 16,
    fontWeight: '600',
  },
});
```

#### Pressable (Modern Alternative)

Newer, more flexible component.

```typescript
import { Pressable, Text } from 'react-native';

<Pressable
  onPress={() => console.log('Pressed')}
  onLongPress={() => console.log('Long pressed')}
  style={({ pressed }) => [
    styles.button,
    pressed && styles.buttonPressed
  ]}
>
  {({ pressed }) => (
    <Text style={styles.text}>
      {pressed ? 'Pressed!' : 'Press me'}
    </Text>
  )}
</Pressable>
```

### 1.7 TextInput - User Input

```typescript
import { useState } from 'react';
import { TextInput, StyleSheet } from 'react-native';

function MyForm() {
  const [text, setText] = useState('');

  return (
    <TextInput
      style={styles.input}
      value={text}
      onChangeText={setText}
      placeholder="Enter text here"
      placeholderTextColor="#999"
    />
  );
}

const styles = StyleSheet.create({
  input: {
    height: 50,
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    paddingHorizontal: 15,
    fontSize: 16,
  },
});
```

#### Input Types

```typescript
// Email input
<TextInput
  keyboardType="email-address"
  autoCapitalize="none"
  autoCorrect={false}
/>

// Password input
<TextInput
  secureTextEntry
  autoCapitalize="none"
/>

// Numeric input
<TextInput
  keyboardType="numeric"
/>

// Phone number
<TextInput
  keyboardType="phone-pad"
/>

// Multiline text
<TextInput
  multiline
  numberOfLines={4}
  style={{ textAlignVertical: 'top' }}
/>
```

### 1.8 Modal - Overlay Content

```typescript
import { useState } from 'react';
import { Modal, View, Text, Button, StyleSheet } from 'react-native';

function MyModal() {
  const [visible, setVisible] = useState(false);

  return (
    <>
      <Button title="Show Modal" onPress={() => setVisible(true)} />

      <Modal
        visible={visible}
        animationType="slide" // 'none' | 'slide' | 'fade'
        transparent={true}
        onRequestClose={() => setVisible(false)}
      >
        <View style={styles.modalOverlay}>
          <View style={styles.modalContent}>
            <Text style={styles.modalTitle}>Modal Title</Text>
            <Text>Modal content goes here</Text>
            <Button title="Close" onPress={() => setVisible(false)} />
          </View>
        </View>
      </Modal>
    </>
  );
}

const styles = StyleSheet.create({
  modalOverlay: {
    flex: 1,
    backgroundColor: 'rgba(0, 0, 0, 0.5)',
    justifyContent: 'center',
    alignItems: 'center',
  },
  modalContent: {
    backgroundColor: 'white',
    padding: 20,
    borderRadius: 10,
    width: '80%',
  },
  modalTitle: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 15,
  },
});
```

### 1.9 Alert - System Dialogs

```typescript
import { Alert, Button } from 'react-native';

// Simple alert
<Button
  title="Simple Alert"
  onPress={() => Alert.alert('Alert Title', 'Alert message')}
/>

// Alert with buttons
<Button
  title="Confirm Alert"
  onPress={() =>
    Alert.alert(
      'Confirm Action',
      'Are you sure you want to proceed?',
      [
        { text: 'Cancel', style: 'cancel' },
        { text: 'OK', onPress: () => console.log('OK pressed') },
      ]
    )
  }
/>

// Alert with multiple options
<Button
  title="Multiple Options"
  onPress={() =>
    Alert.alert('Choose Option', 'Select an action:', [
      { text: 'Option 1', onPress: () => console.log('1') },
      { text: 'Option 2', onPress: () => console.log('2') },
      { text: 'Option 3', onPress: () => console.log('3') },
      { text: 'Cancel', style: 'cancel' },
    ])
  }
/>
```

### 1.10 ActivityIndicator - Loading Spinner

```typescript
import { ActivityIndicator, View } from 'react-native';

// Basic usage
<ActivityIndicator size="large" color="#3498db" />

// With loading state
function MyComponent() {
  const [loading, setLoading] = useState(true);

  return (
    <View style={styles.container}>
      {loading ? (
        <ActivityIndicator size="large" color="#3498db" />
      ) : (
        <Text>Content loaded!</Text>
      )}
    </View>
  );
}
```

### 1.11 SafeAreaView - Handle Notches

```typescript
import { SafeAreaView, StyleSheet } from 'react-native';

<SafeAreaView style={styles.container}>
  {/* Your content - will avoid notches, status bar, home indicator */}
</SafeAreaView>

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
});
```

---

## 📚 Lesson 2: Working with Lists

### 2.1 FlatList - Optimized Lists

`FlatList` renders items lazily (only visible items). Use for long lists.

#### Basic Usage

```typescript
import { FlatList, View, Text, StyleSheet } from 'react-native';

const DATA = [
  { id: '1', title: 'Item 1' },
  { id: '2', title: 'Item 2' },
  { id: '3', title: 'Item 3' },
];

function MyList() {
  const renderItem = ({ item }) => (
    <View style={styles.item}>
      <Text>{item.title}</Text>
    </View>
  );

  return (
    <FlatList
      data={DATA}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
    />
  );
}

const styles = StyleSheet.create({
  item: {
    padding: 20,
    borderBottomWidth: 1,
    borderBottomColor: '#ddd',
  },
});
```

#### Empty State

```typescript
<FlatList
  data={DATA}
  renderItem={renderItem}
  keyExtractor={(item) => item.id}
  ListEmptyComponent={() => (
    <View style={styles.empty}>
      <Text>No items found</Text>
    </View>
  )}
/>
```

#### Header & Footer

```typescript
<FlatList
  data={DATA}
  renderItem={renderItem}
  keyExtractor={(item) => item.id}
  ListHeaderComponent={() => (
    <Text style={styles.header}>My List</Text>
  )}
  ListFooterComponent={() => (
    <Text style={styles.footer}>End of list</Text>
  )}
/>
```

#### Pull to Refresh

```typescript
import { useState } from 'react';

function MyList() {
  const [refreshing, setRefreshing] = useState(false);

  const onRefresh = async () => {
    setRefreshing(true);
    await fetchNewData();
    setRefreshing(false);
  };

  return (
    <FlatList
      data={DATA}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
      refreshing={refreshing}
      onRefresh={onRefresh}
    />
  );
}
```

#### Infinite Scroll / Pagination

```typescript
function MyList() {
  const [data, setData] = useState(initialData);
  const [loading, setLoading] = useState(false);

  const loadMore = async () => {
    if (loading) return;

    setLoading(true);
    const newData = await fetchMoreData();
    setData([...data, ...newData]);
    setLoading(false);
  };

  return (
    <FlatList
      data={data}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
      onEndReached={loadMore}
      onEndReachedThreshold={0.5} // Trigger when 50% from bottom
      ListFooterComponent={() =>
        loading ? <ActivityIndicator /> : null
      }
    />
  );
}
```

#### Optimization Props

```typescript
<FlatList
  data={DATA}
  renderItem={renderItem}
  keyExtractor={(item) => item.id}

  // Performance optimizations
  removeClippedSubviews={true}
  maxToRenderPerBatch={10}
  updateCellsBatchingPeriod={50}
  initialNumToRender={10}
  windowSize={10}

  // If items have fixed height
  getItemLayout={(data, index) => ({
    length: ITEM_HEIGHT,
    offset: ITEM_HEIGHT * index,
    index,
  })}
/>
```

### 2.2 SectionList - Grouped Data

```typescript
import { SectionList, Text, View, StyleSheet } from 'react-native';

const DATA = [
  {
    title: 'Fruits',
    data: ['Apple', 'Banana', 'Orange'],
  },
  {
    title: 'Vegetables',
    data: ['Carrot', 'Broccoli', 'Spinach'],
  },
];

function MySectionList() {
  return (
    <SectionList
      sections={DATA}
      keyExtractor={(item, index) => item + index}
      renderItem={({ item }) => (
        <View style={styles.item}>
          <Text>{item}</Text>
        </View>
      )}
      renderSectionHeader={({ section: { title } }) => (
        <Text style={styles.header}>{title}</Text>
      )}
    />
  );
}

const styles = StyleSheet.create({
  header: {
    fontSize: 20,
    fontWeight: 'bold',
    backgroundColor: '#f0f0f0',
    padding: 10,
  },
  item: {
    padding: 15,
    borderBottomWidth: 1,
    borderBottomColor: '#ddd',
  },
});
```

---

## 📚 Lesson 3: React Native APIs

### 3.1 Platform API

```typescript
import { Platform, Text } from "react-native";

// Check platform
if (Platform.OS === "ios") {
  // iOS specific code
}

// Platform-specific values
const styles = StyleSheet.create({
  container: {
    paddingTop: Platform.OS === "ios" ? 20 : 0,
    ...Platform.select({
      ios: {
        shadowColor: "#000",
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.3,
      },
      android: {
        elevation: 4,
      },
    }),
  },
});

// Platform version
console.log(Platform.Version); // iOS: '14.0', Android: 30
```

### 3.2 Dimensions API

```typescript
import { Dimensions, useWindowDimensions } from 'react-native';

// Get screen dimensions
const { width, height } = Dimensions.get('window');
const screenWidth = Dimensions.get('screen').width;

// Hook (updates on orientation change)
function MyComponent() {
  const { width, height } = useWindowDimensions();

  return (
    <View style={{ width: width * 0.9, height: height * 0.5 }}>
      {/* Content */}
    </View>
  );
}

// Listen for dimension changes
useEffect(() => {
  const subscription = Dimensions.addEventListener('change', ({ window, screen }) => {
    console.log('New dimensions:', window.width, window.height);
  });

  return () => subscription?.remove();
}, []);
```

### 3.3 Keyboard API

```typescript
import { useEffect } from 'react';
import { Keyboard, TouchableWithoutFeedback } from 'react-native';

// Dismiss keyboard on tap
<TouchableWithoutFeedback onPress={Keyboard.dismiss}>
  <View>{/* Your form */}</View>
</TouchableWithoutFeedback>

// Listen to keyboard events
useEffect(() => {
  const showListener = Keyboard.addListener('keyboardDidShow', (e) => {
    console.log('Keyboard height:', e.endCoordinates.height);
  });

  const hideListener = Keyboard.addListener('keyboardDidHide', () => {
    console.log('Keyboard hidden');
  });

  return () => {
    showListener.remove();
    hideListener.remove();
  };
}, []);
```

### 3.4 KeyboardAvoidingView

```typescript
import { KeyboardAvoidingView, Platform, TextInput } from 'react-native';

<KeyboardAvoidingView
  behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
  style={{ flex: 1 }}
>
  <TextInput placeholder="Username" />
  <TextInput placeholder="Password" secureTextEntry />
</KeyboardAvoidingView>
```

### 3.5 Linking API

```typescript
import { Linking, Alert } from 'react-native';

// Open URL
const openURL = async (url: string) => {
  const supported = await Linking.canOpenURL(url);

  if (supported) {
    await Linking.openURL(url);
  } else {
    Alert.alert('Cannot open this URL');
  }
};

// Examples
<Button title="Open Website" onPress={() => openURL('https://example.com')} />
<Button title="Send Email" onPress={() => openURL('mailto:support@example.com')} />
<Button title="Make Call" onPress={() => openURL('tel:1234567890')} />
<Button title="Send SMS" onPress={() => openURL('sms:1234567890')} />
```

### 3.6 Clipboard API

```typescript
import Clipboard from "@react-native-clipboard/clipboard";

// Copy to clipboard
const copyToClipboard = () => {
  Clipboard.setString("Hello from React Native!");
};

// Paste from clipboard
const pasteFromClipboard = async () => {
  const text = await Clipboard.getString();
  console.log("Clipboard content:", text);
};
```

### 3.7 Share API

```typescript
import { Share } from "react-native";

const shareContent = async () => {
  try {
    await Share.share({
      message: "Check out this awesome content!",
      url: "https://example.com", // iOS only
      title: "Share Title", // Android only
    });
  } catch (error) {
    console.error("Error sharing:", error);
  }
};
```

---

## 🎯 Hands-on Project 2.1: "Contact List App"

### Objective

Build a searchable, scrollable contact list with add/edit/delete functionality.

### Features

1. Display list of contacts with avatar, name, and phone
2. Search/filter contacts
3. Add new contacts
4. Edit existing contacts
5. Delete contacts
6. Pull to refresh

### Implementation

**Step 1: Setup State and Data**

```typescript
import { useState } from 'react';
import {
  View,
  Text,
  FlatList,
  TextInput,
  TouchableOpacity,
  Modal,
  StyleSheet,
  Alert,
} from 'react-native';

interface Contact {
  id: string;
  name: string;
  phone: string;
  email: string;
}

export default function ContactListApp() {
  const [contacts, setContacts] = useState<Contact[]>([
    { id: '1', name: 'John Doe', phone: '123-456-7890', email: 'john@example.com' },
    { id: '2', name: 'Jane Smith', phone: '098-765-4321', email: 'jane@example.com' },
  ]);
  const [searchQuery, setSearchQuery] = useState('');
  const [modalVisible, setModalVisible] = useState(false);
  const [editingContact, setEditingContact] = useState<Contact | null>(null);
  const [formData, setFormData] = useState({ name: '', phone: '', email: '' });

  // Filter contacts based on search
  const filteredContacts = contacts.filter((contact) =>
    contact.name.toLowerCase().includes(searchQuery.toLowerCase())
  );

  return (
    <View style={styles.container}>
      {/* Search Bar */}
      <TextInput
        style={styles.searchInput}
        placeholder="Search contacts..."
        value={searchQuery}
        onChangeText={setSearchQuery}
      />

      {/* Contact List */}
      <FlatList
        data={filteredContacts}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <ContactItem
            contact={item}
            onEdit={() => handleEdit(item)}
            onDelete={() => handleDelete(item.id)}
          />
        )}
        ListEmptyComponent={() => (
          <View style={styles.emptyState}>
            <Text>No contacts found</Text>
          </View>
        )}
      />

      {/* Add Button */}
      <TouchableOpacity
        style={styles.fab}
        onPress={() => handleAdd()}
      >
        <Text style={styles.fabText}>+</Text>
      </TouchableOpacity>

      {/* Add/Edit Modal */}
      <ContactFormModal
        visible={modalVisible}
        contact={editingContact}
        onSave={handleSave}
        onClose={() => setModalVisible(false)}
      />
    </View>
  );
}
```

**Step 2: Contact Item Component**

```typescript
interface ContactItemProps {
  contact: Contact;
  onEdit: () => void;
  onDelete: () => void;
}

function ContactItem({ contact, onEdit, onDelete }: ContactItemProps) {
  return (
    <View style={styles.contactItem}>
      <View style={styles.avatar}>
        <Text style={styles.avatarText}>
          {contact.name.charAt(0).toUpperCase()}
        </Text>
      </View>

      <View style={styles.contactInfo}>
        <Text style={styles.contactName}>{contact.name}</Text>
        <Text style={styles.contactPhone}>{contact.phone}</Text>
        <Text style={styles.contactEmail}>{contact.email}</Text>
      </View>

      <View style={styles.actions}>
        <TouchableOpacity onPress={onEdit} style={styles.actionButton}>
          <Text style={styles.editText}>Edit</Text>
        </TouchableOpacity>
        <TouchableOpacity onPress={onDelete} style={styles.actionButton}>
          <Text style={styles.deleteText}>Delete</Text>
        </TouchableOpacity>
      </View>
    </View>
  );
}
```

**Step 3: Form Modal Component**

```typescript
interface ContactFormModalProps {
  visible: boolean;
  contact: Contact | null;
  onSave: (data: Omit<Contact, 'id'>) => void;
  onClose: () => void;
}

function ContactFormModal({ visible, contact, onSave, onClose }: ContactFormModalProps) {
  const [name, setName] = useState('');
  const [phone, setPhone] = useState('');
  const [email, setEmail] = useState('');

  useEffect(() => {
    if (contact) {
      setName(contact.name);
      setPhone(contact.phone);
      setEmail(contact.email);
    } else {
      setName('');
      setPhone('');
      setEmail('');
    }
  }, [contact, visible]);

  const handleSubmit = () => {
    if (!name || !phone) {
      Alert.alert('Error', 'Name and phone are required');
      return;
    }

    onSave({ name, phone, email });
    onClose();
  };

  return (
    <Modal visible={visible} animationType="slide" transparent>
      <View style={styles.modalOverlay}>
        <View style={styles.modalContent}>
          <Text style={styles.modalTitle}>
            {contact ? 'Edit Contact' : 'Add Contact'}
          </Text>

          <TextInput
            style={styles.input}
            placeholder="Name"
            value={name}
            onChangeText={setName}
          />

          <TextInput
            style={styles.input}
            placeholder="Phone"
            value={phone}
            onChangeText={setPhone}
            keyboardType="phone-pad"
          />

          <TextInput
            style={styles.input}
            placeholder="Email"
            value={email}
            onChangeText={setEmail}
            keyboardType="email-address"
            autoCapitalize="none"
          />

          <View style={styles.modalButtons}>
            <TouchableOpacity
              style={[styles.button, styles.cancelButton]}
              onPress={onClose}
            >
              <Text>Cancel</Text>
            </TouchableOpacity>

            <TouchableOpacity
              style={[styles.button, styles.saveButton]}
              onPress={handleSubmit}
            >
              <Text style={styles.saveButtonText}>Save</Text>
            </TouchableOpacity>
          </View>
        </View>
      </View>
    </Modal>
  );
}
```

**Step 4: Handler Functions**

```typescript
const handleAdd = () => {
  setEditingContact(null);
  setModalVisible(true);
};

const handleEdit = (contact: Contact) => {
  setEditingContact(contact);
  setModalVisible(true);
};

const handleDelete = (id: string) => {
  Alert.alert(
    "Delete Contact",
    "Are you sure you want to delete this contact?",
    [
      { text: "Cancel", style: "cancel" },
      {
        text: "Delete",
        style: "destructive",
        onPress: () => {
          setContacts(contacts.filter((c) => c.id !== id));
        },
      },
    ],
  );
};

const handleSave = (data: Omit<Contact, "id">) => {
  if (editingContact) {
    // Update existing
    setContacts(
      contacts.map((c) => (c.id === editingContact.id ? { ...c, ...data } : c)),
    );
  } else {
    // Add new
    const newContact: Contact = {
      id: Date.now().toString(),
      ...data,
    };
    setContacts([...contacts, newContact]);
  }
};
```

**Complete Styles**

```typescript
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#f5f5f5",
  },
  searchInput: {
    margin: 15,
    padding: 15,
    backgroundColor: "white",
    borderRadius: 10,
    fontSize: 16,
    borderWidth: 1,
    borderColor: "#ddd",
  },
  contactItem: {
    flexDirection: "row",
    padding: 15,
    backgroundColor: "white",
    marginHorizontal: 15,
    marginBottom: 10,
    borderRadius: 10,
    alignItems: "center",
  },
  avatar: {
    width: 50,
    height: 50,
    borderRadius: 25,
    backgroundColor: "#3498db",
    justifyContent: "center",
    alignItems: "center",
    marginRight: 15,
  },
  avatarText: {
    color: "white",
    fontSize: 20,
    fontWeight: "bold",
  },
  contactInfo: {
    flex: 1,
  },
  contactName: {
    fontSize: 16,
    fontWeight: "600",
    marginBottom: 4,
  },
  contactPhone: {
    fontSize: 14,
    color: "#666",
    marginBottom: 2,
  },
  contactEmail: {
    fontSize: 14,
    color: "#999",
  },
  actions: {
    flexDirection: "row",
  },
  actionButton: {
    marginLeft: 10,
  },
  editText: {
    color: "#3498db",
    fontSize: 14,
  },
  deleteText: {
    color: "#e74c3c",
    fontSize: 14,
  },
  fab: {
    position: "absolute",
    bottom: 30,
    right: 30,
    width: 60,
    height: 60,
    borderRadius: 30,
    backgroundColor: "#3498db",
    justifyContent: "center",
    alignItems: "center",
    elevation: 5,
    shadowColor: "#000",
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.3,
    shadowRadius: 4,
  },
  fabText: {
    color: "white",
    fontSize: 32,
    fontWeight: "bold",
  },
  emptyState: {
    alignItems: "center",
    marginTop: 50,
  },
  modalOverlay: {
    flex: 1,
    backgroundColor: "rgba(0, 0, 0, 0.5)",
    justifyContent: "center",
    alignItems: "center",
  },
  modalContent: {
    backgroundColor: "white",
    padding: 20,
    borderRadius: 10,
    width: "85%",
  },
  modalTitle: {
    fontSize: 20,
    fontWeight: "bold",
    marginBottom: 20,
  },
  input: {
    borderWidth: 1,
    borderColor: "#ddd",
    borderRadius: 8,
    padding: 12,
    marginBottom: 15,
    fontSize: 16,
  },
  modalButtons: {
    flexDirection: "row",
    justifyContent: "flex-end",
    marginTop: 10,
  },
  button: {
    padding: 12,
    borderRadius: 8,
    marginLeft: 10,
    minWidth: 80,
    alignItems: "center",
  },
  cancelButton: {
    backgroundColor: "#f0f0f0",
  },
  saveButton: {
    backgroundColor: "#3498db",
  },
  saveButtonText: {
    color: "white",
    fontWeight: "600",
  },
});
```

### Challenge Extensions

- Add contact categories/groups
- Implement contact favorites
- Add profile pictures
- Sort contacts alphabetically
- Add swipe-to-delete gesture

---

## 📝 Module 2 Summary

### What You've Learned

- ✅ All core React Native components (View, Text, Image, Button, etc.)
- ✅ How to build performant lists with FlatList
- ✅ Form handling and user input validation
- ✅ Platform-specific code with Platform API
- ✅ Modal and alert patterns
- ✅ Keyboard handling and avoidance

### Key Takeaways

1. **Use FlatList for long lists**, not ScrollView
2. **Always provide keyExtractor** for list items
3. **TextInput requires controlled component pattern**
4. **Pressable is more flexible** than TouchableOpacity
5. **Platform API handles iOS/Android differences**

### Common Patterns Learned

```typescript
// Controlled input
const [text, setText] = useState('');
<TextInput value={text} onChangeText={setText} />

// Conditional rendering
{loading ? <ActivityIndicator /> : <Content />}

// List with empty state
<FlatList
  data={data}
  renderItem={renderItem}
  ListEmptyComponent={EmptyState}
/>

// Platform-specific styling
...Platform.select({
  ios: { shadowOpacity: 0.3 },
  android: { elevation: 4 },
})
```

---

## ✅ Module 2 Checklist

Before moving to Module 3, ensure you can:

- [ ] Use View, Text, and Image components effectively
- [ ] Build forms with TextInput and validation
- [ ] Create lists with FlatList and handle empty states
- [ ] Implement modals and alerts
- [ ] Handle keyboard dismissal
- [ ] Use Platform API for platform-specific code
- [ ] Optimize FlatList performance
- [ ] Implement pull-to-refresh
- [ ] Create touchable components with feedback

---

## 🎓 Additional Practice

### Exercises

1. **Todo List**: Build a complete todo list with add, edit, delete, and mark complete
2. **Image Gallery**: Create an image gallery with local/remote images
3. **Profile Form**: Build a multi-step profile creation form

### Resources

- [React Native Components](https://reactnative.dev/docs/components-and-apis)
- [FlatList Documentation](https://reactnative.dev/docs/flatlist)
- [Form Validation Library](https://react-hook-form.com/)

---

## 🚀 Ready for Module 3?

Once you're comfortable with:

- Core components
- List handling
- Form inputs

**You're ready to learn Styling with Tailwind CSS (NativeWind)!**

---

**Next Module Preview**: In Module 3, we'll dive into styling with NativeWind (TailwindCSS for React Native), create responsive layouts, build a design system, and implement smooth animations!

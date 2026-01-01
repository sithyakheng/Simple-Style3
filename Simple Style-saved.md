```
SimpleStyleApp/
├── App.js
├── index.js
├── app.json
├── babel.config.js
├── package.json
├── yarn.lock
└── src/
    ├── assets/
    │   └── images/
    │       ├── logo.png
    │       └── placeholder_item.png
    ├── components/
    │   ├── common/
    │   │   ├── Button.js
    │   │   ├── Card.js
    │   │   ├── Header.js
    │   │   ├── Input.js
    │   │   ├── LoadingIndicator.js
    │   │   ├── EmptyState.js
    │   │   ├── ErrorMessage.js
    │   │   ├── Toast.js
    │   │   └── ConfirmationModal.js
    │   ├── wardrobe/
    │   │   ├── WardrobeItemCard.js
    │   │   └── CategoryFilter.js
    │   ├── outfit/
    │   │   └── OutfitCard.js
    │   └── admin/
    │       ├── AdminUserRow.js
    │       └── AdminUserTable.js
    ├── contexts/
    │   ├── AuthContext.js
    │   ├── AdminContext.js
    │   └── WardrobeContext.js
    ├── navigation/
    │   ├── AppNavigator.js
    │   ├── AuthStack.js
    │   ├── MainAppStack.js
    │   └── AdminStack.js
    ├── screens/
    │   ├── auth/
    │   │   ├── WelcomeScreen.js
    │   │   └── LoginScreen.js
    │   ├── main/
    │   │   ├── WardrobeScreen.js
    │   │   ├── ItemDetailScreen.js
    │   │   ├── CameraScreen.js
    │   │   ├── OutfitGeneratorScreen.js
    │   │   └── ProfileScreen.js
    │   ├── admin/
    │   │   ├── AdminLoginScreen.js
    │   │   └── AdminDashboardScreen.js
    │   └── shared/
    │       └── SplashScreen.js
    ├── services/
    │   ├── api.js
    │   └── authService.js
    ├── styles/
    │   ├── theme.js
    │   └── globalStyles.js
    ├── utils/
    │   ├── dateUtils.js
    │   ├── validationUtils.js
    │   ├── imageUtils.js
    │   ├── layoutUtils.js
    │   └── animationUtils.js
    └── hooks/
        └── useAuth.js

```javascript
// App.js
import React from 'react';
import { AuthProvider } from './src/contexts/AuthContext';
import { AdminProvider } from './src/contexts/AdminContext';
import { WardrobeProvider } from './src/contexts/WardrobeContext';
import AppNavigator from './src/navigation/AppNavigator';
import { ToastProvider } from './src/components/common/Toast'; // Assuming a Toast component with provider

const App = () => {
  return (
    <ToastProvider>
      <AuthProvider>
        <AdminProvider>
          <WardrobeProvider>
            <AppNavigator />
          </WardrobeProvider>
        </AdminProvider>
      </AuthProvider>
    </ToastProvider>
  );
};

export default App;

```

```javascript
// index.js
import { AppRegistry } from 'react-native';
import App from './App';
import { name as appName } from './app.json';

AppRegistry.registerComponent(appName, () => App);

```

```json
// app.json
{
  "name": "SimpleStyle",
  "displayName": "SimpleStyle"
}
```

```javascript
// babel.config.js
module.exports = {
  presets: ['module:@react-native/babel-preset'],
};
```

```json
// package.json
{
  "name": "SimpleStyle",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "android": "react-native run-android",
    "ios": "react-native run-ios",
    "lint": "eslint .",
    "start": "react-native start",
    "test": "jest"
  },
  "dependencies": {
    "@react-native-async-storage/async-storage": "^1.21.0",
    "@react-navigation/native": "^6.1.9",
    "@react-navigation/native-stack": "^6.9.17",
    "react": "18.2.0",
    "react-native": "0.73.2",
    "react-native-image-crop-picker": "^0.40.0",
    "react-native-safe-area-context": "^4.8.2",
    "react-native-screens": "^3.29.0",
    "react-native-uuid": "^2.0.1",
    "react-native-camera": "^4.2.1"
  },
  "devDependencies": {
    "@babel/core": "^7.20.0",
    "@babel/preset-env": "^7.20.0",
    "@babel/runtime": "^7.20.0",
    "@react-native/babel-preset": "0.73.19",
    "@react-native/eslint-config": "0.73.2",
    "@react-native/metro-config": "0.73.5",
    "@react-native/typescript-config": "0.73.1",
    "@types/react": "^18.2.6",
    "@types/react-test-renderer": "^18.0.0",
    "babel-jest": "^29.6.3",
    "eslint": "^8.19.0",
    "jest": "^29.6.3",
    "prettier": "2.8.8",
    "react-test-renderer": "18.2.0",
    "typescript": "5.0.4"
  },
  "jest": {
    "preset": "react-native"
  }
}
```

```javascript
// src/assets/images/logo.png
// (Binary image file - Placeholder for a simple black & white logo)

// src/assets/images/placeholder_item.png
// (Binary image file - Placeholder for a generic clothing item)
```

```javascript
// src/components/common/Button.js
import React from 'react';
import { TouchableOpacity, Text, StyleSheet, ActivityIndicator } from 'react-native';
import { globalStyles } from '../../styles/globalStyles';
import { colors } from '../../styles/theme';

const Button = ({ title, onPress, style, textStyle, loading, disabled, type = 'primary' }) => {
  const buttonStyles = [
    globalStyles.roundedButton,
    type === 'secondary' && globalStyles.roundedButtonSecondary,
    disabled && globalStyles.roundedButtonDisabled,
    style,
  ];

  const buttonTextStyles = [
    globalStyles.buttonText,
    type === 'secondary' && globalStyles.buttonTextSecondary,
    disabled && globalStyles.buttonTextDisabled,
    textStyle,
  ];

  return (
    <TouchableOpacity
      style={buttonStyles}
      onPress={onPress}
      disabled={loading || disabled}
      activeOpacity={0.7}
    >
      {loading ? (
        <ActivityIndicator color={type === 'primary' ? colors.secondary : colors.primary} />
      ) : (
        <Text style={buttonTextStyles}>{title}</Text>
      )}
    </TouchableOpacity>
  );
};

export default Button;

```

```javascript
// src/components/common/Card.js
import React from 'react';
import { View, StyleSheet } from 'react-native';
import { globalStyles } from '../../styles/globalStyles';

const Card = ({ children, style }) => {
  return (
    <View style={[globalStyles.roundedCard, style]}>
      {children}
    </View>
  );
};

export default Card;

```

```javascript
// src/components/common/Header.js
import React from 'react';
import { View, Text, StyleSheet, SafeAreaView, TouchableOpacity } from 'react-native';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes } from '../../styles/theme';

const Header = ({ title, leftIcon, onLeftPress, rightIcon, onRightPress, showBackButton = false, navigation }) => {
  const handleBack = () => {
    if (onLeftPress) {
      onLeftPress();
    } else if (navigation && navigation.canGoBack()) {
      navigation.goBack();
    }
  };

  return (
    <SafeAreaView style={globalStyles.headerContainer}>
      <View style={globalStyles.headerContent}>
        <View style={styles.leftContainer}>
          {(showBackButton || leftIcon) && (
            <TouchableOpacity onPress={handleBack} style={styles.iconButton}>
              {leftIcon || <Text style={styles.backText}>{'<'}</Text>}
            </TouchableOpacity>
          )}
        </View>
        <Text style={globalStyles.headerTitle}>{title}</Text>
        <View style={styles.rightContainer}>
          {rightIcon && (
            <TouchableOpacity onPress={onRightPress} style={styles.iconButton}>
              {rightIcon}
            </TouchableOpacity>
          )}
        </View>
      </View>
    </SafeAreaView>
  );
};

const styles = StyleSheet.create({
  leftContainer: {
    minWidth: 40,
    justifyContent: 'center',
  },
  rightContainer: {
    minWidth: 40,
    justifyContent: 'center',
    alignItems: 'flex-end',
  },
  iconButton: {
    padding: spacing.s,
  },
  backText: {
    fontSize: fontSizes.h2,
    color: colors.primary,
    fontWeight: 'bold',
  },
});

export default Header;

```

```javascript
// src/components/common/Input.js
import React, { useState } from 'react';
import { View, TextInput, Text, StyleSheet, TouchableOpacity } from 'react-native';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes } from '../../styles/theme';

const Input = ({
  label,
  value,
  onChangeText,
  placeholder,
  keyboardType = 'default',
  secureTextEntry = false,
  error,
  style,
  inputStyle,
  showTogglePassword = false,
}) => {
  const [isSecure, setIsSecure] = useState(secureTextEntry);

  const toggleSecureEntry = () => {
    setIsSecure(!isSecure);
  };

  return (
    <View style={[styles.container, style]}>
      {label && <Text style={styles.label}>{label}</Text>}
      <View style={[globalStyles.inputContainer, error && globalStyles.inputError, inputStyle]}>
        <TextInput
          style={globalStyles.inputText}
          value={value}
          onChangeText={onChangeText}
          placeholder={placeholder}
          placeholderTextColor={colors.border}
          keyboardType={keyboardType}
          secureTextEntry={isSecure}
          autoCapitalize="none"
        />
        {showTogglePassword && (
          <TouchableOpacity onPress={toggleSecureEntry} style={styles.toggleButton}>
            <Text style={styles.toggleText}>{isSecure ? 'Show' : 'Hide'}</Text>
          </TouchableOpacity>
        )}
      </View>
      {error && <Text style={globalStyles.errorText}>{error}</Text>}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    marginBottom: spacing.m,
  },
  label: {
    fontSize: fontSizes.body,
    color: colors.text,
    marginBottom: spacing.s,
    fontWeight: '500',
  },
  toggleButton: {
    padding: spacing.s,
  },
  toggleText: {
    color: colors.primary,
    fontSize: fontSizes.small,
  },
});

export default Input;

```

```javascript
// src/components/common/LoadingIndicator.js
import React from 'react';
import { View, ActivityIndicator, StyleSheet, Text } from 'react-native';
import { colors, fontSizes, spacing } from '../../styles/theme';
import { globalStyles } from '../../styles/globalStyles';

const LoadingIndicator = ({ message = 'Loading...', fullScreen = false }) => {
  return (
    <View style={[styles.container, fullScreen && styles.fullScreen]}>
      <ActivityIndicator size="large" color={colors.primary} />
      {message && <Text style={styles.message}>{message}</Text>}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    justifyContent: 'center',
    alignItems: 'center',
    padding: spacing.l,
  },
  fullScreen: {
    ...StyleSheet.absoluteFillObject,
    backgroundColor: 'rgba(255,255,255,0.8)',
    zIndex: 1000,
  },
  message: {
    marginTop: spacing.m,
    fontSize: fontSizes.body,
    color: colors.primary,
  },
});

export default LoadingIndicator;

```

```javascript
// src/components/common/EmptyState.js
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { colors, fontSizes, spacing } from '../../styles/theme';
import Button from './Button';

const EmptyState = ({ message, ctaText, onCtaPress, hintText }) => {
  return (
    <View style={styles.container}>
      <Text style={styles.message}>{message}</Text>
      {ctaText && onCtaPress && (
        <Button title={ctaText} onPress={onCtaPress} style={styles.button} />
      )}
      {hintText && <Text style={styles.hintText}>{hintText}</Text>}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: spacing.l,
  },
  message: {
    fontSize: fontSizes.h3,
    color: colors.text,
    textAlign: 'center',
    marginBottom: spacing.l,
    fontWeight: 'bold',
  },
  button: {
    marginTop: spacing.m,
  },
  hintText: {
    marginTop: spacing.m,
    fontSize: fontSizes.small,
    color: colors.text,
    textAlign: 'center',
  },
});

export default EmptyState;

```

```javascript
// src/components/common/ErrorMessage.js
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { colors, fontSizes, spacing } from '../../styles/theme';
import Button from './Button';

const ErrorMessage = ({ message, onRetry }) => {
  return (
    <View style={styles.container}>
      <Text style={styles.message}>Error: {message}</Text>
      {onRetry && <Button title="Retry" onPress={onRetry} style={styles.retryButton} />}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: spacing.l,
  },
  message: {
    fontSize: fontSizes.h3,
    color: colors.error,
    textAlign: 'center',
    marginBottom: spacing.l,
  },
  retryButton: {
    backgroundColor: colors.primary,
  },
});

export default ErrorMessage;

```

```javascript
// src/components/common/Toast.js
import React, { createContext, useState, useContext, useRef, useEffect } from 'react';
import { View, Text, StyleSheet, Animated, Dimensions } from 'react-native';
import { colors, spacing, borderRadius, fontSizes } from '../../styles/theme';

const ToastContext = createContext();

export const ToastProvider = ({ children }) => {
  const [toast, setToast] = useState(null);
  const fadeAnim = useRef(new Animated.Value(0)).current;
  const timeoutRef = useRef(null);

  const showToast = (message, type = 'info', duration = 3000) => {
    if (timeoutRef.current) {
      clearTimeout(timeoutRef.current);
    }
    setToast({ message, type });
    Animated.sequence([
      Animated.timing(fadeAnim, {
        toValue: 1,
        duration: 300,
        useNativeDriver: true,
      }),
      Animated.delay(duration),
      Animated.timing(fadeAnim, {
        toValue: 0,
        duration: 300,
        useNativeDriver: true,
      }),
    ]).start(() => setToast(null));
  };

  const getBackgroundColor = (type) => {
    switch (type) {
      case 'success': return colors.success;
      case 'error': return colors.error;
      case 'warning': return colors.warning;
      default: return colors.info;
    }
  };

  return (
    <ToastContext.Provider value={{ showToast }}>
      {children}
      {toast && (
        <Animated.View
          style={[
            styles.toastContainer,
            { backgroundColor: getBackgroundColor(toast.type), opacity: fadeAnim },
          ]}
        >
          <Text style={styles.toastMessage}>{toast.message}</Text>
        </Animated.View>
      )}
    </ToastContext.Provider>
  );
};

export const useToast = () => useContext(ToastContext);

const styles = StyleSheet.create({
  toastContainer: {
    position: 'absolute',
    bottom: spacing.xl,
    left: spacing.m,
    right: spacing.m,
    padding: spacing.m,
    borderRadius: borderRadius.m,
    alignItems: 'center',
    justifyContent: 'center',
    zIndex: 9999,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.25,
    shadowRadius: 3.84,
    elevation: 5,
  },
  toastMessage: {
    color: colors.secondary,
    fontSize: fontSizes.body,
    textAlign: 'center',
  },
});

```

```javascript
// src/components/common/ConfirmationModal.js
import React from 'react';
import { Modal, View, Text, StyleSheet } from 'react-native';
import Button from './Button';
import Card from './Card';
import { colors, spacing, fontSizes } from '../../styles/theme';

const ConfirmationModal = ({
  isVisible,
  title,
  message,
  onConfirm,
  onCancel,
  confirmText = 'Confirm',
  cancelText = 'Cancel',
  confirmButtonStyle,
  cancelButtonStyle,
}) => {
  return (
    <Modal
      animationType="fade"
      transparent={true}
      visible={isVisible}
      onRequestClose={onCancel}
    >
      <View style={styles.overlay}>
        <Card style={styles.modalContent}>
          <Text style={styles.title}>{title}</Text>
          <Text style={styles.message}>{message}</Text>
          <View style={styles.buttonContainer}>
            <Button
              title={cancelText}
              onPress={onCancel}
              style={[styles.button, cancelButtonStyle]}
              type="secondary"
            />
            <Button
              title={confirmText}
              onPress={onConfirm}
              style={[styles.button, confirmButtonStyle]}
            />
          </View>
        </Card>
      </View>
    </Modal>
  );
};

const styles = StyleSheet.create({
  overlay: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: 'rgba(0, 0, 0, 0.5)',
  },
  modalContent: {
    width: '80%',
    alignItems: 'center',
    padding: spacing.l,
  },
  title: {
    fontSize: fontSizes.h3,
    fontWeight: 'bold',
    color: colors.primary,
    marginBottom: spacing.m,
    textAlign: 'center',
  },
  message: {
    fontSize: fontSizes.body,
    color: colors.text,
    marginBottom: spacing.l,
    textAlign: 'center',
  },
  buttonContainer: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    width: '100%',
  },
  button: {
    flex: 1,
    marginHorizontal: spacing.s,
  },
});

export default ConfirmationModal;

```

```javascript
// src/components/wardrobe/WardrobeItemCard.js
import React from 'react';
import { TouchableOpacity, Image, Text, StyleSheet } from 'react-native';
import Card from '../common/Card';
import { colors, spacing, fontSizes } from '../../styles/theme';
import { globalStyles } from '../../styles/globalStyles';

const WardrobeItemCard = ({ item, onPress }) => {
  return (
    <TouchableOpacity onPress={() => onPress(item)} style={styles.touchable}>
      <Card style={styles.card}>
        <Image
          source={item.imageUri ? { uri: item.imageUri } : require('../../assets/images/placeholder_item.png')}
          style={styles.image}
        />
        <Text style={styles.categoryText}>{item.category || 'Uncategorized'}</Text>
      </Card>
    </TouchableOpacity>
  );
};

const styles = StyleSheet.create({
  touchable: {
    flex: 1,
    margin: spacing.s,
  },
  card: {
    padding: spacing.s,
    alignItems: 'center',
    height: 180, // Fixed height for consistent grid
  },
  image: {
    width: '100%',
    height: 120,
    borderRadius: globalStyles.roundedCard.borderRadius,
    marginBottom: spacing.s,
    resizeMode: 'cover',
  },
  categoryText: {
    fontSize: fontSizes.small,
    color: colors.text,
    marginTop: spacing.xs,
    textAlign: 'center',
  },
});

export default WardrobeItemCard;

```

```javascript
// src/components/wardrobe/CategoryFilter.js
import React from 'react';
import { ScrollView, TouchableOpacity, Text, StyleSheet } from 'react-native';
import { colors, spacing, borderRadius, fontSizes } from '../../styles/theme';

const CategoryFilter = ({ categories, selectedCategory, onSelectCategory }) => {
  return (
    <ScrollView
      horizontal
      showsHorizontalScrollIndicator={false}
      contentContainerStyle={styles.container}
    >
      {categories.map((category) => (
        <TouchableOpacity
          key={category}
          style={[
            styles.button,
            selectedCategory === category && styles.selectedButton,
          ]}
          onPress={() => onSelectCategory(category)}
        >
          <Text
            style={[
              styles.buttonText,
              selectedCategory === category && styles.selectedButtonText,
            ]}
          >
            {category}
          </Text>
        </TouchableOpacity>
      ))}
    </ScrollView>
  );
};

const styles = StyleSheet.create({
  container: {
    paddingVertical: spacing.s,
    paddingHorizontal: spacing.m,
  },
  button: {
    backgroundColor: colors.border,
    paddingVertical: spacing.s,
    paddingHorizontal: spacing.m,
    borderRadius: borderRadius.l,
    marginRight: spacing.s,
  },
  selectedButton: {
    backgroundColor: colors.primary,
  },
  buttonText: {
    color: colors.primary,
    fontSize: fontSizes.body,
  },
  selectedButtonText: {
    color: colors.secondary,
  },
});

export default CategoryFilter;

```

```javascript
// src/components/outfit/OutfitCard.js
import React from 'react';
import { View, Text, Image, StyleSheet, TouchableOpacity } from 'react-native';
import Card from '../common/Card';
import Button from '../common/Button';
import { colors, spacing, fontSizes, borderRadius } from '../../styles/theme';
import { globalStyles } from '../../styles/globalStyles';

const OutfitCard = ({ outfit, onSave, onRegenerate }) => {
  return (
    <Card style={styles.card}>
      <Text style={styles.outfitTitle}>{outfit.title}</Text>
      <View style={styles.outfitImageContainer}>
        {/* For simplicity, we'll just display the first item's image or a collage if available */}
        <Image
          source={outfit.items[0]?.imageUri ? { uri: outfit.items[0].imageUri } : require('../../assets/images/placeholder_item.png')}
          style={styles.mainOutfitImage}
          resizeMode="cover"
        />
        {outfit.items.length > 1 && (
          <View style={styles.overlayTextContainer}>
            <Text style={styles.overlayText}>+{outfit.items.length - 1} more</Text>
          </View>
        )}
      </View>

      <View style={styles.itemBreakdown}>
        {outfit.items.map((item, index) => (
          <View key={item.id || index} style={styles.miniItem}>
            <Image
              source={item.imageUri ? { uri: item.imageUri } : require('../../assets/images/placeholder_item.png')}
              style={styles.miniItemImage}
            />
            <Text style={styles.miniItemText}>{item.name || item.category}</Text>
          </View>
        ))}
      </View>

      <View style={styles.buttonContainer}>
        <Button
          title="Regenerate"
          onPress={() => onRegenerate(outfit.id)}
          type="secondary"
          style={styles.actionButton}
        />
        <Button
          title="Save"
          onPress={() => onSave(outfit)}
          style={styles.actionButton}
        />
      </View>
    </Card>
  );
};

const styles = StyleSheet.create({
  card: {
    marginBottom: spacing.l,
    padding: spacing.m,
  },
  outfitTitle: {
    fontSize: fontSizes.h3,
    fontWeight: 'bold',
    color: colors.primary,
    marginBottom: spacing.m,
    textAlign: 'center',
  },
  outfitImageContainer: {
    width: '100%',
    height: 200,
    borderRadius: borderRadius.m,
    overflow: 'hidden',
    marginBottom: spacing.m,
    position: 'relative',
    backgroundColor: colors.border, // Placeholder background
  },
  mainOutfitImage: {
    width: '100%',
    height: '100%',
  },
  overlayTextContainer: {
    position: 'absolute',
    bottom: spacing.s,
    right: spacing.s,
    backgroundColor: 'rgba(0,0,0,0.6)',
    borderRadius: borderRadius.s,
    paddingHorizontal: spacing.s,
    paddingVertical: spacing.xs,
  },
  overlayText: {
    color: colors.secondary,
    fontSize: fontSizes.small,
  },
  itemBreakdown: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'center',
    marginBottom: spacing.m,
  },
  miniItem: {
    alignItems: 'center',
    margin: spacing.s,
    width: 60,
  },
  miniItemImage: {
    width: 50,
    height: 50,
    borderRadius: borderRadius.s,
    resizeMode: 'cover',
    marginBottom: spacing.xs,
    backgroundColor: colors.border, // Placeholder background
  },
  miniItemText: {
    fontSize: fontSizes.small,
    color: colors.text,
    textAlign: 'center',
  },
  buttonContainer: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginTop: spacing.m,
  },
  actionButton: {
    flex: 1,
    marginHorizontal: spacing.s,
  },
});

export default OutfitCard;

```

```javascript
// src/components/admin/AdminUserRow.js
import React, { useState } from 'react';
import { View, Text, StyleSheet, ActivityIndicator } from 'react-native';
import Button from '../common/Button';
import Input from '../common/Input';
import ConfirmationModal from '../common/ConfirmationModal';
import { colors, spacing, fontSizes, borderRadius } from '../../styles/theme';
import { globalStyles } from '../../styles/globalStyles';
import { addMonths, formatDate } from '../../utils/dateUtils';
import { useToast } from '../common/Toast';

const AdminUserRow = ({ user, onAction, adminLoading }) => {
  const [showExtendModal, setShowExtendModal] = useState(false);
  const [extensionMonths, setExtensionMonths] = useState('1');
  const { showToast } = useToast();

  const handleConfirm = () => {
    onAction(user.id, 'confirmPayment');
    showToast(`Payment confirmed for ${user.email}`, 'success');
  };

  const handleReject = () => {
    onAction(user.id, 'rejectPayment');
    showToast(`Payment rejected for ${user.email}`, 'info');
  };

  const handleExtend = () => {
    const months = parseInt(extensionMonths, 10);
    if (isNaN(months) || months <= 0) {
      showToast('Please enter a valid number of months.', 'error');
      return;
    }
    onAction(user.id, 'extendSubscription', months);
    setShowExtendModal(false);
    setExtensionMonths('1');
    showToast(`Subscription extended by ${months} months for ${user.email}`, 'success');
  };

  const handleDisable = () => {
    onAction(user.id, 'disableSubscription');
    showToast(`Subscription disabled for ${user.email}`, 'warning');
  };

  const renderActionButton = (actionType, icon, color, buttonText, onClick, condition) => {
    if (!condition) return null;
    return (
      <Button
        title={icon}
        onPress={onClick}
        style={[styles.actionButton, { backgroundColor: color }]}
        textStyle={styles.actionButtonText}
        loading={adminLoading && adminLoading.userId === user.id && adminLoading.action === actionType}
      />
    );
  };

  const getStatusStyle = (status) => {
    switch (status) {
      case 'Active': return { color: colors.success };
      case 'Pending': return { color: colors.warning };
      case 'Rejected': return { color: colors.error };
      case 'Disabled': return { color: colors.info };
      default: return { color: colors.text };
    }
  };

  return (
    <View style={styles.row}>
      <Text style={styles.cell}>{user.email}</Text>
      <Text style={styles.cell}>{user.paymentMethod || 'N/A'}</Text>
      <Text style={styles.cell}>{user.paymentEmail || 'N/A'}</Text>
      <Text style={[styles.cell, getStatusStyle(user.accountStatus)]}>
        {user.accountStatus}
      </Text>
      <Text style={styles.cell}>{user.subscriptionExpirationDate ? formatDate(user.subscriptionExpirationDate) : 'N/A'}</Text>
      <View style={styles.actionsCell}>
        {renderActionButton('confirmPayment', '✅', colors.success, 'Confirm', handleConfirm, user.accountStatus === 'Pending')}
        {renderActionButton('rejectPayment', '❌', colors.error, 'Reject', handleReject, user.accountStatus === 'Pending')}
        {renderActionButton('extendSubscription', '➕', colors.info, 'Extend', () => setShowExtendModal(true), user.accountStatus === 'Active')}
        {renderActionButton('disableSubscription', '⛔', colors.warning, 'Disable', handleDisable, user.accountStatus === 'Active')}
      </View>

      <ConfirmationModal
        isVisible={showExtendModal}
        title="Extend Subscription"
        message="Enter the number of months to extend the subscription:"
        onConfirm={handleExtend}
        onCancel={() => setShowExtendModal(false)}
        confirmText="Extend"
      >
        <Input
          value={extensionMonths}
          onChangeText={setExtensionMonths}
          keyboardType="numeric"
          placeholder="e.g., 1, 3, 6, 12"
          style={styles.modalInput}
        />
        <View style={styles.modalButtonContainer}>
          <Button
            title="Cancel"
            onPress={() => setShowExtendModal(false)}
            type="secondary"
            style={styles.modalButton}
          />
          <Button
            title="Extend"
            onPress={handleExtend}
            style={styles.modalButton}
          />
        </View>
      </ConfirmationModal>
    </View>
  );
};

const styles = StyleSheet.create({
  row: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingVertical: spacing.s,
    borderBottomWidth: 1,
    borderBottomColor: colors.border,
  },
  cell: {
    flex: 1,
    fontSize: fontSizes.small,
    color: colors.text,
    paddingHorizontal: spacing.xs,
  },
  actionsCell: {
    flex: 1.5,
    flexDirection: 'row',
    justifyContent: 'space-around',
    alignItems: 'center',
    paddingHorizontal: spacing.xs,
  },
  actionButton: {
    width: 36,
    height: 36,
    borderRadius: borderRadius.circle,
    justifyContent: 'center',
    alignItems: 'center',
    marginHorizontal: spacing.xs,
    paddingVertical: 0,
    paddingHorizontal: 0,
  },
  actionButtonText: {
    color: colors.secondary,
    fontSize: fontSizes.body,
    fontWeight: 'bold',
  },
  modalInput: {
    width: '100%',
    marginBottom: spacing.m,
  },
  modalButtonContainer: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    width: '100%',
  },
  modalButton: {
    flex: 1,
    marginHorizontal: spacing.s,
  },
});

export default AdminUserRow;

```

```javascript
// src/components/admin/AdminUserTable.js
import React from 'react';
import { View, Text, StyleSheet, ScrollView } from 'react-native';
import AdminUserRow from './AdminUserRow';
import { colors, spacing, fontSizes } from '../../styles/theme';
import { globalStyles } from '../../styles/globalStyles';

const AdminUserTable = ({ users, onAction, adminLoading }) => {
  return (
    <View style={styles.tableContainer}>
      <View style={styles.headerRow}>
        <Text style={styles.headerCell}>User Email</Text>
        <Text style={styles.headerCell}>Payment Method</Text>
        <Text style={styles.headerCell}>Payment Email</Text>
        <Text style={styles.headerCell}>Status</Text>
        <Text style={styles.headerCell}>Expiration</Text>
        <Text style={styles.headerActionsCell}>Actions</Text>
      </View>
      <ScrollView>
        {users.map((user) => (
          <AdminUserRow key={user.id} user={user} onAction={onAction} adminLoading={adminLoading} />
        ))}
      </ScrollView>
    </View>
  );
};

const styles = StyleSheet.create({
  tableContainer: {
    flex: 1,
    margin: spacing.m,
    backgroundColor: colors.secondary,
    borderRadius: globalStyles.roundedCard.borderRadius,
    ...globalStyles.roundedCard, // Apply card shadows, etc.
  },
  headerRow: {
    flexDirection: 'row',
    paddingVertical: spacing.s,
    borderBottomWidth: 2,
    borderBottomColor: colors.primary,
    backgroundColor: colors.background, // Slightly different background for header
    borderTopLeftRadius: globalStyles.roundedCard.borderRadius,
    borderTopRightRadius: globalStyles.roundedCard.borderRadius,
  },
  headerCell: {
    flex: 1,
    fontSize: fontSizes.small,
    fontWeight: 'bold',
    color: colors.primary,
    paddingHorizontal: spacing.xs,
  },
  headerActionsCell: {
    flex: 1.5,
    fontSize: fontSizes.small,
    fontWeight: 'bold',
    color: colors.primary,
    textAlign: 'center',
    paddingHorizontal: spacing.xs,
  },
});

export default AdminUserTable;

```

```javascript
// src/contexts/AuthContext.js
import React, { createContext, useState, useContext, useEffect } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { api } from '../services/api'; // Mock API
import { useToast } from '../components/common/Toast';
import { isSubscriptionExpired as checkSubscriptionExpired } from '../utils/dateUtils';

const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const { showToast } = useToast();

  useEffect(() => {
    checkAuthStatus();
  }, []);

  const checkAuthStatus = async () => {
    try {
      setLoading(true);
      const userData = await AsyncStorage.getItem('user');
      if (userData) {
        const parsedUser = JSON.parse(userData);
        // Re-fetch user status from 'backend' to ensure it's up-to-date
        const fetchedUser = await api.getUserById(parsedUser.id);
        if (fetchedUser) {
          // Check subscription status
          if (fetchedUser.accountStatus === 'Active' && checkSubscriptionExpired(fetchedUser.subscriptionExpirationDate)) {
            fetchedUser.accountStatus = 'Expired';
            // Optionally update this in mock API
            await api.updateUser(fetchedUser.id, { accountStatus: 'Expired' });
          }
          setUser(fetchedUser);
        } else {
          // User not found on backend, clear local storage
          await AsyncStorage.removeItem('user');
          setUser(null);
        }
      }
    } catch (error) {
      console.error('Failed to load user from storage or API:', error);
      setUser(null);
    } finally {
      setLoading(false);
    }
  };

  const login = async (email, password) => {
    setLoading(true);
    try {
      const userData = await api.login(email, password); // Mock API call
      if (userData) {
        await AsyncStorage.setItem('user', JSON.stringify(userData));
        setUser(userData);
        showToast('Logged in successfully!', 'success');
        return true;
      }
      showToast('Invalid credentials.', 'error');
      return false;
    } catch (error) {
      console.error('Login error:', error);
      showToast(error.message || 'Login failed.', 'error');
      return false;
    } finally {
      setLoading(false);
    }
  };

  const logout = async () => {
    setLoading(true);
    try {
      await AsyncStorage.removeItem('user');
      setUser(null);
      showToast('Logged out.', 'info');
    } catch (error) {
      console.error('Logout error:', error);
      showToast('Logout failed.', 'error');
    } finally {
      setLoading(false);
    }
  };

  // Function to update the current user's status, typically called by AdminContext
  const updateCurrentUserStatus = (updatedUser) => {
    if (user && user.id === updatedUser.id) {
      setUser(prevUser => ({
        ...prevUser,
        ...updatedUser,
      }));
      AsyncStorage.setItem('user', JSON.stringify({ ...user, ...updatedUser })); // Keep local storage in sync
      showToast(`Your account status updated to: ${updatedUser.accountStatus}`, 'info', 5000);
    }
  };

  const accountStatus = user?.accountStatus;
  const isAccountActive = accountStatus === 'Active';
  const isAccountPending = accountStatus === 'Pending';
  const isAccountExpired = accountStatus === 'Expired';
  const isAccountRejected = accountStatus === 'Rejected';

  const value = {
    user,
    loading,
    login,
    logout,
    checkAuthStatus,
    updateCurrentUserStatus,
    accountStatus,
    isAccountActive,
    isAccountPending,
    isAccountExpired,
    isAccountRejected,
  };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};

export const useAuth = () => useContext(AuthContext);

```

```javascript
// src/contexts/AdminContext.js
import React, { createContext, useState, useContext, useEffect } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { api } from '../services/api'; // Mock API
import { useToast } from '../components/common/Toast';
import { addMonths } from '../utils/dateUtils';
import { useAuth } from './AuthContext'; // To update user status if current user is affected

const AdminContext = createContext();

export const AdminProvider = ({ children }) => {
  const [adminLoggedIn, setAdminLoggedIn] = useState(false);
  const [adminLoading, setAdminLoading] = useState(false); // Global admin loading state
  const [users, setUsers] = useState([]);
  const [adminActionLoading, setAdminActionLoading] = useState(null); // {userId, action} for inline loading
  const { showToast } = useToast();
  const { updateCurrentUserStatus } = useAuth(); // Function from AuthContext

  useEffect(() => {
    checkAdminLoginStatus();
  }, []);

  const checkAdminLoginStatus = async () => {
    try {
      const loggedIn = await AsyncStorage.getItem('adminLoggedIn');
      if (loggedIn === 'true') {
        setAdminLoggedIn(true);
        fetchUsers();
      }
    } catch (error) {
      console.error('Failed to check admin login status:', error);
    }
  };

  const fetchUsers = async () => {
    setAdminLoading(true);
    try {
      const allUsers = await api.getAllUsers(); // Mock API call
      setUsers(allUsers);
    } catch (error) {
      console.error('Failed to fetch users:', error);
      showToast('Failed to load user data.', 'error');
    } finally {
      setAdminLoading(false);
    }
  };

  const adminLogin = async (email, password) => {
    setAdminLoading(true);
    try {
      if (email === 'finsmple4@gmail.com' && password === 'X10Z11') {
        await AsyncStorage.setItem('adminLoggedIn', 'true');
        setAdminLoggedIn(true);
        showToast('Admin logged in!', 'success');
        fetchUsers(); // Fetch users immediately after login
        return true;
      } else {
        showToast('Invalid admin credentials.', 'error');
        return false;
      }
    } catch (error) {
      console.error('Admin login error:', error);
      showToast('Admin login failed.', 'error');
      return false;
    } finally {
      setAdminLoading(false);
    }
  };

  const adminLogout = async () => {
    setAdminLoading(true);
    try {
      await AsyncStorage.removeItem('adminLoggedIn');
      setAdminLoggedIn(false);
      setUsers([]);
      showToast('Admin logged out.', 'info');
    } catch (error) {
      console.error('Admin logout error:', error);
      showToast('Admin logout failed.', 'error');
    } finally {
      setAdminLoading(false);
    }
  };

  const performUserAction = async (userId, action, payload = {}) => {
    setAdminActionLoading({ userId, action });
    try {
      let updatedUser = null;
      switch (action) {
        case 'confirmPayment':
          updatedUser = await api.updateUser(userId, {
            accountStatus: 'Active',
            subscriptionExpirationDate: addMonths(new Date(), 1).toISOString(),
          });
          break;
        case 'rejectPayment':
          updatedUser = await api.updateUser(userId, { accountStatus: 'Rejected' });
          break;
        case 'extendSubscription':
          const userToExtend = users.find(u => u.id === userId);
          if (userToExtend) {
            const currentExpDate = userToExtend.subscriptionExpirationDate ? new Date(userToExtend.subscriptionExpirationDate) : new Date();
            updatedUser = await api.updateUser(userId, {
              subscriptionExpirationDate: addMonths(currentExpDate, payload).toISOString(),
            });
          }
          break;
        case 'disableSubscription':
          updatedUser = await api.updateUser(userId, { accountStatus: 'Disabled' });
          break;
        default:
          throw new Error('Unknown admin action');
      }

      if (updatedUser) {
        setUsers(prevUsers =>
          prevUsers.map(u => (u.id === userId ? { ...u, ...updatedUser } : u))
        );
        updateCurrentUserStatus(updatedUser); // Notify AuthContext if this is the logged-in user
        return true;
      }
      return false;
    } catch (error) {
      console.error(`Admin action ${action} for user ${userId} failed:`, error);
      showToast(`Failed to perform action: ${action}.`, 'error');
      return false;
    } finally {
      setAdminActionLoading(null);
    }
  };

  const value = {
    adminLoggedIn,
    adminLoading,
    adminActionLoading,
    users,
    adminLogin,
    adminLogout,
    fetchUsers,
    performUserAction,
  };

  return <AdminContext.Provider value={value}>{children}</AdminContext.Provider>;
};

export const useAdmin = () => useContext(AdminContext);

```

```javascript
// src/contexts/WardrobeContext.js
import React, { createContext, useState, useContext, useEffect } from 'react';
import uuid from 'react-native-uuid';
import { api } from '../services/api'; // Mock API
import { useToast } from '../components/common/Toast';
import { useAuth } from './AuthContext'; // To link wardrobe items to user

const WardrobeContext = createContext();

export const WardrobeProvider = ({ children }) => {
  const { user, isAccountActive, loading: authLoading } = useAuth();
  const [wardrobeItems, setWardrobeItems] = useState([]);
  const [outfitSuggestions, setOutfitSuggestions] = useState([]);
  const [loadingWardrobe, setLoadingWardrobe] = useState(false);
  const [loadingOutfits, setLoadingOutfits] = useState(false);
  const { showToast } = useToast();

  useEffect(() => {
    if (user && isAccountActive && !authLoading) {
      fetchWardrobeItems(user.id);
    } else {
      setWardrobeItems([]); // Clear wardrobe if user is not active or logged out
      setOutfitSuggestions([]);
    }
  }, [user, isAccountActive, authLoading]);

  const fetchWardrobeItems = async (userId) => {
    setLoadingWardrobe(true);
    try {
      const items = await api.getWardrobeItems(userId);
      setWardrobeItems(items);
    } catch (error) {
      console.error('Failed to fetch wardrobe items:', error);
      showToast('Failed to load wardrobe.', 'error');
    } finally {
      setLoadingWardrobe(false);
    }
  };

  const addItem = async (imageUri, initialCategory = 'Uncategorized', name = '') => {
    if (!user?.id) {
      showToast('Please log in to add items.', 'error');
      return false;
    }
    setLoadingWardrobe(true); // Indicate loading for item addition
    try {
      // Mock AI category assignment
      const aiCategory = await api.getAICategory(imageUri);
      const newItem = {
        id: uuid.v4(),
        userId: user.id,
        imageUri,
        category: aiCategory || initialCategory,
        name: name || `Item ${uuid.v4().slice(0,4)}`,
        addedAt: new Date().toISOString(),
      };
      await api.addWardrobeItem(newItem); // Mock API call
      setWardrobeItems(prevItems => [...prevItems, newItem]);
      showToast('Item added to wardrobe!', 'success');
      return newItem;
    } catch (error) {
      console.error('Failed to add item:', error);
      showToast('Failed to add item. Please try again.', 'error');
      return false;
    } finally {
      setLoadingWardrobe(false);
    }
  };

  const updateItem = async (itemId, updatedFields) => {
    if (!user?.id) return false;
    try {
      const updatedItem = await api.updateWardrobeItem(user.id, itemId, updatedFields);
      setWardrobeItems(prevItems =>
        prevItems.map(item => (item.id === itemId ? { ...item, ...updatedItem } : item))
      );
      showToast('Item updated!', 'success');
      return true;
    } catch (error) {
      console.error('Failed to update item:', error);
      showToast('Failed to update item.', 'error');
      return false;
    }
  };

  const deleteItem = async (itemId) => {
    if (!user?.id) return false;
    try {
      await api.deleteWardrobeItem(user.id, itemId);
      setWardrobeItems(prevItems => prevItems.filter(item => item.id !== itemId));
      showToast('Item deleted!', 'info');
      return true;
    } catch (error) {
      console.error('Failed to delete item:', error);
      showToast('Failed to delete item.', 'error');
      return false;
    }
  };

  const generateOutfits = async () => {
    if (!user?.id) {
      showToast('Please log in to generate outfits.', 'error');
      return false;
    }
    if (wardrobeItems.length < 3) { // Arbitrary minimum for outfit generation
      showToast('Add more items to unlock outfit suggestions!', 'info', 4000);
      return false;
    }

    setLoadingOutfits(true);
    try {
      const suggestions = await api.generateOutfits(user.id, wardrobeItems); // Mock AI generation
      setOutfitSuggestions(suggestions);
      showToast('Outfits generated!', 'success');
      return true;
    } catch (error) {
      console.error('Failed to generate outfits:', error);
      showToast('Outfit generation failed. Please try again.', 'error');
      return false;
    } finally {
      setLoadingOutfits(false);
    }
  };

  const value = {
    wardrobeItems,
    outfitSuggestions,
    loadingWardrobe,
    loadingOutfits,
    fetchWardrobeItems,
    addItem,
    updateItem,
    deleteItem,
    generateOutfits,
  };

  return <WardrobeContext.Provider value={value}>{children}</WardrobeContext.Provider>;
};

export const useWardrobe = () => useContext(WardrobeContext);

```

```javascript
// src/navigation/AppNavigator.js
import React, { useEffect } from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { useAuth } from '../contexts/AuthContext';
import { useAdmin } from '../contexts/AdminContext';

import AuthStack from './AuthStack';
import MainAppStack from './MainAppStack';
import AdminStack from './AdminStack';
import SplashScreen from '../screens/shared/SplashScreen';
import { View, Text, StyleSheet } from 'react-native';
import { colors, fontSizes, spacing } from '../styles/theme';
import Button from '../components/common/Button';

const RootStack = createNativeStackNavigator();

const AccountStatusScreen = ({ navigation }) => {
  const { accountStatus, logout, user } = useAuth();

  let message = '';
  let subMessage = '';
  let buttonText = 'Log Out';
  let buttonAction = logout;
  let showLoginRedirect = false;

  switch (accountStatus) {
    case 'Pending':
      message = "Account Pending Approval";
      subMessage = "Your account is awaiting admin approval. Please check back later!";
      break;
    case 'Expired':
      message = "Subscription Expired";
      subMessage = "Your subscription has expired. Please contact support or renew to access features.";
      // In a real app, this would redirect to a payment screen. For now, log out.
      break;
    case 'Rejected':
      message = "Account Rejected";
      subMessage = "Your account application has been rejected. Please contact support for more details.";
      break;
    case 'Disabled':
      message = "Account Disabled";
      subMessage = "Your account has been disabled by an administrator. Please contact support.";
      break;
    default:
      message = "Unknown Account Status";
      subMessage = "There was an issue with your account. Please log out and try again.";
      showLoginRedirect = true;
  }

  return (
    <View style={styles.container}>
      <Text style={styles.title}>{message}</Text>
      <Text style={styles.message}>{subMessage}</Text>
      <Button title={buttonText} onPress={buttonAction} style={styles.button} />
      {showLoginRedirect && (
        <Button title="Go to Login" onPress={() => navigation.navigate('Login')} type="secondary" style={styles.button} />
      )}
    </View>
  );
};

const AppNavigator = () => {
  const { user, loading: authLoading, accountStatus, isAccountActive } = useAuth();
  const { adminLoggedIn, adminLoading } = useAdmin();

  if (authLoading || adminLoading) {
    return <SplashScreen />;
  }

  // Admin flow takes precedence if admin is logged in
  if (adminLoggedIn) {
    return (
      <NavigationContainer>
        <AdminStack />
      </NavigationContainer>
    );
  }

  // Regular user flow
  return (
    <NavigationContainer>
      <RootStack.Navigator screenOptions={{ headerShown: false, animation: 'fade' }}>
        {user ? (
          // User is logged in
          isAccountActive ? (
            // User account is active, proceed to main app
            <RootStack.Screen name="MainApp" component={MainAppStack} />
          ) : (
            // User account is not active, show status screen
            <RootStack.Screen name="AccountStatus" component={AccountStatusScreen} />
          )
        ) : (
          // User is not logged in, show auth flow
          <RootStack.Screen name="Auth" component={AuthStack} />
        )}
      </RootStack.Navigator>
    </NavigationContainer>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: colors.background,
    padding: spacing.l,
  },
  title: {
    fontSize: fontSizes.h2,
    fontWeight: 'bold',
    color: colors.primary,
    marginBottom: spacing.m,
    textAlign: 'center',
  },
  message: {
    fontSize: fontSizes.body,
    color: colors.text,
    textAlign: 'center',
    marginBottom: spacing.xl,
  },
  button: {
    marginTop: spacing.m,
    width: '80%',
  },
});

export default AppNavigator;

```

```javascript
// src/navigation/AuthStack.js
import React from 'react';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import WelcomeScreen from '../screens/auth/WelcomeScreen';
import LoginScreen from '../screens/auth/LoginScreen';
import AdminLoginScreen from '../screens/admin/AdminLoginScreen'; // Admin Login is part of initial auth flow

const Stack = createNativeStackNavigator();

const AuthStack = () => {
  return (
    <Stack.Navigator screenOptions={{ headerShown: false }}>
      <Stack.Screen name="Welcome" component={WelcomeScreen} />
      <Stack.Screen name="Login" component={LoginScreen} />
      <Stack.Screen name="AdminLogin" component={AdminLoginScreen} />
    </Stack.Navigator>
  );
};

export default AuthStack;

```

```javascript
// src/navigation/MainAppStack.js
import React from 'react';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import WardrobeScreen from '../screens/main/WardrobeScreen';
import ItemDetailScreen from '../screens/main/ItemDetailScreen';
import CameraScreen from '../screens/main/CameraScreen';
import OutfitGeneratorScreen from '../screens/main/OutfitGeneratorScreen';
import ProfileScreen from '../screens/main/ProfileScreen'; // Placeholder

const Stack = createNativeStackNavigator();

const MainAppStack = () => {
  return (
    <Stack.Navigator screenOptions={{ headerShown: false, animation: 'slide_from_right' }}>
      <Stack.Screen name="Wardrobe" component={WardrobeScreen} />
      <Stack.Screen name="ItemDetail" component={ItemDetailScreen} />
      <Stack.Screen name="Camera" component={CameraScreen} />
      <Stack.Screen name="OutfitGenerator" component={OutfitGeneratorScreen} />
      <Stack.Screen name="Profile" component={ProfileScreen} />
    </Stack.Navigator>
  );
};

export default MainAppStack;

```

```javascript
// src/navigation/AdminStack.js
import React from 'react';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import AdminDashboardScreen from '../screens/admin/AdminDashboardScreen';

const Stack = createNativeStackNavigator();

const AdminStack = () => {
  return (
    <Stack.Navigator screenOptions={{ headerShown: false, animation: 'fade' }}>
      <Stack.Screen name="AdminDashboard" component={AdminDashboardScreen} />
    </Stack.Navigator>
  );
};

export default AdminStack;

```

```javascript
// src/screens/auth/WelcomeScreen.js
import React from 'react';
import { View, Text, Image, StyleSheet } from 'react-native';
import Button from '../../components/common/Button';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes } from '../../styles/theme';

const WelcomeScreen = ({ navigation }) => {
  return (
    <View style={globalStyles.container}>
      <View style={styles.content}>
        <Image source={require('../../assets/images/logo.png')} style={styles.logo} />
        <Text style={styles.title}>Simple Style</Text>
        <Text style={styles.subtitle}>Your personal AI stylist.</Text>
      </View>
      <View style={styles.buttonContainer}>
        <Button
          title="Log In"
          onPress={() => navigation.navigate('Login')}
          style={styles.button}
        />
        {/* Placeholder for Sign Up / Register if it were implemented */}
        {/* <Button
          title="Sign Up"
          onPress={() => navigation.navigate('Register')}
          type="secondary"
          style={styles.button}
        /> */}
        <Button
          title="Admin Login"
          onPress={() => navigation.navigate('AdminLogin')}
          type="secondary"
          style={styles.button}
          textStyle={{ color: colors.primary }}
        />
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  content: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: spacing.l,
  },
  logo: {
    width: 150,
    height: 150,
    resizeMode: 'contain',
    marginBottom: spacing.l,
  },
  title: {
    fontSize: fontSizes.h1,
    fontWeight: 'bold',
    color: colors.primary,
    marginBottom: spacing.s,
  },
  subtitle: {
    fontSize: fontSizes.h3,
    color: colors.text,
    textAlign: 'center',
  },
  buttonContainer: {
    padding: spacing.l,
    width: '100%',
  },
  button: {
    marginBottom: spacing.m,
  },
});

export default WelcomeScreen;

```

```javascript
// src/screens/auth/LoginScreen.js
import React, { useState } from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { useAuth } from '../../contexts/AuthContext';
import Header from '../../components/common/Header';
import Input from '../../components/common/Input';
import Button from '../../components/common/Button';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes } from '../../styles/theme';
import { validateEmail, validatePassword } from '../../utils/validationUtils';
import { useToast } from '../../components/common/Toast';

const LoginScreen = ({ navigation }) => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [emailError, setEmailError] = useState('');
  const [passwordError, setPasswordError] = useState('');
  const { login, loading } = useAuth();
  const { showToast } = useToast();

  const handleLogin = async () => {
    setEmailError('');
    setPasswordError('');

    const emailValid = validateEmail(email);
    const passwordValid = validatePassword(password); // Basic validation: not empty

    if (!emailValid) {
      setEmailError('Please enter a valid email address.');
    }
    if (!passwordValid) {
      setPasswordError('Password cannot be empty.');
    }

    if (emailValid && passwordValid) {
      const success = await login(email, password);
      if (success) {
        // Navigation handled by AppNavigator based on AuthContext state
      } else {
        showToast('Login failed. Please check your credentials.', 'error');
      }
    }
  };

  return (
    <View style={globalStyles.container}>
      <Header title="User Login" showBackButton navigation={navigation} />
      <View style={styles.content}>
        <Text style={styles.title}>Welcome Back!</Text>
        <Input
          label="Email"
          placeholder="your@email.com"
          keyboardType="email-address"
          value={email}
          onChangeText={(text) => {
            setEmail(text);
            setEmailError('');
          }}
          error={emailError}
        />
        <Input
          label="Password"
          placeholder="Password"
          secureTextEntry
          showTogglePassword
          value={password}
          onChangeText={(text) => {
            setPassword(text);
            setPasswordError('');
          }}
          error={passwordError}
        />
        <Button
          title="Log In"
          onPress={handleLogin}
          loading={loading}
          style={styles.loginButton}
        />
        <Button
          title="Admin Login"
          onPress={() => navigation.navigate('AdminLogin')}
          type="secondary"
          style={styles.adminLoginButton}
        />
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  content: {
    flex: 1,
    padding: spacing.l,
    justifyContent: 'center',
  },
  title: {
    fontSize: fontSizes.h2,
    fontWeight: 'bold',
    color: colors.primary,
    textAlign: 'center',
    marginBottom: spacing.xl,
  },
  loginButton: {
    marginTop: spacing.xl,
  },
  adminLoginButton: {
    marginTop: spacing.m,
    backgroundColor: colors.border,
  },
});

export default LoginScreen;

```

```javascript
// src/screens/main/WardrobeScreen.js
import React, { useState, useEffect } from 'react';
import { View, Text, StyleSheet, ScrollView, RefreshControl, Dimensions, TouchableOpacity } from 'react-native';
import { useAuth } from '../../contexts/AuthContext';
import { useWardrobe } from '../../contexts/WardrobeContext';
import Header from '../../components/common/Header';
import LoadingIndicator from '../../components/common/LoadingIndicator';
import EmptyState from '../../components/common/EmptyState';
import ErrorMessage from '../../components/common/ErrorMessage';
import WardrobeItemCard from '../../components/wardrobe/WardrobeItemCard';
import CategoryFilter from '../../components/wardrobe/CategoryFilter';
import Button from '../../components/common/Button';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes, borderRadius } from '../../styles/theme';
import { responsiveGridCols } from '../../utils/layoutUtils';
import { pickImageFromGallery } from '../../utils/imageUtils'; // Assuming pickImageFromGallery is here
import { useToast } from '../../components/common/Toast';

const { width } = Dimensions.get('window');

const WardrobeScreen = ({ navigation }) => {
  const { user, isAccountActive, loading: authLoading } = useAuth();
  const { wardrobeItems, loadingWardrobe, fetchWardrobeItems, addItem } = useWardrobe();
  const { showToast } = useToast();

  const [selectedCategory, setSelectedCategory] = useState('All');
  const [refreshing, setRefreshing] = useState(false);
  const [error, setError] = useState(null);

  const availableCategories = ['All', ...new Set(wardrobeItems.map(item => item.category))];
  const filteredItems = selectedCategory === 'All'
    ? wardrobeItems
    : wardrobeItems.filter(item => item.category === selectedCategory);

  const onRefresh = async () => {
    setRefreshing(true);
    setError(null);
    try {
      await fetchWardrobeItems(user.id);
    } catch (err) {
      setError(err.message);
    } finally {
      setRefreshing(false);
    }
  };

  const handleAddItemFromGallery = async () => {
    if (!isAccountActive) {
      showToast('Your account is not active. Cannot add items.', 'error');
      return;
    }
    try {
      showToast('Opening gallery...', 'info');
      const imageUri = await pickImageFromGallery();
      if (imageUri) {
        const addedItem = await addItem(imageUri);
        if (addedItem) {
          // Optionally navigate to ItemDetail to allow immediate edit
          // navigation.navigate('ItemDetail', { item: addedItem, isNew: true });
        }
      } else {
        showToast('No image selected.', 'info');
      }
    } catch (err) {
      console.error('Gallery image error:', err);
      showToast('Failed to add photos from gallery. Please try again.', 'error');
    }
  };

  const handleOpenCameraButton = () => {
    if (!isAccountActive) {
      showToast('Your account is not active. Cannot add items.', 'error');
      return;
    }
    navigation.navigate('Camera');
  };

  if (authLoading || loadingWardrobe && wardrobeItems.length === 0) {
    return (
      <View style={globalStyles.container}>
        <Header title="My Wardrobe" />
        <LoadingIndicator fullScreen message="Loading wardrobe..." />
      </View>
    );
  }

  if (error) {
    return (
      <View style={globalStyles.container}>
        <Header title="My Wardrobe" />
        <ErrorMessage message={error} onRetry={onRefresh} />
      </View>
    );
  }

  if (wardrobeItems.length === 0 && !loadingWardrobe) {
    return (
      <View style={globalStyles.container}>
        <Header title="My Wardrobe" />
        <EmptyState
          message="Your wardrobe is empty! Tap the '+' button to start adding items."
          ctaText="Add First Item"
          onCtaPress={handleOpenCameraButton} // Direct to camera or a modal choice
          hintText="You can also tap the '+' button in the corner."
        />
        {/* Floating action button still visible */}
        <TouchableOpacity
          style={[styles.fab, { bottom: spacing.l }]}
          onPress={handleOpenCameraButton} // Defaults to camera
        >
          <Text style={styles.fabText}>+</Text>
        </TouchableOpacity>
      </View>
    );
  }

  return (
    <View style={globalStyles.container}>
      <Header
        title="My Wardrobe"
        rightIcon={
          <Text style={styles.headerRightText}>
            {user?.email ? user.email.split('@')[0] : 'User'}
          </Text>
        }
        onRightPress={() => navigation.navigate('Profile')} // Navigates to a dummy profile
      />
      <CategoryFilter
        categories={availableCategories}
        selectedCategory={selectedCategory}
        onSelectCategory={setSelectedCategory}
      />
      {wardrobeItems.length < 5 && ( // "Friendly Suggestion" if item count is low
        <Text style={styles.suggestionText}>
          Add more items for better outfit results.
        </Text>
      )}
      <ScrollView
        contentContainerStyle={styles.gridContainer}
        refreshControl={
          <RefreshControl refreshing={refreshing} onRefresh={onRefresh} colors={[colors.primary]} tintColor={colors.primary} />
        }
      >
        <View style={styles.grid}>
          {filteredItems.map((item) => (
            <WardrobeItemCard
              key={item.id}
              item={item}
              onPress={(selectedItem) => navigation.navigate('ItemDetail', { item: selectedItem })}
            />
          ))}
        </View>
      </ScrollView>
      <View style={styles.bottomBar}>
        <Button
          title="Generate Outfits"
          onPress={() => navigation.navigate('OutfitGenerator')}
          style={styles.bottomButton}
        />
        <TouchableOpacity
          style={styles.fab}
          onPress={handleOpenCameraButton}
        >
          <Text style={styles.fabText}>+</Text>
        </TouchableOpacity>
        <Button
          title="Add from Gallery"
          onPress={handleAddItemFromGallery}
          type="secondary"
          style={styles.bottomButton}
          textStyle={{color: colors.primary}}
        />
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  gridContainer: {
    padding: spacing.s,
  },
  grid: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'flex-start',
    marginHorizontal: -spacing.s, // Counteract card margin
  },
  suggestionText: {
    fontSize: fontSizes.body,
    color: colors.text,
    textAlign: 'center',
    marginVertical: spacing.m,
  },
  bottomBar: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingHorizontal: spacing.m,
    paddingBottom: spacing.m,
    borderTopWidth: 1,
    borderTopColor: colors.border,
    backgroundColor: colors.background,
  },
  bottomButton: {
    flex: 1,
    marginHorizontal: spacing.s,
  },
  fab: {
    backgroundColor: colors.primary,
    width: 60,
    height: 60,
    borderRadius: borderRadius.circle,
    justifyContent: 'center',
    alignItems: 'center',
    marginHorizontal: spacing.m,
    shadowColor: colors.primary,
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.3,
    shadowRadius: 5,
    elevation: 6,
  },
  fabText: {
    color: colors.secondary,
    fontSize: fontSizes.h1,
    fontWeight: 'bold',
    lineHeight: 55, // Center the '+' vertically
  },
  headerRightText: {
    fontSize: fontSizes.body,
    color: colors.primary,
  }
});

export default WardrobeScreen;

```

```javascript
// src/screens/main/ItemDetailScreen.js
import React, { useState, useEffect } from 'react';
import { View, Text, Image, StyleSheet, ScrollView, Alert, LayoutAnimation, Platform, UIManager } from 'react-native';
import Header from '../../components/common/Header';
import Input from '../../components/common/Input';
import Button from '../../components/common/Button';
import ConfirmationModal from '../../components/common/ConfirmationModal';
import { useWardrobe } from '../../contexts/WardrobeContext';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes, borderRadius } from '../../styles/theme';
import { useToast } from '../../components/common/Toast';
import { pickImageFromGallery } from '../../utils/imageUtils'; // Assuming this utility

if (Platform.OS === 'android' && UIManager.setLayoutAnimationEnabledExperimental) {
  UIManager.setLayoutAnimationEnabledExperimental(true);
}

const ItemDetailScreen = ({ route, navigation }) => {
  const { item: initialItem } = route.params;
  const { updateItem, deleteItem } = useWardrobe();
  const { showToast } = useToast();

  const [item, setItem] = useState(initialItem);
  const [editing, setEditing] = useState(false);
  const [imageUri, setImageUri] = useState(initialItem.imageUri);
  const [modalVisible, setModalVisible] = useState(false);
  const [isSaving, setIsSaving] = useState(false);
  const [isDeleting, setIsDeleting] = useState(false);

  useEffect(() => {
    LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut);
  }, [editing]);

  const handleSave = async () => {
    setIsSaving(true);
    try {
      const success = await updateItem(item.id, {
        name: item.name,
        category: item.category,
        imageUri: imageUri,
      });
      if (success) {
        setEditing(false);
        showToast('Item updated successfully!', 'success');
      }
    } catch (error) {
      showToast('Failed to save item details.', 'error');
    } finally {
      setIsSaving(false);
    }
  };

  const handleDelete = async () => {
    setModalVisible(false);
    setIsDeleting(true);
    try {
      const success = await deleteItem(item.id);
      if (success) {
        navigation.goBack();
        showToast('Item deleted successfully!', 'info');
      }
    } catch (error) {
      showToast('Failed to delete item.', 'error');
    } finally {
      setIsDeleting(false);
    }
  };

  const handleImageChange = async () => {
    try {
      const newImageUri = await pickImageFromGallery();
      if (newImageUri) {
        setImageUri(newImageUri);
        setItem(prev => ({ ...prev, imageUri: newImageUri }));
        showToast('Image updated. Remember to save!', 'info');
      }
    } catch (error) {
      showToast('Failed to pick new image.', 'error');
    }
  };

  return (
    <View style={globalStyles.container}>
      <Header
        title={item.name || 'Item Details'}
        showBackButton
        navigation={navigation}
        rightIcon={editing ? null : <Text style={styles.editButtonText}>Edit</Text>}
        onRightPress={() => setEditing(true)}
      />
      <ScrollView contentContainerStyle={styles.scrollContent}>
        <TouchableOpacity onPress={editing ? handleImageChange : null} disabled={!editing}>
          <Image
            source={imageUri ? { uri: imageUri } : require('../../assets/images/placeholder_item.png')}
            style={styles.itemImage}
          />
          {editing && <Text style={styles.changeImageText}>Tap to change image</Text>}
        </TouchableOpacity>

        <View style={styles.infoContainer}>
          <Input
            label="Name"
            value={item.name}
            onChangeText={(text) => setItem(prev => ({ ...prev, name: text }))}
            editable={editing}
            style={styles.inputField}
          />
          <Input
            label="Category"
            value={item.category}
            onChangeText={(text) => setItem(prev => ({ ...prev, category: text }))}
            editable={editing}
            style={styles.inputField}
          />
          <Text style={styles.dateAdded}>Added: {new Date(item.addedAt).toLocaleDateString()}</Text>
        </View>

        {editing && (
          <View style={styles.buttonContainer}>
            <Button
              title="Save Changes"
              onPress={handleSave}
              loading={isSaving}
              style={styles.saveButton}
            />
            <Button
              title="Cancel"
              onPress={() => {
                setItem(initialItem); // Revert changes
                setImageUri(initialItem.imageUri);
                setEditing(false);
              }}
              type="secondary"
              style={styles.cancelButton}
            />
            <Button
              title="Delete Item"
              onPress={() => setModalVisible(true)}
              style={styles.deleteButton}
            />
          </View>
        )}
      </ScrollView>

      <ConfirmationModal
        isVisible={modalVisible}
        title="Delete Item"
        message={`Are you sure you want to delete "${item.name || item.category}"? This action cannot be undone.`}
        onConfirm={handleDelete}
        onCancel={() => setModalVisible(false)}
        confirmText="Delete"
        confirmButtonStyle={{ backgroundColor: colors.error }}
        cancelButtonStyle={{ backgroundColor: colors.border }}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  scrollContent: {
    padding: spacing.m,
    alignItems: 'center',
  },
  itemImage: {
    width: '100%',
    height: 300,
    borderRadius: borderRadius.l,
    resizeMode: 'cover',
    marginBottom: spacing.m,
    backgroundColor: colors.border,
  },
  changeImageText: {
    position: 'absolute',
    bottom: spacing.s,
    alignSelf: 'center',
    color: colors.secondary,
    backgroundColor: 'rgba(0,0,0,0.5)',
    paddingHorizontal: spacing.m,
    paddingVertical: spacing.s,
    borderRadius: borderRadius.s,
  },
  infoContainer: {
    width: '100%',
    padding: spacing.s,
    marginBottom: spacing.l,
  },
  inputField: {
    marginBottom: spacing.m,
  },
  dateAdded: {
    fontSize: fontSizes.small,
    color: colors.text,
    textAlign: 'right',
    marginTop: spacing.s,
  },
  buttonContainer: {
    width: '100%',
    marginTop: spacing.m,
  },
  saveButton: {
    marginBottom: spacing.s,
  },
  cancelButton: {
    marginBottom: spacing.s,
  },
  deleteButton: {
    backgroundColor: colors.error,
  },
  editButtonText: {
    color: colors.primary,
    fontSize: fontSizes.body,
    fontWeight: '500',
    paddingHorizontal: spacing.s,
  },
});

export default ItemDetailScreen;

```

```javascript
// src/screens/main/CameraScreen.js
import React, { useState, useRef, useEffect } from 'react';
import { View, Text, StyleSheet, TouchableOpacity, Image, Modal, Dimensions } from 'react-native';
import { RNCamera } from 'react-native-camera'; // using RNCamera for camera functionality
import ImageCropPicker from 'react-native-image-crop-picker'; // For post-capture editing
import Header from '../../components/common/Header';
import Button from '../../components/common/Button';
import Input from '../../components/common/Input';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes, borderRadius } from '../../styles/theme';
import { useToast } from '../../components/common/Toast';
import { useWardrobe } from '../../contexts/WardrobeContext';

const { width, height } = Dimensions.get('window');

const CameraScreen = ({ navigation }) => {
  const cameraRef = useRef(null);
  const [cameraType, setCameraType] = useState(RNCamera.Constants.Type.back);
  const [flashMode, setFlashMode] = useState(RNCamera.Constants.FlashMode.off);
  const [isCapturing, setIsCapturing] = useState(false);
  const [capturedImageUri, setCapturedImageUri] = useState(null);
  const [modalVisible, setModalVisible] = useState(false);
  const [itemName, setItemName] = useState('');
  const [itemCategory, setItemCategory] = useState('Uncategorized');
  const [isSaving, setIsSaving] = useState(false);

  const { showToast } = useToast();
  const { addItem } = useWardrobe();

  useEffect(() => {
    // Cleanup if component unmounts with modal open
    return () => {
      if (capturedImageUri) {
        ImageCropPicker.cleanSingle(capturedImageUri); // Clean up temp image
      }
    };
  }, [capturedImageUri]);

  const toggleCameraType = () => {
    setCameraType(
      cameraType === RNCamera.Constants.Type.back
        ? RNCamera.Constants.Type.front
        : RNCamera.Constants.Type.back
    );
  };

  const toggleFlashMode = () => {
    setFlashMode(
      flashMode === RNCamera.Constants.FlashMode.off
        ? RNCamera.Constants.FlashMode.on
        : RNCamera.Constants.FlashMode.off
    );
  };

  const takePicture = async () => {
    if (cameraRef.current && !isCapturing) {
      setIsCapturing(true);
      try {
        const options = { quality: 0.8, base64: false, doNotSave: true };
        const data = await cameraRef.current.takePictureAsync(options);
        
        // Post-capture edit (crop)
        const croppedImage = await ImageCropPicker.openCropper({
          path: data.uri,
          mediaType: 'photo',
          width: 800,
          height: 800,
          cropperCircleOverlay: false,
          compressImageQuality: 0.8,
          freeStyleCropEnabled: true,
          cropperToolbarTitle: 'Crop Item Photo',
        });

        if (croppedImage && croppedImage.path) {
          setCapturedImageUri(croppedImage.path);
          // Mock AI auto-assignment (can be done here or in addItem)
          // For now, prompt user to edit
          setItemName(''); // Clear previous name
          setItemCategory('Uncategorized'); // Default category
          setModalVisible(true);
        } else {
          showToast('Image capture cancelled or crop failed.', 'error');
        }
      } catch (error) {
        console.error('Failed to take picture:', error);
        showToast('Failed to capture photo. Please try again.', 'error');
      } finally {
        setIsCapturing(false);
      }
    }
  };

  const handleSaveItem = async () => {
    if (!capturedImageUri) {
      showToast('No image to save.', 'error');
      return;
    }
    setIsSaving(true);
    try {
      const addedItem = await addItem(capturedImageUri, itemCategory, itemName);
      if (addedItem) {
        setModalVisible(false);
        setCapturedImageUri(null);
        navigation.goBack(); // Return to wardrobe screen
      }
    } catch (error) {
      showToast('Error saving item.', 'error');
    } finally {
      setIsSaving(false);
    }
  };

  const handleCancelModal = () => {
    setModalVisible(false);
    if (capturedImageUri) {
      ImageCropPicker.cleanSingle(capturedImageUri); // Clean up temp image
      setCapturedImageUri(null);
    }
  };

  return (
    <View style={globalStyles.container}>
      <Header title="Add Item" showBackButton navigation={navigation} />
      <RNCamera
        ref={cameraRef}
        style={styles.preview}
        type={cameraType}
        flashMode={flashMode}
        androidCameraPermissionOptions={{
          title: 'Permission to use camera',
          message: 'We need your permission to use your camera',
          buttonPositive: 'Ok',
          buttonNegative: 'Cancel',
        }}
        androidRecordAudioPermissionOptions={{
          title: 'Permission to use audio recording',
          message: 'We need your permission to use your audio',
          buttonPositive: 'Ok',
          buttonNegative: 'Cancel',
        }}
        captureAudio={false}
      >
        <View style={styles.cameraControls}>
          <TouchableOpacity onPress={toggleFlashMode} style={styles.controlButton}>
            <Text style={styles.controlText}>⚡</Text>
          </TouchableOpacity>
          <TouchableOpacity onPress={takePicture} style={styles.captureButton}>
            {isCapturing ? <Text style={styles.captureText}>...</Text> : <Text style={styles.captureText}></Text>}
          </TouchableOpacity>
          <TouchableOpacity onPress={toggleCameraType} style={styles.controlButton}>
            <Text style={styles.controlText}>🔄</Text>
          </TouchableOpacity>
        </View>
      </RNCamera>

      <Modal
        animationType="slide"
        transparent={true}
        visible={modalVisible}
        onRequestClose={handleCancelModal}
      >
        <View style={styles.modalOverlay}>
          <View style={styles.modalContent}>
            <Text style={styles.modalTitle}>Confirm & Edit Item</Text>
            {capturedImageUri && (
              <Image source={{ uri: capturedImageUri }} style={styles.capturedImagePreview} />
            )}
            <Input
              label="Item Name"
              placeholder="e.g., Blue T-shirt"
              value={itemName}
              onChangeText={setItemName}
              style={styles.modalInput}
            />
            <Input
              label="Category (AI Suggested)"
              placeholder="e.g., Shirt, Pants, Shoes"
              value={itemCategory}
              onChangeText={setItemCategory}
              style={styles.modalInput}
            />
            <View style={styles.modalButtonContainer}>
              <Button
                title="Cancel"
                onPress={handleCancelModal}
                type="secondary"
                style={styles.modalButton}
              />
              <Button
                title="Save Item"
                onPress={handleSaveItem}
                loading={isSaving}
                style={styles.modalButton}
              />
            </View>
          </View>
        </View>
      </Modal>
    </View>
  );
};

const styles = StyleSheet.create({
  preview: {
    flex: 1,
    justifyContent: 'flex-end',
    alignItems: 'center',
  },
  cameraControls: {
    flexDirection: 'row',
    backgroundColor: 'rgba(0,0,0,0.6)',
    width: '100%',
    justifyContent: 'space-around',
    alignItems: 'center',
    paddingVertical: spacing.m,
  },
  captureButton: {
    width: 70,
    height: 70,
    borderRadius: 35,
    backgroundColor: colors.secondary,
    borderWidth: 5,
    borderColor: colors.primary,
    justifyContent: 'center',
    alignItems: 'center',
  },
  captureText: {
    color: colors.primary,
    fontSize: fontSizes.h1,
    fontWeight: 'bold',
  },
  controlButton: {
    padding: spacing.m,
  },
  controlText: {
    color: colors.secondary,
    fontSize: fontSizes.h3,
  },
  modalOverlay: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: 'rgba(0,0,0,0.5)',
  },
  modalContent: {
    backgroundColor: colors.background,
    borderRadius: borderRadius.l,
    padding: spacing.l,
    width: '90%',
    alignItems: 'center',
    maxHeight: height * 0.8,
  },
  modalTitle: {
    fontSize: fontSizes.h3,
    fontWeight: 'bold',
    color: colors.primary,
    marginBottom: spacing.m,
  },
  capturedImagePreview: {
    width: '100%',
    height: 200,
    borderRadius: borderRadius.m,
    marginBottom: spacing.l,
    resizeMode: 'cover',
    backgroundColor: colors.border,
  },
  modalInput: {
    width: '100%',
    marginBottom: spacing.m,
  },
  modalButtonContainer: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    width: '100%',
    marginTop: spacing.m,
  },
  modalButton: {
    flex: 1,
    marginHorizontal: spacing.s,
  },
});

export default CameraScreen;

```

```javascript
// src/screens/main/OutfitGeneratorScreen.js
import React, { useState, useEffect } from 'react';
import { View, Text, StyleSheet, ScrollView, Dimensions, RefreshControl } from 'react-native';
import Header from '../../components/common/Header';
import LoadingIndicator from '../../components/common/LoadingIndicator';
import EmptyState from '../../components/common/EmptyState';
import ErrorMessage from '../../components/common/ErrorMessage';
import OutfitCard from '../../components/outfit/OutfitCard';
import Button from '../../components/common/Button';
import { useWardrobe } from '../../contexts/WardrobeContext';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes } from '../../styles/theme';
import { useToast } from '../../components/common/Toast';

const OutfitGeneratorScreen = ({ navigation }) => {
  const { wardrobeItems, outfitSuggestions, loadingOutfits, generateOutfits } = useWardrobe();
  const { showToast } = useToast();

  const [error, setError] = useState(null);
  const [refreshing, setRefreshing] = useState(false);
  const [savedOutfits, setSavedOutfits] = useState([]); // In a real app, this would be global state/persisted

  const handleGenerateNewOutfits = async () => {
    setError(null);
    setRefreshing(true); // Use refreshing for initial load too
    try {
      await generateOutfits();
    } catch (err) {
      setError(err.message);
    } finally {
      setRefreshing(false);
    }
  };

  const handleSaveOutfit = (outfit) => {
    setSavedOutfits(prev => [...prev, outfit]);
    showToast('Outfit saved!', 'success');
  };

  const handleRegenerateSpecificOutfit = async (outfitId) => {
    // For simplicity, this will regenerate ALL outfits,
    // in a real app, it would re-generate suggestions for a specific style slot.
    showToast('Regenerating new outfit suggestions...', 'info');
    await handleGenerateNewOutfits();
  };

  useEffect(() => {
    // Automatically generate outfits on first visit if not already done
    if (!loadingOutfits && wardrobeItems.length > 0 && outfitSuggestions.length === 0) {
      handleGenerateNewOutfits();
    }
  }, [wardrobeItems, loadingOutfits]);


  if (loadingOutfits && outfitSuggestions.length === 0) {
    return (
      <View style={globalStyles.container}>
        <Header title="AI Outfits" showBackButton navigation={navigation} />
        <LoadingIndicator fullScreen message="Generating stylish outfits..." />
      </View>
    );
  }

  if (error) {
    return (
      <View style={globalStyles.container}>
        <Header title="AI Outfits" showBackButton navigation={navigation} />
        <ErrorMessage message={error} onRetry={handleGenerateNewOutfits} />
      </View>
    );
  }

  if (wardrobeItems.length < 3) {
    return (
      <View style={globalStyles.container}>
        <Header title="AI Outfits" showBackButton navigation={navigation} />
        <EmptyState
          message="Add more items to unlock outfit suggestions!"
          ctaText="Go to Wardrobe"
          onCtaPress={() => navigation.navigate('Wardrobe')}
        />
      </View>
    );
  }

  if (outfitSuggestions.length === 0 && !loadingOutfits) {
    return (
      <View style={globalStyles.container}>
        <Header title="AI Outfits" showBackButton navigation={navigation} />
        <EmptyState
          message="No outfit suggestions yet. Try generating some!"
          ctaText="Generate Outfits"
          onCtaPress={handleGenerateNewOutfits}
        />
      </View>
    );
  }

  return (
    <View style={globalStyles.container}>
      <Header title="AI Outfits" showBackButton navigation={navigation} />
      <ScrollView
        contentContainerStyle={styles.scrollContent}
        refreshControl={
          <RefreshControl refreshing={refreshing} onRefresh={handleGenerateNewOutfits} colors={[colors.primary]} tintColor={colors.primary} />
        }
      >
        {outfitSuggestions.map((outfit) => (
          <OutfitCard
            key={outfit.id}
            outfit={outfit}
            onSave={handleSaveOutfit}
            onRegenerate={handleRegenerateSpecificOutfit}
          />
        ))}
        <Text style={styles.noteText}>Suggestions only (not forced).</Text>
        <Button
          title="Generate New Outfits"
          onPress={handleGenerateNewOutfits}
          loading={loadingOutfits}
          style={styles.generateButton}
        />
      </ScrollView>
    </View>
  );
};

const styles = StyleSheet.create({
  scrollContent: {
    padding: spacing.m,
    paddingBottom: spacing.xl * 2, // Extra space for FAB/bottom button
  },
  noteText: {
    fontSize: fontSizes.small,
    color: colors.text,
    textAlign: 'center',
    marginVertical: spacing.m,
  },
  generateButton: {
    marginTop: spacing.m,
    marginBottom: spacing.xl,
  },
});

export default OutfitGeneratorScreen;

```

```javascript
// src/screens/main/ProfileScreen.js
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import Header from '../../components/common/Header';
import Button from '../../components/common/Button';
import { useAuth } from '../../contexts/AuthContext';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes } from '../../styles/theme';

const ProfileScreen = ({ navigation }) => {
  const { user, accountStatus, logout } = useAuth();

  return (
    <View style={globalStyles.container}>
      <Header title="My Profile" showBackButton navigation={navigation} />
      <View style={styles.content}>
        <Text style={styles.label}>Email:</Text>
        <Text style={styles.value}>{user?.email || 'N/A'}</Text>

        <Text style={styles.label}>Account Status:</Text>
        <Text style={[styles.value, styles[accountStatus?.toLowerCase()]]}>
          {accountStatus || 'N/A'}
        </Text>

        {user?.subscriptionExpirationDate && (
          <>
            <Text style={styles.label}>Subscription Expires:</Text>
            <Text style={styles.value}>
              {new Date(user.subscriptionExpirationDate).toLocaleDateString()}
            </Text>
          </>
        )}

        <Button
          title="Log Out"
          onPress={logout}
          style={styles.logoutButton}
        />
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  content: {
    flex: 1,
    padding: spacing.l,
    justifyContent: 'center',
  },
  label: {
    fontSize: fontSizes.body,
    fontWeight: 'bold',
    color: colors.primary,
    marginTop: spacing.m,
  },
  value: {
    fontSize: fontSizes.h3,
    color: colors.text,
    marginBottom: spacing.s,
  },
  active: {
    color: colors.success,
  },
  pending: {
    color: colors.warning,
  },
  expired: {
    color: colors.error,
  },
  rejected: {
    color: colors.error,
  },
  disabled: {
    color: colors.info,
  },
  logoutButton: {
    marginTop: spacing.xl * 2,
    backgroundColor: colors.error,
  },
});

export default ProfileScreen;

```

```javascript
// src/screens/admin/AdminLoginScreen.js
import React, { useState } from 'react';
import { View, Text, StyleSheet, Image } from 'react-native';
import Header from '../../components/common/Header';
import Input from '../../components/common/Input';
import Button from '../../components/common/Button';
import { useAdmin } from '../../contexts/AdminContext';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes } from '../../styles/theme';
import { validateEmail, validatePassword } from '../../utils/validationUtils';
import { useToast } from '../../components/common/Toast';

const AdminLoginScreen = ({ navigation }) => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [emailError, setEmailError] = useState('');
  const [passwordError, setPasswordError] = useState('');
  const { adminLogin, adminLoading } = useAdmin();
  const { showToast } = useToast();

  const handleAdminLogin = async () => {
    setEmailError('');
    setPasswordError('');

    const emailValid = validateEmail(email);
    const passwordValid = validatePassword(password);

    if (!emailValid) {
      setEmailError('Please enter a valid email address.');
    }
    if (!passwordValid) {
      setPasswordError('Password cannot be empty.');
    }

    if (emailValid && passwordValid) {
      const success = await adminLogin(email, password);
      if (success) {
        // Navigation handled by AppNavigator based on AdminContext state
      } else {
        showToast('Invalid admin credentials. Please try again.', 'error');
      }
    }
  };

  return (
    <View style={globalStyles.container}>
      <Header title="Admin Login" showBackButton navigation={navigation} />
      <View style={styles.content}>
        <Image source={require('../../assets/images/logo.png')} style={styles.logo} />
        <Text style={styles.appTitle}>Simple Style Admin</Text>
        <Text style={styles.title}>Admin Login</Text>
        <Text style={styles.description}>Access the user management dashboard.</Text>

        <Input
          label="Email Address"
          placeholder="admin@simplestyle.com"
          keyboardType="email-address"
          value={email}
          onChangeText={(text) => {
            setEmail(text);
            setEmailError('');
          }}
          error={emailError}
        />
        <Input
          label="Password"
          placeholder="Password"
          secureTextEntry
          showTogglePassword
          value={password}
          onChangeText={(text) => {
            setPassword(text);
            setPasswordError('');
          }}
          error={passwordError}
        />
        <Button
          title="Log In"
          onPress={handleAdminLogin}
          loading={adminLoading}
          style={styles.loginButton}
        />
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  content: {
    flex: 1,
    padding: spacing.l,
    justifyContent: 'center',
  },
  logo: {
    width: 80,
    height: 80,
    resizeMode: 'contain',
    alignSelf: 'center',
    marginBottom: spacing.s,
  },
  appTitle: {
    fontSize: fontSizes.h1,
    fontWeight: 'bold',
    color: colors.primary,
    textAlign: 'center',
    marginBottom: spacing.m,
  },
  title: {
    fontSize: fontSizes.h2,
    fontWeight: 'bold',
    color: colors.primary,
    textAlign: 'center',
    marginBottom: spacing.s,
  },
  description: {
    fontSize: fontSizes.body,
    color: colors.text,
    textAlign: 'center',
    marginBottom: spacing.xl,
  },
  loginButton: {
    marginTop: spacing.xl,
  },
});

export default AdminLoginScreen;

```

```javascript
// src/screens/admin/AdminDashboardScreen.js
import React, { useEffect, useState } from 'react';
import { View, Text, StyleSheet, RefreshControl, ScrollView } from 'react-native';
import Header from '../../components/common/Header';
import Button from '../../components/common/Button';
import AdminUserTable from '../../components/admin/AdminUserTable';
import LoadingIndicator from '../../components/common/LoadingIndicator';
import EmptyState from '../../components/common/EmptyState';
import ErrorMessage from '../../components/common/ErrorMessage';
import { useAdmin } from '../../contexts/AdminContext';
import { globalStyles } from '../../styles/globalStyles';
import { colors, spacing, fontSizes } from '../../styles/theme';

const AdminDashboardScreen = ({ navigation }) => {
  const {
    users,
    adminLoading,
    adminActionLoading,
    fetchUsers,
    adminLogout,
    performUserAction,
  } = useAdmin();
  const [error, setError] = useState(null);
  const [refreshing, setRefreshing] = useState(false);

  useEffect(() => {
    onRefresh(); // Initial fetch
  }, []);

  const onRefresh = async () => {
    setRefreshing(true);
    setError(null);
    try {
      await fetchUsers();
    } catch (err) {
      setError(err.message);
    } finally {
      setRefreshing(false);
    }
  };

  const handleLogout = async () => {
    await adminLogout();
    // Navigation handled by AppNavigator
  };

  const handleAdminAction = async (userId, action, payload) => {
    const success = await performUserAction(userId, action, payload);
    if (!success) {
      // Error toast already handled in context
    }
  };

  if (adminLoading && users.length === 0) {
    return (
      <View style={globalStyles.container}>
        <Header title="Admin Dashboard" />
        <LoadingIndicator fullScreen message="Loading user data..." />
      </View>
    );
  }

  if (error) {
    return (
      <View style={globalStyles.container}>
        <Header title="Admin Dashboard" />
        <ErrorMessage message={error} onRetry={onRefresh} />
      </View>
    );
  }

  if (users.length === 0 && !adminLoading) {
    return (
      <View style={globalStyles.container}>
        <Header title="Admin Dashboard" rightIcon={<Text style={styles.logoutText}>Logout</Text>} onRightPress={handleLogout} />
        <EmptyState message="No users registered yet." />
      </View>
    );
  }

  return (
    <View style={globalStyles.container}>
      <Header
        title="Admin Dashboard"
        rightIcon={<Text style={styles.logoutText}>Logout</Text>}
        onRightPress={handleLogout}
      />
      <ScrollView
        style={styles.content}
        refreshControl={
          <RefreshControl refreshing={refreshing} onRefresh={onRefresh} colors={[colors.primary]} tintColor={colors.primary} />
        }
      >
        <AdminUserTable users={users} onAction={handleAdminAction} adminLoading={adminActionLoading} />
      </ScrollView>
    </View>
  );
};

const styles = StyleSheet.create({
  content: {
    flex: 1,
    padding: spacing.s,
  },
  logoutText: {
    color: colors.primary,
    fontSize: fontSizes.body,
    fontWeight: '500',
  },
});

export default AdminDashboardScreen;

```

```javascript
// src/screens/shared/SplashScreen.js
import React from 'react';
import { View, Text, StyleSheet, Image, ActivityIndicator } from 'react-native';
import { colors, spacing, fontSizes } from '../../styles/theme';
import { globalStyles } from '../../styles/globalStyles';

const SplashScreen = () => {
  return (
    <View style={styles.container}>
      <Image source={require('../../assets/images/logo.png')} style={styles.logo} />
      <Text style={styles.title}>Simple Style</Text>
      <ActivityIndicator size="large" color={colors.primary} style={styles.indicator} />
      <Text style={styles.loadingText}>Loading...</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: colors.background,
  },
  logo: {
    width: 120,
    height: 120,
    resizeMode: 'contain',
    marginBottom: spacing.l,
  },
  title: {
    fontSize: fontSizes.h1,
    fontWeight: 'bold',
    color: colors.primary,
    marginBottom: spacing.xl,
  },
  indicator: {
    marginBottom: spacing.m,
  },
  loadingText: {
    fontSize: fontSizes.body,
    color: colors.text,
  },
});

export default SplashScreen;

```

```javascript
// src/services/api.js
import AsyncStorage from '@react-native-async-storage/async-storage';
import uuid from 'react-native-uuid';
import { addMonths } from '../utils/dateUtils'; // Assuming dateUtils is defined

// --- Mock Data Store ---
let mockUsers = [
  {
    id: 'user123',
    email: 'test@example.com',
    password: 'password123',
    accountStatus: 'Active',
    paymentMethod: 'Credit Card',
    paymentEmail: 'payment@example.com',
    subscriptionExpirationDate: addMonths(new Date(), 3).toISOString(), // Active for 3 months
  },
  {
    id: 'user456',
    email: 'pending@example.com',
    password: 'password456',
    accountStatus: 'Pending',
    paymentMethod: 'PayPal',
    paymentEmail: 'pending_pay@example.com',
    subscriptionExpirationDate: null,
  },
  {
    id: 'user789',
    email: 'expired@example.com',
    password: 'password789',
    accountStatus: 'Expired', // Should be handled by AuthContext on load if date is past
    paymentMethod: 'Stripe',
    paymentEmail: 'expired_pay@example.com',
    subscriptionExpirationDate: new Date(new Date().setMonth(new Date().getMonth() - 1)).toISOString(), // Expired last month
  },
  {
    id: 'user000',
    email: 'disabled@example.com',
    password: 'password000',
    accountStatus: 'Disabled',
    paymentMethod: 'Credit Card',
    paymentEmail: 'disabled_pay@example.com',
    subscriptionExpirationDate: addMonths(new Date(), 2).toISOString(),
  },
];

let mockWardrobeItems = [
  {
    id: uuid.v4(),
    userId: 'user123',
    imageUri: 'https://via.placeholder.com/150/0000FF/FFFFFF?text=Blue+Shirt',
    category: 'Shirt',
    name: 'Blue T-shirt',
    addedAt: new Date().toISOString(),
  },
  {
    id: uuid.v4(),
    userId: 'user123',
    imageUri: 'https://via.placeholder.com/150/000000/FFFFFF?text=Black+Pants',
    category: 'Pants',
    name: 'Black Jeans',
    addedAt: new Date().toISOString(),
  },
  {
    id: uuid.v4(),
    userId: 'user123',
    imageUri: 'https://via.placeholder.com/150/FF0000/FFFFFF?text=Red+Sneakers',
    category: 'Shoes',
    name: 'Red Sneakers',
    addedAt: new Date().toISOString(),
  },
  {
    id: uuid.v4(),
    userId: 'user123',
    imageUri: 'https://via.placeholder.com/150/FFFFFF/000000?text=White+Dress',
    category: 'Dress',
    name: 'White Summer Dress',
    addedAt: new Date().toISOString(),
  },
  {
    id: uuid.v4(),
    userId: 'user123',
    imageUri: 'https://via.placeholder.com/150/808080/FFFFFF?text=Grey+Jacket',
    category: 'Jacket',
    name: 'Grey Denim Jacket',
    addedAt: new Date().toISOString(),
  },
];


// Simulate network delay
const delay = (ms) => new Promise((res) => setTimeout(res, ms));

export const api = {
  // --- Auth & User Management ---
  async login(email, password) {
    await delay(1000);
    const user = mockUsers.find((u) => u.email === email && u.password === password);
    if (!user) {
      throw new Error('Invalid email or password');
    }
    // Return a copy to avoid direct modification of store
    return { ...user };
  },

  async register(email, password) {
    await delay(1000);
    if (mockUsers.some((u) => u.email === email)) {
      throw new Error('User with this email already exists');
    }
    const newUser = {
      id: uuid.v4(),
      email,
      password, // In real app, hash this!
      accountStatus: 'Pending',
      paymentMethod: null,
      paymentEmail: null,
      subscriptionExpirationDate: null,
    };
    mockUsers.push(newUser);
    return { ...newUser };
  },

  async getUserById(userId) {
    await delay(500);
    const user = mockUsers.find(u => u.id === userId);
    return user ? { ...user } : null;
  },

  async getAllUsers() {
    await delay(1000);
    // Return without passwords for security
    return mockUsers.map(({ password, ...user }) => user);
  },

  async updateUser(userId, updates) {
    await delay(1000);
    const index = mockUsers.findIndex((u) => u.id === userId);
    if (index === -1) {
      throw new Error('User not found');
    }
    mockUsers[index] = { ...mockUsers[index], ...updates };
    // console.log(`User ${userId} updated. New status: ${mockUsers[index].accountStatus}`);
    return { ...mockUsers[index] }; // Return updated user
  },

  // --- Wardrobe Management ---
  async getWardrobeItems(userId) {
    await delay(800);
    return mockWardrobeItems.filter((item) => item.userId === userId);
  },

  async addWardrobeItem(item) {
    await delay(1200);
    mockWardrobeItems.push(item);
    return { ...item };
  },

  async updateWardrobeItem(userId, itemId, updates) {
    await delay(800);
    const index = mockWardrobeItems.findIndex((item) => item.id === itemId && item.userId === userId);
    if (index === -1) {
      throw new Error('Item not found or does not belong to user');
    }
    mockWardrobeItems[index] = { ...mockWardrobeItems[index], ...updates };
    return { ...mockWardrobeItems[index] };
  },

  async deleteWardrobeItem(userId, itemId) {
    await delay(500);
    const initialLength = mockWardrobeItems.length;
    mockWardrobeItems = mockWardrobeItems.filter((item) => !(item.id === itemId && item.userId === userId));
    if (mockWardrobeItems.length === initialLength) {
      throw new Error('Item not found or does not belong to user');
    }
    return true;
  },

  // --- AI Functions ---
  async getAICategory(imageUri) {
    await delay(1500);
    // Mock AI logic: parse imageUri for hints or return random
    const categories = ['Shirt', 'Pants', 'Dress', 'Shoes', 'Jacket', 'Accessory', 'Skirt'];
    const randomCategory = categories[Math.floor(Math.random() * categories.length)];

    if (imageUri.toLowerCase().includes('shirt')) return 'Shirt';
    if (imageUri.toLowerCase().includes('pant') || imageUri.toLowerCase().includes('jeans')) return 'Pants';
    if (imageUri.toLowerCase().includes('dress')) return 'Dress';
    if (imageUri.toLowerCase().includes('shoe') || imageUri.toLowerCase().includes('sneaker')) return 'Shoes';
    if (imageUri.toLowerCase().includes('jacket')) return 'Jacket';

    return randomCategory;
  },

  async generateOutfits(userId, wardrobeItems) {
    await delay(2000);
    if (wardrobeItems.length < 3) {
      return []; // Not enough items
    }

    const outfits = [];
    const availableCategories = [...new Set(wardrobeItems.map(item => item.category))];

    const pickRandomItem = (category, excludeIds = []) => {
      const filtered = wardrobeItems.filter(item => item.category === category && !excludeIds.includes(item.id));
      if (filtered.length === 0) return null;
      return filtered[Math.floor(Math.random() * filtered.length)];
    };

    // Generate a few random outfit combinations
    for (let i = 0; i < 3; i++) {
      let outfitItems = [];
      let usedItemIds = [];

      const shirt = pickRandomItem('Shirt');
      if (shirt) {
        outfitItems.push(shirt);
        usedItemIds.push(shirt.id);
      }

      const pants = pickRandomItem('Pants', usedItemIds);
      if (pants) {
        outfitItems.push(pants);
        usedItemIds.push(pants.id);
      }

      const shoes = pickRandomItem('Shoes', usedItemIds);
      if (shoes) {
        outfitItems.push(shoes);
        usedItemIds.push(shoes.id);
      }

      // Add an optional accessory or jacket if available
      const jacket = pickRandomItem('Jacket', usedItemIds);
      if (jacket && Math.random() > 0.5) { // 50% chance
        outfitItems.push(jacket);
        usedItemIds.push(jacket.id);
      }

      if (outfitItems.length >= 2) { // At least 2 items for a valid outfit
        outfits.push({
          id: uuid.v4(),
          title: `Casual Look #${i + 1}`,
          items: outfitItems,
        });
      }
    }

    // Add a simple uniform-like suggestion if possible (e.g., all same color)
    const blackItems = wardrobeItems.filter(item => item.name?.toLowerCase().includes('black') || item.category === 'Black');
    if (blackItems.length >= 2) {
      outfits.push({
        id: uuid.v4(),
        title: 'All Black Uniform',
        items: blackItems.slice(0, 3), // Pick up to 3 black items
      });
    }

    return outfits;
  },
};

```

```javascript
// src/services/authService.js
// This file is less critical now as AuthContext directly handles login via api.js
// But it could encapsulate more complex auth logic if needed (e.g., token refresh)

// For now, it's just a placeholder as its functionality is absorbed by AuthContext and api.js
export const authService = {
  // Login function, might delegate to api.js
  // login: async (email, password) => { /* ... */ },
  // Register function
  // register: async (email, password) => { /* ... */ },
  // Get current user details
  // getCurrentUser: async () => { /* ... */ },
};

```

```javascript
// src/styles/theme.js
export const colors = {
  primary: '#000000', // Black
  secondary: '#FFFFFF', // White
  background: '#FFFFFF', // Main app background
  text: '#000000', // Default text color
  border: '#E0E0E0', // Light grey for borders, secondary buttons
  success: '#4CAF50', // Green
  error: '#F44336', // Red
  warning: '#FFC107', // Amber/Yellow
  info: '#2196F3', // Blue
};

export const spacing = {
  xs: 4,
  s: 8,
  m: 16,
  l: 24,
  xl: 32,
  xxl: 40,
};

export const fontSizes = {
  h1: 32,
  h2: 24,
  h3: 20,
  body: 16,
  small: 12,
  xs: 10,
};

export const borderRadius = {
  s: 8,
  m: 12,
  l: 20,
  circle: 999, // For perfectly round elements
};

export const shadows = {
  soft: {
    shadowColor: colors.primary,
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  medium: {
    shadowColor: colors.primary,
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.2,
    shadowRadius: 6,
    elevation: 6,
  },
};

```

```javascript
// src/styles/globalStyles.js
import { StyleSheet } from 'react-native';
import { colors, spacing, fontSizes, borderRadius, shadows } from './theme';

export const globalStyles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.background,
  },

  // --- Typography ---
  title: {
    fontSize: fontSizes.h1,
    fontWeight: 'bold',
    color: colors.primary,
  },
  subtitle: {
    fontSize: fontSizes.h2,
    color: colors.text,
  },
  bodyText: {
    fontSize: fontSizes.body,
    color: colors.text,
  },
  smallText: {
    fontSize: fontSizes.small,
    color: colors.text,
  },
  errorText: {
    fontSize: fontSizes.small,
    color: colors.error,
    marginTop: spacing.xs,
  },

  // --- Buttons ---
  roundedButton: {
    backgroundColor: colors.primary,
    borderRadius: borderRadius.l,
    paddingVertical: spacing.m,
    paddingHorizontal: spacing.l,
    alignItems: 'center',
    justifyContent: 'center',
    ...shadows.soft,
  },
  roundedButtonSecondary: {
    backgroundColor: colors.secondary,
    borderWidth: 1,
    borderColor: colors.primary,
    ...shadows.soft,
  },
  roundedButtonDisabled: {
    backgroundColor: colors.border,
    borderColor: colors.border,
  },
  buttonText: {
    color: colors.secondary,
    fontSize: fontSizes.body,
    fontWeight: 'bold',
  },
  buttonTextSecondary: {
    color: colors.primary,
  },
  buttonTextDisabled: {
    color: colors.text,
  },

  // --- Cards ---
  roundedCard: {
    backgroundColor: colors.secondary,
    borderRadius: borderRadius.m,
    padding: spacing.m,
    ...shadows.soft,
  },

  // --- Headers ---
  headerContainer: {
    backgroundColor: colors.background,
    borderBottomWidth: 1,
    borderBottomColor: colors.border,
    ...shadows.soft, // Optional subtle shadow for header
  },
  headerContent: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'space-between',
    paddingHorizontal: spacing.m,
    paddingVertical: spacing.s,
    height: 60, // Consistent header height
  },
  headerTitle: {
    flex: 1,
    fontSize: fontSizes.h2,
    fontWeight: 'bold',
    color: colors.primary,
    textAlign: 'center',
  },

  // --- Inputs ---
  inputContainer: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: colors.secondary,
    borderWidth: 1,
    borderColor: colors.border,
    borderRadius: borderRadius.s,
    paddingHorizontal: spacing.s,
    height: 50,
  },
  inputText: {
    flex: 1,
    fontSize: fontSizes.body,
    color: colors.text,
    paddingVertical: 0, // Remove default padding
  },
  inputError: {
    borderColor: colors.error,
  },

  // --- Grid Layout (Generic) ---
  gridColumn: {
    flex: 1,
    marginHorizontal: spacing.xs, // Adjust based on responsiveGridCols setup
  },
});

```

```javascript
// src/utils/dateUtils.js
import moment from 'moment'; // Using moment.js for robust date handling

export const formatDate = (dateString, format = 'MM/DD/YYYY') => {
  if (!dateString) return '';
  return moment(dateString).format(format);
};

export const addMonths = (date, months) => {
  return moment(date).add(months, 'months').toDate();
};

export const isSubscriptionExpired = (expirationDateString) => {
  if (!expirationDateString) return true; // No expiration date means it's expired/not active
  const expirationDate = moment(expirationDateString);
  const now = moment();
  return expirationDate.isBefore(now);
};

export const getDaysRemaining = (expirationDateString) => {
  if (!expirationDateString) return 0;
  const expirationDate = moment(expirationDateString);
  const now = moment();
  return Math.max(0, expirationDate.diff(now, 'days'));
};

```

```javascript
// src/utils/validationUtils.js
export const validateEmail = (email) => {
  // Basic email regex for demonstration
  const re = /^(([^<>()[\]\\.,;:\s@"]+(\.[^<>()[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
  return re.test(String(email).toLowerCase());
};

export const validatePassword = (password) => {
  // Password must not be empty
  return password.trim().length > 0;
};

export const isValidPaymentInfo = (cardNumber, expiry, cvv) => {
  // Placeholder for real payment validation logic
  // In a real app, this would involve a payment gateway SDK.
  const isCardValid = cardNumber && cardNumber.length >= 13 && cardNumber.length <= 19;
  const isExpiryValid = expiry && expiry.match(/^(0[1-9]|1[0-2])\/?([0-9]{4}|[0-9]{2})$/);
  const isCvvValid = cvv && cvv.length >= 3 && cvv.length <= 4;
  return isCardValid && isExpiryValid && isCvvValid;
};

```

```javascript
// src/utils/imageUtils.js
import ImageCropPicker from 'react-native-image-crop-picker';
import { Platform } from 'react-native';

export const pickImageFromGallery = async () => {
  try {
    const image = await ImageCropPicker.openPicker({
      mediaType: 'photo',
      cropping: true,
      width: 800,
      height: 800,
      cropperCircleOverlay: false,
      compressImageQuality: 0.8,
      freeStyleCropEnabled: true,
    });

    if (image && image.path) {
      return image.path;
    }
    return null;
  } catch (error) {
    if (error.code === 'E_PICKER_CANCELLED') {
      console.log('Image picker cancelled');
    } else {
      console.error('Image picker error:', error);
      throw new Error('Failed to select image from gallery.');
    }
    return null;
  }
};

export const takePhoto = async () => {
  // This function would typically be implemented inside the CameraScreen
  // using RNCamera, but its logic is handled there.
  // This utility is mostly for `pickImageFromGallery` and `resizeImage`.
  console.warn("takePhoto utility not implemented directly here. Use CameraScreen.");
  return null;
};

export const resizeImage = async (imageUri, maxWidth, maxHeight, compressQuality = 0.8) => {
  // In a real scenario, ImageCropPicker.openCropper/openPicker can also resize/compress.
  // If more specific resizing is needed without cropping, a library like
  // 'react-native-image-resizer' would be used.
  // For this mock, we assume the initial pick/capture provides a suitable size.
  console.log(`Mock resizing image: ${imageUri} to max ${maxWidth}x${maxHeight}`);
  return imageUri; // Return original URI for mock
};

export const uploadImage = async (imageUri) => {
  // Mock image upload to a server
  await new Promise(resolve => setTimeout(resolve, 1500)); // Simulate network delay
  const mockImageUrl = `https://via.placeholder.com/150/000000/FFFFFF?text=Uploaded_${Date.now()}`;
  console.log(`Mock upload of ${imageUri} complete. URL: ${mockImageUrl}`);
  return mockImageUrl;
};

```

```javascript
// src/utils/layoutUtils.js
import { Dimensions } from 'react-native';

export const responsiveGridCols = (minItemWidth = 150, padding = 16) => {
  const { width } = Dimensions.get('window');
  const availableWidth = width - (padding * 2); // Account for screen padding
  const numberOfColumns = Math.floor(availableWidth / minItemWidth);
  const itemWidth = availableWidth / numberOfColumns;
  return { numberOfColumns, itemWidth };
};

```

```javascript
// src/utils/animationUtils.js
import { Animated, Easing, LayoutAnimation, Platform, UIManager } from 'react-native';

// Enable LayoutAnimation for Android
if (Platform.OS === 'android' && UIManager.setLayoutAnimationEnabledExperimental) {
  UIManager.setLayoutAnimationEnabledExperimental(true);
}

export const Animations = {
  // Standard LayoutAnimation presets
  easeInEaseOut: LayoutAnimation.Presets.easeInEaseOut,
  linear: LayoutAnimation.Presets.linear,
  spring: LayoutAnimation.Presets.spring,

  // Custom configuration for smooth transitions
  customSpring: {
    duration: 300,
    update: {
      type: LayoutAnimation.Types.spring,
      springDamping: 0.7,
    },
    delete: {
      type: LayoutAnimation.Types.easeInEaseOut,
      property: LayoutAnimation.Properties.opacity,
    },
  },
  customFade: {
    duration: 200,
    update: {
      type: LayoutAnimation.Types.easeInEaseOut,
      property: LayoutAnimation.Properties.opacity,
    },
    delete: {
      type: LayoutAnimation.Types.easeInEaseOut,
      property: LayoutAnimation.Properties.opacity,
    },
  },

  // Animated API examples (for more granular control, often used with Animated.Value)
  fade: (value, toValue = 1, duration = 300) => {
    Animated.timing(value, {
      toValue,
      duration,
      easing: Easing.ease,
      useNativeDriver: true,
    }).start();
  },
  slide: (value, toValue = 0, duration = 300) => {
    Animated.timing(value, {
      toValue,
      duration,
      easing: Easing.out(Easing.ease),
      useNativeDriver: true,
    }).start();
  },
  scale: (value, toValue = 1, duration = 300) => {
    Animated.timing(value, {
      toValue,
      duration,
      easing: Easing.out(Easing.back(1.7)),
      useNativeDriver: true,
    }).start();
  },
};

// Example usage:
// To animate adding/removing items in a list:
// LayoutAnimation.configureNext(Animations.customSpring);
// setState(prev => [...prev, newItem]);
//
// For complex, interactive animations, use Animated.Value
// const animatedOpacity = useRef(new Animated.Value(0)).current;
// useEffect(() => { Animations.fade(animatedOpacity, 1); }, []);
// <Animated.View style={{ opacity: animatedOpacity }}>...</Animated.View>

```

```javascript
// src/hooks/useAuth.js
// This hook is implemented directly in contexts/AuthContext.js
// so this file is not strictly necessary for this project structure.
// It serves as a good pattern for larger applications to abstract context usage.

/*
import { useContext } from 'react';
import { AuthContext } from '../contexts/AuthContext';

const useAuth = () => {
  return useContext(AuthContext);
};

export default useAuth;
*/

```
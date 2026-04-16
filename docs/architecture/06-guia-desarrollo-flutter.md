# Guía de Desarrollo Flutter - PluriOne Mobile App

## 1. Información del Documento

### 1.1 Metadatos
- **Proyecto**: PluriOne Mobile App
- **Versión**: 1.0
- **Fecha**: 2024-01-15
- **Autor**: RaiSE Tech Lead Agent
- **Revisado por**: RaiSE Architect Agent
- **Estado**: Activo

### 1.2 Propósito
Esta guía establece las mejores prácticas, convenciones y estándares específicos para el desarrollo Flutter en el proyecto PluriOne, asegurando consistencia, calidad y mantenibilidad del código.

## 2. Setup del Entorno de Desarrollo

### 2.1 Requisitos del Sistema
```bash
# Flutter SDK
Flutter 3.16.0 o superior
Dart 3.2.0 o superior

# IDEs Recomendados
VS Code con extensiones Flutter/Dart
Android Studio con plugins Flutter/Dart

# Plataformas de Desarrollo
Android SDK 21+ (Android 5.0+)
iOS 12.0+ (Xcode 14+)
```

### 2.2 Configuración Inicial
```bash
# Verificar instalación de Flutter
flutter doctor

# Configurar proyecto
git clone <repository-url>
cd plurione_app
flutter pub get

# Ejecutar en modo debug
flutter run --debug

# Ejecutar tests
flutter test
```

### 2.3 Extensiones Recomendadas (VS Code)
```json
{
  "recommendations": [
    "dart-code.flutter",
    "dart-code.dart-code",
    "ms-vscode.vscode-json",
    "bradlc.vscode-tailwindcss",
    "usernamehw.errorlens",
    "esbenp.prettier-vscode"
  ]
}
```

## 3. Estructura del Proyecto

### 3.1 Organización de Directorios
```
lib/
├── main.dart                    # Entry point
├── config/                     # Configuraciones
│   ├── app_config.dart         # Config principal
│   ├── environment.dart        # Variables de entorno
│   ├── constants.dart          # Constantes globales
│   └── dependency_injection.dart # DI setup
├── models/                     # Modelos de datos
│   ├── base/                   # Modelos base
│   ├── dto/                    # Data Transfer Objects
│   └── entities/               # Entidades de negocio
├── providers/                  # State management
│   ├── auth_provider.dart
│   ├── data_provider.dart
│   └── ui_provider.dart
├── services/                   # Servicios externos
│   ├── api/                    # APIs
│   ├── storage/                # Almacenamiento
│   └── utils/                  # Servicios utilitarios
├── repositories/               # Capa de datos
│   ├── interfaces/             # Contratos
│   └── implementations/        # Implementaciones
├── pages/                      # Pantallas principales
│   ├── auth/                   # Autenticación
│   ├── dashboard/              # Dashboard
│   ├── reports/                # Reportes
│   └── profile/                # Perfil
├── components/                 # Widgets reutilizables
│   ├── common/                 # Componentes comunes
│   ├── forms/                  # Formularios
│   ├── charts/                 # Gráficos
│   └── navigation/             # Navegación
├── utils/                      # Utilidades
│   ├── theme/                  # Temas y estilos
│   ├── helpers/                # Funciones helper
│   ├── validators/             # Validadores
│   ├── formatters/             # Formateadores
│   └── extensions/             # Extensions de Dart
├── middleware/                 # Middleware de rutas
├── rutas/                      # Configuración de rutas
└── assets/                     # Recursos estáticos
    ├── images/
    ├── icons/
    └── fonts/
```

### 3.2 Convenciones de Nomenclatura

#### 3.2.1 Archivos y Directorios
```dart
// ✅ Correcto - snake_case
auth_provider.dart
user_repository.dart
login_page.dart
plurione_card.dart

// ❌ Incorrecto
AuthProvider.dart
userRepository.dart
LoginPage.dart
PluriOneCard.dart
```

#### 3.2.2 Clases y Tipos
```dart
// ✅ Correcto - PascalCase
class AuthProvider extends ChangeNotifier {}
class UserRepository implements IUserRepository {}
enum LoadingState { idle, loading, success, error }

// ❌ Incorrecto
class authProvider extends ChangeNotifier {}
class userRepository implements IUserRepository {}
```

#### 3.2.3 Variables y Métodos
```dart
// ✅ Correcto - camelCase
String userName;
bool isAuthenticated;
Future<void> loginUser() async {}
void _handleError() {}

// ❌ Incorrecto
String user_name;
String UserName;
bool IsAuthenticated;
```

#### 3.2.4 Constantes
```dart
// ✅ Correcto - UPPER_SNAKE_CASE
static const String API_BASE_URL = 'https://api.example.com';
static const int MAX_RETRY_ATTEMPTS = 3;
static const Duration DEFAULT_TIMEOUT = Duration(seconds: 30);

// ❌ Incorrecto
static const String apiBaseUrl = 'https://api.example.com';
static const int maxRetryAttempts = 3;
```

## 4. Patrones de Desarrollo

### 4.1 Provider Pattern Implementation

#### 4.1.1 Estructura Base de Provider
```dart
// lib/providers/base_provider.dart
abstract class BaseProvider extends ChangeNotifier {
  bool _isLoading = false;
  String? _errorMessage;

  bool get isLoading => _isLoading;
  String? get errorMessage => _errorMessage;
  bool get hasError => _errorMessage != null;

  @protected
  void setLoading(bool loading) {
    _isLoading = loading;
    notifyListeners();
  }

  @protected
  void setError(String? error) {
    _errorMessage = error;
    notifyListeners();
  }

  @protected
  void clearError() {
    _errorMessage = null;
    notifyListeners();
  }
}
```

#### 4.1.2 Implementación de Provider Específico
```dart
// lib/providers/auth_provider.dart
class AuthProvider extends BaseProvider {
  Usuario? _currentUser;
  String? _token;

  // Getters
  Usuario? get currentUser => _currentUser;
  String? get token => _token;
  bool get isAuthenticated => _token != null && _currentUser != null;

  // Constructor con dependency injection
  AuthProvider(this._authRepository);

  final IAuthRepository _authRepository;

  Future<bool> login(String username, String password) async {
    setLoading(true);
    clearError();

    try {
      final result = await _authRepository.login(username, password);
      
      if (result.isSuccess) {
        _currentUser = result.data.user;
        _token = result.data.token;
        await _saveSession();
        setLoading(false);
        return true;
      } else {
        setError(result.errorMessage);
        setLoading(false);
        return false;
      }
    } catch (e) {
      setError('Error de conexión: ${e.toString()}');
      setLoading(false);
      return false;
    }
  }

  Future<void> logout() async {
    _currentUser = null;
    _token = null;
    await _clearSession();
    notifyListeners();
  }

  Future<void> _saveSession() async {
    if (_token != null) {
      await SecureStorage.saveToken(_token!);
    }
    if (_currentUser != null) {
      await SecureStorage.saveUserData(_currentUser!.toJson());
    }
  }

  Future<void> _clearSession() async {
    await SecureStorage.clearAll();
  }
}
```

### 4.2 Repository Pattern

#### 4.2.1 Interface Definition
```dart
// lib/repositories/interfaces/auth_repository.dart
abstract class IAuthRepository {
  Future<Result<LoginResponse>> login(String username, String password);
  Future<Result<void>> logout();
  Future<Result<String>> refreshToken(String token);
  Future<Result<bool>> validateToken(String token);
}
```

#### 4.2.2 Implementation
```dart
// lib/repositories/implementations/auth_repository_impl.dart
class AuthRepositoryImpl implements IAuthRepository {
  final IAuthService _authService;
  final ICacheService _cacheService;

  AuthRepositoryImpl(this._authService, this._cacheService);

  @override
  Future<Result<LoginResponse>> login(String username, String password) async {
    try {
      // Verificar cache primero
      final cachedResponse = await _cacheService.get<LoginResponse>('login_$username');
      if (cachedResponse != null && _isValidCache(cachedResponse)) {
        return Result.success(cachedResponse);
      }

      // Llamar al servicio
      final response = await _authService.login(username, password);
      
      if (response['respuesta'] == 'OK') {
        final loginResponse = LoginResponse.fromJson(response);
        
        // Guardar en cache
        await _cacheService.set('login_$username', loginResponse, 
            duration: Duration(hours: 1));
        
        return Result.success(loginResponse);
      } else {
        return Result.error(response['mensaje'] ?? 'Error de autenticación');
      }
    } catch (e) {
      return Result.error('Error de conexión: ${e.toString()}');
    }
  }

  bool _isValidCache(LoginResponse response) {
    // Lógica para validar si el cache es válido
    return DateTime.now().difference(response.timestamp).inHours < 1;
  }
}
```

### 4.3 Result Pattern para Manejo de Errores

#### 4.3.1 Result Class
```dart
// lib/utils/result.dart
sealed class Result<T> {
  const Result();
  
  bool get isSuccess => this is Success<T>;
  bool get isError => this is Error<T>;
  
  T get data => switch (this) {
    Success<T>(data: final data) => data,
    Error<T>() => throw Exception('Attempted to get data from Error result'),
  };
  
  String get errorMessage => switch (this) {
    Success<T>() => throw Exception('Attempted to get error from Success result'),
    Error<T>(message: final message) => message,
  };
}

class Success<T> extends Result<T> {
  final T data;
  const Success(this.data);
}

class Error<T> extends Result<T> {
  final String message;
  const Error(this.message);
}
```

#### 4.3.2 Usage Example
```dart
// Uso en provider
Future<void> loadUserData() async {
  setLoading(true);
  
  final result = await _userRepository.getUserData();
  
  switch (result) {
    case Success(data: final userData):
      _userData = userData;
      clearError();
    case Error(message: final message):
      setError(message);
  }
  
  setLoading(false);
}
```

## 5. Componentes UI

### 5.1 Widget Base Structure
```dart
// lib/components/common/base_widget.dart
abstract class BaseWidget extends StatelessWidget {
  const BaseWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return buildWidget(context);
  }

  Widget buildWidget(BuildContext context);
}

// Implementación específica
class PluriOneCard extends BaseWidget {
  final String title;
  final String subtitle;
  final Widget? leading;
  final Widget? trailing;
  final VoidCallback? onTap;

  const PluriOneCard({
    super.key,
    required this.title,
    required this.subtitle,
    this.leading,
    this.trailing,
    this.onTap,
  });

  @override
  Widget buildWidget(BuildContext context) {
    return Card(
      elevation: 2.0,
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(AppConfig.cardBorderRadius),
      ),
      child: InkWell(
        onTap: onTap,
        borderRadius: BorderRadius.circular(AppConfig.cardBorderRadius),
        child: Padding(
          padding: const EdgeInsets.all(16.0),
          child: _buildContent(context),
        ),
      ),
    );
  }

  Widget _buildContent(BuildContext context) {
    return Row(
      children: [
        if (leading != null) ...[
          leading!,
          const SizedBox(width: 12),
        ],
        Expanded(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text(
                title,
                style: Theme.of(context).textTheme.titleMedium?.copyWith(
                  fontWeight: FontWeight.bold,
                ),
              ),
              const SizedBox(height: 4),
              Text(
                subtitle,
                style: Theme.of(context).textTheme.bodyMedium?.copyWith(
                  color: Colors.grey[600],
                ),
              ),
            ],
          ),
        ),
        if (trailing != null) ...[
          const SizedBox(width: 12),
          trailing!,
        ],
      ],
    );
  }
}
```

### 5.2 Responsive Design
```dart
// lib/utils/responsive.dart
class Responsive {
  static bool isMobile(BuildContext context) =>
      MediaQuery.of(context).size.width < 768;

  static bool isTablet(BuildContext context) =>
      MediaQuery.of(context).size.width >= 768 &&
      MediaQuery.of(context).size.width < 1024;

  static bool isDesktop(BuildContext context) =>
      MediaQuery.of(context).size.width >= 1024;

  static double getWidth(BuildContext context) =>
      MediaQuery.of(context).size.width;

  static double getHeight(BuildContext context) =>
      MediaQuery.of(context).size.height;
}

// Uso en widgets
class ResponsiveWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    if (Responsive.isMobile(context)) {
      return _buildMobileLayout();
    } else if (Responsive.isTablet(context)) {
      return _buildTabletLayout();
    } else {
      return _buildDesktopLayout();
    }
  }
}
```

### 5.3 Theme Management
```dart
// lib/utils/theme/app_theme.dart
class AppTheme {
  static ThemeData get lightTheme => ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(
      seedColor: AppConfig.primaryColor,
      brightness: Brightness.light,
    ),
    appBarTheme: const AppBarTheme(
      elevation: 0,
      centerTitle: true,
      titleTextStyle: TextStyle(
        fontSize: 18,
        fontWeight: FontWeight.w600,
      ),
    ),
    cardTheme: CardTheme(
      elevation: 2,
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(AppConfig.cardBorderRadius),
      ),
    ),
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      fillColor: AppConfig.inputFillColor,
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(AppConfig.inputBorderRadius),
        borderSide: BorderSide.none,
      ),
      contentPadding: AppConfig.inputPadding,
    ),
  );

  static ThemeData get darkTheme => ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(
      seedColor: AppConfig.primaryColor,
      brightness: Brightness.dark,
    ),
    // Configuración específica para tema oscuro
  );
}
```

## 6. Testing Guidelines

### 6.1 Unit Testing Structure
```dart
// test/providers/auth_provider_test.dart
void main() {
  group('AuthProvider', () {
    late AuthProvider authProvider;
    late MockAuthRepository mockAuthRepository;

    setUp(() {
      mockAuthRepository = MockAuthRepository();
      authProvider = AuthProvider(mockAuthRepository);
    });

    tearDown(() {
      authProvider.dispose();
    });

    group('login', () {
      test('should authenticate user successfully', () async {
        // Arrange
        const username = 'test@example.com';
        const password = 'password123';
        final loginResponse = LoginResponse(
          user: Usuario(id: '1', nombre: 'Test User'),
          token: 'test_token',
        );
        
        when(mockAuthRepository.login(username, password))
            .thenAnswer((_) async => Result.success(loginResponse));

        // Act
        final result = await authProvider.login(username, password);

        // Assert
        expect(result, true);
        expect(authProvider.isAuthenticated, true);
        expect(authProvider.currentUser?.nombre, 'Test User');
        expect(authProvider.token, 'test_token');
        verify(mockAuthRepository.login(username, password)).called(1);
      });

      test('should handle login failure', () async {
        // Arrange
        const username = 'test@example.com';
        const password = 'wrong_password';
        
        when(mockAuthRepository.login(username, password))
            .thenAnswer((_) async => Result.error('Credenciales inválidas'));

        // Act
        final result = await authProvider.login(username, password);

        // Assert
        expect(result, false);
        expect(authProvider.isAuthenticated, false);
        expect(authProvider.errorMessage, 'Credenciales inválidas');
      });
    });
  });
}
```

### 6.2 Widget Testing
```dart
// test/components/plurione_card_test.dart
void main() {
  group('PluriOneCard', () {
    testWidgets('should display title and subtitle', (WidgetTester tester) async {
      // Arrange
      const title = 'Test Title';
      const subtitle = 'Test Subtitle';

      // Act
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: PluriOneCard(
              title: title,
              subtitle: subtitle,
            ),
          ),
        ),
      );

      // Assert
      expect(find.text(title), findsOneWidget);
      expect(find.text(subtitle), findsOneWidget);
    });

    testWidgets('should call onTap when tapped', (WidgetTester tester) async {
      // Arrange
      bool wasTapped = false;
      void onTap() => wasTapped = true;

      // Act
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: PluriOneCard(
              title: 'Title',
              subtitle: 'Subtitle',
              onTap: onTap,
            ),
          ),
        ),
      );

      await tester.tap(find.byType(PluriOneCard));

      // Assert
      expect(wasTapped, true);
    });
  });
}
```

### 6.3 Integration Testing
```dart
// integration_test/app_test.dart
void main() {
  group('PluriOne App Integration Tests', () {
    testWidgets('complete authentication flow', (WidgetTester tester) async {
      // Arrange
      app.main();
      await tester.pumpAndSettle();

      // Act - Navigate through splash to login
      await tester.pump(Duration(seconds: 3)); // Wait for splash
      
      // Enter credentials
      await tester.enterText(
        find.byKey(Key('username_field')), 
        'PINEDA51048L'
      );
      await tester.enterText(
        find.byKey(Key('password_field')), 
        '18864741'
      );
      
      await tester.tap(find.byKey(Key('login_button')));
      await tester.pumpAndSettle();

      // Assert - Should be on dashboard
      expect(find.text('Dashboard'), findsOneWidget);
      expect(find.byKey(Key('drawer_button')), findsOneWidget);
    });

    testWidgets('navigation flow', (WidgetTester tester) async {
      // Test navigation between screens
      // ... implementation
    });
  });
}
```

## 7. Performance Best Practices

### 7.1 Widget Optimization
```dart
// ✅ Correcto - Widget const
class MyWidget extends StatelessWidget {
  const MyWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return const Card(
      child: Text('Static content'),
    );
  }
}

// ✅ Correcto - ListView.builder para listas grandes
Widget buildTransactionList(List<Transaction> transactions) {
  return ListView.builder(
    itemCount: transactions.length,
    itemBuilder: (context, index) {
      return TransactionTile(
        key: ValueKey(transactions[index].id),
        transaction: transactions[index],
      );
    },
  );
}

// ❌ Incorrecto - ListView para listas grandes
Widget buildTransactionListWrong(List<Transaction> transactions) {
  return ListView(
    children: transactions.map((transaction) => 
      TransactionTile(transaction: transaction)
    ).toList(),
  );
}
```

### 7.2 State Management Optimization
```dart
// ✅ Correcto - Consumer específico
class UserProfileWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Consumer<AuthProvider>(
      builder: (context, authProvider, child) {
        return Text(authProvider.currentUser?.nombre ?? 'Usuario');
      },
    );
  }
}

// ✅ Correcto - Selector para propiedades específicas
class LoadingIndicator extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Selector<AuthProvider, bool>(
      selector: (context, authProvider) => authProvider.isLoading,
      builder: (context, isLoading, child) {
        return isLoading ? CircularProgressIndicator() : SizedBox.shrink();
      },
    );
  }
}
```

### 7.3 Memory Management
```dart
// ✅ Correcto - Dispose de controllers
class MyFormWidget extends StatefulWidget {
  @override
  _MyFormWidgetState createState() => _MyFormWidgetState();
}

class _MyFormWidgetState extends State<MyFormWidget> {
  late TextEditingController _controller;
  late StreamSubscription _subscription;

  @override
  void initState() {
    super.initState();
    _controller = TextEditingController();
    _subscription = someStream.listen(_handleData);
  }

  @override
  void dispose() {
    _controller.dispose();
    _subscription.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return TextField(controller: _controller);
  }
}
```

## 8. Error Handling

### 8.1 Global Error Handler
```dart
// lib/utils/error_handler.dart
class GlobalErrorHandler {
  static void initialize() {
    FlutterError.onError = (FlutterErrorDetails details) {
      FlutterError.presentError(details);
      _reportError(details.exception, details.stack);
    };

    PlatformDispatcher.instance.onError = (error, stack) {
      _reportError(error, stack);
      return true;
    };
  }

  static void _reportError(dynamic error, StackTrace? stack) {
    if (kDebugMode) {
      debugPrint('Error: $error');
      debugPrint('Stack: $stack');
    } else {
      // Report to crash analytics service
      FirebaseCrashlytics.instance.recordError(error, stack);
    }
  }

  static void handleError(dynamic error, {StackTrace? stack}) {
    _reportError(error, stack);
    
    // Show user-friendly message
    if (Get.context != null) {
      _showErrorSnackbar(error);
    }
  }

  static void _showErrorSnackbar(dynamic error) {
    String message = 'Ha ocurrido un error inesperado';
    
    if (error is NetworkException) {
      message = 'Error de conexión. Verifica tu internet.';
    } else if (error is AuthException) {
      message = 'Error de autenticación. Inicia sesión nuevamente.';
    } else if (error is ValidationException) {
      message = error.message;
    }
    
    Get.snackbar(
      'Error',
      message,
      snackPosition: SnackPosition.BOTTOM,
      backgroundColor: Colors.red,
      colorText: Colors.white,
    );
  }
}
```

### 8.2 Custom Exceptions
```dart
// lib/utils/exceptions.dart
abstract class AppException implements Exception {
  final String message;
  final String? code;
  
  const AppException(this.message, {this.code});
  
  @override
  String toString() => 'AppException: $message (Code: $code)';
}

class NetworkException extends AppException {
  const NetworkException(super.message, {super.code});
}

class AuthException extends AppException {
  const AuthException(super.message, {super.code});
}

class ValidationException extends AppException {
  const ValidationException(super.message, {super.code});
}

class ApiException extends AppException {
  final int? statusCode;
  
  const ApiException(super.message, {super.code, this.statusCode});
}
```

## 9. Security Best Practices

### 9.1 Secure Storage Implementation
```dart
// lib/utils/secure_storage.dart
class SecureStorage {
  static const _storage = FlutterSecureStorage(
    aOptions: AndroidOptions(
      encryptedSharedPreferences: true,
      keyCipherAlgorithm: KeyCipherAlgorithm.RSA_ECB_PKCS1Padding,
      storageCipherAlgorithm: StorageCipherAlgorithm.AES_GCM_NoPadding,
    ),
    iOptions: IOSOptions(
      accessibility: IOSAccessibility.first_unlock_this_device,
      accountName: 'PluriOneApp',
    ),
  );

  static Future<void> saveToken(String token) async {
    await _storage.write(key: _Keys.authToken, value: token);
  }

  static Future<String?> getToken() async {
    return await _storage.read(key: _Keys.authToken);
  }

  static Future<void> saveUserData(Map<String, dynamic> userData) async {
    final encryptedData = _encryptData(jsonEncode(userData));
    await _storage.write(key: _Keys.userData, value: encryptedData);
  }

  static Future<Map<String, dynamic>?> getUserData() async {
    final encryptedData = await _storage.read(key: _Keys.userData);
    if (encryptedData != null) {
      final decryptedData = _decryptData(encryptedData);
      return jsonDecode(decryptedData);
    }
    return null;
  }

  static Future<void> clearAll() async {
    await _storage.deleteAll();
  }

  static String _encryptData(String data) {
    // Implementar cifrado adicional si es necesario
    return data;
  }

  static String _decryptData(String encryptedData) {
    // Implementar descifrado adicional si es necesario
    return encryptedData;
  }
}

class _Keys {
  static const String authToken = 'auth_token';
  static const String userData = 'user_data';
  static const String refreshToken = 'refresh_token';
}
```

### 9.2 Input Validation
```dart
// lib/utils/validators.dart
class Validators {
  static String? validateEmail(String? value) {
    if (value == null || value.isEmpty) {
      return 'El email es requerido';
    }
    
    final emailRegex = RegExp(
      r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    );
    
    if (!emailRegex.hasMatch(value)) {
      return 'Ingresa un email válido';
    }
    
    return null;
  }

  static String? validatePassword(String? value) {
    if (value == null || value.isEmpty) {
      return 'La contraseña es requerida';
    }
    
    if (value.length < 8) {
      return 'La contraseña debe tener al menos 8 caracteres';
    }
    
    // Validar que contenga al menos una mayúscula, minúscula y número
    if (!RegExp(r'^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)').hasMatch(value)) {
      return 'La contraseña debe contener mayúsculas, minúsculas y números';
    }
    
    return null;
  }

  static String? validateRequired(String? value, String fieldName) {
    if (value == null || value.trim().isEmpty) {
      return '$fieldName es requerido';
    }
    return null;
  }

  static String? validateNumeric(String? value, {bool allowDecimals = false}) {
    if (value == null || value.isEmpty) return null;
    
    final regex = allowDecimals 
        ? RegExp(r'^\d+\.?\d*$')
        : RegExp(r'^\d+$');
    
    if (!regex.hasMatch(value)) {
      return 'Ingresa un valor numérico válido';
    }
    
    return null;
  }
}
```

## 10. Deployment y Build

### 10.1 Build Configuration
```yaml
# pubspec.yaml - Configuración de build
flutter:
  generate: true
  assets:
    - lib/assets/images/
    - lib/assets/icons/
    - lib/assets/fonts/

# Build commands
# Debug
flutter build apk --debug --flavor development

# Release
flutter build apk --release --flavor production
flutter build appbundle --release --flavor production

# iOS
flutter build ios --release --flavor production
```

### 10.2 Environment Configuration
```dart
// lib/config/environment.dart
enum Environment { development, staging, production }

class EnvironmentConfig {
  static Environment _current = Environment.development;
  
  static Environment get current => _current;
  
  static void setEnvironment(Environment env) {
    _current = env;
  }
  
  static String get apiBaseUrl {
    switch (_current) {
      case Environment.development:
        return 'https://dev-api.plurione.com.mx';
      case Environment.staging:
        return 'https://staging-api.plurione.com.mx';
      case Environment.production:
        return 'https://corporativo-ag.plurione.com.mx';
    }
  }
  
  static bool get isProduction => _current == Environment.production;
  static bool get isDevelopment => _current == Environment.development;
}
```

---

**Documento creado**: 2024-01-15  
**Última actualización**: 2024-01-15  
**Versión**: 1.0  
**Autor**: RaiSE Tech Lead Agent  
**Revisado por**: RaiSE Architect Agent 
# Diseño Técnico Detallado - PluriOne Mobile App

## 1. Información del Documento

### 1.1 Metadatos
- **Proyecto**: PluriOne Mobile App
- **Versión**: 1.0
- **Fecha**: 2024-01-15
- **Autor**: RaiSE Tech Lead Agent
- **Revisado por**: RaiSE Architect Agent
- **Estado**: En Desarrollo

### 1.2 Propósito
Este documento especifica el diseño técnico detallado para la implementación de la aplicación móvil PluriOne, definiendo la estructura de código, patrones de implementación, y guías técnicas específicas para el equipo de desarrollo.

## 2. Arquitectura Técnica Detallada

### 2.1 Estructura de Directorios Optimizada

```
lib/
├── main.dart                           # Punto de entrada de la aplicación
├── config/                            # Configuraciones de la aplicación
│   ├── app_config.dart                # Configuración principal
│   ├── environment.dart               # Variables de entorno
│   └── constants.dart                 # Constantes globales
├── models/                            # Modelos de datos
│   ├── usuario.dart                   # Modelo de usuario
│   ├── sesion.dart                    # Modelo de sesión global
│   ├── transaction.dart               # Modelo de transacciones
│   ├── chart.dart                     # Modelo para gráficos
│   └── expenses.dart                  # Modelo de gastos
├── providers/                         # Gestión de estado con Provider
│   ├── auth_provider.dart             # Provider de autenticación
│   ├── data_provider.dart             # Provider de datos
│   ├── ui_provider.dart               # Provider de UI/UX
│   └── session_provider.dart          # Provider de sesión
├── services/                          # Servicios de comunicación
│   ├── api_service.dart               # Servicio principal de API
│   ├── auth_service.dart              # Servicio de autenticación
│   ├── reports_service.dart           # Servicio de reportes
│   └── cache_service.dart             # Servicio de caché local
├── repositories/                      # Repositorios de datos
│   ├── auth_repository.dart           # Repositorio de autenticación
│   ├── reports_repository.dart        # Repositorio de reportes
│   └── user_repository.dart           # Repositorio de usuarios
├── pages/                             # Pantallas de la aplicación
│   ├── splash/                        # Pantalla de splash
│   ├── auth/                          # Pantallas de autenticación
│   ├── dashboard/                     # Dashboard principal
│   ├── reports/                       # Pantallas de reportes
│   └── profile/                       # Pantallas de perfil
├── components/                        # Componentes reutilizables
│   ├── common/                        # Componentes comunes
│   ├── forms/                         # Componentes de formularios
│   ├── charts/                        # Componentes de gráficos
│   └── drawer/                        # Componentes del drawer
├── utils/                             # Utilidades y helpers
│   ├── theme/                         # Temas y estilos
│   ├── helpers/                       # Funciones de ayuda
│   ├── validators/                    # Validadores
│   └── formatters/                    # Formateadores
├── rutas/                             # Configuración de rutas
│   ├── routes.dart                    # Definición de rutas
│   ├── route_guards.dart              # Guards de navegación
│   └── route_transitions.dart         # Transiciones personalizadas
└── assets/                            # Recursos estáticos
    ├── images/                        # Imágenes
    ├── icons/                         # Iconos
    └── fonts/                         # Fuentes personalizadas
```

### 2.2 Gestión de Estado con Provider

#### 2.2.1 AuthProvider
```dart
class AuthProvider extends ChangeNotifier {
  // Estado de autenticación
  bool _isAuthenticated = false;
  bool _isLoading = false;
  Usuario? _currentUser;
  String? _token;
  String? _errorMessage;

  // Getters
  bool get isAuthenticated => _isAuthenticated;
  bool get isLoading => _isLoading;
  Usuario? get currentUser => _currentUser;
  String? get token => _token;
  String? get errorMessage => _errorMessage;

  // Métodos de autenticación
  Future<bool> login(String username, String password);
  Future<void> logout();
  Future<bool> refreshToken();
  void clearError();
}
```

#### 2.2.2 DataProvider
```dart
class DataProvider extends ChangeNotifier {
  // Estado de datos
  bool _isLoading = false;
  Map<String, dynamic> _accountSummary = {};
  List<Transaction> _transactions = [];
  List<Chart> _chartData = [];
  String? _errorMessage;

  // Getters
  bool get isLoading => _isLoading;
  Map<String, dynamic> get accountSummary => _accountSummary;
  List<Transaction> get transactions => _transactions;
  List<Chart> get chartData => _chartData;
  String? get errorMessage => _errorMessage;

  // Métodos de datos
  Future<void> loadAccountSummary();
  Future<void> loadTransactions(String dateRange);
  Future<void> loadChartData(String period);
  void clearError();
}
```

### 2.3 Servicios de Comunicación

#### 2.3.1 ApiService (Servicio Base)
```dart
class ApiService {
  static const String _baseUrl = AppConfig.urlBase;
  static const String _apiPath = AppConfig.firstPart;
  
  final http.Client _client;
  final Duration _timeout = const Duration(seconds: 30);

  // Métodos HTTP base
  Future<http.Response> get(String endpoint, {Map<String, String>? headers});
  Future<http.Response> post(String endpoint, {Map<String, dynamic>? body, Map<String, String>? headers});
  
  // Manejo de errores
  void _handleError(http.Response response);
  Map<String, dynamic> _parseResponse(String responseBody);
}
```

#### 2.3.2 AuthService
```dart
class AuthService extends ApiService {
  // Endpoints de autenticación
  static const String _loginEndpoint = '/participantes/login.jsp';
  static const String _refreshEndpoint = '/participantes/refresh.jsp';
  
  // Métodos de autenticación
  Future<Map<String, dynamic>> login(String username, String password);
  Future<Map<String, dynamic>> refreshToken(String token);
  Future<void> logout(String token);
}
```

### 2.4 Modelos de Datos

#### 2.4.1 Usuario
```dart
class Usuario {
  final String id;
  final String nombre;
  final String numeroEmpleado;
  final List<String> permisos;
  final DateTime ultimaConexion;

  const Usuario({
    required this.id,
    required this.nombre,
    required this.numeroEmpleado,
    required this.permisos,
    required this.ultimaConexion,
  });

  // Serialización JSON
  factory Usuario.fromJson(Map<String, dynamic> json);
  Map<String, dynamic> toJson();
  
  // Métodos de utilidad
  bool hasPermission(String permission);
  Usuario copyWith({...});
}
```

#### 2.4.2 Transaction
```dart
class Transaction {
  final String id;
  final String concepto;
  final double monto;
  final DateTime fecha;
  final String tipo; // 'ingreso' o 'egreso'
  final String plan;
  final String status;

  const Transaction({
    required this.id,
    required this.concepto,
    required this.monto,
    required this.fecha,
    required this.tipo,
    required this.plan,
    required this.status,
  });

  // Serialización JSON
  factory Transaction.fromJson(Map<String, dynamic> json);
  Map<String, dynamic> toJson();
  
  // Métodos de utilidad
  bool isIncome() => tipo == 'ingreso';
  bool isExpense() => tipo == 'egreso';
  String get formattedAmount => NumberFormat.currency(locale: 'es_MX', symbol: '\$').format(monto);
}
```

### 2.5 Componentes Reutilizables

#### 2.5.1 PluriOneCard
```dart
class PluriOneCard extends StatelessWidget {
  final String title;
  final String subtitle;
  final Widget? leading;
  final Widget? trailing;
  final VoidCallback? onTap;
  final Color? backgroundColor;
  final EdgeInsets? padding;

  const PluriOneCard({
    Key? key,
    required this.title,
    required this.subtitle,
    this.leading,
    this.trailing,
    this.onTap,
    this.backgroundColor,
    this.padding,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    // Implementación del widget
  }
}
```

#### 2.5.2 PluriOneChart
```dart
class PluriOneChart extends StatelessWidget {
  final List<Chart> data;
  final ChartType type;
  final String title;
  final Color? primaryColor;
  final bool showLegend;

  const PluriOneChart({
    Key? key,
    required this.data,
    required this.type,
    required this.title,
    this.primaryColor,
    this.showLegend = true,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    // Implementación del gráfico
  }
}
```

### 2.6 Navegación y Rutas

#### 2.6.1 Configuración de Rutas
```dart
class AppRoutes {
  static const String splash = '/';
  static const String login = '/login';
  static const String dashboard = '/dashboard';
  static const String reports = '/reports';
  static const String accountSummary = '/account-summary';
  static const String analytics = '/analytics';
  static const String profile = '/profile';

  static List<GetPage> getPages = [
    GetPage(name: splash, page: () => const SplashScreen()),
    GetPage(name: login, page: () => const LoginPage()),
    GetPage(name: dashboard, page: () => const DashboardPage(), middlewares: [AuthGuard()]),
    GetPage(name: reports, page: () => const ReportsPage(), middlewares: [AuthGuard()]),
    GetPage(name: accountSummary, page: () => const AccountSummaryPage(), middlewares: [AuthGuard()]),
    GetPage(name: analytics, page: () => const AnalyticsPage(), middlewares: [AuthGuard()]),
    GetPage(name: profile, page: () => const ProfilePage(), middlewares: [AuthGuard()]),
  ];
}
```

#### 2.6.2 Guards de Navegación
```dart
class AuthGuard extends GetMiddleware {
  @override
  RouteSettings? redirect(String? route) {
    final authProvider = Get.find<AuthProvider>();
    if (!authProvider.isAuthenticated) {
      return const RouteSettings(name: AppRoutes.login);
    }
    return null;
  }
}
```

## 3. Patrones de Implementación

### 3.1 Repository Pattern
```dart
abstract class AuthRepository {
  Future<Result<Usuario>> login(String username, String password);
  Future<Result<void>> logout();
  Future<Result<String>> refreshToken();
}

class AuthRepositoryImpl implements AuthRepository {
  final AuthService _authService;
  final CacheService _cacheService;

  AuthRepositoryImpl(this._authService, this._cacheService);

  @override
  Future<Result<Usuario>> login(String username, String password) async {
    try {
      final response = await _authService.login(username, password);
      final usuario = Usuario.fromJson(response);
      await _cacheService.saveUser(usuario);
      return Result.success(usuario);
    } catch (e) {
      return Result.error(e.toString());
    }
  }
}
```

### 3.2 Result Pattern para Manejo de Errores
```dart
class Result<T> {
  final T? data;
  final String? error;
  final bool isSuccess;

  const Result._({this.data, this.error, required this.isSuccess});

  factory Result.success(T data) => Result._(data: data, isSuccess: true);
  factory Result.error(String error) => Result._(error: error, isSuccess: false);

  bool get isError => !isSuccess;
}
```

### 3.3 Dependency Injection
```dart
class DependencyInjection {
  static void init() {
    // Servicios
    Get.lazyPut<ApiService>(() => ApiService());
    Get.lazyPut<AuthService>(() => AuthService());
    Get.lazyPut<ReportsService>(() => ReportsService());
    Get.lazyPut<CacheService>(() => CacheService());

    // Repositorios
    Get.lazyPut<AuthRepository>(() => AuthRepositoryImpl(Get.find(), Get.find()));
    Get.lazyPut<ReportsRepository>(() => ReportsRepositoryImpl(Get.find(), Get.find()));

    // Providers
    Get.put(AuthProvider(Get.find()));
    Get.put(DataProvider(Get.find()));
    Get.put(UIProvider());
  }
}
```

## 4. Estándares de Código

### 4.1 Convenciones de Nomenclatura
- **Clases**: PascalCase (ej: `AuthProvider`)
- **Variables/Métodos**: camelCase (ej: `isAuthenticated`)
- **Constantes**: UPPER_SNAKE_CASE (ej: `API_BASE_URL`)
- **Archivos**: snake_case.dart (ej: `auth_provider.dart`)
- **Directorios**: snake_case (ej: `auth_service`)

### 4.2 Estructura de Clases
```dart
class ExampleClass extends BaseClass with MixinClass implements InterfaceClass {
  // 1. Constantes estáticas
  static const String CONSTANT_VALUE = 'value';

  // 2. Variables privadas
  final String _privateField;
  late bool _lateInitialized;

  // 3. Variables públicas
  final String publicField;

  // 4. Constructor
  const ExampleClass({
    required this.publicField,
    required String privateField,
  }) : _privateField = privateField;

  // 5. Getters/Setters
  String get privateField => _privateField;

  // 6. Métodos públicos
  void publicMethod() {
    // Implementación
  }

  // 7. Métodos privados
  void _privateMethod() {
    // Implementación
  }

  // 8. Métodos sobrescritos
  @override
  String toString() => 'ExampleClass(publicField: $publicField)';
}
```

### 4.3 Manejo de Errores
```dart
class ErrorHandler {
  static void handleError(dynamic error, StackTrace? stackTrace) {
    if (kDebugMode) {
      debugPrint('Error: $error');
      debugPrint('StackTrace: $stackTrace');
    }
    
    // Log to crash reporting service
    FirebaseCrashlytics.instance.recordError(error, stackTrace);
    
    // Show user-friendly message
    _showUserMessage(error);
  }

  static void _showUserMessage(dynamic error) {
    String message = 'Ha ocurrido un error inesperado';
    
    if (error is NetworkException) {
      message = 'Error de conexión. Verifica tu internet.';
    } else if (error is AuthException) {
      message = 'Error de autenticación. Inicia sesión nuevamente.';
    }
    
    Get.snackbar('Error', message, snackPosition: SnackPosition.BOTTOM);
  }
}
```

## 5. Testing Strategy

### 5.1 Unit Tests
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

    test('should authenticate user successfully', () async {
      // Arrange
      const username = 'test@example.com';
      const password = 'password123';
      final user = Usuario(id: '1', nombre: 'Test User', ...);
      
      when(mockAuthRepository.login(username, password))
          .thenAnswer((_) async => Result.success(user));

      // Act
      final result = await authProvider.login(username, password);

      // Assert
      expect(result, true);
      expect(authProvider.isAuthenticated, true);
      expect(authProvider.currentUser, user);
    });
  });
}
```

### 5.2 Widget Tests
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
  });
}
```

### 5.3 Integration Tests
```dart
// integration_test/app_test.dart
void main() {
  group('PluriOne App Integration Tests', () {
    testWidgets('complete login flow', (WidgetTester tester) async {
      // Arrange
      app.main();
      await tester.pumpAndSettle();

      // Act - Navigate through splash to login
      await tester.pump(Duration(seconds: 3)); // Wait for splash
      
      // Enter credentials
      await tester.enterText(find.byKey(Key('username_field')), 'test@example.com');
      await tester.enterText(find.byKey(Key('password_field')), 'password123');
      await tester.tap(find.byKey(Key('login_button')));
      await tester.pumpAndSettle();

      // Assert - Should be on dashboard
      expect(find.text('Dashboard'), findsOneWidget);
    });
  });
}
```

## 6. Performance Optimizations

### 6.1 Widget Optimization
```dart
class OptimizedListView extends StatelessWidget {
  final List<Transaction> transactions;

  const OptimizedListView({Key? key, required this.transactions}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: transactions.length,
      itemBuilder: (context, index) {
        return TransactionTile(
          key: ValueKey(transactions[index].id), // Importante para performance
          transaction: transactions[index],
        );
      },
    );
  }
}

class TransactionTile extends StatelessWidget {
  final Transaction transaction;

  const TransactionTile({Key? key, required this.transaction}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: CircleAvatar(
        backgroundColor: transaction.isIncome() ? Colors.green : Colors.red,
        child: Icon(transaction.isIncome() ? Icons.add : Icons.remove),
      ),
      title: Text(transaction.concepto),
      subtitle: Text(DateFormat('dd/MM/yyyy').format(transaction.fecha)),
      trailing: Text(
        transaction.formattedAmount,
        style: TextStyle(
          fontWeight: FontWeight.bold,
          color: transaction.isIncome() ? Colors.green : Colors.red,
        ),
      ),
    );
  }
}
```

### 6.2 Caché Strategy
```dart
class CacheService {
  static const Duration _defaultCacheDuration = Duration(hours: 1);
  final Map<String, CacheEntry> _cache = {};

  Future<T?> get<T>(String key) async {
    final entry = _cache[key];
    if (entry != null && !entry.isExpired) {
      return entry.data as T;
    }
    return null;
  }

  Future<void> set<T>(String key, T data, {Duration? duration}) async {
    final expiry = DateTime.now().add(duration ?? _defaultCacheDuration);
    _cache[key] = CacheEntry(data: data, expiry: expiry);
  }

  void clear() => _cache.clear();
}

class CacheEntry {
  final dynamic data;
  final DateTime expiry;

  CacheEntry({required this.data, required this.expiry});

  bool get isExpired => DateTime.now().isAfter(expiry);
}
```

## 7. Security Implementation

### 7.1 Secure Storage
```dart
class SecureStorageService {
  static const _storage = FlutterSecureStorage(
    aOptions: AndroidOptions(
      encryptedSharedPreferences: true,
    ),
    iOptions: IOSOptions(
      accessibility: IOSAccessibility.first_unlock_this_device,
    ),
  );

  static Future<void> saveToken(String token) async {
    await _storage.write(key: 'auth_token', value: token);
  }

  static Future<String?> getToken() async {
    return await _storage.read(key: 'auth_token');
  }

  static Future<void> deleteToken() async {
    await _storage.delete(key: 'auth_token');
  }

  static Future<void> clearAll() async {
    await _storage.deleteAll();
  }
}
```

### 7.2 Input Validation
```dart
class Validators {
  static String? validateEmail(String? value) {
    if (value == null || value.isEmpty) {
      return 'El email es requerido';
    }
    final emailRegex = RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$');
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
    return null;
  }

  static String? validateRequired(String? value, String fieldName) {
    if (value == null || value.isEmpty) {
      return '$fieldName es requerido';
    }
    return null;
  }
}
```

---

**Documento creado**: 2024-01-15  
**Última actualización**: 2024-01-15  
**Versión**: 1.0  
**Autor**: RaiSE Tech Lead Agent  
**Revisado por**: RaiSE Architect Agent 
# Especificación de APIs - PluriOne Mobile App

## 1. Información del Documento

### 1.1 Metadatos
- **Proyecto**: PluriOne Mobile App
- **Versión**: 1.0
- **Fecha**: 2024-01-15
- **Autor**: RaiSE Tech Lead Agent
- **Revisado por**: RaiSE Architect Agent
- **Estado**: En Desarrollo

### 1.2 Propósito
Este documento especifica las APIs utilizadas por la aplicación móvil PluriOne para comunicarse con el backend Java/WebLogic existente, definiendo endpoints, parámetros, respuestas y casos de error.

## 2. Configuración Base

### 2.1 Configuración del Servidor
```
Base URL: https://corporativo-ag.plurione.com.mx
API Path: /sistemaFondos
Content-Type: application/json
Timeout: 30 segundos
```

### 2.2 Autenticación
- **Tipo**: Token-based authentication
- **Header**: No requerido (token enviado como query parameter)
- **Duración**: Configurada por el servidor
- **Renovación**: Manual a través de endpoint específico

## 3. APIs de Autenticación

### 3.1 Login de Usuario

#### Endpoint
```
GET /participantes/login.jsp
```

#### Parámetros de Query
| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| u | string | Sí | Nombre de usuario o RFC |
| p | string | Sí | Contraseña del usuario |

#### Ejemplo de Solicitud
```
GET https://corporativo-ag.plurione.com.mx/sistemaFondos/participantes/login.jsp?u=PINEDA51048L&p=18864741
```

#### Respuesta Exitosa (200)
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "nombre": "Juan Pérez",
  "numero_empleado": "12345",
  "permisos": "consulta,reportes",
  "respuesta": "OK",
  "hora_actual": 1642291200000
}
```

#### Respuesta de Error (200 con error)
```json
{
  "respuesta": "ERROR",
  "mensaje": "Credenciales inválidas",
  "hora_actual": 1642291200000
}
```

#### Códigos de Estado
- **200**: Solicitud procesada (verificar campo "respuesta")
- **400**: Parámetros faltantes o inválidos
- **500**: Error interno del servidor

### 3.2 Obtener Timestamp del Servidor

#### Endpoint
```
GET /participantes/timestamp.jsp
```

#### Parámetros
Ninguno

#### Ejemplo de Solicitud
```
GET https://corporativo-ag.plurione.com.mx/sistemaFondos/participantes/timestamp.jsp
```

#### Respuesta Exitosa (200)
```json
{
  "hora_actual": 1642291200000
}
```

## 4. APIs de Reportes

### 4.1 Resumen de Estado de Cuenta

#### Endpoint
```
GET /participantesReportes/reporte_edo_cuenta_ws.jsp
```

#### Parámetros de Query
| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| token | string | Sí | Token de autenticación |
| plan | string | Sí | Identificador del plan |

#### Ejemplo de Solicitud
```
GET https://corporativo-ag.plurione.com.mx/sistemaFondos/participantesReportes/reporte_edo_cuenta_ws.jsp?token=eyJhbGciOiJIUzI1NiJ9...&plan=PLAN001
```

#### Respuesta Exitosa (200)
```json
{
  "respuesta": "OK",
  "datos": {
    "saldo_aportaciones": 125000.50,
    "saldo_rendimientos": 15750.25,
    "saldo_total": 140750.75,
    "ultimo_movimiento": "2024-01-10",
    "participante": {
      "nombre": "Juan Pérez",
      "numero_empleado": "12345",
      "plan": "PLAN001"
    },
    "resumen_periodo": {
      "ingresos": 5000.00,
      "egresos": 0.00,
      "rendimientos": 750.25
    }
  }
}
```

#### Respuesta de Error (200 con error)
```json
{
  "respuesta": "ERROR",
  "mensaje": "Token inválido o expirado"
}
```

### 4.2 Detalle de Movimientos

#### Endpoint
```
GET /participantesReportes/reporte_detalle_movimientos.jsp
```

#### Parámetros de Query
| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| fecha | string | Sí | Fecha en formato YYYY-MM-DD |
| token | string | Sí | Token de autenticación |
| plan | string | Sí | Identificador del plan |

#### Ejemplo de Solicitud
```
GET https://corporativo-ag.plurione.com.mx/sistemaFondos/participantesReportes/reporte_detalle_movimientos.jsp?fecha=2024-01-01&token=eyJhbGciOiJIUzI1NiJ9...&plan=PLAN001
```

#### Respuesta Exitosa (200)
```json
{
  "respuesta": "OK",
  "movimientos": [
    {
      "id": "MOV001",
      "fecha": "2024-01-15",
      "concepto": "Aportación quincenal",
      "tipo": "ingreso",
      "monto": 2500.00,
      "saldo_anterior": 138250.75,
      "saldo_actual": 140750.75,
      "status": "aplicado"
    },
    {
      "id": "MOV002",
      "fecha": "2024-01-10",
      "concepto": "Rendimiento mensual",
      "tipo": "ingreso",
      "monto": 750.25,
      "saldo_anterior": 137500.50,
      "saldo_actual": 138250.75,
      "status": "aplicado"
    }
  ],
  "total_movimientos": 2,
  "periodo": {
    "fecha_inicio": "2024-01-01",
    "fecha_fin": "2024-01-31"
  }
}
```

## 5. Modelos de Datos

### 5.1 Usuario
```json
{
  "token": "string",
  "nombre": "string",
  "numero_empleado": "string",
  "permisos": "string (comma-separated)",
  "respuesta": "OK|ERROR",
  "hora_actual": "number (timestamp)"
}
```

### 5.2 Resumen de Cuenta
```json
{
  "respuesta": "OK|ERROR",
  "datos": {
    "saldo_aportaciones": "number",
    "saldo_rendimientos": "number",
    "saldo_total": "number",
    "ultimo_movimiento": "string (YYYY-MM-DD)",
    "participante": {
      "nombre": "string",
      "numero_empleado": "string",
      "plan": "string"
    },
    "resumen_periodo": {
      "ingresos": "number",
      "egresos": "number",
      "rendimientos": "number"
    }
  }
}
```

### 5.3 Movimiento
```json
{
  "id": "string",
  "fecha": "string (YYYY-MM-DD)",
  "concepto": "string",
  "tipo": "ingreso|egreso",
  "monto": "number",
  "saldo_anterior": "number",
  "saldo_actual": "number",
  "status": "aplicado|pendiente|cancelado"
}
```

## 6. Manejo de Errores

### 6.1 Tipos de Error

#### Error de Autenticación
```json
{
  "respuesta": "ERROR",
  "codigo": "AUTH_001",
  "mensaje": "Token inválido o expirado"
}
```

#### Error de Parámetros
```json
{
  "respuesta": "ERROR",
  "codigo": "PARAM_001",
  "mensaje": "Parámetro requerido faltante: plan"
}
```

#### Error de Servidor
```json
{
  "respuesta": "ERROR",
  "codigo": "SERVER_001",
  "mensaje": "Error interno del servidor"
}
```

#### Error de Datos
```json
{
  "respuesta": "ERROR",
  "codigo": "DATA_001",
  "mensaje": "No se encontraron datos para el período especificado"
}
```

### 6.2 Códigos de Estado HTTP

| Código | Descripción | Acción Recomendada |
|--------|-------------|-------------------|
| 200 | OK | Verificar campo "respuesta" en JSON |
| 400 | Bad Request | Validar parámetros enviados |
| 401 | Unauthorized | Renovar token de autenticación |
| 403 | Forbidden | Verificar permisos del usuario |
| 404 | Not Found | Verificar URL del endpoint |
| 500 | Internal Server Error | Reintentar después de un tiempo |
| 503 | Service Unavailable | Servidor en mantenimiento |

## 7. Estrategias de Implementación

### 7.1 Retry Logic
```dart
class ApiRetryStrategy {
  static const int maxRetries = 3;
  static const Duration retryDelay = Duration(seconds: 2);
  
  static Future<T> executeWithRetry<T>(Future<T> Function() operation) async {
    int attempts = 0;
    
    while (attempts < maxRetries) {
      try {
        return await operation();
      } catch (e) {
        attempts++;
        if (attempts >= maxRetries) rethrow;
        await Future.delayed(retryDelay * attempts);
      }
    }
    
    throw Exception('Max retries exceeded');
  }
}
```

### 7.2 Response Caching
```dart
class ApiCache {
  static const Duration defaultCacheDuration = Duration(minutes: 5);
  static final Map<String, CacheEntry> _cache = {};
  
  static Future<T?> get<T>(String key) async {
    final entry = _cache[key];
    if (entry != null && !entry.isExpired) {
      return entry.data as T;
    }
    return null;
  }
  
  static void set<T>(String key, T data, {Duration? duration}) {
    final expiry = DateTime.now().add(duration ?? defaultCacheDuration);
    _cache[key] = CacheEntry(data: data, expiry: expiry);
  }
}
```

### 7.3 Network Error Handling
```dart
class NetworkErrorHandler {
  static String getErrorMessage(dynamic error) {
    if (error is SocketException) {
      return 'Sin conexión a internet';
    } else if (error is TimeoutException) {
      return 'Tiempo de espera agotado';
    } else if (error is FormatException) {
      return 'Error en formato de datos';
    } else {
      return 'Error de conexión: ${error.toString()}';
    }
  }
  
  static bool shouldRetry(dynamic error) {
    return error is SocketException || 
           error is TimeoutException ||
           (error is HttpException && error.message.contains('500'));
  }
}
```

## 8. Testing de APIs

### 8.1 Unit Tests para Servicios
```dart
void main() {
  group('AuthService Tests', () {
    late AuthService authService;
    late MockHttpClient mockClient;

    setUp(() {
      mockClient = MockHttpClient();
      authService = AuthService(client: mockClient);
    });

    test('should login successfully with valid credentials', () async {
      // Arrange
      final mockResponse = MockResponse();
      when(mockResponse.statusCode).thenReturn(200);
      when(mockResponse.body).thenReturn('''
        {
          "token": "test_token",
          "nombre": "Test User",
          "respuesta": "OK"
        }
      ''');
      
      when(mockClient.get(any)).thenAnswer((_) async => mockResponse);

      // Act
      final result = await authService.login('test_user', 'test_password');

      // Assert
      expect(result['respuesta'], 'OK');
      expect(result['token'], 'test_token');
    });
  });
}
```

### 8.2 Integration Tests
```dart
void main() {
  group('API Integration Tests', () {
    testWidgets('complete authentication flow', (WidgetTester tester) async {
      // Test real API calls in integration environment
      final authService = AuthService();
      
      // Test login
      final loginResult = await authService.login(
        TestConfig.testUsername,
        TestConfig.testPassword,
      );
      
      expect(loginResult['respuesta'], 'OK');
      expect(loginResult['token'], isNotNull);
      
      // Test reports with token
      final reportsService = ReportsService();
      final summaryResult = await reportsService.getAccountSummary(
        TestConfig.testPlan,
        loginResult['token'],
      );
      
      expect(summaryResult['respuesta'], 'OK');
      expect(summaryResult['datos'], isNotNull);
    });
  });
}
```

## 9. Configuración de Ambientes

### 9.1 Desarrollo
```dart
class DevConfig {
  static const String baseUrl = 'corporativo-ag.plurione.com.mx';
  static const String apiPath = '/sistemaFondos';
  static const Duration timeout = Duration(seconds: 30);
  static const bool enableLogging = true;
}
```

### 9.2 Producción
```dart
class ProdConfig {
  static const String baseUrl = 'corporativo-ag.plurione.com.mx';
  static const String apiPath = '/sistemaFondos';
  static const Duration timeout = Duration(seconds: 15);
  static const bool enableLogging = false;
}
```

---

**Documento creado**: 2024-01-15  
**Última actualización**: 2024-01-15  
**Versión**: 1.0  
**Autor**: RaiSE Tech Lead Agent  
**Revisado por**: RaiSE Architect Agent 
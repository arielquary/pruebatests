# Plan de Implementación Detallado Flutter - US-LF-002: Splash Screen Renovado

**ID JIRA:** US-LF-002
**Historia de Usuario:** Splash Screen Renovado con Branding Corporativo
**Epic Relacionada:** EPIC-LF-001 - Identidad Visual Corporativa
**Feature Relacionada:** FEAT-LF-001 - Branding Principal

**Imagen de Referencia:** ![Splash Screen AG](../assets/mockups/look-and-feel/splash-screen-ag.png)

## Resumen de Análisis de Brechas Flutter

**Análisis de Código Actual:**

- ✅ Archivo `lib/components/splashscreen.dart` existe como base
- ✅ Controller `lib/controllers/splash_screen_controller.dart` disponible
- ⚠️ Requiere actualización visual completa con branding AG
- ⚠️ Falta logo triangular AG y gradiente corporativo
- ⚠️ Necesita optimización de timing y animaciones

**Principales Componentes Identificados:**

- `SplashScreenWidget` - Componente principal (renovar)
- `AGLogoAnimation` - Animación logo triangular (nuevo)
- `SplashController` - Controller GetX (modificar)

---

## 1. Preparación y Configuración Flutter

- [ ] Crear rama feature/US-LF-002-splash-screen desde main
- [ ] Verificar dependencias en pubspec.yaml (get, flutter_svg)
- [ ] Configurar assets del logo AG triangular
- [ ] Revisar timing actual del splash screen
- [ ] Configurar constantes de duración y animación

## 2. Diseño UI/UX y Wireframes

- [ ] Revisar mockup de referencia: `splash-screen-ag.png`
- [ ] Definir especificaciones del logo AG triangular centrado
- [ ] Especificar gradiente azul corporativo para fondo
- [ ] Documentar timing: 2-3 segundos duración total
- [ ] Definir animación suave de aparición del logo

## 3. Desarrollo de Widgets y Componentes

### 3.1 Widget Splash Screen Renovado

- [ ] Modificar `lib/components/splashscreen.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar fondo con gradiente azul corporativo AG
- [ ] Centrar logo AG triangular en pantalla
- [ ] Configurar layout responsive para diferentes pantallas
- [ ] Optimizar para rendimiento en dispositivos de gama baja

### 3.2 Animación del Logo AG

- [ ] Crear `lib/components/ag_logo_animation.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar animación suave de aparición (fade in)
- [ ] Configurar duración de animación (500-800ms)
- [ ] Añadir animación de escala sutil si es necesario
- [ ] Optimizar para 60fps en todos los dispositivos

### 3.3 Transición Fluida

- [ ] Implementar transición suave al login/onboarding
- [ ] Configurar PageRouteBuilder personalizado si es necesario
- [ ] Añadir fade out del splash antes de transición
- [ ] Asegurar que no hay parpadeos o cortes visuales

## 4. Gestión de Estado (Controllers GetX)

### 4.1 SplashController

- [ ] Modificar `lib/controllers/splash_screen_controller.dart` (Ref: L2-02 GetX State Management)
- [ ] Definir estados: loading, animating, ready, navigating
- [ ] Implementar timer para duración del splash (2-3 segundos)
- [ ] Añadir método `startSplashSequence()` para control de flujo
- [ ] Configurar navegación automática al completar

### 4.2 Integración con Navegación

- [ ] Configurar navegación a onboarding o login según estado de usuario
- [ ] Implementar verificación de primera vez vs usuario existente
- [ ] Añadir manejo de deep links si es necesario
- [ ] Configurar transiciones suaves entre pantallas

## 5. Servicios y Comunicación API

### 5.1 Inicialización de Servicios

- [ ] Verificar inicialización de GetStorage durante splash
- [ ] Configurar verificación de conectividad de red
- [ ] Implementar pre-carga de configuraciones críticas
- [ ] Añadir verificación de versión de app si es necesario

### 5.2 Manejo de Estados de Inicialización

- [ ] Implementar indicadores visuales para diferentes estados de carga
- [ ] Configurar fallbacks para errores de inicialización
- [ ] Añadir retry logic para servicios críticos
- [ ] Implementar timeout para evitar splash infinito

## 6. Navegación y Routing

- [ ] Configurar rutas en `lib/rutas/routes.dart` (Ref: L2-04 Navigation Routing)
- [ ] Implementar lógica de navegación condicional
- [ ] Configurar splash como ruta inicial
- [ ] Añadir transiciones personalizadas entre pantallas

## 7. Pruebas Flutter

### 7.1 Unit Tests

- [ ] Crear `test/controllers/splash_controller_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar timing del splash (2-3 segundos)
- [ ] Verificar navegación automática después del timer
- [ ] Probar manejo de errores de inicialización
- [ ] Validar estados del controller

### 7.2 Widget Tests

- [ ] Crear `test/widgets/splash_screen_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar renderizado del logo AG triangular
- [ ] Verificar gradiente azul corporativo
- [ ] Probar animaciones de aparición
- [ ] Validar responsive design

### 7.3 Integration Tests

- [ ] Crear `test_driver/splash_flow_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar flujo completo: splash → navegación
- [ ] Verificar timing en dispositivos reales
- [ ] Probar en diferentes resoluciones de pantalla

## 8. Integración de Componentes Flutter

- [ ] Integrar SplashController con SplashScreenWidget (Ref: L2-02 GetX State Management)
- [ ] Conectar animaciones con estados del controller
- [ ] Integrar verificación de servicios con navegación
- [ ] Configurar inicialización de dependencias globales

## 9. Pruebas de Aceptación Mobile

- [ ] **AC1**: Verificar logo AG triangular centrado en pantalla en Android e iOS
- [ ] **AC2**: Confirmar fondo azul gradiente corporativo sin distorsiones
- [ ] **AC3**: Validar animación suave de aparición del logo
- [ ] **AC4**: Probar duración total de 2-3 segundos en diferentes dispositivos
- [ ] **AC5**: Verificar transición fluida a siguiente pantalla sin parpadeos

## 10. Documentación Flutter

- [ ] Añadir dartdoc comments a SplashScreenWidget
- [ ] Documentar especificaciones de timing y animaciones
- [ ] Crear README para componente de splash
- [ ] Documentar assets utilizados y especificaciones de logo
- [ ] Añadir ejemplos de configuración de timing

## 11. Refinamiento y Revisión Final Mobile

- [ ] Ejecutar `dart format` en archivos modificados
- [ ] Ejecutar `dart analyze` y resolver warnings
- [ ] Verificar cumplimiento de convenciones de nomenclatura Dart
- [ ] Realizar code review con enfoque en performance
- [ ] Probar en dispositivos físicos de diferentes gamas
- [ ] Verificar que no hay memory leaks en animaciones
- [ ] Validar con stakeholders usando mockup de referencia

---

**Estimación Total:** 3 Story Points | 2 días de desarrollo

**Dependencias Críticas:**

- US-LF-001 (Icono AG) debe estar completo para logo triangular
- TASK-LF-001 (Paleta de colores corporativa) definida
- Assets del logo AG en resolución adecuada disponibles

# Plan de Implementación Detallado Flutter - US-LF-003: Onboarding Motivacional

**ID JIRA:** US-LF-003
**Historia de Usuario:** Onboarding Motivacional con Mensaje Inspiracional
**Epic Relacionada:** EPIC-LF-002 - Experiencia de Acceso
**Feature Relacionada:** FEAT-LF-002 - Onboarding Motivacional

**Imagen de Referencia:** ![Onboarding Caja Fuerte](../assets/mockups/look-and-feel/onboarding-caja-fuerte.png)

## Resumen de Análisis de Brechas Flutter

**Análisis de Código Actual:**

- ⚠️ No existe pantalla de onboarding en el código actual
- ✅ Sistema de navegación GetX disponible para integración
- ⚠️ Requiere creación completa de nueva pantalla
- ⚠️ Necesita integración con flujo de autenticación existente
- ⚠️ Falta lógica para mostrar solo en primera instalación

**Principales Componentes Identificados:**

- `OnboardingScreen` - Pantalla principal (nuevo)
- `SafeVaultWidget` - Componente caja fuerte (nuevo)
- `OnboardingController` - Controller GetX (nuevo)
- `FirstTimeService` - Servicio para detectar primera vez (nuevo)

---

## 1. Preparación y Configuración Flutter

- [ ] Crear rama feature/US-LF-003-onboarding desde main
- [ ] Verificar dependencias para animaciones (flutter_animate)
- [ ] Configurar assets de iconos (caja fuerte, candado)
- [ ] Configurar estructura para nueva pantalla
- [ ] Revisar integración con sistema de navegación existente

## 2. Diseño UI/UX y Wireframes

- [ ] Revisar mockup de referencia: `onboarding-caja-fuerte.png`
- [ ] Definir especificaciones de caja fuerte azul con candado
- [ ] Documentar texto: "Empieza tu camino hacia la tranquilidad financiera"
- [ ] Especificar botón "Inicia sesión" corporativo
- [ ] Definir selector de idioma (Español por defecto)
- [ ] Configurar fondo azul gradiente consistente con branding

## 3. Desarrollo de Widgets y Componentes

### 3.1 Pantalla Principal de Onboarding

- [ ] Crear `lib/pages/onboarding_screen.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar estructura base con SafeArea
- [ ] Configurar fondo azul gradiente corporativo
- [ ] Implementar layout responsive para diferentes pantallas
- [ ] Añadir navegación al login al completar

### 3.2 Widget Caja Fuerte

- [ ] Crear `lib/components/safe_vault_widget.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Diseñar caja fuerte azul con candado
- [ ] Implementar animaciones sutiles (respiración, brillo)
- [ ] Configurar tamaño responsive según pantalla
- [ ] Optimizar para diferentes densidades de píxeles

### 3.3 Sección de Mensaje Motivacional

- [ ] Crear `lib/components/motivational_message.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar texto "Empieza tu camino hacia la tranquilidad financiera"
- [ ] Configurar tipografía corporativa AG
- [ ] Añadir animación de aparición progresiva
- [ ] Asegurar legibilidad en diferentes tamaños de pantalla

### 3.4 Botón de Acción y Selector de Idioma

- [ ] Crear botón "Inicia sesión" con estilo corporativo
- [ ] Implementar selector de idioma (Español predeterminado)
- [ ] Configurar estados de botón (normal, pressed, disabled)
- [ ] Añadir feedback haptic al tocar botón
- [ ] Implementar navegación al login

## 4. Gestión de Estado (Controllers GetX)

### 4.1 OnboardingController

- [ ] Crear `lib/controllers/onboarding_controller.dart` (Ref: L2-02 GetX State Management)
- [ ] Definir estados: initial, animating, ready, navigating
- [ ] Implementar método `startOnboardingSequence()` para animaciones
- [ ] Añadir método `navigateToLogin()` para transición
- [ ] Configurar variables reactivas para estado de UI

### 4.2 FirstTimeService

- [ ] Crear `lib/services/first_time_service.dart` (Ref: L2-05 Local Storage)
- [ ] Implementar verificación de primera instalación
- [ ] Usar GetStorage para persistir estado
- [ ] Añadir método `markOnboardingCompleted()`
- [ ] Configurar lógica para saltar onboarding en visitas posteriores

## 5. Servicios y Comunicación API

### 5.1 Configuración de Idioma

- [ ] Integrar con sistema de internacionalización existente
- [ ] Configurar persistencia de selección de idioma
- [ ] Implementar cambio dinámico de idioma si es necesario
- [ ] Añadir validación de idiomas soportados

### 5.2 Analytics y Tracking

- [ ] Implementar tracking de completación de onboarding
- [ ] Añadir métricas de tiempo en pantalla
- [ ] Configurar eventos para selección de idioma
- [ ] Implementar tracking de abandono si es necesario

## 6. Navegación y Routing

- [ ] Añadir ruta en `lib/rutas/routes.dart` (Ref: L2-04 Navigation Routing)
- [ ] Configurar navegación condicional desde splash
- [ ] Implementar transición suave a login
- [ ] Añadir manejo de back button (Android)
- [ ] Configurar deep linking si es necesario

## 7. Pruebas Flutter

### 7.1 Unit Tests

- [ ] Crear `test/controllers/onboarding_controller_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar lógica de primera vez vs usuario existente
- [ ] Verificar navegación correcta al login
- [ ] Probar persistencia de estado de onboarding completado
- [ ] Validar manejo de selección de idioma

### 7.2 Widget Tests

- [ ] Crear `test/widgets/onboarding_screen_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar renderizado de caja fuerte y mensaje
- [ ] Verificar botón "Inicia sesión" funcional
- [ ] Probar selector de idioma
- [ ] Validar animaciones y transiciones

### 7.3 Integration Tests

- [ ] Crear `test_driver/onboarding_flow_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar flujo completo: onboarding → login
- [ ] Verificar que no se muestra en visitas posteriores
- [ ] Probar en diferentes idiomas y dispositivos

## 8. Integración de Componentes Flutter

- [ ] Integrar OnboardingController con OnboardingScreen
- [ ] Conectar FirstTimeService con navegación desde splash
- [ ] Integrar selector de idioma con sistema de localización
- [ ] Configurar transiciones entre onboarding y login

## 9. Pruebas de Aceptación Mobile

- [ ] **AC1**: Verificar caja fuerte azul con candado como elemento central
- [ ] **AC2**: Confirmar mensaje "Empieza tu camino hacia la tranquilidad financiera"
- [ ] **AC3**: Validar botón "Inicia sesión" corporativo funcional
- [ ] **AC4**: Probar selector idioma (Español) disponible
- [ ] **AC5**: Verificar fondo azul gradiente consistente
- [ ] **AC6**: Confirmar animaciones sutiles sin afectar performance

## 10. Documentación Flutter

- [ ] Añadir dartdoc comments a OnboardingScreen y componentes
- [ ] Documentar lógica de primera vez vs usuario existente
- [ ] Crear README para módulo de onboarding
- [ ] Documentar assets utilizados y especificaciones
- [ ] Añadir guía de personalización de mensaje motivacional

## 11. Refinamiento y Revisión Final Mobile

- [ ] Ejecutar `dart format` en archivos nuevos
- [ ] Ejecutar `dart analyze` y resolver warnings
- [ ] Verificar cumplimiento de convenciones de nomenclatura
- [ ] Realizar code review con enfoque en UX
- [ ] Probar en dispositivos físicos diferentes
- [ ] Verificar accesibilidad con lectores de pantalla
- [ ] Validar mensaje motivacional con stakeholders

---

**Estimación Total:** 5 Story Points | 3 días de desarrollo

**Dependencias Críticas:**

- US-LF-002 (Splash screen) debe estar completo para flujo
- TASK-LF-001 (Paleta de colores corporativa) definida
- Aprobación de mensaje motivacional por equipo de marketing

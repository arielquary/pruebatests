# Plan de Implementación Detallado Flutter - US-LF-005: Tarjeta Bancaria Premium

**ID JIRA:** US-LF-005
**Historia de Usuario:** Tarjeta Bancaria Premium para Información de Cuenta
**Epic Relacionada:** EPIC-LF-003 - Dashboard y Navegación Principal
**Feature Relacionada:** FEAT-LF-004 - Dashboard Principal Renovado

**Imagen de Referencia:** ![Tarjeta Bancaria Premium](../assets/mockups/look-and-feel/tarjeta-bancaria-premium.png)

## Resumen de Análisis de Brechas Flutter

**Análisis de Código Actual:**

- ✅ Archivo `lib/pages/my_cards_screen.dart` existe pero requiere renovación visual completa
- ✅ Componente `lib/components/my_cards_view.dart` disponible como base
- ⚠️ Falta implementación de diseño tipo tarjeta bancaria con chip dorado
- ⚠️ Requiere integración con GetX controller para gestión de estado
- ⚠️ Necesita widgets personalizados para elementos visuales específicos

**Principales Componentes Identificados:**

- `BankCardWidget` - Widget principal de tarjeta bancaria (nuevo)
- `ChipWidget` - Componente del chip dorado (nuevo)
- `UserInfoController` - Controller para datos de usuario (modificar)
- `MyCardsScreen` - Pantalla principal (renovar)

---

## 1. Preparación y Configuración Flutter

- [ ] Crear rama feature/US-LF-005-tarjeta-bancaria desde main
- [ ] Verificar dependencias en pubspec.yaml (get, flutter_svg para iconos)
- [ ] Configurar estructura de carpetas para componentes de tarjeta
- [ ] Revisar assets de iconos y colores corporativos AG
- [ ] Configurar constantes de diseño para tarjeta bancaria

## 2. Diseño UI/UX y Wireframes

- [ ] Revisar mockup de referencia: `tarjeta-bancaria-premium.png`
- [ ] Definir dimensiones y proporciones de tarjeta bancaria
- [ ] Especificar paleta de colores para gradiente azul AG
- [ ] Documentar especificaciones del chip dorado (tamaño, posición)
- [ ] Definir tipografía para nombre, saldo e ID de usuario

## 3. Desarrollo de Widgets y Componentes

### 3.1 Widget Principal de Tarjeta Bancaria

- [ ] Crear `lib/components/bank_card_widget.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar estructura base con Container y decoración
- [ ] Añadir gradiente azul corporativo AG como fondo
- [ ] Configurar esquinas redondeadas y sombra de tarjeta
- [ ] Implementar layout responsive para diferentes pantallas

### 3.2 Componente Chip Dorado

- [ ] Crear `lib/components/chip_widget.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Diseñar chip dorado en esquina superior izquierda
- [ ] Implementar animación sutil de brillo (opcional)
- [ ] Configurar posicionamiento absoluto dentro de tarjeta

### 3.3 Sección de Información de Usuario

- [ ] Crear `lib/components/user_info_section.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar header con nombre completo corporativo
- [ ] Añadir campo "Nombre y Apellido" con estilo definido
- [ ] Crear sección para "Saldo Neto" con formato monetario
- [ ] Implementar campo "Id 000000" con estilo apropiado

### 3.4 Icono de Accesibilidad

- [ ] Añadir icono de accesibilidad en esquina derecha (Ref: L2-01 Widgets Reutilizables)
- [ ] Configurar funcionalidad de accesibilidad al tocarlo
- [ ] Implementar feedback visual para interacción

## 4. Gestión de Estado (Controllers GetX)

### 4.1 UserInfoController

- [ ] Modificar `lib/controllers/user_info_controller.dart` (Ref: L2-02 GetX State Management)
- [ ] Definir estados: idle, loading, success, error para datos de usuario
- [ ] Implementar método `fetchUserInfo()` para obtener datos
- [ ] Añadir método `refreshUserData()` para actualización
- [ ] Configurar variables reactivas: `userName`, `netBalance`, `userId`
- [ ] Implementar formateo de saldo con símbolo de moneda

### 4.2 Integración con Widgets

- [ ] Configurar widgets Obx en BankCardWidget (Ref: L2-02 GetX State Management)
- [ ] Implementar binding de datos reactivos
- [ ] Añadir indicadores de carga durante fetch de datos
- [ ] Configurar manejo de estados de error

## 5. Servicios y Comunicación API

### 5.1 UserDataService

- [ ] Modificar `lib/providers/data_provider.dart` (Ref: L2-03 HTTP Services)
- [ ] Implementar endpoint para datos de tarjeta bancaria
- [ ] Añadir método `getUserCardInfo()` con manejo de errores
- [ ] Configurar caché local para datos de usuario (Ref: L2-05 Local Storage)
- [ ] Implementar serialización de modelo UserCardModel

### 5.2 Modelos de Datos

- [ ] Crear `lib/models/user_card_model.dart` (Ref: L2-06 Data Models Serialization)
- [ ] Definir propiedades: fullName, netBalance, userId, accountType
- [ ] Implementar métodos toJson() y fromJson()
- [ ] Añadir validaciones de datos obligatorios

## 6. Navegación y Routing

- [ ] Verificar integración en `lib/rutas/routes.dart` (Ref: L2-04 Navigation Routing)
- [ ] Confirmar navegación desde dashboard principal
- [ ] Implementar transiciones suaves entre pantallas
- [ ] Configurar parámetros de navegación si es necesario

## 7. Pruebas Flutter

### 7.1 Unit Tests

- [ ] Crear `test/controllers/user_info_controller_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar estados del controller: idle → loading → success
- [ ] Probar escenario de error en fetchUserInfo()
- [ ] Verificar formateo correcto de saldo monetario
- [ ] Probar actualización reactiva de datos

### 7.2 Widget Tests

- [ ] Crear `test/widgets/bank_card_widget_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar renderizado correcto de tarjeta bancaria
- [ ] Verificar posicionamiento del chip dorado
- [ ] Probar responsive design en diferentes tamaños
- [ ] Verificar accesibilidad de elementos

### 7.3 Integration Tests

- [ ] Crear `test_driver/tarjeta_bancaria_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar flujo completo: carga → mostrar tarjeta → interacción
- [ ] Verificar integración con backend para datos reales
- [ ] Probar en dispositivos Android e iOS

## 8. Integración de Componentes Flutter

- [ ] Integrar BankCardWidget con MyCardsScreen (Ref: L2-02 GetX State Management)
- [ ] Conectar UserInfoController con BankCardWidget via Obx
- [ ] Integrar UserDataService con UserInfoController para data fetching
- [ ] Configurar refresh automático de datos al abrir pantalla
- [ ] Implementar manejo de errores de red con UI apropiada

## 9. Pruebas de Aceptación Mobile

- [ ] **AC1**: Verificar diseño tipo tarjeta bancaria con información clara en Android e iOS (Estrategia guiada por L3-02 Testing Flutter)
- [ ] **AC2**: Confirmar chip dorado en esquina superior izquierda en diferentes densidades de pantalla
- [ ] **AC3**: Validar campos "Nombre y Apellido", "Saldo Neto" e "Id 000000" organizados correctamente
- [ ] **AC4**: Probar fondo azul gradiente tarjeta en modo claro y oscuro
- [ ] **AC5**: Verificar esquinas redondeadas y sombra en diferentes dispositivos
- [ ] **AC6**: Confirmar icono accesibilidad funcional en esquina derecha

## 10. Documentación Flutter

- [ ] Añadir dartdoc comments a BankCardWidget y componentes públicos
- [ ] Documentar propiedades de UserCardModel
- [ ] Crear README específico para componente de tarjeta bancaria
- [ ] Documentar paleta de colores y especificaciones de diseño
- [ ] Añadir ejemplos de uso en documentación

## 11. Refinamiento y Revisión Final Mobile

- [ ] Ejecutar `dart format` en todos los archivos modificados
- [ ] Ejecutar `dart analyze` y resolver warnings
- [ ] Verificar cumplimiento de convenciones de nomenclatura Dart (Ref: 220-convenciones-nomenclatura-dart.mdc)
- [ ] Realizar code review con enfoque mobile-first
- [ ] Probar en dispositivos físicos Android e iOS
- [ ] Verificar performance en dispositivos de gama baja
- [ ] Confirmar accesibilidad con lectores de pantalla
- [ ] Validar con stakeholders usando mockup de referencia

---

**Referencias Técnicas:**

- Kata L2-01: Widgets Reutilizables Flutter
- Kata L2-02: GetX State Management
- Kata L2-03: HTTP Services Flutter
- Kata L2-05: Local Storage Flutter
- Kata L2-06: Data Models Serialization
- Kata L3-02: Testing Flutter
- Regla 220: Convenciones Nomenclatura Dart

**Estimación Total:** 8 Story Points | 3-4 días de desarrollo

**Dependencias Críticas:**

- US-LF-004 (Login renovado) debe estar completo
- TASK-LF-001 (Paleta de colores corporativa) definida
- TASK-LF-003 (Widgets base reutilizables) disponibles

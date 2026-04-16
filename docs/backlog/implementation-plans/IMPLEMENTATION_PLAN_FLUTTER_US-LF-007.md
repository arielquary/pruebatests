# Plan de Implementación Detallado Flutter - US-LF-007: Drawer de Navegación Moderno

**ID JIRA:** US-LF-007
**Historia de Usuario:** Drawer de Navegación con Diseño Moderno Corporativo
**Epic Relacionada:** EPIC-LF-003 - Dashboard y Navegación
**Feature Relacionada:** FEAT-LF-003 - Navegación Renovada

**Imagen de Referencia:** ![Drawer Navegación Moderno](../assets/mockups/look-and-feel/drawer-navegacion-moderno.png)

## Resumen de Análisis de Brechas Flutter

**Análisis de Código Actual:**

- ✅ Archivo `lib/components/drawer_component.dart` existe como base
- ✅ Archivo `lib/components/drawer/oval_right_clipper.dart` para diseño
- ⚠️ Requiere renovación visual completa con branding AG
- ⚠️ Necesita actualización de items de menú y iconografía
- ⚠️ Falta integración con nuevos colores corporativos

**Principales Componentes Identificados:**

- `DrawerComponent` - Componente principal (renovar)
- `OvalRightClipper` - Clipper para diseño (verificar)
- `DrawerMenuItem` - Items de menú (renovar)
- `NavigationController` - Controller GetX (modificar)

---

## 1. Preparación y Configuración Flutter

- [ ] Crear rama feature/US-LF-007-drawer-navegacion desde main
- [ ] Verificar dependencias para iconos corporativos
- [ ] Configurar assets de iconos de navegación
- [ ] Revisar estructura de navegación existente
- [ ] Configurar constantes de colores corporativos AG para drawer

## 2. Diseño UI/UX y Wireframes

- [ ] Revisar mockup de referencia: `drawer-navegacion-moderno.png`
- [ ] Definir especificaciones de header con información de usuario
- [ ] Documentar items de menú: Dashboard, Mis Cuentas, Resumen, etc.
- [ ] Especificar iconos corporativos para cada sección
- [ ] Definir colores de selección y estados activos
- [ ] Configurar footer con versión de app y logout

## 3. Desarrollo de Widgets y Componentes

### 3.1 Drawer Principal Renovado

- [ ] Modificar `lib/components/drawer_component.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar header con foto de perfil y datos de usuario
- [ ] Configurar fondo azul gradiente corporativo
- [ ] Actualizar ancho y diseño responsive
- [ ] Optimizar para diferentes tamaños de pantalla

### 3.2 Header de Usuario

- [ ] Crear `lib/components/drawer_user_header.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar avatar de usuario con iniciales o foto
- [ ] Configurar nombre de usuario y información básica
- [ ] Añadir indicador de estado de sesión
- [ ] Implementar tap para editar perfil si es aplicable

### 3.3 Items de Menú Corporativos

- [ ] Crear `lib/components/drawer_menu_item.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar diseño de item con icono y texto
- [ ] Configurar estados: normal, seleccionado, disabled
- [ ] Añadir animaciones sutiles al tocar
- [ ] Implementar indicador visual de sección activa

### 3.4 Footer del Drawer

- [ ] Crear `lib/components/drawer_footer.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar versión de app y información de build
- [ ] Configurar botón de logout con confirmación
- [ ] Añadir enlaces a términos y condiciones si es necesario
- [ ] Implementar información de soporte o contacto

## 4. Gestión de Estado (Controllers GetX)

### 4.1 NavigationController

- [ ] Crear o modificar `lib/controllers/navigation_controller.dart` (Ref: L2-02 GetX State Management)
- [ ] Definir índice de sección activa reactivo
- [ ] Implementar método `navigateToSection()` para cambio de pantalla
- [ ] Configurar estado de drawer abierto/cerrado
- [ ] Añadir manejo de navegación con historial

### 4.2 UserProfileController

- [ ] Integrar con controller de perfil de usuario existente
- [ ] Implementar datos reactivos de usuario para header
- [ ] Configurar actualización automática de información
- [ ] Añadir manejo de avatar y foto de perfil
- [ ] Implementar logout con limpieza de sesión

## 5. Servicios y Comunicación API

### 5.1 Servicio de Navegación

- [ ] Crear `lib/services/navigation_service.dart` (Ref: L2-04 Navigation Routing)
- [ ] Implementar mapeo de rutas para items del drawer
- [ ] Configurar deep linking para secciones específicas
- [ ] Añadir tracking de navegación para analytics
- [ ] Implementar caché de estado de navegación

### 5.2 Servicio de Usuario

- [ ] Integrar con servicio de perfil de usuario existente
- [ ] Implementar carga de datos de usuario para header
- [ ] Configurar actualización periódica de información
- [ ] Añadir manejo de sesión y logout
- [ ] Implementar caché de datos de usuario

## 6. Navegación y Routing

- [ ] Actualizar rutas en `lib/rutas/routes.dart` (Ref: L2-04 Navigation Routing)
- [ ] Configurar navegación para cada item del drawer
- [ ] Implementar cierre automático del drawer tras navegación
- [ ] Añadir manejo de back button en Android
- [ ] Configurar transiciones suaves entre secciones

## 7. Pruebas Flutter

### 7.1 Unit Tests

- [ ] Crear `test/controllers/navigation_controller_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar navegación entre secciones
- [ ] Verificar estado de sección activa
- [ ] Probar manejo de logout y limpieza de sesión
- [ ] Validar mapeo correcto de rutas

### 7.2 Widget Tests

- [ ] Crear `test/widgets/drawer_component_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar renderizado de header con datos de usuario
- [ ] Verificar items de menú y navegación
- [ ] Probar estados activos y seleccionados
- [ ] Validar footer con versión y logout

### 7.3 Integration Tests

- [ ] Crear `test_driver/drawer_navigation_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar navegación completa entre todas las secciones
- [ ] Verificar cierre automático del drawer
- [ ] Probar logout y limpieza de sesión
- [ ] Validar en diferentes dispositivos

## 8. Integración de Componentes Flutter

- [ ] Integrar NavigationController con DrawerComponent
- [ ] Conectar items de menú con sistema de rutas
- [ ] Integrar header con datos de usuario del controller
- [ ] Configurar sincronización con estado global de navegación

## 9. Pruebas de Aceptación Mobile

- [ ] **AC1**: Verificar header con foto de perfil y datos de usuario
- [ ] **AC2**: Confirmar items de menú con iconos corporativos AG
- [ ] **AC3**: Validar navegación funcional a todas las secciones
- [ ] **AC4**: Probar indicador visual de sección activa
- [ ] **AC5**: Verificar fondo azul gradiente corporativo
- [ ] **AC6**: Confirmar footer con versión y botón logout
- [ ] **AC7**: Probar cierre automático tras navegación
- [ ] **AC8**: Validar responsive design en diferentes pantallas

## 10. Documentación Flutter

- [ ] Actualizar dartdoc comments en DrawerComponent
- [ ] Documentar nuevos componentes de navegación
- [ ] Crear README para módulo de navegación
- [ ] Documentar estructura de rutas y navegación
- [ ] Añadir guía de personalización de items de menú

## 11. Refinamiento y Revisión Final Mobile

- [ ] Ejecutar `dart format` en archivos modificados
- [ ] Ejecutar `dart analyze` y resolver warnings
- [ ] Verificar cumplimiento de convenciones de nomenclatura
- [ ] Realizar code review con enfoque en UX
- [ ] Probar navegación en dispositivos físicos
- [ ] Verificar accesibilidad con lectores de pantalla
- [ ] Validar con stakeholders usando mockup de referencia
- [ ] Optimizar animaciones para performance

---

**Estimación Total:** 5 Story Points | 3 días de desarrollo

**Dependencias Críticas:**

- Sistema de rutas existente debe estar estable
- Datos de usuario disponibles en sesión
- TASK-LF-001 (Paleta de colores corporativa) definida
- Definición final de secciones y navegación de la app

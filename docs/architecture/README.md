# Documentación de Arquitectura - PluriOne Mobile App

## 📋 Índice de Documentos

Esta carpeta contiene la documentación completa de arquitectura para la aplicación móvil PluriOne, siguiendo la metodología RaiSE (Rational AI Software Engineering).

### 🏗️ Documentos de Arquitectura

| Documento | Descripción | Estado | Autor |
|-----------|-------------|---------|-------|
| [01-vision-arquitectonica-plurione.md](./01-vision-arquitectonica-plurione.md) | Visión arquitectónica unificada, principios fundamentales y decisiones estructurales | ✅ Completo | RaiSE Architect |
| [02-diseno-tecnico-detallado-plurione.md](./02-diseno-tecnico-detallado-plurione.md) | Diseño técnico detallado, estructura de código y patrones de implementación | ✅ Completo | RaiSE Tech Lead |
| [03-especificacion-apis-plurione.md](./03-especificacion-apis-plurione.md) | Especificación completa de APIs, endpoints y contratos de datos | 🔄 En Progreso | RaiSE Tech Lead |
| [04-plan-implementacion-mvp.md](./04-plan-implementacion-mvp.md) | Plan detallado de implementación del MVP con sprints y entregables | ✅ Completo | RaiSE Tech Lead |
| [05-adr-decisiones-arquitectonicas.md](./05-adr-decisiones-arquitectonicas.md) | Architecture Decision Records con justificaciones y consecuencias | ✅ Completo | RaiSE Architect |
| [06-guia-desarrollo-flutter.md](./06-guia-desarrollo-flutter.md) | Guía específica de desarrollo Flutter con mejores prácticas | 🔄 En Progreso | RaiSE Tech Lead |

## 🎯 Resumen Ejecutivo

### Arquitectura Seleccionada
- **Patrón Principal**: Arquitectura en Capas (4 niveles)
- **State Management**: Provider Pattern
- **Navegación**: GetX
- **Comunicación**: HTTP/REST con backend Java/WebLogic
- **Seguridad**: Flutter Secure Storage + Token-based Auth

### Stack Tecnológico
```
Frontend:     Flutter 3.16+ / Dart 3.2+
State Mgmt:   Provider + GetX (navegación)
HTTP Client:  http package
Storage:      flutter_secure_storage + shared_preferences
Testing:      flutter_test + mockito + integration_test
```

### Principios Arquitectónicos Clave
1. **Separación de Responsabilidades**: 4 capas bien definidas
2. **Gestión de Estado Reactiva**: Provider para estado global
3. **Comunicación Robusta**: APIs REST con manejo de errores
4. **Seguridad por Diseño**: Almacenamiento seguro y validaciones

## 🏛️ Arquitectura de Alto Nivel

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                       │
│  Pages/Screens  │  Components  │  Widgets  │  Navigation    │
│  - SplashScreen │  - Drawer    │  - Cards  │  - Routes      │
│  - LoginPage    │  - Progress  │  - Charts │  - Guards      │
│  - Dashboard    │  - Analytics │  - Forms  │  - Transitions │
│  - Reports      │  - Dialogs   │  - Lists  │  - Deep Links  │
└─────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────┐
│                   BUSINESS LOGIC LAYER                      │
│   Providers     │  Controllers │  Services  │  Validators   │
│  - AuthProvider │  - Dashboard │  - Auth    │  - Form       │
│  - DataProvider │  - Reports   │  - Reports │  - Business   │
│  - UIProvider   │  - Analytics │  - Cache   │  - Security   │
│  - AppProvider  │  - Session   │  - Sync    │  - Data       │
└─────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────┐
│                      DATA LAYER                             │
│   Models        │  Repositories│  Storage   │  Network      │
│  - Usuario      │  - Auth      │  - Secure  │  - HTTP       │
│  - Transaction │  - Reports   │  - Local   │  - GraphQL    │
│  - Chart        │  - Analytics │  - Cache   │  - WebSocket  │
│  - Sesion       │  - Session   │  - Prefs   │  - Retry      │
└─────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────┐
│                  INFRASTRUCTURE LAYER                       │
│  Configuration  │  Utilities   │  Themes    │  Platform     │
│  - AppConfig    │  - Helpers   │  - Colors  │  - Android    │
│  - Environment  │  - Extensions│  - Styles  │  - iOS        │
│  - Constants    │  - Formatters│  - Fonts   │  - Web        │
│  - Secrets      │  - Validators│  - Icons   │  - Desktop    │
└─────────────────────────────────────────────────────────────┘
```

## 📱 Funcionalidades del MVP

### ✅ Incluidas en MVP
- **Splash Screen**: Pantalla de inicio con verificación de auth
- **Login**: Autenticación con backend Java/WebLogic
- **Dashboard Principal**: Vista principal con navegación
- **Análisis de Ingresos**: Pantalla de análisis anual
- **Resumen Estado de Cuenta**: Consulta de saldos y movimientos
- **Drawer Navigation**: Menú lateral de navegación

### ❌ Excluidas del MVP (Fase 2)
- Análisis de Egresos
- Notificaciones Push
- Autenticación Biométrica
- Modo Offline Avanzado
- Reportes PDF

## 🔧 Decisiones Arquitectónicas Principales

### ADR-001: Provider para State Management
**Decisión**: Adoptar Provider como patrón principal de gestión de estado
**Justificación**: Simplicidad, performance, soporte oficial Flutter, compatibilidad con GetX

### ADR-002: Arquitectura en Capas
**Decisión**: Implementar arquitectura en 4 capas
**Justificación**: Mantenibilidad, testabilidad, escalabilidad, separación clara

### ADR-003: HTTP/REST para Backend
**Decisión**: Comunicación HTTP/REST con backend existente
**Justificación**: No requiere cambios backend, protocolo estándar, debugging fácil

### ADR-004: GetX para Navegación
**Decisión**: GetX para navegación y DI, Provider para estado
**Justificación**: API simple, features completas, compatibilidad, productividad

### ADR-005: Flutter Secure Storage
**Decisión**: Almacenamiento seguro para datos sensibles
**Justificación**: Seguridad automática, API simple, compliance financiero

## 🚀 Plan de Implementación

### Sprint 1 - Fundamentos (2 semanas)
- Setup del proyecto y estructura
- Componentes base y servicios core
- Sistema de navegación

### Sprint 2 - Autenticación (2 semanas)
- SplashScreen con auth check
- LoginPage con validaciones
- AuthProvider completo

### Sprint 3 - Dashboard y Navegación (2 semanas)
- Dashboard principal
- Drawer navigation
- Navigation guards

### Sprint 4 - Reportes y Analytics (2 semanas)
- AnalyticsScreen con gráficos
- ResumenEdoCuenta con APIs
- DataProvider completo

## 📊 Métricas de Calidad

### Objetivos Técnicos
- **Performance**: < 3s tiempo de carga
- **Estabilidad**: < 1% crash rate
- **Testing**: > 70% code coverage
- **Calidad**: 0 bugs críticos

### Testing Strategy
- **70% Unit Tests**: Lógica de negocio
- **20% Widget Tests**: Componentes UI
- **10% Integration Tests**: Flujos completos

## 📚 Recursos Adicionales

### Documentación Externa
- [Flutter Documentation](https://docs.flutter.dev/)
- [Provider Package](https://pub.dev/packages/provider)
- [GetX Documentation](https://github.com/jonataslaw/getx)
- [Material Design Guidelines](https://material.io/design)

### Herramientas de Desarrollo
- **IDE**: VS Code + Flutter/Dart extensions
- **Testing**: flutter_test + mockito
- **CI/CD**: GitHub Actions (configurar)
- **Analytics**: Firebase (futuro)

## 🔄 Proceso de Actualización

Este documento y la arquitectura son **documentos vivos** que evolucionan con el proyecto:

1. **Cambios Menores**: Actualización directa con commit
2. **Cambios Mayores**: Nuevo ADR + revisión de arquitecto
3. **Revisiones**: Cada sprint review
4. **Validación**: Tests de arquitectura automatizados

---

**Documentación creada**: 2024-01-15  
**Última actualización**: 2024-01-15  
**Metodología**: RaiSE (Rational AI Software Engineering)  
**Equipo**: RaiSE Architect + RaiSE Tech Lead 
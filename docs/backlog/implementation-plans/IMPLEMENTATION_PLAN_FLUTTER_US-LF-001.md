# Plan de Implementación Detallado Flutter - US-LF-001: Nuevo Icono de Aplicación AG

**ID JIRA:** US-LF-001
**Historia de Usuario:** Nuevo Icono de Aplicación con Identidad AG
**Epic Relacionada:** EPIC-LF-001 - Identidad Visual Corporativa
**Feature Relacionada:** FEAT-LF-001 - Branding Principal

**Imagen de Referencia:** ![Icono AG Triangular](../assets/mockups/look-and-feel/app-icon-ag-triangular.png)

## Resumen de Análisis de Brechas Flutter

**Análisis de Assets Actuales:**

- ✅ Estructura de iconos en `android/app/src/main/res/mipmap-*` existe
- ✅ Configuración iOS en `ios/Runner/Assets.xcassets/AppIcon.appiconset/` disponible
- ⚠️ Iconos actuales no reflejan identidad AG triangular
- ⚠️ Falta configuración de launcher_icons en pubspec.yaml
- ⚠️ Requiere assets en múltiples resoluciones para ambas plataformas

**Principales Componentes Identificados:**

- Assets de iconos en múltiples resoluciones (Android/iOS)
- Configuración flutter_launcher_icons
- Metadatos de aplicación (nombres, descripciones)

---

## 1. Preparación y Configuración Flutter

- [ ] Crear rama feature/US-LF-001-icono-ag desde main
- [ ] Instalar dependencia flutter_launcher_icons en pubspec.yaml
- [ ] Verificar estructura de carpetas de assets
- [ ] Backup de iconos actuales para rollback si es necesario
- [ ] Configurar permisos de escritura en directorios de assets

## 2. Diseño UI/UX y Assets

- [ ] Revisar mockup de referencia: `app-icon-ag-triangular.png`
- [ ] Verificar logo triangular AG en resolución 1024x1024
- [ ] Validar paleta de colores azul corporativo AG
- [ ] Confirmar legibilidad en tamaños pequeños (16x16, 24x24)
- [ ] Preparar variantes para modo claro y oscuro (iOS)

## 3. Generación de Assets Multiplataforma

### 3.1 Configuración de flutter_launcher_icons

- [ ] Añadir configuración en pubspec.yaml (Ref: L2-01 Widgets Reutilizables)
- [ ] Especificar ruta del icono fuente (1024x1024)
- [ ] Configurar generación para Android (adaptive_icon_background/foreground)
- [ ] Configurar generación para iOS (incluyendo todas las resoluciones)
- [ ] Habilitar remove_alpha_ios para compatibilidad

### 3.2 Assets Android

- [ ] Generar iconos para densidades: mdpi, hdpi, xhdpi, xxhdpi, xxxhdpi
- [ ] Crear adaptive icon con background y foreground separados
- [ ] Configurar launcher_icon.png en todas las densidades
- [ ] Verificar compatibilidad con Android 8.0+ (API 26+)

### 3.3 Assets iOS

- [ ] Generar iconos para todos los tamaños requeridos (20x20 a 1024x1024)
- [ ] Crear variantes @1x, @2x, @3x según especificaciones
- [ ] Configurar Contents.json con metadatos correctos
- [ ] Verificar compatibilidad con iOS 13+ y diferentes dispositivos

## 4. Configuración de Metadatos

### 4.1 Android Configuration

- [ ] Actualizar android:label en AndroidManifest.xml si es necesario
- [ ] Verificar android:icon apunta a recursos correctos
- [ ] Confirmar configuración en build.gradle para release
- [ ] Validar roundIcon para dispositivos que lo soporten

### 4.2 iOS Configuration

- [ ] Actualizar CFBundleDisplayName en Info.plist si es necesario
- [ ] Verificar CFBundleIconFiles apunta a iconos correctos
- [ ] Confirmar configuración para App Store submission
- [ ] Validar configuración de Spotlight y Settings icons

## 5. Pruebas de Iconos

### 5.1 Pruebas de Generación

- [ ] Ejecutar flutter packages pub run flutter_launcher_icons:main
- [ ] Verificar generación exitosa en ambas plataformas
- [ ] Confirmar que no hay errores de resolución o formato
- [ ] Validar que se mantienen colores corporativos AG

### 5.2 Pruebas Visuales

- [ ] Probar en emulador Android (diferentes densidades)
- [ ] Probar en simulador iOS (diferentes dispositivos)
- [ ] Verificar en dispositivos físicos si están disponibles
- [ ] Confirmar legibilidad en diferentes fondos de pantalla
- [ ] Probar en modo oscuro (iOS) y temas (Android)

## 6. Validación de Store Guidelines

### 6.1 Google Play Store

- [ ] Verificar cumplimiento de guidelines de iconos de Google Play
- [ ] Confirmar que el icono no viola políticas de marca
- [ ] Validar que adaptive icon funciona correctamente
- [ ] Probar preview en Google Play Console (si disponible)

### 6.2 Apple App Store

- [ ] Verificar cumplimiento de Human Interface Guidelines
- [ ] Confirmar que el icono cumple criterios de calidad de Apple
- [ ] Validar que no hay elementos prohibidos o confusos
- [ ] Probar preview en App Store Connect (si disponible)

## 7. Pruebas de Integración

### 7.1 Build y Deploy

- [ ] Crear build de debug con nuevos iconos
- [ ] Probar instalación en dispositivos de prueba
- [ ] Verificar que el icono aparece correctamente en launcher
- [ ] Confirmar que no hay regresiones en funcionalidad

### 7.2 Pruebas de Usuario

- [ ] Validar reconocimiento de marca AG con stakeholders
- [ ] Confirmar que el icono transmite confianza financiera
- [ ] Verificar distinguibilidad de otras apps financieras
- [ ] Probar con usuarios reales si es posible

## 8. Documentación y Assets

- [ ] Documentar proceso de generación de iconos
- [ ] Crear README para futuros cambios de iconografía
- [ ] Guardar assets fuente en repositorio de diseño
- [ ] Documentar paleta de colores AG utilizada
- [ ] Crear guía para mantenimiento de iconos

## 9. Pruebas de Aceptación Mobile

- [ ] **AC1**: Verificar logo triangular AG en azul en todas las plataformas
- [ ] **AC2**: Confirmar legibilidad en todos los tamaños (16x16 a 1024x1024)
- [ ] **AC3**: Validar compatibilidad iOS/Android sin distorsiones
- [ ] **AC4**: Probar cumplimiento con guidelines de App Store/Google Play
- [ ] **AC5**: Verificar calidad visual en diferentes densidades de pantalla

## 10. Deployment y Rollback

### 10.1 Preparación para Release

- [ ] Crear build de release con iconos finales
- [ ] Preparar assets para submission a stores
- [ ] Documentar cambios para release notes
- [ ] Configurar gradual rollout si es necesario

### 10.2 Plan de Rollback

- [ ] Mantener backup de iconos anteriores
- [ ] Documentar proceso de reversión rápida
- [ ] Preparar comunicación en caso de problemas
- [ ] Definir criterios para activar rollback

## 11. Refinamiento y Revisión Final

- [ ] Ejecutar flutter clean && flutter pub get
- [ ] Regenerar iconos con comando final
- [ ] Verificar que no hay warnings en build
- [ ] Realizar code review de cambios en configuración
- [ ] Probar en dispositivos de diferentes gamas
- [ ] Confirmar con equipo de branding AG
- [ ] Validar con stakeholders finales

---

**Estimación Total:** 2 Story Points | 1-2 días de desarrollo

**Dependencias Críticas:**

- TASK-LF-001 (Paleta de colores corporativa AG) definida
- TASK-LF-002 (Assets gráficos en múltiples resoluciones) disponibles
- Aprobación final de logo triangular AG por equipo de branding

**Archivos Principales Modificados:**

- `pubspec.yaml` (configuración flutter_launcher_icons)
- `android/app/src/main/res/mipmap-*/` (iconos Android)
- `ios/Runner/Assets.xcassets/AppIcon.appiconset/` (iconos iOS)

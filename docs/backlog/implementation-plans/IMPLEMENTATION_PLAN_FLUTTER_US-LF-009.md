# Plan de Implementación Detallado Flutter - US-LF-009: Análisis Anual de Ingresos

**ID JIRA:** US-LF-009
**Historia de Usuario:** Análisis Anual de Ingresos con Gráficos Modernos
**Epic Relacionada:** EPIC-LF-004 - Módulos Financieros
**Feature Relacionada:** FEAT-LF-004 - Analytics Financieros

**Imagen de Referencia:** ![Análisis Ingresos Gráfico](../assets/mockups/look-and-feel/analisis-ingresos-grafico.png)

## Resumen de Análisis de Brechas Flutter

**Análisis de Código Actual:**

- ✅ Archivo `lib/pages/analytics_screen.dart` existe como base
- ✅ Archivo `lib/components/analytics_view.dart` disponible
- ✅ Modelo `lib/models/chart.dart` para datos de gráficos
- ⚠️ Requiere renovación visual completa con gráficos modernos
- ⚠️ Necesita actualización de librería de charts (fl_chart)
- ⚠️ Falta integración con nuevos colores corporativos

**Principales Componentes Identificados:**

- `AnalyticsScreen` - Pantalla principal (renovar)
- `AnalyticsView` - Vista de análisis (renovar)
- `IncomeBarChart` - Gráfico de barras (nuevo)
- `AnalyticsController` - Controller GetX (modificar)

---

## 1. Preparación y Configuración Flutter

- [ ] Crear rama feature/US-LF-009-analisis-ingresos desde main
- [ ] Verificar y actualizar dependencia `fl_chart` en pubspec.yaml
- [ ] Configurar assets de iconos para analytics
- [ ] Revisar modelo de datos de chart existente
- [ ] Configurar constantes de colores para gráficos corporativos

## 2. Diseño UI/UX y Wireframes

- [ ] Revisar mockup de referencia: `analisis-ingresos-grafico.png`
- [ ] Definir especificaciones de gráfico de barras mensual
- [ ] Documentar colores azules corporativos para barras
- [ ] Especificar etiquetas de meses y valores
- [ ] Definir interacciones táctiles en gráfico
- [ ] Configurar header con título y selector de año

## 3. Desarrollo de Widgets y Componentes

### 3.1 Pantalla de Analytics Renovada

- [ ] Modificar `lib/pages/analytics_screen.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar AppBar con branding corporativo AG
- [ ] Configurar fondo azul gradiente corporativo
- [ ] Actualizar estructura para nuevos gráficos
- [ ] Añadir navegación entre ingresos y egresos

### 3.2 Vista de Análisis de Ingresos

- [ ] Modificar `lib/components/analytics_view.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar header con total anual y variación
- [ ] Configurar selector de año con navegación
- [ ] Añadir indicadores de período anterior
- [ ] Implementar resumen estadístico (promedio, máximo, mínimo)

### 3.3 Gráfico de Barras Moderno

- [ ] Crear `lib/components/income_bar_chart.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar gráfico de barras con fl_chart
- [ ] Configurar colores azules corporativos graduales
- [ ] Añadir animaciones de aparición y interacción
- [ ] Implementar tooltips informativos al tocar barras

### 3.4 Controles de Navegación

- [ ] Crear `lib/components/analytics_controls.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar selector de año con flechas
- [ ] Configurar botones para cambiar entre ingresos/egresos
- [ ] Añadir botón de exportar o compartir si es necesario
- [ ] Implementar indicador de carga durante cambios

## 4. Gestión de Estado (Controllers GetX)

### 4.1 AnalyticsController

- [ ] Modificar controller existente o crear `lib/controllers/analytics_controller.dart` (Ref: L2-02 GetX State Management)
- [ ] Definir estados: loading, loaded, empty, error
- [ ] Implementar datos reactivos de ingresos por mes
- [ ] Añadir método `loadIncomeAnalytics(year)` para cargar datos
- [ ] Configurar cambio de año y recarga automática

### 4.2 Gestión de Datos de Gráficos

- [ ] Implementar transformación de datos para fl_chart
- [ ] Añadir cálculos de totales, promedios y variaciones
- [ ] Configurar formateo de datos para visualización
- [ ] Implementar caché de datos por año
- [ ] Añadir validación de rangos de años disponibles

## 5. Servicios y Comunicación API

### 5.1 Servicio de Analytics

- [ ] Crear o modificar `lib/services/analytics_service.dart` (Ref: L2-03 HTTP Services)
- [ ] Implementar llamada API para obtener ingresos anuales
- [ ] Configurar parámetros de año y filtros
- [ ] Añadir caché local para mejorar performance
- [ ] Implementar manejo de errores específicos de analytics

### 5.2 Procesamiento de Datos

- [ ] Crear `lib/utils/chart_data_processor.dart` (Ref: L2-06 Utils)
- [ ] Implementar transformación de datos de API a formato de gráfico
- [ ] Configurar agrupación por meses
- [ ] Añadir cálculos estadísticos (promedio, tendencias)
- [ ] Implementar formateo de montos para visualización

## 6. Navegación y Routing

- [ ] Configurar navegación desde tarjeta "Mis Cuentas" en dashboard
- [ ] Implementar navegación entre análisis de ingresos y egresos
- [ ] Añadir deep linking para años específicos
- [ ] Configurar navegación a detalle mensual si es necesario

## 7. Pruebas Flutter

### 7.1 Unit Tests

- [ ] Crear `test/controllers/analytics_controller_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar carga de datos de analytics desde API
- [ ] Verificar cálculos estadísticos y transformaciones
- [ ] Probar cambio de años y recarga de datos
- [ ] Validar formateo de datos para gráficos

### 7.2 Widget Tests

- [ ] Crear `test/widgets/income_bar_chart_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar renderizado de gráfico de barras
- [ ] Verificar colores corporativos en barras
- [ ] Probar interacciones táctiles y tooltips
- [ ] Validar animaciones y transiciones

### 7.3 Integration Tests

- [ ] Crear `test_driver/analytics_flow_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar navegación desde dashboard a analytics
- [ ] Verificar cambio de años y actualización de datos
- [ ] Probar navegación entre ingresos y egresos
- [ ] Validar performance con datos grandes

## 8. Integración de Componentes Flutter

- [ ] Integrar AnalyticsController con componentes de gráficos
- [ ] Conectar servicio de API con controller
- [ ] Integrar procesamiento de datos con fl_chart
- [ ] Configurar navegación desde dashboard

## 9. Pruebas de Aceptación Mobile

- [ ] **AC1**: Verificar gráfico de barras mensual con colores corporativos
- [ ] **AC2**: Confirmar selector de año funcional con navegación
- [ ] **AC3**: Validar tooltips informativos al tocar barras
- [ ] **AC4**: Probar header con total anual y variación
- [ ] **AC5**: Verificar animaciones suaves en gráfico
- [ ] **AC6**: Confirmar navegación desde tarjeta "Mis Cuentas"
- [ ] **AC7**: Probar estados de carga y error
- [ ] **AC8**: Validar formato correcto de montos

## 10. Documentación Flutter

- [ ] Actualizar dartdoc comments en componentes de analytics
- [ ] Documentar integración con fl_chart
- [ ] Crear README para módulo de analytics financieros
- [ ] Documentar procesamiento de datos y cálculos
- [ ] Añadir guía de personalización de gráficos

## 11. Refinamiento y Revisión Final Mobile

- [ ] Ejecutar `dart format` en archivos modificados
- [ ] Ejecutar `dart analyze` y resolver warnings
- [ ] Verificar cumplimiento de convenciones de nomenclatura
- [ ] Realizar code review con enfoque en performance de gráficos
- [ ] Probar con diferentes rangos de datos y años
- [ ] Verificar accesibilidad con lectores de pantalla
- [ ] Validar con stakeholders usando mockup de referencia
- [ ] Optimizar animaciones para dispositivos de gama baja

---

**Estimación Total:** 8 Story Points | 4 días de desarrollo

**Dependencias Críticas:**

- US-LF-005 (Tarjeta bancaria) debe estar completo para navegación
- API de analytics backend disponible y documentada
- Actualización de fl_chart a versión estable reciente
- TASK-LF-001 (Paleta de colores corporativa) definida

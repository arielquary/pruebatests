# Plan de Implementación Detallado Flutter - US-LF-010: Análisis Anual de Egresos

**ID JIRA:** US-LF-010
**Historia de Usuario:** Análisis Anual de Egresos con Gráficos Modernos
**Epic Relacionada:** EPIC-LF-004 - Módulos Financieros
**Feature Relacionada:** FEAT-LF-004 - Analytics Financieros

**Imagen de Referencia:** ![Análisis Egresos Gráfico](../assets/mockups/look-and-feel/analisis-egresos-grafico.png)

## Resumen de Análisis de Brechas Flutter

**Análisis de Código Actual:**

- ✅ Archivo `lib/components/expenses_view.dart` existe como base
- ✅ Modelo `lib/models/expenses.dart` disponible
- ✅ Infraestructura de analytics de US-LF-009 reutilizable
- ⚠️ Requiere renovación visual completa con gráficos modernos
- ⚠️ Necesita actualización de componente de egresos
- ⚠️ Falta integración con colores diferenciados para egresos

**Principales Componentes Identificados:**

- `ExpensesView` - Vista de egresos (renovar)
- `ExpenseBarChart` - Gráfico de barras egresos (nuevo)
- `ExpenseAnalyticsController` - Controller específico (nuevo)
- `ExpenseModel` - Modelo de datos (verificar)

---

## 1. Preparación y Configuración Flutter

- [ ] Crear rama feature/US-LF-010-analisis-egresos desde main
- [ ] Verificar dependencia `fl_chart` ya configurada en US-LF-009
- [ ] Configurar assets de iconos específicos para egresos
- [ ] Revisar modelo de datos de expenses existente
- [ ] Configurar constantes de colores rojos/naranjas para egresos

## 2. Diseño UI/UX y Wireframes

- [ ] Revisar mockup de referencia: `analisis-egresos-grafico.png`
- [ ] Definir especificaciones de gráfico de barras para egresos
- [ ] Documentar colores rojos/naranjas corporativos para barras
- [ ] Especificar categorización de egresos si es aplicable
- [ ] Definir interacciones y tooltips específicos de egresos
- [ ] Configurar navegación desde análisis de ingresos

## 3. Desarrollo de Widgets y Componentes

### 3.1 Vista de Egresos Renovada

- [ ] Modificar `lib/components/expenses_view.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar header con total anual de egresos
- [ ] Configurar indicadores de variación vs año anterior
- [ ] Añadir resumen de categorías principales de gastos
- [ ] Implementar diseño coherente con análisis de ingresos

### 3.2 Gráfico de Barras de Egresos

- [ ] Crear `lib/components/expense_bar_chart.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar gráfico de barras con colores rojos/naranjas
- [ ] Configurar animaciones consistentes con ingresos
- [ ] Añadir tooltips específicos para egresos
- [ ] Implementar interacciones táctiles para detalle mensual

### 3.3 Categorización de Egresos

- [ ] Crear `lib/components/expense_categories.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar lista de principales categorías de gastos
- [ ] Configurar iconos específicos por categoría
- [ ] Añadir porcentajes de participación por categoría
- [ ] Implementar navegación a detalle de categoría

### 3.4 Controles de Navegación Egresos

- [ ] Reutilizar `lib/components/analytics_controls.dart` de US-LF-009
- [ ] Configurar toggle entre ingresos y egresos
- [ ] Añadir selector de año específico para egresos
- [ ] Implementar botón de comparación ingresos vs egresos
- [ ] Configurar exportación de datos de egresos

## 4. Gestión de Estado (Controllers GetX)

### 4.1 ExpenseAnalyticsController

- [ ] Crear `lib/controllers/expense_analytics_controller.dart` (Ref: L2-02 GetX State Management)
- [ ] Definir estados específicos para egresos: loading, loaded, empty, error
- [ ] Implementar datos reactivos de egresos por mes y categoría
- [ ] Añadir método `loadExpenseAnalytics(year)` para cargar datos
- [ ] Configurar sincronización con AnalyticsController principal

### 4.2 Gestión de Categorías

- [ ] Implementar categorización automática de egresos
- [ ] Añadir filtrado por categorías principales
- [ ] Configurar cálculos de tendencias por categoría
- [ ] Implementar comparación mes a mes por categoría
- [ ] Añadir alertas de gastos inusuales si es aplicable

## 5. Servicios y Comunicación API

### 5.1 Servicio de Egresos

- [ ] Crear o modificar `lib/services/expense_service.dart` (Ref: L2-03 HTTP Services)
- [ ] Implementar llamada API para obtener egresos anuales
- [ ] Configurar parámetros de categorización y filtros
- [ ] Añadir caché específico para datos de egresos
- [ ] Implementar sincronización con servicio de ingresos

### 5.2 Procesamiento de Datos de Egresos

- [ ] Extender `lib/utils/chart_data_processor.dart` para egresos
- [ ] Implementar categorización automática de transacciones
- [ ] Configurar cálculos específicos de egresos (promedio, picos)
- [ ] Añadir comparación ingresos vs egresos
- [ ] Implementar detección de patrones de gasto

## 6. Navegación y Routing

- [ ] Configurar navegación desde análisis de ingresos
- [ ] Implementar toggle suave entre ingresos y egresos
- [ ] Añadir navegación a detalle de categorías
- [ ] Configurar deep linking para egresos por año

## 7. Pruebas Flutter

### 7.1 Unit Tests

- [ ] Crear `test/controllers/expense_analytics_controller_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar carga de datos de egresos desde API
- [ ] Verificar categorización automática de gastos
- [ ] Probar cálculos de tendencias y comparaciones
- [ ] Validar sincronización con controller de ingresos

### 7.2 Widget Tests

- [ ] Crear `test/widgets/expense_bar_chart_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar renderizado de gráfico con colores de egresos
- [ ] Verificar tooltips específicos de egresos
- [ ] Probar categorización visual
- [ ] Validar navegación entre ingresos y egresos

### 7.3 Integration Tests

- [ ] Extender `test_driver/analytics_flow_test.dart` para egresos
- [ ] Probar navegación completa ingresos → egresos
- [ ] Verificar comparación ingresos vs egresos
- [ ] Probar filtrado por categorías
- [ ] Validar performance con datos grandes de egresos

## 8. Integración de Componentes Flutter

- [ ] Integrar ExpenseAnalyticsController con componentes de UI
- [ ] Conectar con infraestructura de analytics existente
- [ ] Integrar categorización con visualización
- [ ] Configurar navegación fluida con análisis de ingresos

## 9. Pruebas de Aceptación Mobile

- [ ] **AC1**: Verificar gráfico de barras de egresos con colores diferenciados
- [ ] **AC2**: Confirmar navegación fluida desde análisis de ingresos
- [ ] **AC3**: Validar categorización de egresos funcional
- [ ] **AC4**: Probar tooltips informativos específicos de gastos
- [ ] **AC5**: Verificar total anual y variaciones de egresos
- [ ] **AC6**: Confirmar selector de año coherente con ingresos
- [ ] **AC7**: Probar comparación visual ingresos vs egresos
- [ ] **AC8**: Validar estados de carga y error específicos

## 10. Documentación Flutter

- [ ] Actualizar dartdoc comments en componentes de egresos
- [ ] Documentar categorización automática de gastos
- [ ] Extender README de analytics para incluir egresos
- [ ] Documentar integración con análisis de ingresos
- [ ] Añadir guía de personalización de categorías

## 11. Refinamiento y Revisión Final Mobile

- [ ] Ejecutar `dart format` en archivos modificados
- [ ] Ejecutar `dart analyze` y resolver warnings
- [ ] Verificar cumplimiento de convenciones de nomenclatura
- [ ] Realizar code review con enfoque en coherencia con ingresos
- [ ] Probar navegación fluida entre ingresos y egresos
- [ ] Verificar accesibilidad con lectores de pantalla
- [ ] Validar con stakeholders usando mockup de referencia
- [ ] Optimizar performance para carga simultánea de datos

---

**Estimación Total:** 8 Story Points | 4 días de desarrollo

**Dependencias Críticas:**

- US-LF-009 (Análisis Ingresos) debe estar completo para navegación
- Infraestructura de analytics y fl_chart configurada
- API de egresos backend disponible y documentada
- Definición de categorías de egresos y clasificación

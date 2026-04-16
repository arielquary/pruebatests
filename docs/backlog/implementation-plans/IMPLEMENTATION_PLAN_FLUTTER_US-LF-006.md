# Plan de Implementación Detallado Flutter - US-LF-006: Movimientos Recientes Renovados

**ID JIRA:** US-LF-006
**Historia de Usuario:** Movimientos Recientes con Diseño Corporativo
**Epic Relacionada:** EPIC-LF-003 - Dashboard y Navegación
**Feature Relacionada:** FEAT-LF-003 - Dashboard Financiero

**Imagen de Referencia:** ![Movimientos Recientes](../assets/mockups/look-and-feel/movimientos-recientes.png)

## Resumen de Análisis de Brechas Flutter

**Análisis de Código Actual:**

- ✅ Archivo `lib/components/recent_transaction_view.dart` existe como base
- ✅ Modelo `lib/models/transaction.dart` disponible
- ⚠️ Requiere renovación visual completa con branding AG
- ⚠️ Necesita actualización de layout de tarjetas de transacciones
- ⚠️ Falta integración con nuevos colores corporativos

**Principales Componentes Identificados:**

- `RecentTransactionView` - Componente principal (renovar)
- `TransactionCard` - Tarjeta individual (renovar)
- `TransactionController` - Controller GetX (modificar)
- `TransactionModel` - Modelo de datos (verificar)

---

## 1. Preparación y Configuración Flutter

- [ ] Crear rama feature/US-LF-006-movimientos-recientes desde main
- [ ] Verificar dependencias para iconos y animaciones
- [ ] Configurar assets de iconos de transacciones
- [ ] Revisar modelo de datos de transacciones existente
- [ ] Configurar constantes de colores para diferentes tipos de transacciones

## 2. Diseño UI/UX y Wireframes

- [ ] Revisar mockup de referencia: `movimientos-recientes.png`
- [ ] Definir especificaciones de tarjetas de transacciones individuales
- [ ] Documentar iconos para diferentes tipos de movimientos
- [ ] Especificar colores para ingresos (verde) y egresos (rojo)
- [ ] Definir formato de fechas y montos
- [ ] Configurar layout de lista scrolleable

## 3. Desarrollo de Widgets y Componentes

### 3.1 Vista Principal de Movimientos

- [ ] Modificar `lib/components/recent_transaction_view.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar header "Movimientos Recientes" con estilo corporativo
- [ ] Configurar lista scrolleable de transacciones
- [ ] Añadir estados de carga y vacío
- [ ] Implementar pull-to-refresh para actualizar datos

### 3.2 Tarjeta de Transacción Individual

- [ ] Crear `lib/components/transaction_card.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar diseño de tarjeta con sombra sutil
- [ ] Configurar icono de tipo de transacción (ingreso/egreso)
- [ ] Añadir descripción, fecha y monto formateado
- [ ] Implementar colores diferenciados por tipo de movimiento

### 3.3 Estados de Lista

- [ ] Crear `lib/components/transaction_list_states.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar estado de carga con shimmer effect
- [ ] Configurar estado vacío con mensaje motivacional
- [ ] Añadir estado de error con opción de reintentar
- [ ] Implementar indicador de carga al final de lista (paginación)

### 3.4 Filtros y Búsqueda (Opcional)

- [ ] Crear `lib/components/transaction_filters.dart` (Ref: L2-01 Widgets Reutilizables)
- [ ] Implementar filtro por tipo (ingreso/egreso/todos)
- [ ] Añadir filtro por rango de fechas
- [ ] Configurar búsqueda por descripción
- [ ] Implementar chips de filtros activos

## 4. Gestión de Estado (Controllers GetX)

### 4.1 TransactionController

- [ ] Modificar controller existente o crear `lib/controllers/transaction_controller.dart` (Ref: L2-02 GetX State Management)
- [ ] Definir estados: loading, loaded, empty, error
- [ ] Implementar lista reactiva de transacciones
- [ ] Añadir método `loadRecentTransactions()` para cargar datos
- [ ] Configurar paginación y refresh de datos

### 4.2 Filtrado y Búsqueda

- [ ] Implementar filtros reactivos para tipo de transacción
- [ ] Añadir búsqueda en tiempo real por descripción
- [ ] Configurar filtro por rango de fechas
- [ ] Implementar reset de filtros
- [ ] Añadir persistencia de filtros preferidos

## 5. Servicios y Comunicación API

### 5.1 Servicio de Transacciones

- [ ] Crear o modificar `lib/services/transaction_service.dart` (Ref: L2-03 HTTP Services)
- [ ] Implementar llamada API para obtener movimientos recientes
- [ ] Configurar paginación para listas grandes
- [ ] Añadir caché local para mejorar performance
- [ ] Implementar sincronización en background

### 5.2 Formateo de Datos

- [ ] Crear `lib/utils/transaction_formatter.dart` (Ref: L2-06 Utils)
- [ ] Implementar formateo de montos con moneda mexicana
- [ ] Configurar formateo de fechas localizadas
- [ ] Añadir formateo de descripciones de transacciones
- [ ] Implementar categorización automática de movimientos

## 6. Navegación y Routing

- [ ] Configurar navegación a detalle de transacción si es necesario
- [ ] Implementar deep linking para transacciones específicas
- [ ] Añadir navegación a filtros avanzados
- [ ] Configurar compartir transacciones si es aplicable

## 7. Pruebas Flutter

### 7.1 Unit Tests

- [ ] Crear `test/controllers/transaction_controller_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar carga de transacciones desde API
- [ ] Verificar filtrado y búsqueda de transacciones
- [ ] Probar formateo de montos y fechas
- [ ] Validar manejo de estados de error

### 7.2 Widget Tests

- [ ] Crear `test/widgets/transaction_card_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar renderizado de tarjetas de transacciones
- [ ] Verificar colores correctos para ingresos/egresos
- [ ] Probar estados de carga y vacío
- [ ] Validar pull-to-refresh funcional

### 7.3 Integration Tests

- [ ] Crear `test_driver/transactions_flow_test.dart` (Ref: L3-02 Testing Flutter)
- [ ] Probar carga y visualización de transacciones
- [ ] Verificar filtrado y búsqueda end-to-end
- [ ] Probar performance con listas grandes
- [ ] Validar en diferentes dispositivos

## 8. Integración de Componentes Flutter

- [ ] Integrar TransactionController con RecentTransactionView
- [ ] Conectar servicio de API con controller
- [ ] Integrar formateo de datos con componentes de UI
- [ ] Configurar refresh automático desde dashboard

## 9. Pruebas de Aceptación Mobile

- [ ] **AC1**: Verificar lista de movimientos recientes con diseño corporativo
- [ ] **AC2**: Confirmar tarjetas individuales con iconos y colores diferenciados
- [ ] **AC3**: Validar formato correcto de fechas y montos en pesos mexicanos
- [ ] **AC4**: Probar pull-to-refresh para actualizar datos
- [ ] **AC5**: Verificar estados de carga, vacío y error
- [ ] **AC6**: Confirmar scroll suave en listas largas
- [ ] **AC7**: Probar filtros por tipo de transacción (si implementados)

## 10. Documentación Flutter

- [ ] Actualizar dartdoc comments en RecentTransactionView
- [ ] Documentar nuevos componentes de tarjetas
- [ ] Crear README para módulo de transacciones
- [ ] Documentar integración con API de transacciones
- [ ] Añadir guía de personalización de formatos

## 11. Refinamiento y Revisión Final Mobile

- [ ] Ejecutar `dart format` en archivos modificados
- [ ] Ejecutar `dart analyze` y resolver warnings
- [ ] Verificar cumplimiento de convenciones de nomenclatura
- [ ] Realizar code review con enfoque en performance
- [ ] Probar con listas grandes de transacciones
- [ ] Verificar accesibilidad con lectores de pantalla
- [ ] Validar con stakeholders usando mockup de referencia
- [ ] Optimizar para diferentes tamaños de pantalla

---

**Estimación Total:** 5 Story Points | 3 días de desarrollo

**Dependencias Críticas:**

- US-LF-005 (Tarjeta bancaria) debe estar completo para integración dashboard
- API de transacciones backend disponible y documentada
- TASK-LF-001 (Paleta de colores corporativa) definida
- Definición de tipos de transacciones y categorías

# Product Requirements Document (PRD) & MVP: PluriOne Mobile App
## Consulta de Información Financiera y Análisis de Cuentas
### Epic: Aplicación Móvil para Participantes de Fondos
### ID: PLU-MVP-001
### Creado: 21 Diciembre 2024
### Autor: RaiSE Tech Lead Agent

## 1. Introducción y Contexto del Producto

**PluriOne** es una plataforma financiera utilizada por grupos financieros en México para la administración de fondos, cajas de ahorro y planes de pensiones, entre otros. La plataforma permite crear diversos sistemas financieros mediante la personalización de reglas de negocio.

Este documento describe los requisitos y especificaciones del MVP para la aplicación móvil de PluriOne. **El propósito de esta aplicación es servir como una herramienta de consulta** para que los participantes puedan revisar reportes e información de sus cuentas.

### 1.1 Audiencia Objetivo
Los usuarios principales de esta aplicación son los **participantes** de los fondos, cajas de ahorro o planes de pensiones administrados en la plataforma PluriOne.

### 1.2 Arquitectura del Sistema
La aplicación móvil se conectará a la infraestructura de backend existente de PluriOne. La plataforma actual está construida en Java, utiliza una base de datos Oracle y se conecta a través de un servicio WebLogic.

### 1.3 Alcance Funcional
La aplicación se centrará en la consulta de información. **Las funciones de administración se realizan exclusivamente a través de la plataforma web de administración.**

## 🎯 Historia de Usuario Principal

**YO COMO** participante de fondos, cajas de ahorro o planes de pensiones **QUIERO** contar con una aplicación móvil nativa **PARA** consultar información de mis cuentas, revisar reportes financieros y analizar mis aportaciones y rendimientos **DE MANERA QUE** pueda tomar decisiones informadas sobre mis inversiones y ahorros.

## 💎 CRITERIOS DE ACEPTACIÓN 💎

### Acceso y Autenticación
La aplicación debe funcionar para todos los participantes registrados en la plataforma PluriOne. El acceso será mediante credenciales de usuario proporcionadas por su grupo financiero.

### Navegación Principal
La aplicación debe permitir al participante navegar a través de dos opciones principales:
1. **Dashboard Principal** - Vista central con tarjetas de acceso rápido
2. **Menú Lateral (Drawer)** - Navegación completa a todas las secciones

### Estructura del Dashboard Principal
El dashboard incluirá las siguientes tarjetas de acceso:
1. **Mis Cuentas** - Acceso a análisis financieros
2. **Resumen Rápido** - Vista general de saldos
3. **Notificaciones** - Alertas y comunicados importantes
4. **Ayuda** - Soporte y guías de uso

### Menú Lateral (Drawer)
El drawer incluirá las siguientes opciones:
1. **Resumen de Estado de Cuenta** - Información detallada de saldos
2. **Análisis Anuales** - Reportes de ingresos y rendimientos
3. **Configuración** - Preferencias de la aplicación
4. **Acerca de** - Información de la app y términos
5. **Cerrar Sesión** - Terminar sesión segura

### Gestión de Sesión
La aplicación cuenta con una opción que permite terminar la sesión de manera segura. Adicionalmente, tras un periodo de inactividad (definido por las políticas de seguridad financiera), la aplicación debe cerrar la sesión automáticamente para proteger los datos del participante.

### Funcionalidad "Mis Cuentas"
Al hacer clic en la tarjeta "Mis Cuentas" desde el dashboard principal, el participante accederá a:

**Análisis Anual de Ingresos** que incluirá:
- Visualización gráfica de aportaciones anuales
- Desglose mensual de contribuciones
- Comparativo con años anteriores
- Proyecciones de crecimiento
- Filtros por periodo y tipo de aportación

### Resumen de Estado de Cuenta
Accesible desde el drawer, esta sección permitirá consultar:

**Información Financiera Detallada:**
1. **Saldo de Aportaciones** - Monto total acumulado
2. **Rendimientos Generados** - Ganancias por inversiones
3. **Aportaciones del Periodo** - Contribuciones recientes
4. **Historial de Movimientos** - Registro de transacciones
5. **Distribución de Inversiones** - Portafolio de fondos

**Validaciones y Seguridad:**
- Todos los datos deben ser validados contra la base de datos Oracle
- La información debe sincronizarse con el sistema central PluriOne
- Se debe mantener consistencia con la plataforma web de administración
- Implementar encriptación para datos sensibles

### Análisis y Reportes
La aplicación debe permitir generar y consultar:

**Reportes Disponibles:**
1. **Análisis Anual de Ingresos** - Resumen de aportaciones y rendimientos
2. **Estado de Cuenta Detallado** - Información completa de la cuenta
3. **Proyecciones de Ahorro** - Estimaciones de crecimiento futuro
4. **Comparativos de Performance** - Rendimiento vs benchmarks

**Filtros y Personalización:**
- Filtrado por rango de fechas
- Selección de tipo de movimiento
- Agrupación por categorías
- Exportación de datos (futura implementación)

### Funcionalidad "Acerca de"
Se requiere que el participante pueda consultar la opción "Acerca de", que permita conocer:
- La versión de la aplicación
- Los términos y condiciones de uso
- Las políticas de privacidad
- Información de contacto del grupo financiero
- Enlaces a recursos adicionales

### Sistema de Ayuda
La aplicación debe contar con un sistema de ayuda integrado que incluya:
- Guías paso a paso para cada funcionalidad
- Preguntas frecuentes (FAQ)
- Tooltips contextuales
- Videos tutoriales (enlaces externos)
- Información de contacto para soporte técnico

### Dashboard y Navegación
Al acceder a la aplicación, después del login, el participante verá:

**Dashboard Principal** con:
- Resumen visual de saldos principales
- Tarjetas de acceso rápido a funcionalidades clave
- Indicadores de estado de cuenta
- Acceso al menú lateral (drawer)
- Notificaciones importantes

**Flujo de Navegación:**
1. **Splash Screen** → **Login**
2. **Login** → **Dashboard Principal**
3. **Dashboard** → Clic en "Mis Cuentas" → **Análisis de Ingresos**
4. **Dashboard** → Clic en menú → **Apertura de Drawer**
5. **Drawer** → "Resumen Estado de Cuenta" → **Información Detallada**

### Integración con Backend
La aplicación debe integrarse con la infraestructura existente de PluriOne:

**Conectividad:**
- Conexión segura con servicios Java/WebLogic
- Consultas a base de datos Oracle
- Sincronización en tiempo real con sistema central
- Manejo de timeouts y reconexión automática

**APIs Requeridas:**
- Servicio de autenticación de participantes
- API de consulta de saldos y movimientos
- Servicio de generación de reportes
- API de configuración de usuario
- Servicio de notificaciones

### Consideraciones de Seguridad Financiera
**Medidas de Seguridad Obligatorias:**
- Almacenamiento seguro de credenciales (flutter_secure_storage)
- Encriptación de datos sensibles en tránsito y reposo
- Validación de certificados SSL/TLS
- Logs de auditoría para operaciones críticas
- Timeout automático de sesión por inactividad
- Protección contra screenshots en pantallas sensibles

### Consideraciones Técnicas Generales
**Arquitectura y Performance:**
- La aplicación debe identificar claramente los datos consultados desde PluriOne Mobile
- El participante debe poder cambiar de dispositivo y acceder a su información de manera transparente
- Diseño responsivo que se adapte a diferentes tamaños de pantalla y orientaciones
- Optimización para dispositivos Android e iOS en sus versiones más recientes
- Implementación de cache inteligente para mejorar performance
- Manejo graceful de errores de conectividad

**Experiencia de Usuario:**
- Interfaz intuitiva siguiendo principios de Material Design
- Navegación fluida y consistente
- Tiempos de carga optimizados
- Feedback visual para todas las acciones del usuario
- Soporte para modo oscuro (futura implementación)
- Accesibilidad para usuarios con discapacidades

### Criterios de Calidad
**Funcionales:**
- Todas las consultas deben reflejar datos actualizados del sistema central
- Los reportes deben ser precisos y consistentes con la plataforma web
- La navegación debe ser intuitiva y sin errores

**No Funcionales:**
- Tiempo de respuesta máximo de 3 segundos para consultas
- Disponibilidad del 99.5% durante horarios de operación
- Soporte para al menos 1000 usuarios concurrentes
- Compatibilidad con Android 8.0+ e iOS 12.0+
- Consumo eficiente de batería y datos móviles

### Exclusiones del MVP
**Funcionalidades NO incluidas en esta versión:**
- Análisis de Egresos (Fase 2)
- Notificaciones Push (Fase 2)
- Autenticación Biométrica (Fase 2)
- Modo Offline Avanzado (Fase 2)
- Generación de Reportes PDF (Fase 2)
- Gestión de Beneficiarios (Fase 2)
- Chat de Soporte en Vivo (Fase 2)
- Calculadoras Financieras Avanzadas (Fase 2)

## 2. Flujo de Pantallas Detallado

El flujo de navegación específico basado en las funcionalidades requeridas es el siguiente:

1. **Splash Screen** → **Login**
2. **Login** → **Pantalla Principal (Dashboard)**
3. **Pantalla Principal** → Clic en tarjeta "Mis Cuentas" → **Análisis del Año – Ingresos**
4. **Pantalla Principal** → Clic en ícono de Menú → **Apertura de Drawer**
5. **Drawer** → Clic en "Resumen de Estado de Cuenta" → **Pantalla de Resumen de Estado de Cuenta**

### 2.1 Funcionalidades Específicas por Pantalla

#### Acceso y Autenticación
- **Splash Screen**: Se mostrará una pantalla de inicio (splash screen) al abrir la aplicación
- **Login**: La aplicación debe presentar una pantalla de inicio de sesión para que los usuarios se autentiquen y accedan a su información

#### Pantalla Principal y Navegación
- **Pantalla Principal**: Después del login, el usuario accederá a una pantalla "Principal" que funcionará como el dashboard central
- **Menú de Navegación (Drawer)**: Se podrá acceder a un menú lateral (Drawer) desde la pantalla Principal a través de un ícono. Este menú contendrá los accesos a las diferentes secciones de la app

#### Consulta de Cuentas y Movimientos
- **Análisis Anual de Ingresos**: El usuario podrá acceder a una pantalla de "Análisis del Año – Ingresos". Esta vista se abrirá al hacer clic en la tarjeta de "Mis Cuentas" desde la pantalla Principal
- **Análisis Anual de Egresos**: La aplicación deberá contar con una pantalla para el "Análisis del Año – Egresos" (Fase 2)
- **Resumen de Estado de Cuenta**: El menú de navegación (Drawer) incluirá un enlace al "Resumen de Estado de Cuenta". Esta sección permitirá consultar información detallada como el "Saldo de Aportaciones"

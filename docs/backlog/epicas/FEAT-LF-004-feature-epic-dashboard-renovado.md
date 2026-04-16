# Funcionalidad: Dashboard Principal Renovado

**ID JIRA:** FEAT-LF-004
**Capacidad Relacionada:** EPIC-LF-RENOVATION - Renovación Visual Completa PluriOne

## Descripción

Rediseño completo del dashboard principal de PluriOne Mobile App, implementando una experiencia visual moderna centrada en una tarjeta bancaria estilo premium para mostrar información de cuenta del participante, junto con una sección de movimientos recientes optimizada. Esta funcionalidad transforma la pantalla más crítica de la aplicación, donde los usuarios pasan el 60% de su tiempo de sesión.

## Hipótesis de Beneficio

**Creemos que** implementar un dashboard con diseño tipo tarjeta bancaria y movimientos organizados
**para** participantes de fondos y planes de pensiones
**resultará en** mayor comprensión de su información financiera y incremento en engagement.
**Sabremos que hemos tenido éxito cuando** observemos incremento del 40% en tiempo promedio en dashboard, reducción del 50% en consultas de soporte sobre información de cuenta, y puntuación de usabilidad superior a 4.5/5.

## Criterios de Aceptación

*   Criterio 1: Los usuarios pueden visualizar su información de cuenta en formato tarjeta bancaria con chip dorado, nombre completo, saldo neto e ID claramente organizados.
*   Criterio 2: La sección de movimientos recientes muestra cada transacción en tarjetas individuales con iconos descriptivos y información clara.
*   Criterio 3: El dashboard responde dentro de 1.5 segundos bajo carga normal y mantiene consistencia visual en dispositivos iOS y Android.
*   Criterio 4: La información se actualiza en tiempo real al refrescar y mantiene estado durante navegación entre pantallas.
*   Criterio 5: Todos los elementos cumplen con estándares de accesibilidad WCAG 2.1 AA con soporte para lectores de pantalla.

## Historias de Usuario Asociadas

*   US-LF-005: Tarjeta Bancaria Premium - Visualización de información de cuenta
*   US-LF-006: Movimientos Recientes Organizados - Lista de transacciones optimizada

## Requisitos No Funcionales (NFRs)

*   **Rendimiento:** El dashboard debe cargar completamente en menos de 1.5 segundos en conexiones 4G.
*   **Seguridad:** Debe implementar enmascaramiento automático de datos sensibles cuando la app pasa a background.
*   **Usabilidad:** Debe seguir las pautas de diseño Material Design 3 y Human Interface Guidelines de Apple.
*   **Accesibilidad:** Soporte completo para VoiceOver (iOS) y TalkBack (Android) con navegación por gestos.
*   **Responsive:** Adaptación automática a diferentes tamaños de pantalla manteniendo proporciones visuales.

## Dependencias

*   Dependencia 1: US-LF-004 (Login renovado) debe estar completo para acceso al dashboard
*   Dependencia 2: TASK-LF-001 (Paleta de colores corporativa) debe estar definida
*   Dependencia 3: TASK-LF-003 (Widgets base reutilizables) debe estar implementado
*   Dependencia 4: API de backend debe soportar formato de datos requerido para la tarjeta
*   Dependencia 5: Servicio de movimientos debe proveer iconografía categorizada por tipo de transacción

## Contexto / Notas

El dashboard es la pantalla de mayor impacto visual y funcional en la experiencia del usuario. El diseño de tarjeta bancaria debe transmitir confianza y familiaridad, aprovechando patrones mentales que los usuarios ya tienen con sus tarjetas físicas. La implementación debe considerar diferentes estados: carga, error, datos vacíos, y actualizaciones en tiempo real. Es crítico mantener performance óptimo dado que es la pantalla más visitada de la aplicación. 
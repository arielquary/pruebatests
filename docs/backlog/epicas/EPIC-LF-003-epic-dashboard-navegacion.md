# Funcionalidad: Dashboard y Navegación Principal

**ID JIRA:** EPIC-LF-003
**Capacidad Relacionada:** EPIC-LF-RENOVATION - Renovación Visual Completa PluriOne

## Descripción

Rediseño completo del dashboard principal y sistema de navegación de PluriOne Mobile App, implementando una tarjeta bancaria premium para visualización de cuenta, movimientos recientes organizados y un drawer de navegación lateral moderno. Esta funcionalidad transforma el corazón de la aplicación donde los usuarios pasan la mayor parte de su tiempo de sesión.

## Hipótesis de Beneficio

**Creemos que** implementar un dashboard tipo tarjeta bancaria con navegación intuitiva
**para** participantes que consultan diariamente su información financiera
**resultará en** mayor comprensión de su estado financiero y uso más frecuente de la aplicación.
**Sabremos que hemos tenido éxito cuando** observemos incremento del 50% en tiempo promedio en dashboard, incremento del 30% en navegación entre secciones, y reducción del 45% en consultas de soporte sobre información de cuenta.

## Criterios de Aceptación

* Criterio 1: La tarjeta bancaria presenta información de cuenta de manera clara y profesional con chip dorado distintivo.
* Criterio 2: Los movimientos recientes se muestran en formato organizado con iconografía descriptiva.
* Criterio 3: El drawer de navegación proporciona acceso eficiente a todas las secciones principales.
* Criterio 4: Toda la experiencia mantiene consistencia visual con la identidad AG.
* Criterio 5: La navegación es intuitiva tanto para usuarios nuevos como experimentados.

## Historias de Usuario Asociadas

* US-LF-005: Tarjeta Bancaria Premium para Información de Cuenta
* US-LF-006: Movimientos Recientes Organizados
* US-LF-007: Drawer de Navegación Lateral Moderno

## Requisitos No Funcionales (NFRs)

* **Rendimiento:** El dashboard debe cargar completamente en menos de 1.5 segundos con datos en tiempo real.
* **Seguridad:** Implementar enmascaramiento automático de datos sensibles cuando la app pasa a background.
* **Usabilidad:** Navegación debe ser accesible con una mano y seguir patrones familiares de apps bancarias.
* **Accesibilidad:** Soporte completo para VoiceOver y TalkBack con etiquetas descriptivas.
* **Responsive:** Adaptación perfecta a diferentes tamaños de pantalla manteniendo usabilidad.

## Dependencias

* Dependencia 1: EPIC-LF-002 (Experiencia de acceso) debe estar completada para flujo coherente
* Dependencia 2: API de backend debe soportar formato de datos requerido para tarjeta bancaria
* Dependencia 3: Servicio de movimientos debe proveer categorización e iconografía
* Dependencia 4: TASK-LF-003 (Widgets base reutilizables) debe estar implementado
* Dependencia 5: Definición de arquitectura de navegación con GetX para drawer

## Contexto / Notas

Esta épica representa el núcleo de la experiencia de usuario en PluriOne. El diseño de tarjeta bancaria debe evocar confianza y familiaridad, aprovechando patrones mentales que los usuarios ya tienen con sus tarjetas físicas. Es crítico que el performance sea óptimo ya que es la pantalla más visitada. La navegación debe ser intuitiva pero también eficiente para usuarios que acceden múltiples veces al día para consultar sus fondos de pensiones y ahorros.

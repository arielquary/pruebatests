# Historia de Usuario: US-LF-007: Drawer de Navegación Lateral Moderno

**ID JIRA:** US-LF-007
**Epic Relacionada:** EPIC-LF-003 - Dashboard y Navegación Principal
**Feature Relacionada:** FEAT-LF-005 - Sistema Navegación Lateral

*Como* participante del fondo
*Quiero* un menú lateral moderno y fácil de usar
*Para* navegar eficientemente por las diferentes secciones

*Criterios de Aceptación*

```gherkin
# language: es
@historia-US-LF-007

Escenario: Apertura y navegación del drawer
  @escenario-1
  Dado que estoy en el dashboard principal
  Cuando toco el icono de menú
  Entonces se abre el drawer con transición suave
  Y veo el header con logo AG y nombre corporativo
  Y aparece mi información: "Nombre y Apellido" e "Id 000000"
  Y hay un botón de encendido/apagado para cerrar sesión
  Y veo las opciones: "Home" con icono casa
  Y "Resumen de cuenta" con icono usuario
  Y "Contáctanos" con icono chat
  Y todos los iconos son modernos y consistentes
  Y el fondo es blanco con elementos azul

Escenario: Navegación entre secciones
  @escenario-2
  Dado que tengo el drawer abierto
  Cuando selecciono "Resumen de cuenta"
  Entonces navego a esa sección
  Y el drawer se cierra automáticamente
  Y mantengo contexto de navegación
```

*Detalles Técnicos*

*Componentes Clave*

```yaml
componentes:
  - nombre: "CustomDrawer"
    descripción: "Menú lateral de navegación"
    responsabilidad: "Proporcionar navegación principal de la app"
  - nombre: "DrawerHeader"
    descripción: "Header del drawer con info usuario"
    responsabilidad: "Mostrar información de usuario y branding"
```

*Estimación*

| Métrica           | Valor   |
| ------------------ | ------- |
| Puntos de Historia | 6       |
| Tiempo Estimado    | 3 días |

*Dependencias*

| ID          | Tipo         | Descripción                   | Estado      |
| ----------- | ------------ | ------------------------------ | ----------- |
| US-LF-005   | Facilitadora | Dashboard debe estar accesible | Por Iniciar |
| TASK-LF-003 | Bloqueante   | Widgets base reutilizables     | Por Iniciar |

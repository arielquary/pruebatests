# Historia de Usuario: US-LF-003: Onboarding Motivacional con Mensaje Inspiracional

**ID JIRA:** US-LF-003
**Epic Relacionada:** EPIC-LF-002 - Experiencia de Acceso
**Feature Relacionada:** FEAT-LF-002 - Onboarding Motivacional

*Como* nuevo usuario de la aplicación
*Quiero* ver una pantalla de bienvenida atractiva con mensaje motivacional
*Para* entender el valor de la aplicación y sentirme motivado a usarla

*Criterios de Aceptación*

```gherkin
# language: es
@historia-US-LF-003

Escenario: Primera experiencia de onboarding
  @escenario-1
  Dado que soy un usuario nuevo en PluriOne
  Cuando accedo por primera vez después del splash
  Entonces veo una caja fuerte azul con candado como elemento central
  Y el mensaje "Empieza tu camino hacia la tranquilidad financiera" es prominente
  Y hay un botón "Inicia sesión" con diseño corporativo AG
  Y el selector de idioma muestra "Español" por defecto
  Y el fondo tiene gradiente azul corporativo
  Y las animaciones son sutiles y profesionales

Escenario: Navegación desde onboarding a login
  @escenario-2
  Dado que estoy en la pantalla de onboarding
  Cuando presiono el botón "Inicia sesión"
  Entonces navego directamente a la pantalla de login
  Y la transición es suave y coherente
  Y mantengo el contexto visual de marca AG
```

*Detalles Técnicos*

*Componentes Clave*

```yaml
componentes:
  - nombre: "OnboardingScreen"
    descripción: "Pantalla de bienvenida motivacional"
    responsabilidad: "Presentar valor de la app y motivar al usuario"
  - nombre: "SafeBoxWidget"
    descripción: "Caja fuerte azul con candado"
    responsabilidad: "Elemento visual central que transmite seguridad"
```

*Estimación*

| Métrica           | Valor     |
| ------------------ | --------- |
| Puntos de Historia | 5         |
| Tiempo Estimado    | 2-3 días |

*Dependencias*

| ID          | Tipo         | Descripción                      | Estado      |
| ----------- | ------------ | --------------------------------- | ----------- |
| US-LF-002   | Facilitadora | Splash screen debe estar completo | Por Iniciar |
| TASK-LF-001 | Bloqueante   | Paleta de colores corporativa     | Por Iniciar |

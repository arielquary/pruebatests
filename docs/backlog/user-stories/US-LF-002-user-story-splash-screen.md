# Historia de Usuario: US-LF-002: Splash Screen Renovado con Branding Corporativo

**ID JIRA:** US-LF-002
**Epic Relacionada:** EPIC-LF-001 - Identidad Visual Corporativa
**Feature Relacionada:** FEAT-LF-001 - Branding Principal

*Como* participante del fondo de pensiones
*Quiero* ver una pantalla de carga moderna con el nuevo logo AG
*Para* tener una primera impresión profesional de la aplicación

*Criterios de Aceptación*

```gherkin
# language: es
@historia-US-LF-002

Escenario: Carga exitosa del splash screen renovado
  @escenario-1
  Dado que abro la aplicación PluriOne
  Cuando la app está cargando
  Entonces veo el logo AG triangular centrado en pantalla
  Y el fondo tiene gradiente azul corporativo
  Y la animación de aparición es suave y profesional
  Y la duración total es de 2-3 segundos
  Y la transición al login es fluida

Escenario: Adaptación a diferentes orientaciones
  @escenario-2
  Dado que roto mi dispositivo durante el splash
  Cuando cambia la orientación
  Entonces el logo mantiene su posición centrada
  Y el gradiente se adapta correctamente
  Y no hay cortes o distorsiones visuales
```

*Detalles Técnicos*

*Componentes Clave*

```yaml
componentes:
  - nombre: "SplashScreenWidget"
    descripción: "Pantalla de carga con branding AG"
    responsabilidad: "Mostrar logo y transición profesional"
  - nombre: "AGLogoAnimation"
    descripción: "Animación del logo triangular"
    responsabilidad: "Animación suave de aparición del logo"
```

*Estimación*

| Métrica           | Valor   |
| ------------------ | ------- |
| Puntos de Historia | 3       |
| Tiempo Estimado    | 2 días |

*Dependencias*

| ID          | Tipo       | Descripción                  | Estado      |
| ----------- | ---------- | ----------------------------- | ----------- |
| US-LF-001   | Bloqueante | Icono AG debe estar definido  | Por Iniciar |
| TASK-LF-001 | Bloqueante | Paleta de colores corporativa | Por Iniciar |

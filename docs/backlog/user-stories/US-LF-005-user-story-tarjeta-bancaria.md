# Historia de Usuario: US-LF-005: Tarjeta Bancaria Premium para Información de Cuenta

**ID JIRA:** US-LF-005
**Epic Relacionada:** EPIC-LF-003 - Dashboard y Navegación Principal
**Feature Relacionada:** FEAT-LF-004 - Dashboard Principal Renovado

**Imagen de Referencia:** ![Tarjeta Bancaria Premium](assets/mockups/look-and-feel/tarjeta-bancaria-premium.png)
**Plan de Implementación:** [IMPLEMENTATION_PLAN_FLUTTER_US-LF-005.md](implementation-plans/IMPLEMENTATION_PLAN_FLUTTER_US-LF-005.md)

*Como* participante del fondo de pensiones
*Quiero* ver mi información de cuenta en una tarjeta moderna tipo bancaria
*Para* visualizar mis datos de manera profesional y familiar como una tarjeta física

*Criterios de Aceptación*

```gherkin
# language: es
@historia-US-LF-005

Escenario: Visualización exitosa de tarjeta bancaria con información completa
  @escenario-1
  Dado que soy un participante autenticado en PluriOne
  Y tengo datos de cuenta válidos en el sistema
  Cuando accedo al dashboard principal
  Entonces veo una tarjeta con diseño bancario premium
  Y el chip dorado aparece en la esquina superior izquierda
  Y mi nombre completo se muestra en el header corporativo
  Y el campo "Nombre y Apellido" es claramente visible
  Y el "Saldo Neto" se presenta de forma destacada
  Y mi "Id 000000" aparece correctamente organizado
  Y la tarjeta tiene fondo azul gradiente corporativo
  Y las esquinas están redondeadas con sombra sutil
  Y el icono de accesibilidad aparece en esquina derecha

Escenario: Adaptación responsive en diferentes dispositivos
  @escenario-2
  Dado que accedo desde diferentes tamaños de pantalla
  Cuando visualizo la tarjeta bancaria
  Entonces los elementos mantienen proporciones adecuadas
  Y el texto permanece legible en pantallas pequeñas
  Y el chip dorado conserva su posición relativa
  Y los colores del gradiente se mantienen consistentes

Escenario: Manejo de estados de carga y error
  @escenario-3
  Dado que la información de cuenta está cargando
  Cuando accedo al dashboard
  Entonces veo un skeleton loader con forma de tarjeta
  Y cuando ocurre un error de carga
  Entonces se muestra mensaje de error amigable
  Y opción para reintentar la carga
```

*Detalles Técnicos*

*Componentes Clave*

```yaml
componentes:
  - nombre: "BankCardWidget"
    descripción: "Widget principal de tarjeta bancaria"
    responsabilidad: "Renderizar información de cuenta en formato tarjeta"
  - nombre: "ChipGoldenWidget"
    descripción: "Componente del chip dorado"
    responsabilidad: "Mostrar elemento visual distintivo de tarjeta premium"
  - nombre: "GradientBackgroundWidget"
    descripción: "Fondo con gradiente corporativo"
    responsabilidad: "Aplicar colores de marca AG en gradiente azul"
```

*Endpoints de API*

```yaml
api:
  - método: "GET"
    ruta: "/api/participante/cuenta"
    propósito: "Obtener información completa de cuenta del participante"
    respuesta:
      nombreCompleto: "string"
      saldoNeto: "decimal"
      idParticipante: "string"
      fechaUltimaActualizacion: "datetime"
```

*Cambios en el Modelo de Datos*

```dart
// Modelo para información de tarjeta bancaria
class CuentaParticipante {
  final String nombreCompleto;
  final double saldoNeto;
  final String idParticipante;
  final DateTime fechaActualizacion;
  final bool esActivo;
}
```

*Consideraciones UI/UX*

- [ ] Chip dorado debe ser visualmente prominente pero no distraer
- [ ] Gradiente azul debe transmitir confianza y profesionalismo
- [ ] Tipografía debe ser legible en diferentes condiciones de luz
- [ ] Sombra de tarjeta debe crear sensación de profundidad
- [ ] Espaciado entre elementos debe seguir regla de 8px
- [ ] Animaciones sutiles al cargar información

*Mockups / Diseños*

![Tarjeta Bancaria Dashboard](../assets/mockups/dashboard-tarjeta-bancaria.png)

*Pruebas Requeridas*

- [ ] *Pruebas Unitarias*
  ```dart
  group('BankCardWidget', () {
    testWidgets('should display complete account information', (tester) async {
      // Arrange
      final cuenta = CuentaParticipante(
        nombreCompleto: 'Juan Pérez García',
        saldoNeto: 125000.50,
        idParticipante: '000123',
      );

      // Act
      await tester.pumpWidget(BankCardWidget(cuenta: cuenta));

      // Assert
      expect(find.text('Juan Pérez García'), findsOneWidget);
      expect(find.text('\$125,000.50'), findsOneWidget);
      expect(find.text('Id 000123'), findsOneWidget);
    });
  });
  ```
- [ ] *Pruebas de Integración* - Validar carga de datos desde API
- [ ] *Pruebas de UI* - Golden tests para consistencia visual
- [ ] *Pruebas de Rendimiento* - Tiempo de renderizado < 100ms
- [ ] *Pruebas de Seguridad* - Enmascaramiento en background
- [ ] *Pruebas de Accesibilidad* - VoiceOver y TalkBack

*Dependencias*

| ID          | Tipo         | Descripción                           | Estado      |
| ----------- | ------------ | -------------------------------------- | ----------- |
| US-LF-004   | Bloqueante   | Login renovado debe estar completo     | Por Iniciar |
| TASK-LF-001 | Bloqueante   | Paleta de colores corporativa definida | Por Iniciar |
| TASK-LF-003 | Facilitadora | Widgets base reutilizables disponibles | Por Iniciar |

*Estimación*

| Métrica           | Valor     |
| ------------------ | --------- |
| Puntos de Historia | 8         |
| Tiempo Estimado    | 3-4 días |

*Notas Adicionales*

*Consideraciones Especiales*

- El diseño debe evocar confianza similar a tarjetas bancarias físicas premium
- Los colores del gradiente deben alinearse exactamente con la identidad AG
- La información sensible debe enmascararse automáticamente en screenshots
- Debe soportar diferentes longitudes de nombres sin romper el layout

*Referencias*

- [Material Design Cards](https://material.io/components/cards)
- [Flutter Card Widget](https://api.flutter.dev/flutter/material/Card-class.html)
- [Identidad Visual AG](../brand/ag-visual-identity.md)

# Historia de Usuario: US-LF-006: Movimientos Recientes Organizados

**ID JIRA:** US-LF-006
**Epic Relacionada:** EPIC-LF-003 - Dashboard y Navegación Principal
**Feature Relacionada:** FEAT-LF-004 - Dashboard Principal Renovado

*Como* participante del fondo
*Quiero* ver mis movimientos recientes en un formato limpio y organizado
*Para* revisar rápidamente mi actividad financiera

*Criterios de Aceptación*

```gherkin
# language: es
@historia-US-LF-006

Escenario: Visualización de movimientos recientes
  @escenario-1
  Dado que estoy en el dashboard principal
  Cuando veo la sección "Movimientos Recientes"
  Entonces cada movimiento aparece en una tarjeta individual
  Y cada tarjeta tiene un icono gráfico descriptivo
  Y veo el texto "Aportación del Empleado" con fecha clara
  Y el símbolo de moneda ($) está alineado a la derecha
  Y el fondo tiene contraste gris claro
  Y hay separación visual clara entre movimientos

Escenario: Interacción con movimientos
  @escenario-2
  Dado que veo la lista de movimientos recientes
  Cuando toco un movimiento específico
  Entonces puedo ver detalles adicionales del movimiento
  Y la navegación mantiene consistencia visual
```

*Detalles Técnicos*

*Componentes Clave*

```yaml
componentes:
  - nombre: "MovimientosRecentesWidget"
    descripción: "Lista de movimientos recientes"
    responsabilidad: "Mostrar transacciones recientes organizadas"
  - nombre: "MovimientoCardWidget"
    descripción: "Tarjeta individual de movimiento"
    responsabilidad: "Presentar información de transacción individual"
```

*Estimación*

| Métrica           | Valor     |
| ------------------ | --------- |
| Puntos de Historia | 5         |
| Tiempo Estimado    | 2-3 días |

*Dependencias*

| ID          | Tipo         | Descripción                             | Estado      |
| ----------- | ------------ | ---------------------------------------- | ----------- |
| US-LF-005   | Facilitadora | Tarjeta bancaria debe estar implementada | Por Iniciar |
| TASK-LF-003 | Bloqueante   | Widgets base reutilizables               | Por Iniciar |

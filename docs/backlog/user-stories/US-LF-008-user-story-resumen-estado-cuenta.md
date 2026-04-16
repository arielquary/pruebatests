# Historia de Usuario: US-LF-008: Resumen Estado de Cuenta Modernizado

**ID JIRA:** US-LF-008
**Epic Relacionada:** EPIC-LF-004 - Módulos Financieros
**Feature Relacionada:** FEAT-LF-006 - Resumen Estado Cuenta

*Como* participante del fondo
*Quiero* ver mi estado de cuenta en un formato moderno y organizado
*Para* entender claramente mi situación financiera

*Criterios de Aceptación*

```gherkin
# language: es
@historia-US-LF-008

Escenario: Visualización del resumen de estado de cuenta
  @escenario-1
  Dado que accedo al resumen desde el drawer
  Cuando se carga la pantalla
  Entonces veo el header "Resumen del Estado de Cuenta"
  Y mi "Saldo Neto" aparece destacado
  Y los conceptos aparecen en tarjetas individuales
  Y veo "Saldo Aportaciones", "Intereses", "Total Recibido"
  Y "Total Ingresos" aparece en verde
  Y veo "Préstamos" y "Comisiones"
  Y "Saldo Retiros" y "Total Egresos" en verde
  Y cada tarjeta tiene un icono gráfico descriptivo
  Y hay iconos de menú (tres líneas) para detalles
  Y el símbolo $ está alineado a la derecha
  Y los colores diferencian ingresos de otros conceptos

Escenario: Navegación a detalles de conceptos
  @escenario-2
  Dado que veo el resumen de estado de cuenta
  Cuando toco el icono de menú en una tarjeta
  Entonces accedo a los detalles de ese concepto
  Y mantengo consistencia visual
```

*Detalles Técnicos*

*Componentes Clave*

```yaml
componentes:
  - nombre: "ResumenEstadoCuentaScreen"
    descripción: "Pantalla de resumen financiero"
    responsabilidad: "Mostrar estado de cuenta organizado"
  - nombre: "ConceptoFinancieroCard"
    descripción: "Tarjeta de concepto financiero"
    responsabilidad: "Presentar información financiera individual"
```

*Estimación*

| Métrica           | Valor     |
| ------------------ | --------- |
| Puntos de Historia | 10        |
| Tiempo Estimado    | 4-5 días |

*Dependencias*

| ID          | Tipo         | Descripción                   | Estado      |
| ----------- | ------------ | ------------------------------ | ----------- |
| US-LF-007   | Facilitadora | Drawer debe estar implementado | Por Iniciar |
| TASK-LF-003 | Bloqueante   | Widgets base reutilizables     | Por Iniciar |

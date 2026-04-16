# Historia de Usuario: US-LF-009: Análisis Anual de Ingresos con Gráficos Modernos

**ID JIRA:** US-LF-009
**Epic Relacionada:** EPIC-LF-004 - Módulos Financieros
**Feature Relacionada:** FEAT-LF-007 - Análisis Anual Visual

*Como* participante del fondo
*Quiero* ver mis análisis anuales en gráficos modernos e interactivos
*Para* entender mejor mis patrones financieros de ingresos

*Criterios de Aceptación*
```gherkin
# language: es
@historia-US-LF-009

Escenario: Visualización del análisis anual de ingresos
  @escenario-1
  Dado que accedo al análisis anual
  Cuando selecciono la pestaña "Ingresos"
  Entonces veo el header "Análisis del Año" con selector de período
  Y las pestañas "Ingresos" y "Egresos" están claramente definidas
  Y aparece un gráfico de barras con datos mensuales
  Y veo la leyenda: Feb, Mar, Abr, May
  Y las barras tienen diferentes tonos de azul
  Y los valores numéricos son visibles (10, 20, 20, 10)
  Y hay un selector de período "Feb - May"
  Y veo la sección "Ingresos este mes"
  Y aparece la tarjeta "Aportación Empleado" con icono de tendencia
  Y el diseño es responsive en diferentes pantallas
  Y las animaciones de carga de gráficos son suaves

Escenario: Interacción con gráficos
  @escenario-2
  Dado que veo el gráfico de ingresos
  Cuando toco una barra específica
  Entonces veo información detallada de ese período
  Y la interacción es fluida y responsive
```

*Detalles Técnicos*

*Componentes Clave*
```yaml
componentes:
  - nombre: "AnalisisIngresosScreen"
    descripción: "Pantalla de análisis de ingresos"
    responsabilidad: "Mostrar gráficos y análisis de ingresos"
  - nombre: "InteractiveChart"
    descripción: "Gráfico interactivo de barras"
    responsabilidad: "Visualizar datos financieros con interactividad"
```

*Estimación*

| Métrica | Valor |
|---------|-------|
| Puntos de Historia | 12 |
| Tiempo Estimado | 5-6 días |

*Dependencias*

| ID | Tipo | Descripción | Estado |
|----|------|-------------|--------|
| US-LF-008 | Facilitadora | Resumen debe estar navegable | Por Iniciar |
| TASK-LF-005 | Bloqueante | Charts library integrada | Por Iniciar |

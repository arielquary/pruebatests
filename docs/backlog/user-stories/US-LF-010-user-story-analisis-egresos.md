*ID JIRA:* US-LF-010
*Funcionalidad Relacionada:* [EPIC-LF-004](epic-modulos-financieros.md)

*Como* participante del fondo
*Quiero* visualizar mis egresos en el mismo formato moderno
*Para* tener consistencia en la experiencia de análisis

*Criterios de Aceptación*
```gherkin
# language: es
@historia-US-LF-010

Escenario: Visualización del análisis anual de egresos
  @escenario-1
  Dado que estoy en la pantalla de análisis anual
  Cuando selecciono la pestaña "Egresos"
  Entonces veo la misma estructura que análisis de ingresos
  Y la pestaña "Egresos" está activa visualmente
  Y el gráfico muestra datos de egresos mensuales
  Y los colores están diferenciados para egresos
  Y veo la sección "Egresos este mes"
  Y mantengo consistencia visual con pantalla de ingresos

Escenario: Navegación entre ingresos y egresos
  @escenario-2
  Dado que estoy viendo análisis de egresos
  Cuando cambio a la pestaña "Ingresos"
  Entonces la transición es suave
  Y los datos se actualizan correctamente
  Y mantengo el contexto de período seleccionado
```

*Detalles Técnicos*

*Componentes Clave*
```yaml
componentes:
  - nombre: "AnalisisEgresosScreen"
    descripción: "Pantalla de análisis de egresos"
    responsabilidad: "Mostrar gráficos y análisis de egresos"
  - nombre: "TabController"
    descripción: "Controlador de pestañas ingresos/egresos"
    responsabilidad: "Manejar navegación entre tipos de análisis"
```

*Estimación*

| Métrica | Valor |
|---------|-------|
| Puntos de Historia | 8 |
| Tiempo Estimado | 3-4 días |

*Dependencias*

| ID | Tipo | Descripción | Estado |
|----|------|-------------|--------|
| US-LF-009 | Facilitadora | Análisis ingresos debe estar completo | Por Iniciar |
| TASK-LF-005 | Bloqueante | Charts library integrada | Por Iniciar |

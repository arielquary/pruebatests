# Reporte de Error - Look and Feel PluriOne

**ID JIRA:** [Insertar ID JIRA, ej., BUG-LF-001]
**Severidad:** [Crítica/Alta/Media/Baja]
**Prioridad:** [Alta/Media/Baja]
**Componente Afectado:** [Splash/Login/Dashboard/Drawer/Resumen/Análisis]
**Epic Relacionado:** [EPIC-LF-001/002/003/004]

## Descripción del Error

### Comportamiento Actual
*(Describa el problema visual o funcional específico en el componente renovado)*

### Comportamiento Esperado
*(Describa cómo debería verse o funcionar según el diseño aprobado)*

## Pasos para Reproducir

1. [Abrir PluriOne Mobile App]
2. [Navegar a pantalla específica]
3. [Acción específica que causa el error]
4. [Observar comportamiento incorrecto]

## Contexto

**Ambiente:** [Desarrollo/Staging/Producción]
**Dispositivo:** [iPhone 12/Samsung Galaxy S21/etc.]
**OS Versión:** [iOS 15.0/Android 11/etc.]
**App Versión:** [v2.0.0-LF-beta]
**Resolución Pantalla:** [375x812/414x896/etc.]
**Usuario Afectado:** [Tipo de participante si es relevante]

## Evidencia

*(Incluya capturas de pantalla comparando diseño esperado vs actual, videos de comportamiento incorrecto, logs de errores de renderizado)*

**Screenshot Actual:**
![Error Actual](../assets/bugs/bug-lf-001-actual.png)

**Diseño Esperado:**
![Diseño Esperado](../assets/bugs/bug-lf-001-expected.png)

**Logs de Error:**
```
[ERROR] Flutter: RenderFlex overflowed by 15 pixels on the right.
[ERROR] GetX: Controller BankCardController not found.
```

## Impacto

**Impacto en UX:** [Describe cómo afecta la experiencia del usuario]
**Impacto en Branding:** [Si afecta la percepción de marca AG]
**Frecuencia:** [Siempre/Intermitente/Específico a ciertos usuarios]
**Usuarios Afectados:** [Estimación de % de usuarios impactados]

## Solución Propuesta

*(Si tiene alguna idea técnica de cómo podría resolverse el error visual)*

**Posible Causa:** [ej., Overflow en Container, colores incorrectos en Theme]
**Solución Sugerida:** [ej., Ajustar padding, corregir valores de color en constants]

## Información Adicional

**Relacionado con:**
- [ ] Paleta de colores corporativa (TASK-LF-001)
- [ ] Widgets base reutilizables (TASK-LF-003)
- [ ] Golden tests visuales (TASK-LF-004)
- [ ] Responsive design
- [ ] Accesibilidad
- [ ] Performance de renderizado

**Archivos Posiblemente Afectados:**
- `lib/components/bank_card_widget.dart`
- `lib/utils/colores.dart`
- `lib/theme/style.dart`

## Checklist de Resolución

- [ ] Error reproducido en ambiente de desarrollo
- [ ] Causa raíz identificada (CSS/Flutter layout issue)
- [ ] Solución implementada siguiendo design system AG
- [ ] Pruebas visuales realizadas (Golden tests)
- [ ] Verificación en múltiples dispositivos/resoluciones
- [ ] Documentación de componente actualizada
- [ ] Revisión de código completada
- [ ] Pruebas de regresión ejecutadas en pantallas relacionadas
- [ ] Validación con equipo de diseño UX/UI
- [ ] Verificación de cumplimiento con identidad visual AG

## Criterios de Aceptación de Fix

- [ ] El componente se renderiza exactamente como en el diseño aprobado
- [ ] No hay overflows o elementos cortados en ninguna resolución soportada
- [ ] Los colores coinciden exactamente con la paleta corporativa AG
- [ ] Las animaciones y transiciones funcionan suavemente (60fps)
- [ ] El componente mantiene consistencia visual entre iOS y Android
- [ ] No se introducen regresiones en componentes relacionados 
---
document_id: "TEC-PLU-FRONT-002"
title: "Diagramas de Arquitectura Consolidados: MVP PluriOne Mobile App"
project_name: "PluriOne Mobile App (Frontend)"
feature_us_ref: ".raise/docs/auditoria-mvp-existente.md"
version: "3.0"
date: "2024-12-21"
author: "RaiSE Tech Lead Agent"
related_docs:
  - ".raise/docs/auditoria-mvp-existente.md"
  - ".raise/docs/mvp.md"
status: "Final"
---
# Diagramas de Arquitectura Consolidados: MVP de PluriOne Mobile App

Este documento contiene la documentación consolidada de diagramas técnicos del MVP de PluriOne, combinando los mejores elementos de PlantUML y Mermaid. Los diagramas están basados en los hallazgos de la auditoría técnica consolidada (`.raise/docs/auditoria-mvp-existente.md`) y siguen las reglas de arquitectura Flutter para funcionalidades financieras.

## 1. Arquitectura de Componentes de Alto Nivel (PlantUML)

Este diagrama ilustra la arquitectura por capas de la aplicación financiera con iconos y temas visuales, mostrando cómo los componentes principales interactúan desde la interfaz hasta el backend PluriOne.

```plantuml
@startuml
!theme spacelab

package "PluriOne Mobile App (Flutter)" {
  !define ICONURL https://raw.githubusercontent.com/tupadr3/plantuml-icon-font-sprites/v2.4.0
  !includeurl ICONURL/common.puml
  !includeurl ICONURL/devicons/flutter.puml
  !includeurl ICONURL/devicons/database.puml
  !includeurl ICONURL/font-awesome-5/server.puml
  !includeurl ICONURL/font-awesome-5/user_lock.puml

  rectangle "UI (Screens & Components)" as UI <<DEV_FLUTTER>>
  rectangle "State Management (Providers)" as Providers
  rectangle "Business Logic (Services)" as Services
  rectangle "Financial Models" as Models

  UI --> Providers : "Observa y llama a métodos"
  Providers ..> Models : "Gestiona estado financiero"
  Providers --> Services : "Delega lógica de negocio"
  Services ..> Models : "Usa como DTOs financieros"
}

cloud "Backend PluriOne (Java/WebLogic)" as Backend <<FA5_SERVER>>
database "Oracle Database" as OracleDB <<DEV_DATABASE>>
database "Secure Storage" as SecureStorage <<DEV_DATABASE>>
actor "Participante" as User <<FA5_USER_LOCK>>

User -> UI : "Consulta información financiera"
Services -> Backend : "Llamadas HTTP (REST)"
Backend -> OracleDB : "Consultas financieras"
Services -> SecureStorage : "Guarda/Lee Tokens JWT"

@enduml
```

## 2. Flujo de Autenticación de Participantes (Mermaid)

Diagrama de secuencia que muestra el flujo completo de autenticación para participantes de fondos.

```mermaid
sequenceDiagram
    participant Usuario as "Participante"
    participant Splash as "SplashScreenPage"
    participant Login as "LoginPage"
    participant AuthProv as "AuthProvider"
    participant AuthServ as "AuthService"
    participant SecureStorage as "Secure Storage"
    participant API as "Backend PluriOne"

    Usuario->>Splash: "Abre la aplicación"
    activate Splash
  
    Splash->>AuthProv: "verificarSesionExistente()"
    activate AuthProv
  
    AuthProv->>AuthServ: "getTokenGuardado()"
    activate AuthServ
    AuthServ->>SecureStorage: "Lee token de sesión"
    SecureStorage-->>AuthServ: "Token o vacío"
    AuthServ-->>AuthProv: "Estado de sesión"
    deactivate AuthServ
  
    alt "Sesión válida existente"
        AuthProv-->>Splash: "Usuario autenticado"
        Splash-->>Usuario: "Navegar a Dashboard"
    else "Sin sesión válida"
        AuthProv-->>Splash: "Requiere login"
        Splash->>Login: "Mostrar pantalla de login"
        activate Login
        Login-->>Usuario: "Formulario de credenciales"
      
        Usuario->>Login: "Ingresa credenciales"
        Login->>AuthProv: "iniciarSesion(usuario, password)"
        AuthProv->>AuthServ: "autenticarParticipante()"
        activate AuthServ
        AuthServ->>API: "POST /api/plurione/auth/login"
      
        alt "Credenciales válidas"
            API-->>AuthServ: "Token JWT + datos participante"
            AuthServ->>SecureStorage: "Guarda token y sesión"
            AuthServ-->>AuthProv: "Login exitoso"
            AuthProv-->>Login: "Navegar a Dashboard"
            Login-->>Usuario: "Dashboard Principal"
        else "Credenciales inválidas"
            API-->>AuthServ: "Error 401 - No autorizado"
            AuthServ-->>AuthProv: "Error de autenticación"
            AuthProv-->>Login: "Mostrar error"
            Login-->>Usuario: "Mensaje: Credenciales incorrectas"
        end
        deactivate AuthServ
        deactivate Login
    end
  
    deactivate AuthProv
    deactivate Splash
```

## 3. Consulta de Análisis Financiero (PlantUML)

Este diagrama detalla el flujo de interacciones dinámicas que ocurren cuando un participante consulta el análisis anual de sus aportaciones desde "Mis Cuentas".

```plantuml
@startuml
!theme materia
autonumber

actor Participante

box "Frontend (Flutter)" #LightBlue
  participant "Dashboard Principal" as Dashboard
  participant "MyCardsView" as MyCards
  participant "AnalyticsScreen" as Analytics
  participant "DataProvider" as Provider
  participant "ReportsService" as Service
end box

participant "Backend PluriOne" as API
participant "Oracle Database" as DB

Participante -> Dashboard: Ve dashboard principal
Dashboard -> MyCards: Muestra tarjeta "Mis Cuentas"
Participante -> MyCards: Presiona "Mis Cuentas"
MyCards -> Analytics: Navega a pantalla de análisis
Analytics -> Provider: Llama a `cargarAnalisisAnual()`
Provider -> Service: Llama a `obtenerAnalisisAnual()`
Service -> API: `GET /api/plurione/analytics/annual-income`
API -> DB: Consulta datos de aportaciones y rendimientos
DB --> API: Retorna datos financieros
API --> Service: Retorna `(análisis anual + gráficos)`
Service --> Provider: Procesa datos financieros
Provider --> Analytics: `notifyListeners()` con datos
Analytics --> Participante: Muestra gráficos de aportaciones

note right of Analytics
  Muestra:
  - Gráfico de aportaciones mensuales
  - Total de rendimientos
  - Comparativo año anterior
  - Proyección anual
end note

Participante -> Analytics: Aplica filtro de período
Analytics -> Provider: Llama a `filtrarPorPeriodo()`
Provider -> Service: `obtenerAnalisisPorPeriodo(fechas)`
Service -> API: `GET /api/plurione/analytics/period`
API -> DB: Consulta con filtros de fecha
DB --> API: Datos filtrados
API --> Service: Retorna datos del período
Service --> Provider: Actualiza estado
Provider --> Analytics: `notifyListeners()` con filtros
Analytics --> Participante: Vista actualizada con período

@enduml
```

## 4. Gestión de Estado Financiero con Provider (Mermaid)

Diagrama que ilustra cómo fluye el estado de datos financieros en la aplicación usando el patrón Provider.

```mermaid
graph TD
    subgraph "UI Components"
        A["AnalyticsScreen<br/>(Consumer)"]
        B["MyCardsView<br/>(Selector)"]
        C["ResumenEdoCuenta<br/>(Builder)"]
        D["DrawerComponent<br/>(Watch)"]
    end
  
    subgraph "DataProvider (ChangeNotifier)"
        E["Estado Financiero"]
        F["Métodos Públicos"]
        G["notifyListeners()"]
        H["_saldoAportaciones"]
        I["_analisisAnual"]
        J["_transacciones"]
        K["_isLoading"]
    end
  
    subgraph "Services Layer"
        L["ReportsService"]
        M["ApiService"]
        N["CacheService"]
    end
  
    A -->|"context.watch<DataProvider>()"| E
    B -->|"context.select<DataProvider>()"| E
    C -->|"context.read<DataProvider>().cargarSaldo()"| F
    D -->|"context.watch<DataProvider>()"| E
  
    F --> H
    F --> I
    F --> J
    F --> K
    F --> L
    F --> N
  
    H --> G
    I --> G
    J --> G
    K --> G
    G -->|"Rebuilds UI"| A
    G -->|"Rebuilds UI"| B
    G -->|"Rebuilds UI"| C
    G -->|"Rebuilds UI"| D
  
    L -->|"Datos financieros"| F
    M -->|"API Response"| F
    N -->|"Cache Data"| F
```

## 5. Modelo de Datos Financieros (PlantUML)

Diagrama de clases que muestra la estructura completa de los modelos financieros y sus relaciones.

```plantuml
@startuml
!theme plain

class Usuario {
  + id: String
  + nombre: String
  + email: String
  + grupoFinanciero: String
  + fondosAsociados: List<Fondo>
  + perfilRiesgo: String
  + fechaRegistro: DateTime
}

class Transaction {
  + id: String
  + fecha: DateTime
  + tipo: TipoTransaccion
  + monto: double
  + descripcion: String
  + fondoId: String
  + saldoAnterior: double
  + saldoNuevo: double
  + comision: double?
  + rendimiento: double?
}

class SaldoAportaciones {
  + saldoTotal: double
  + aportacionesPeriodo: double
  + rendimientosGenerados: double
  + comisionesDescontadas: double
  + fechaUltimaActualizacion: DateTime
  + proyeccionAnual: double?
}

class AnalisisAnual {
  + año: int
  + totalAportaciones: double
  + totalRendimientos: double
  + porcentajeRendimiento: double
  + comparativoAñoAnterior: double
  + graficoMensual: Chart
  + proyeccionSiguienteAño: double?
}

class Chart {
  + titulo: String
  + tipo: TipoGrafico
  + dataSeries: List<DataPoint>
  + periodo: PeriodoAnalisis
  + moneda: String
  + fechaGeneracion: DateTime
}

class DataPoint {
  + fecha: DateTime
  + valor: double
  + etiqueta: String
  + categoria: String?
}

class Fondo {
  + id: String
  + nombre: String
  + tipo: TipoFondo
  + saldoActual: double
  + fechaApertura: DateTime
  + tasaRendimiento: double
  + riesgo: NivelRiesgo
}

enum TipoTransaccion {
  APORTACION
  RETIRO
  RENDIMIENTO
  COMISION
  TRANSFERENCIA
}

enum TipoFondo {
  AHORRO
  PENSION
  INVERSION
}

Usuario "1" *-- "*" Transaction
Usuario "1" *-- "1" SaldoAportaciones
Usuario "1" *-- "*" AnalisisAnual
Usuario "1" *-- "*" Fondo
AnalisisAnual "1" *-- "1" Chart
Chart "1" *-- "*" DataPoint

@enduml
```

## 6. Flujo de Decisión: Autenticación de Participante (Mermaid)

Este diagrama de flujo describe el proceso de decisión completo para autenticar a un participante de fondos.

```mermaid
graph TD
    A["Inicio en SplashScreenPage"] --> B{"¿Hay token de sesión guardado?"};
    B -- Sí --> C{"¿Token es válido y no expirado?"};
    B -- No --> D["Mostrar LoginPage"];

    C -- Sí --> E["Cargar datos del participante"];
    C -- No --> F["Limpiar sesión expirada"];

    E --> G{"¿Datos cargados correctamente?"};
    G -- Sí --> H["Navegar a Dashboard Principal"];
    G -- No --> D;

    F --> D;
    
    D --> I["Participante ingresa credenciales"];
    I --> J["Presiona botón 'Iniciar Sesión'"];
    J --> K{"¿Credenciales válidas en PluriOne?"};

    K -- Sí --> L["Guardar token JWT y datos"];
    K -- No --> M["Mostrar error de autenticación"];

    L --> N["Cargar información financiera inicial"];
    N --> H;
    
    M --> D;

    H --> O["Dashboard muestra: Saldos, Transacciones, Análisis"];
```

## 7. Arquitectura de Servicios Financieros (PlantUML)

Diagrama que muestra la organización de servicios y su comunicación con el backend PluriOne.

```plantuml
@startuml
!theme cerulean-outline

package "Frontend Services" {
  class AuthService {
    +autenticarParticipante(usuario, password)
    +cerrarSesion()
    +renovarToken()
    +getDatosParticipante()
    -_keyToken: String
    -_keyUserData: String
  }
  
  class ReportsService {
    +obtenerAnalisisAnual()
    +obtenerSaldoAportaciones()
    +obtenerHistorialTransacciones()
    +obtenerResumenEstadoCuenta()
    -_buildReportRequest()
  }
  
  class ApiService {
    +get(endpoint, headers)
    +post(endpoint, data, headers)
    +handleResponse(response)
    +handleError(error)
    -_baseUrl: String
    -_timeout: Duration
  }
  
  class CacheService {
    +guardarDatosFinancieros(key, data)
    +obtenerDatosCache(key)
    +limpiarCache()
    +esCacheValido(key)
  }
}

package "Backend PluriOne APIs" {
  interface AuthAPI {
    POST /api/plurione/auth/login
    POST /api/plurione/auth/logout
    GET /api/plurione/participant/profile
  }
  
  interface FinancialAPI {
    GET /api/plurione/accounts/balance
    GET /api/plurione/analytics/annual-income
    GET /api/plurione/transactions/history
    GET /api/plurione/reports/account-summary
  }
  
  interface NotificationAPI {
    GET /api/plurione/notifications
    POST /api/plurione/notifications/read
  }
}

AuthService --> AuthAPI
ReportsService --> FinancialAPI
ApiService --> AuthAPI
ApiService --> FinancialAPI
ApiService --> NotificationAPI

@enduml
```

## 8. Flujo de Navegación de la Aplicación Financiera (Mermaid)

Diagrama que muestra las rutas y la navegación entre pantallas principales de PluriOne.

```mermaid
graph TD
    A["SplashScreenPage"] -->|"Verificar sesión"| B["LoginPage"]
    A -->|"Sesión válida"| C["Dashboard Principal"]
  
    B -->|"Login exitoso"| C
    B -->|"Error credenciales"| B
  
    C --> D["DrawerComponent"]
    C --> E["MyCardsView"]
    C --> F["RecentTransactionView"]
  
    D -->|"Resumen Estado Cuenta"| G["ResumenEdoCuenta"]
    D -->|"Análisis Anuales"| H["AnalyticsScreen"]
    D -->|"Configuración"| I["ConfiguracionPage"]
    D -->|"Acerca de"| J["AcercaDePage"]
    D -->|"Cerrar sesión"| A
  
    E -->|"Mis Cuentas"| H
    E -->|"Ver saldos"| G
  
    F -->|"Ver todas"| K["HistorialTransacciones"]
  
    G -->|"Detalle cuenta"| L["DetallesCuenta"]
    G -->|"Descargar estado"| M["GenerarReporte"]
  
    H -->|"Filtrar periodo"| N["FiltrosFecha"]
    H -->|"Comparar años"| O["ComparativoAnual"]
  
    I -->|"Notificaciones"| P["ConfigNotificaciones"]
    I -->|"Seguridad"| Q["ConfigSeguridad"]
  
    N -->|"Aplicar filtros"| H
    O -->|"Ver análisis"| H
```

## 9. Manejo de Estados Financieros y Errores (Mermaid)

Diagrama que ilustra cómo se manejan los diferentes estados en operaciones financieras.

```mermaid
stateDiagram-v2
    [*] --> Inicial
  
    Inicial --> CargandoDatos : Usuario solicita información
    CargandoDatos --> DatosObtenidos : Respuesta exitosa del backend
    CargandoDatos --> ErrorConexion : Fallo de conectividad
    CargandoDatos --> ErrorServidor : Error interno del sistema
  
    DatosObtenidos --> MostrandoInformacion : Renderizar UI
    MostrandoInformacion --> [*] : Usuario navega
    MostrandoInformacion --> ActualizandoDatos : Refresh manual
  
    ErrorConexion --> Reintentando : Usuario reintenta
    ErrorServidor --> MostrandoError : Mostrar mensaje
    MostrandoError --> Inicial : Usuario acepta error
  
    Reintentando --> CargandoDatos : Nueva solicitud
    ActualizandoDatos --> DatosObtenidos : Datos actualizados
  
    state CargandoDatos {
        [*] --> ValidandoSesion
        ValidandoSesion --> ConsultandoAPI
        ConsultandoAPI --> ProcesandoRespuesta
        ProcesandoRespuesta --> [*]
    }
  
    state ErrorConexion {
        [*] --> SinInternet
        [*] --> TimeoutServicio
        [*] --> ErrorSSL
        
        SinInternet --> [*] : Mostrar SnackBar
        TimeoutServicio --> [*] : Mostrar diálogo
        ErrorSSL --> [*] : Verificar certificados
    }
  
    state MostrandoInformacion {
        [*] --> VisualizandoGraficos
        [*] --> MostrandoSaldos
        [*] --> ListandoTransacciones
        
        VisualizandoGraficos --> [*]
        MostrandoSaldos --> [*]
        ListandoTransacciones --> [*]
    }
```

## 10. Arquitectura de Cache para Datos Financieros (Mermaid)

Diagrama que muestra la estrategia de cache para optimizar el rendimiento con datos financieros.

```mermaid
graph TD
    subgraph "UI Layer"
        A["AnalyticsScreen"]
        B["ResumenEdoCuenta"]
        C["Dashboard"]
    end
  
    subgraph "Provider Layer"
        D["DataProvider"]
    end
  
    subgraph "Cache Strategy"
        E["CacheService"]
        F["Shared Preferences<br/>(Datos no sensibles)"]
        G["Secure Storage<br/>(Datos sensibles)"]
        H["Memory Cache<br/>(Sesión actual)"]
    end
  
    subgraph "Backend"
        I["PluriOne API"]
        J["Oracle Database"]
    end
  
    A --> D
    B --> D
    C --> D
  
    D -->|"Verificar cache"| E
    E -->|"Cache hit"| D
    E -->|"Cache miss"| I
  
    E --> F
    E --> G
    E --> H
  
    I --> J
    I -->|"Nuevos datos"| E
  
    E -->|"Actualizar cache"| F
    E -->|"Actualizar cache"| G
    E -->|"Actualizar cache"| H
```

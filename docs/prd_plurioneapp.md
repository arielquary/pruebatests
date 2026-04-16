# Product Requirements Document (PRD): PluriOne Mobile App

## 1. Introducción

[cite_start]PluriOne es una plataforma financiera utilizada por grupos financieros en México para la administración de fondos, cajas de ahorro y planes de pensiones, entre otros. [cite_start]La plataforma permite crear diversos sistemas financieros mediante la personalización de reglas de negocio.

Este documento describe los requisitos para la aplicación móvil de PluriOne. [cite_start]El propósito de esta aplicación es servir como una herramienta de consulta para que los participantes puedan revisar reportes e información de sus cuentas.

## 2. Audiencia Objetivo

[cite_start]Los usuarios principales de esta aplicación son los **participantes** de los fondos, cajas de ahorro o planes de pensiones administrados en la plataforma PluriOne.

## 3. Arquitectura del Sistema

[cite_start]La aplicación móvil se conectará a la infraestructura de backend existente de PluriOne. [cite_start]La plataforma actual está construida en Java, utiliza una base de datos Oracle y se conecta a través de un servicio WebLogic.

## 4. Características y Funcionalidades de la App

La aplicación se centrará en la consulta de información. [cite_start]Las funciones de administración se realizan exclusivamente a través de la plataforma web de administración.

A continuación se detallan las pantallas y funcionalidades requeridas para la aplicación móvil:

### 4.1. Acceso y Autenticación
* [cite_start]**Splash Screen**: Se mostrará una pantalla de inicio (splash screen) al abrir la aplicación.
* [cite_start]**Login**: La aplicación debe presentar una pantalla de inicio de sesión para que los usuarios se autentiquen y accedan a su información.

### 4.2. Pantalla Principal y Navegación
* [cite_start]**Pantalla Principal**: Después del login, el usuario accederá a una pantalla "Principal" que funcionará como el dashboard central.
* [cite_start]**Menú de Navegación (Drawer)**: Se podrá acceder a un menú lateral (Drawer) desde la pantalla Principal a través de un ícono. [cite_start]Este menú contendrá los accesos a las diferentes secciones de la app.

### 4.3. Consulta de Cuentas y Movimientos
* [cite_start]**Análisis Anual de Ingresos**: El usuario podrá acceder a una pantalla de "Análisis del Año – Ingresos". [cite_start]Esta vista se abrirá al hacer clic en la tarjeta de "Mis Cuentas" desde la pantalla Principal.
* [cite_start]**Análisis Anual de Egresos**: La aplicación deberá contar con una pantalla para el "Análisis del Año – Egresos".
* **Resumen de Estado de Cuenta**:
    * [cite_start]El menú de navegación (Drawer) incluirá un enlace al "Resumen de Estado de Cuenta".
    * [cite_start]Esta sección permitirá consultar información detallada como el "Saldo de Aportaciones".

## 5. Flujo de Pantallas

El flujo de navegación propuesto basado en las funcionalidades es el siguiente:

1.  [cite_start]**Splash** -> **Login**.
2.  [cite_start]**Login** -> **Principal**.
3.  [cite_start]**Principal** -> Clic en tarjeta "Mis Cuentas" -> **Análisis del Año – Ingresos**.
4.  [cite_start]**Principal** -> Clic en ícono de Menú -> **Apertura de Drawer**.
5.  [cite_start]**Drawer** -> Clic en "Resumen de Estado de Cuenta" -> **Pantalla de Resumen de Estado de Cuenta**.
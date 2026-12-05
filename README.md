# FlowTrack

**Aplicación de escritorio para la gestión de finanzas personales**

Registra ingresos, gastos, transferencias, deudas y objetivos de ahorro, y consulta tu resumen financiero del mes de un vistazo.

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Swing-5382A1?style=for-the-badge&logo=java&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-8-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![License](https://img.shields.io/badge/Licencia-MIT-green?style=for-the-badge)

<img src="screenshots/home.png" alt="Pantalla de inicio de FlowTrack" width="850">

---

## Índice

- [Sobre el proyecto](#-sobre-el-proyecto)
- [Funcionalidades](#-funcionalidades)
- [Stack tecnológico](#️-stack-tecnológico)
- [Arquitectura](#️-arquitectura)
- [Instalación y ejecución](#-instalación-y-ejecución)
- [Usuarios de prueba](#-usuarios-de-prueba)
- [Capturas de pantalla](#-capturas-de-pantalla)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Posibles mejoras](#-posibles-mejoras)
- [Autor](#-autor)
- [Licencia](#-licencia)

## Sobre el proyecto

**FlowTrack** es una aplicación de escritorio desarrollada en **Java 21 con Swing** que permite a varios usuarios llevar el control de su economía personal. Toda la información se guarda en una base de datos **SQLite embebida**, por lo que no hace falta instalar ni configurar ningún servidor.

Es el **proyecto integrador** del ciclo formativo de **Desarrollo de Aplicaciones Multiplataforma (DAM)**, y reúne en una sola aplicación interfaces gráficas, acceso a datos con JDBC, programación orientada a objetos y el patrón MVC.

## Funcionalidades

| Módulo | Descripción |
|---|---|
| **Inicio de sesión y registro** | Autenticación por correo y contraseña, con cierre automático tras 3 intentos fallidos. |
| **Panel de inicio** | Resumen financiero del mes en curso. |
| **Transacciones** | Registro de ingresos, gastos (8 categorías) y transferencias entre usuarios registrados. |
| **Deudas** | Alta y seguimiento con monto total, pendiente, fecha de vencimiento y estado automático (`EN PROGRESO` / `FINALIZADO`). |
| **Objetivos financieros** | Metas de ahorro con coste objetivo, ahorro mensual sugerido y tiempo estimado. |
| **Estadísticas** | Visión global acumulada de ingresos, gastos, transferencias, deudas y objetivos. |
| **Perfil** | Cambio de nombre y contraseña con validaciones, y cierre de sesión. |
| **Guía de uso** | Ayuda integrada que documenta cada sección de la app. |

## Stack tecnológico

| Tecnología | Uso |
|---|---|
| **Java 21** | Lenguaje principal |
| **Swing** (`javax.swing`) | Interfaz gráfica de escritorio |
| **SQLite** + `sqlite-jdbc` 3.49 | Base de datos embebida |
| **JDBC** (`PreparedStatement`) | Acceso a datos con consultas parametrizadas |
| **Gradle 8** (wrapper incluido) | Compilación, dependencias y ejecución |

## Arquitectura

El proyecto sigue el patrón **Modelo-Vista-Controlador (MVC)**:

```
┌──────────────┐      ┌──────────────────┐      ┌──────────────────────┐
│     view     │ ───▶ │     control      │ ───▶ │        model         │
│ Paneles Swing│ ◀─── │ AppControlador   │ ◀─── │ Entidades + bbdd/    │
└──────────────┘      └──────────────────┘      └──────────┬───────────┘
                                                           │ JDBC
                                                           ▼
                                                 ┌──────────────────────┐
                                                 │   SQLite (BBDD/)     │
                                                 └──────────────────────┘
```

- **`model`**: entidades del dominio (`Usuario`, `Gasto`, `Ingreso`, `Deuda`…) y la capa `bbdd`, con una clase por tabla que encapsula el acceso a datos.
- **`view`**: paneles Swing. `MainView` organiza la navegación con una barra lateral y un `CardLayout`, y `UIUtils` centraliza la paleta de colores y los estilos.
- **`control`**: coordina el inicio de sesión, el registro y la sesión activa (`SesionUsuario`, implementado como *singleton*).

## Instalación y ejecución

### Requisitos

- **JDK 21** o superior ([descargar Temurin](https://adoptium.net/))
- **Git**

> No hace falta instalar SQLite ni ninguna otra dependencia: el driver JDBC y la base de datos de prueba vienen incluidos en el repositorio.

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/Kalrezor/Flow-Track-DAM-Integrador.git
cd Flow-Track-DAM-Integrador

# 2. Ejecutar la aplicación
./gradlew run        # Linux / macOS
.\gradlew.bat run    # Windows
```

La primera vez, Gradle descargará lo necesario automáticamente.

## Usuarios de prueba

La base de datos incluida trae estos usuarios con datos de ejemplo, para que puedas probar la app sin registrarte:

| Correo | Contraseña |
|---|---|
| `carlos@gmail.com` | `1234abcd` |
| `laura@gmail.com` | `1234abcd` |
| `miguel@gmail.com` | `1234abcd` |

> Para crear tu propio usuario, pulsa **"Crear Cuenta"** en la pantalla de inicio de sesión. El correo debe tener el formato `nombre@gmail.com` y la contraseña al menos 8 caracteres.

## Capturas de pantalla

| Inicio de sesión | Transacciones |
|:---:|:---:|
| ![Login](screenshots/login.png) | ![Transacciones](screenshots/transacciones.png) |
| **Deudas** | **Objetivos financieros** |
| ![Deudas](screenshots/deudas.png) | ![Objetivos](screenshots/objetivos.png) |
| **Estadísticas** | **Perfil de usuario** |
| ![Estadísticas](screenshots/estadisticas.png) | ![Perfil](screenshots/perfil.png) |
| **Guía de uso** | |
| ![Guía](screenshots/guia.png) | |

## Estructura del proyecto

<details>
<summary>Ver árbol de directorios</summary>

```
Flow-Track-DAM-Integrador/
├── src/
│   └── com/dam/finanzas/
│       ├── main/
│       │   └── Inicio.java                  # Punto de entrada (main)
│       ├── control/
│       │   └── AppControlador.java          # Controlador de login y registro
│       ├── model/
│       │   ├── Usuario.java
│       │   ├── Gasto.java
│       │   ├── Ingreso.java
│       │   ├── Deuda.java
│       │   ├── ObjetivoFinanciero.java
│       │   ├── Transferencia.java
│       │   ├── SesionUsuario.java           # Singleton de sesión activa
│       │   └── bbdd/
│       │       ├── ConexionBBDD.java        # Gestión de la conexión SQLite
│       │       ├── TablaUsuario.java
│       │       ├── TablaGastos.java
│       │       ├── TablaIngresos.java
│       │       ├── TablaDeuda.java
│       │       ├── TablaObjetivoFinanciero.java
│       │       ├── TablaTransferencia.java
│       │       └── TablaEstadistica.java
│       └── view/
│           ├── UIUtils.java                 # Paleta de colores y helpers de estilo
│           ├── LoginView.java
│           ├── RegisterView.java
│           ├── MainView.java                # Ventana principal con sidebar y CardLayout
│           ├── TransaccionesView.java
│           ├── DeudasView.java
│           ├── ObjetivosView.java
│           ├── EstadisticasView.java
│           ├── PerfilView.java
│           └── GuiaView.java
├── BBDD/
│   └── Prueba1PIntegrador.db               # Base de datos SQLite con datos de prueba
├── lib/
│   └── sqlite-jdbc-3.49.1.0.jar            # Driver JDBC para SQLite
├── screenshots/                            # Capturas usadas en este README
├── build.gradle
├── settings.gradle
└── gradlew / gradlew.bat
```

</details>

## Posibles mejoras

Ideas para seguir evolucionando el proyecto:

- [ ] **Hash de contraseñas** (BCrypt o Argon2) en lugar de guardarlas en texto plano.
- [ ] **Gráficos** en el módulo de estadísticas (por ejemplo, con JFreeChart).
- [ ] **Exportar movimientos** a CSV o PDF.
- [ ] **Tests unitarios** con JUnit para la capa de modelo y acceso a datos.
- [ ] **Validación de correo** genérica (ahora solo se aceptan direcciones `@gmail.com`).
- [ ] **Empaquetado** como ejecutable nativo con `jpackage`.

## Autor

[![Alejandro](https://img.shields.io/badge/Alejandro-161b22?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kalrezor)

Proyecto desarrollado como trabajo integrador del ciclo formativo de **Desarrollo de Aplicaciones Multiplataforma (DAM)**.

## Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.

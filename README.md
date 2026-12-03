# 🎓 Sistema Escolar Integral - Gestión de Archivos (Actividad 41)

Este proyecto es la culminación de un sistema escolar completo. Implementa un servidor backend desde cero en **C++** (usando sockets puros) y un frontend en **HTML, CSS y JavaScript**. 

Esta versión añade la **Gestión de Archivos**, permitiendo a los usuarios autenticados subir documentos, listarlos y descargarlos de forma segura.

---

## 🚀 Características Principales

* **Backend en C++:** Servidor HTTP ligero sin dependencias externas.
* **Autenticación y Autorización:** Sistema de login con cookies y roles (Admin, Maestro, Alumno).
* **Panel Administrativo:** CRUD completo para la gestión de usuarios.
* **Gestión de Archivos:** 
  * Subida de archivos (imágenes, PDFs, TXT) mediante `multipart/form-data`.
  * Límite de tamaño (10 MB) por seguridad.
  * Descarga forzada con `Content-Disposition: attachment`.
* **Seguridad:** 
  * Sanitización de nombres de archivos (protección contra *Path Traversal*).
  * Nombres únicos en disco (Timestamp) para evitar colisiones.
  * Validación de sesión en todas las rutas.

---

## 🏗️ Arquitectura del Sistema

El proyecto está organizado de la siguiente manera:

```text
Mi-Proyecto/
│
├── servidor.cpp       # Servidor en C++ (API, Sockets, Archivos y Roles)
├── cuentas.txt        # Base de datos de Usuarios (Nombre|User|Pass|Rol)
│
├── data/
│   └── uploads/       # Carpeta donde se guardan los archivos subidos
│       └── index.txt  # Registro de metadatos de los archivos
│
├── index.html         # Pantalla de Login
├── panel.html         # Menú principal del usuario
├── admin.html         # Panel Administrativo (Solo Admin)
├── archivos.html      # Nueva sección para Gestión de Archivos
│
├── styless.css        # Estilos globales del sistema
├── app.js             # Lógica del panel de alumnos
├── admin.js           # Lógica del Panel Administrativo
└── mi.png             # Logo del sistema

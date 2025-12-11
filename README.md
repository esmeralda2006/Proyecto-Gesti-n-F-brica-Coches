🚗🏭 Gestor de Fábrica Honda

Aplicación de consola en C# (.NET) conectada a MySQL/MariaDB, diseñada para gestionar los datos de una fábrica de coches Honda. Incluye menús interactivos para administrar coches, modelos, colores y paquetes de extras, simulando procesos reales de fabricación.

🎯 Objetivo

Digitalizar la gestión de una planta automotriz mediante una herramienta sencilla pero robusta que permita registrar, editar y consultar información de vehículos y sus componentes.

🧩 Funcionalidades principales
🛠️ Gestión por ID lógico

Cada entidad (Coche, Modelo, Color, Paquete) utiliza un ID lógico ascendente independiente del ID real de la base de datos.

📋 Menús disponibles

🚗 Administrar Coches

📄 Administrar Modelos

🎨 Administrar Colores

🔧 Administrar Extras (Paquetes)

🚪 Salir

🔄 Submenús generales

Listar

Añadir

Editar por ID lógico

Volver

🚗 Gestión avanzada de Coches

Crear coches con datos mínimos (VIN y modelo).

Completar información por fases: color, motor, paquete, observaciones.

Ver datos completos con JOIN a modelo, color y extras.

Evitar errores como asignar un motor ya montado en otro coche.

🔍 Validaciones

VIN de 17 caracteres.

No permitir duplicar ID lógico.

Manejo de errores de BD (FK, UNIQUE) con mensajes claros.

Notificación si se intenta editar un ID no existente.

🏗️ Tecnologías utilizadas

C# .NET 6/7/8

MySQL/MariaDB

Arquitectura Modelo – Vista – Controlador (MVC)

Conexión centralizada mediante una única cadena de conexión.

🧪 Ejemplo rápido de uso

Crear modelo ID 1: Civic.

Crear color ID 1: Negro Cristal.

Crear paquete ID 2: Sport.

Registrar coche ID 1 con VIN y modelo.

Completar coche asignando color, paquete y motor.

Listar coches y ver su estado final.

🗄️ Base de datos usada (para pruebas)

Host: 82.223.102.153

Puerto: 3306

Usuario: fabrica_user

Contraseña: Honda2025!

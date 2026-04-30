Trade Management Report 📊
Trade Management Report es un ecosistema integral desarrollado en Java diseñado para la administración, control y auditoría de flujos comerciales. Este sistema no solo gestiona el inventario y las ventas en tiempo real, sino que se especializa en la generación de reportes detallados para la toma de decisiones estratégicas.

✨ Características Principales
Reportería Especializada: Generación de informes detallados de ventas por folio, vendedor, cliente y métodos de pago, incluyendo cálculos automáticos de subtotales.

Gestión de Inventario Inteligente: Control de stock con soporte para entradas de mercancía vinculadas a proveedores específicos.

Módulo de Ventas Transaccional: Registro de transacciones complejas mediante operaciones atómicas (SQL Transactions), garantizando que el stock solo se descuente si la venta se completa exitosamente.

Control de Arqueo: Funcionalidad para apertura y cierre de caja, permitiendo un seguimiento preciso del flujo de efectivo inicial y final.

Administración de Entidades: CRUDs completos para Clientes, Proveedores, Categorías, Productos y Usuarios.

🛠️ Stack Tecnológico
Lenguaje: Java 8+

Arquitectura: DAO (Data Access Object) para una separación limpia entre la lógica de negocio y la persistencia.

Base de Datos: MariaDB / MySQL.

Librerías: JDBC para conectividad y Swing para la interfaz de usuario con estética nativa.

📂 Estructura de Paquetes (DAO)
El corazón del sistema reside en sus objetos de acceso a datos:

DAO	Funcionalidad Clave
VentaDAO	Maneja transacciones complejas y reportes detallados con Joins.
ProductoDAO	Gestiona el catálogo y la búsqueda por códigos de barras.
EntradaInventarioDAO	Implementa lógica de incremento de stock y registro de auditoría.
ArqueoDAO	Controla los tiempos y montos de apertura/cierre de caja.
UsuarioDAO	Gestión de credenciales y roles de sistema.
🚀 Configuración e Inicio Rápido
1. Requisitos de Base de Datos
Asegúrate de tener un servidor MariaDB activo. El sistema busca la base de datos sistema_comercio:

SQL
-- Ejemplo de la conexión centralizada en TradeManagementSystem.java
String url = "jdbc:mariadb://localhost:3306/sistema_comercio";
String user = "root";
String pass = ""; 
2. Ejecución
El punto de entrada principal es com.trade.TradeManagementSystem. Al iniciar:

Se verifica la conexión con el servidor de datos.

Se aplica el SystemLookAndFeel para una experiencia de usuario integrada.

Se lanza el panel de control (por defecto: EntradaInventarioFrame).

🛡️ Integridad y Seguridad
El sistema está diseñado para fallar de manera segura. En procesos críticos como el registro de ventas o entradas de inventario, se utiliza un bloque de Transacción:

Rollback: Si el stock es insuficiente o hay un error de red, el sistema revierte todos los cambios previos.

Commit: Solo cuando todos los inserts y updates son exitosos, los datos se consolidan en el servidor.

Trade Management Report - Precisión técnica en cada transacción.
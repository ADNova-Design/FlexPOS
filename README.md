# FlexPOS - Sistema de Punto de Venta

Sistema de Punto de Venta (POS) inteligente, offline y sin mensualidades, diseñado para pequeños y medianos negocios.

## 📋 Características Principales

- **Ventas rápidas**: Interfaz táctil optimizada para cajeros
- **Control de inventario**: Stock en tiempo real, alertas de bajo stock
- **Gestión de clientes**: Historial de compras, deuda, límite de crédito
- **Turnos de caja**: Apertura/cierre ciego con arqueo de efectivo
- **Múltiples métodos de pago**: Efectivo, transferencia, mixto
- **Reportes y estadísticas**: Ventas por día/mes, productos más vendidos
- **Bitácora de auditoría**: Registro completo de acciones del sistema
- **Actualizaciones automáticas**: Verifica nuevas versiones desde GitHub
- **100% Offline**: Funciona sin conexión a internet
- **Multi-arquitectura**: Instalador para Windows 32 y 64 bits

## 🎯 Roles de Usuario

| Rol | Accesos |
|-----|---------|
| **Administrador** | Acceso total: Dashboard, Ventas, Productos, Clientes, Historial, Reportes, Bitácora, Ajustes, Usuarios |
| **Supervisor** | Dashboard, Ventas, Productos, Clientes, Historial, Reportes |
| **Cajero** | Dashboard, Ventas, Clientes, Historial, Reportes |

## 🔧 Instalación

1. Descarga el instalador `FlexPOS Setup 1.0.0.exe` desde [Releases](https://github.com/ADNova-Design/FlexPOS/releases)
2. Ejecuta el instalador como administrador
3. Sigue el asistente de instalación
4. Al abrir por primera vez, crea tu usuario administrador (PIN por defecto: 1234)
5. Configura los datos de tu negocio en **Ajustes → Negocio**

## 📱 Uso Básico

### Primera configuración
1. Inicia sesión como administrador
2. Ve a **Ajustes → Negocio** e ingresa: nombre, dirección, teléfono, impuesto, moneda
3. En **Ajustes → Usuarios** crea usuarios para tus cajeros/supervisores

### Gestión de productos
- **Productos**: Agrega, edita, importa/exporta desde Excel
- **Categorías**: Organiza tus productos
- **Inventario**: El stock se actualiza automáticamente al vender

### Ventas (POS)
1. Selecciona o busca productos (código de barras, nombre)
2. Ajusta cantidades
3. Selecciona cliente (opcional)
4. Elige método de pago: Efectivo / Transferencia / Mixto
5. Cobrar e imprimir ticket

### Turnos de caja
- **Abrir turno**: Ingresa monto inicial de efectivo
- **Vender**: Las ventas se registran en el turno activo
- **Cerrar turno**: Arqueo ciego (no muestra monto esperado), ingresa conteo real

### Clientes
- Registra clientes con nombre, teléfono, NIT
- Límite de crédito y control de deuda
- Historial de compras por cliente

### Reportes
- Dashboard con KPIs en tiempo real
- Ventas por período
- Productos más/menos vendidos
- Stock bajo

## 🔄 Actualizaciones

El sistema verifica automáticamente nuevas versiones en **Ajustes → Actualizar** (solo administrador). Si hay internet, consulta GitHub Releases y muestra si hay una versión más nueva disponible.

## 🛡️ Seguridad

- Base de datos SQLite local encriptada
- PIN para acceso de usuarios
- Bitácora inmutable de todas las acciones críticas
- Cierre de caja "ciego" para prevenir manipulaciones

## 💻 Requisitos

- Windows 10/11 (32 o 64 bits)
- 4 GB RAM mínimo
- 500 MB espacio en disco
- Resolución 1366x768 o superior

## 📞 Soporte

Para soporte técnico o consultas comerciales, contacta a través de los canales oficiales de ADNova Design.

---

**FlexPOS v1.0.0** — Desarrollado por ADNova Design
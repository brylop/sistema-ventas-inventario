# 🛒 Sistema de Ventas e Inventario

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)
![Dompdf](https://img.shields.io/badge/Reportes-Dompdf-orange)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green)

Sistema de ventas e inventario con control de roles y permisos: ventas, compras, gestión de
stock, caja por turnos y reportes en PDF. Construido en **PHP** con base de datos **MySQL**
y generación de PDF mediante **Dompdf**.

## ✨ Características

- **Ventas** — registro de ventas con su detalle.
- **Compras** — registro de compras a proveedores con su detalle.
- **Inventario** — control de productos, categorías y movimientos de inventario.
- **Proveedores y clientes** — administración de la cartera comercial.
- **Caja por turnos** — apertura/cierre de turnos y movimientos de caja.
- **Roles y permisos** — control de acceso granular (roles, permisos y su relación).
- **Reportes en PDF** — generación de documentos con Dompdf.
- **Usuarios** — autenticación y gestión de usuarios.

## 🛠️ Tecnologías

- **Backend:** PHP (estructura modular)
- **Base de datos:** MySQL / MariaDB
- **Reportes:** Dompdf (PDF)
- **Frontend:** HTML, CSS, JavaScript
- **Entorno de desarrollo:** XAMPP / Apache

## 📋 Requisitos

- PHP 8.0 o superior
- MySQL 8.x o MariaDB

## 🚀 Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/brylop/sistema-ventas-inventario.git
   ```

2. **Crear e importar la base de datos**
   - Crea la base de datos e importa [`tienda_sistema.sql`](tienda_sistema.sql).

3. **Configurar la conexión**
   - Ajusta la configuración en `config/` con tus credenciales de MySQL.

4. **Levantar el proyecto**
   - Coloca la carpeta en `htdocs` de XAMPP y accede vía `http://localhost/mi_sistema/`.
   - Login en `modules/auth/login.php`.

## 🔑 Credenciales de demostración

| Usuario | Contraseña   |
|---------|--------------|
| `admin` | `Xvito2013$` |

> Credenciales correspondientes a los datos de ejemplo. Cámbialas antes de cualquier uso real.

## 📂 Estructura del proyecto

```
mi_sistema/
├── assets/            # CSS y JS
├── config/            # Configuración de conexión
├── core/              # Núcleo de la aplicación
├── includes/          # Componentes compartidos
├── modules/           # Módulos (auth, ventas, compras, inventario...)
├── dompdf/            # Librería Dompdf para PDF
├── index.php          # Punto de entrada
└── tienda_sistema.sql # Esquema y datos de ejemplo
```

## 📸 Capturas

_Próximamente._

## 👤 Autor

**Brayan Lopez** — [github.com/brylop](https://github.com/brylop)

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.

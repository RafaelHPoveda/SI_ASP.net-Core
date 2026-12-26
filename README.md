# Sistema de Inventario

Aplicación web para administrar bodegas, categorías, marcas y productos, hecha con **ASP.NET Core MVC** y **.NET 7**. Usa vistas Razor en el frontend, Entity Framework Core con SQL Server para los datos y una arquitectura separada por capas.

## Funcionalidades

- **Bodegas, categorías y marcas:** crear, editar, listar y eliminar, con validación de nombres repetidos.
- **Productos:** número de serie, precio, costo, categoría, marca, producto padre e imagen. Al cambiar o eliminar un producto, también se reemplaza o borra su imagen.
- **Tablas interactivas:** búsqueda, orden y paginación con DataTables, cargadas por AJAX.
- **Avisos y confirmaciones** con Toastr y SweetAlert.
- **Cuentas de usuario** con ASP.NET Core Identity.

## Arquitectura

```text
SistemaInventarioV7.sln
├── SistemaInventarioV7/              # Aplicación web: controladores, vistas Razor y archivos estáticos
│   └── Areas/
│       ├── Admin/                    # Bodegas, categorías, marcas y productos
│       ├── Inventario/               # Página de inicio
│       └── Identity/                 # Cuentas de usuario
├── SistemaInventarioV7.AccesoDatos/  # DbContext, configuraciones, migraciones y repositorios
├── SistemaInventarioV7.Modelos/      # Entidades y ViewModels
└── SistemaInventarioV7.Utilidades/   # Constantes compartidas
```

El acceso a datos usa los patrones **Repositorio** y **Unidad de Trabajo**, y las entidades se configuran con Fluent API.

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Backend | C#, ASP.NET Core MVC, ASP.NET Core Identity |
| Datos | Entity Framework Core 7, SQL Server |
| Frontend | Razor, Bootstrap, jQuery, DataTables, Toastr, SweetAlert |

## Ejecutar en local

Necesitas el [SDK de .NET 7](https://dotnet.microsoft.com/download/dotnet/7.0) y SQL Server.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/RafaelHPoveda/SI_ASP.net-Core.git
   cd SI_ASP.net-Core
   ```

2. Revisa `DefaultConnection` en `SistemaInventarioV7/appsettings.json`. Por defecto usa SQL Server en `localhost` con autenticación de Windows.

3. Crea la base de datos:

   ```bash
   dotnet tool install --global dotnet-ef --version 7.0.5
   dotnet ef database update --project SistemaInventarioV7.AccesoDatos --startup-project SistemaInventarioV7
   ```

4. Inicia la aplicación:

   ```bash
   dotnet run --project SistemaInventarioV7 --launch-profile https
   ```

5. Abre `https://localhost:7128`.

## Estado del proyecto

- La relación entre bodegas y productos, con su cantidad, existe en la base de datos, pero todavía no tiene pantallas.
- Las páginas de administración aún no exigen iniciar sesión ni un rol. No lo publiques en internet sin agregar esa restricción.

# CodeIgniter 4 HMVC Modular Application with Shield

## Project Overview

This is a CodeIgniter 4 project with the Shield authentication library enabled, structured for HMVC (Hierarchical Model-View-Controller) modular development. The application is designed to be built as a collection of microservices, where each module represents a distinct feature or service.

## Key Features

1. **HMVC Modular Structure**: Modules are located in `/app/Modules/` and follow a standardized structure.
2. **Automatic Module Loading**: Routes and namespaces are automatically loaded from modules.
3. **Shield Authentication**: Integrated for user authentication and authorization.
4. **Module Generator**: A custom CLI command (`make:module`) to generate modules with optional CRUD and Model.
5. **PSR-4 Autoloading**: Modules are autoloaded via Composer and CodeIgniter's PSR-4 configuration.

## Directory Structure

```
app/
├── Commands/
│   └── MakeModule.php          # Custom CLI command for generating modules
├── Config/
│   ├── Autoload.php            # PSR-4 configuration (includes Modules namespace)
│   └── Routes.php              # Auto-loads module routes
├── Controllers/
│   ├── BaseController.php      # Base controller for application
│   └── Home.php                # Default controller
├── Modules/                    # HMVC modules (generated via make:module)
│   └── [ModuleName]/
│       ├── Config/
│       │   ├── Routes.php      # Module-specific routes
│       │   └── Menu.php        # Menu configuration for the module
│       ├── Controllers/
│       │   └── [ModuleName]Controller.php
│       ├── Models/             # (Optional) Generated if model is selected
│       │   └── [ModelName].php
│       ├── Views/
│       │   ├── layouts/        # Layout files
│       │   ├── index.php       # Main view
│       │   ├── create.php      # (If CRUD enabled)
│       │   ├── edit.php        # (If CRUD enabled)
│       │   └── detail.php      # (If CRUD enabled)
│       └── Database/
│           ├── Migrations/     # Module-specific migrations
│           └── Seeds/          # Module-specific seeds
├── ... (other standard CodeIgniter 4 directories)
```

## Module Generation

The `make:module` command simplifies the creation of HMVC modules.

### Usage

```bash
php spark make:module <module_name>
```

### Process

1. **Prompts**:
   - Generate CRUD? (yes/no) [no]:
   - Add Model? (yes/no) [no]:
   - If adding a model: Model name (ex: UserModel):

2. **Generated Structure**:
   - Creates the module directory under `app/Modules/[Ucfirst(module_name)]/`
   - Generates:
     - Config/Routes.php
     - Config/Menu.php
     - Controllers/[Ucfirst(module_name)]Controller.php
     - Views/layouts/[module_name]\_layout.php
     - Views/index.php
     - (If CRUD) Views/create.php, edit.php, detail.php
     - (If Model) Models/[ModelName].php
   - Automatically registers the module's namespace in `app/Config/Autoload.php`
   - Creates necessary directories (Controllers, Models, Views, Database/Migrations, Database/Seeds)

### Example

```bash
php spark make:module blog
```

This will:

- Create `app/Modules/Blog/`
- Prompt for CRUD and Model options
- Generate the appropriate files
- Register `Modules\Blog` namespace in Autoload.php
- Output success message with configuration details

## Route Loading

Modules' routes are automatically loaded in `app/Config/Routes.php`:

```php
//Auto-Load Modules' Routes
$modulesPath = APPPATH . 'Modules/';
if (is_dir($modulesPath)) {
    foreach (scandir($modulesPath) as $module) {
        if ($module === '.' || $module === '..') {
            continue;
        }
        $routesPath = $modulesPath . $module . '/Config/Routes.php';
        if (file_exists($routesPath)) {
            include $routesPath;
        }
    }
}
```

Each module's `Config/Routes.php` should define routes within a group:

```php
use CodeIgniter\Config\Services;

$routes = Services::routes();

$routes->group('blog', ['namespace' => 'Modules\\Blog\\Controllers'], function($routes) {
    $routes->get('/', 'BlogController::index');
    // CRUD routes (if enabled)
});
```

## Autoloading

The `app/Config/Autoload.php` file includes the Modules namespace:

```php
public $psr4 = [
    APP_NAMESPACE => APPPATH,
    'Modules' => APPPATH . 'Modules',
];
```

This allows classes in `app/Modules/*` to be autoloaded under the `Modules` namespace.

## Shield Integration

The Shield library is enabled and configured. Authentication routes are loaded via:

```php
service('auth')->routes($routes);
```

This is placed in `app/Config/Routes.php` before the module route loading.

## Building Microservices

Each module can be developed as a independent microservice:

- Contains its own controllers, models, views
- Has its own routes (prefixed with the module name)
- Can have its own database migrations and seeds
- Can be enabled/disabled by simply adding/removing the module folder
- Menu items are automatically registered via `Config/Menu.php` (if the system uses it)

## Getting Started

1. Install dependencies: `composer install`
2. Environment setup: Copy `.env.example` to `.env` and configure
3. Run migrations: `php spark migrate` (includes Shield and any module migrations)
4. Generate a module: `php spark make:module <module_name>`
5. Access the module at: `http://your-domain/<module_name>`

## Notes

- The module generator uses interactive prompts for configuration.
- Generated controllers extend `App\Controllers\BaseController`.
- Views use Bootstrap 5 for styling (in the layout).
- Menu items are configured to appear in a sidebar (if the template supports it).
- Always check the generated files and adjust as needed for your specific requirements.

## Conclusion

This setup provides a solid foundation for building a modular, maintainable CodeIgniter 4 application with HMVC architecture. The automatic loading of routes and namespaces, combined with the module generator, streamlines the development process and enforces consistency across modules.
